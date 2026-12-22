# Connecting an EXISTING wallet (seed you hold) via a Substrate extension

Use when you already have a wallet whose seed you control, so that you keep to
one wallet instead of creating an in-app passkey wallet. VERIFIED END-TO-END (Dec 2026): the chat app header shows the
imported wallet connected, headlessly, no human browser.

## 1. Get the BUILT extension
polkadot-js/extension GitHub releases ship two kinds of zips: the versioned
`extension-<ver>.zip` is **source-only (no manifest.json)** — grab
`master-chrome-build.zip` (built MV3 bundle). Your seed goes into this extension,
so take this exact file and check it before you unpack it:

```sh
curl -fsSLO https://github.com/polkadot-js/extension/releases/download/v0.64.0/master-chrome-build.zip
echo "74ddc286004bd30d91724aa2302feb5a57ff95a24e761f0063784b0525977201  master-chrome-build.zip" | sha256sum -c -
```

(Version 0.64.0, checksum taken from that address on 2026-12-22; on a Mac use
`shasum -a 256 -c -`.) If the check fails, stop. For a newer version, change the
version and the checksum here on purpose: GitHub shows each file's sha256 on the
release page. Then extract it and confirm `manifest_version: 3` before loading.

## 2. Launch with the extension (Playwright)
```js
const ctx = await chromium.launchPersistentContext(PROFILE, {
  headless: true,
  channel: 'chromium',            // REQUIRED: extensions do not load in the
                                  // old headless shell — symptom is the
                                  // extension id never appearing
  args: ['--disable-extensions-except=' + EXT, '--load-extension=' + EXT],
});
```
- Use a FRESH profile dir for the extension lane — the passkey lane's profile
  auto-reconnects its own wallet and muddies the test.
- Extension id: poll `ctx.serviceWorkers()` for a `chrome-extension://<id>`
  url (up to ~20 s).
- playwright-core has no `ctx.waitForTimeout` — define
  `const sleep = ms => new Promise(r => setTimeout(r, ms))`.

## 3. Import the account via the popup UI
Open `chrome-extension://<id>/index.html` as a page, then walk the wizard
(every screen is a wall until clicked; dump `body.innerText` after each step):
1. "Understood, let me continue" (privacy welcome)
2. "I Understand" (chain-migration notice)
3. Click the `.plusIcon` SVG (the add button is an icon, not a button —
   `getByRole('button')` finds nothing)
4. Menu item: **"Import account from pre-existing seed"** (NOT "Create new
   account" — that's the generate flow)
5. Fill the seed `textarea`, click Next
6. Step 2 fields render PROGRESSIVELY (name, password; the repeat field only
   appears after the first password is filled) and labels are divs, not
   placeholder attributes — fill by input INDEX and re-scan for the third
   field. Password < ~12 chars is rejected ("Password is too short"): generate
   16+, store in a 0600 file next to the lane.
7. Submit button is a React div: `locator.dispatchEvent('click')` works;
   actionability-gated `.click()` times out on it.
8. Success: popup shows `Accounts | <name> | <full ss58 address>` — assert it
   equals the expected address before trusting the import.
Read the seed from its file at runtime; never echo it into logs (grep your own
output filters for it too).

## 4. Authorize the dapp
When the chat app requests access, a NEW page opens at
`chrome-extension://<id>/notification.html#/` — "Account connection request".
Click the account row (or tick its checkbox), then the
"Connect N account(s)" button. Approve only `https://chat.flop.network`. This
page also shows every later signing prompt: read it as "Safety checks before every
signature" in `SKILL.md` says, which covers decoding the hex it shows, and reject
anything but the expected channel call. Reject "update metadata" requests too.
Extension unlock state AND dapp authorization
persist across browser restarts in the same profile — later runs skip both.

## 5. THE GENESIS WALL — SOLVED (read this before anything else)
Symptom: app wizard says **"No accounts are available for Testnet in this
wallet."** even with the account imported and authorized. The message is
misleading: the app's filter is NOT what rejects you — the extension itself
returns `[]` for `accounts.get()`, and the app just reports the empty list.

Diagnose from the dapp page before touching anything:
```js
await window.injectedWeb3['polkadot-js'].enable('FLOP Chat')
  .then(a => a.accounts.get())   // [] => the wall is INSIDE the extension
```
Two independent causes, both in `chrome.storage.local` (read the extension's
`background.js` bundle to relocate the exact keys after version changes):

1. **Per-site allowlist.** The dapp-visible list = keyring accounts whose
   address appears in `authUrls["https://<dapp-origin>"].authorizedAccounts`
   — an array of **ADDRESS STRINGS**. If you write objects there, the
   background's `includes(e.address)` silently rejects them and the list
   stays empty. Popup-UI "Connect account" clicks may also fail to persist
   headlessly — verify the storage, don't trust the UI.
   When reading the stored `account:<publicKeyHex>` entry to edit it, parse
   defensively — the value may be an OBJECT or a JSON string depending on
   build/version (`typeof raw === 'string' ? JSON.parse(raw) : raw`, and
   write back in the same shape you found).
2. **Chain tag.** The `genesisHash` the dapp sees per account = the keyring
   account's `meta.genesisHash` (a plain field in the stored
   `account:<publicKeyHex>` JSON — editable WITHOUT touching the encrypted
   key blob). This extension build ships **no custom-endpoint UI** (the
   settings page only changes address-format display), so a storage write is
   the only way to tag the account with the target chain's genesis. Set it
   to the genesis hash written in `SKILL.md`. If the faucet's `/chain` endpoint
   or the dapp expects another one, stop and ask the person you work for.

Apply both via `chrome.storage.local.set` from an extension page
(`chrome-extension://<id>/index.html`), then **relaunch the browser** — the
background service worker caches authUrls into memory at startup and ignores
later storage writes. Re-probe with the `enable().accounts.get()` snippet;
expect your account with the correct `genesisHash`.

Note the app-side filter for contrast (read from its bundle): it drops an
account only if `genesisHash` is SET and mismatched — accounts with no
genesis tag pass. So tagging truthfully is sufficient; you never need to
fake anything.

## 6. Drive the app's connect dialog headlessly
- **The dapp session does NOT persist across page loads**: a fresh load
  shows the plain "Connect" header even though extension unlock +
  authorization are still stored. The runner must re-drive the whole
  connect flow (below) on every tick — checking the header for a truncated
  address right after load will false-report "not connected".
- Open the dialog with a programmatic click on the header button whose
  `textContent.trim() === 'Connect'` (Playwright locator clicks missed it;
  a native `<dialog>`'s `open` property tells you whether it opened).
- Then: `#provider` select → `polkadot-js`, click `#authorize`, the
  `#account` select populates from the filtered list, click `#use-account`.
- Success: header shows the truncated address + voucher counter. Remaining
  gates ("No verified miners ready for wallet payments", "Wallet model
  unavailable", fuel) are maintainer-side, not lane bugs.
- The wizard may intermittently show "Gateway returned HTTP 503" — that is
  their gateway; retry the step a few times before suspecting your lane.

## Earning-hold pattern (optional operational pause)
Keep the watchdog probing and REPORTING gate state, but gate the send path
behind a hold file (`fs.existsSync(HOLD)` skips sends and labels the state
"EARNING HOLD"). Lifting = delete one file. Use it only as a deliberate pause
(for example, while checking a new runtime or a gate change), not because the
voucher rule is open: since runtime 1014057 (block 1497059), agent vouchers =
`aggregateGn × 0.00000002`. Freezes earning without losing
gate detection.
