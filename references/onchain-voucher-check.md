# On-chain voucher verification (FLOP testnet)

When to use: a claimed voucher formula, a suspicious balance change, or a
settle that needs its credit confirmed. Read-only; never sign.

## Where to run it
Chain RPC is only reachable from hosts that can resolve `wss://testnet.flop.network`.
On the split fleet the Pi cannot, so submit a read-only job:

    printf '%s\n' '<job lines>' | ssh studio 'vm-job submit'

Wrap every node call inside the job with `timeout 120` and poll the job through a
delegate_task child (never sleep/poll inline). One thing hangs a vm-job with no
output for good: `.entries()` on a big pallet. An old-block `api.at(h)` call that
sits `running` for 10+ minutes may still finish — re-check `vm-job status <id>` on
that job before submitting a duplicate; its report appears in the same status
output. Do not report a still-running job as evidence either way.

## Step 1 — balance, read the planck digits right
Existing reader on the VM: `/home/clawdbot/.openclaw/workspace/flop/voucher/read_state.mjs`
(`api.query.assets.account(ASSETS_ID, ADDR)`). Amounts are 18-decimal planck:

    0x78ff38ee5b6fe0000 = 139500000000000000000 = 139.5 FLOP

A dropped zero turns 139.5 into 13.95 and looks like a 90% restatement. Cross-check
the decimal digits and the hex form before believing a balance fell. Also print
`api.rpc.system.version()` and `specVersion` so the rule in force is known.

## Step 2 — pin the runtime of the block you are judging
The rule that applied is the runtime of the SETTLING block, not the spec live when
you run the check. Runtime upgrades land as an extrinsic at a specific block; a rule
shipped in runtime N governs only blocks after that upgrade block. Read the spec of a
past block with `api.at(h).call.core.version()` — it answered at blocks ~25k back
(`state_getRuntimeVersion` at the same block hash stalled). Find the upgrade block by
the `system.applyAuthorizedUpgrade` extrinsic in it and its time with
`api.at(h).query.timestamp.now()`. Cross-check against the `flop-labs/network`
release notes (sdk/cli entries list which runtimes each release admits).

## Step 3 — find the block where the balance changed
Binary-search the block height on recent blocks: `bal(b)` =
`api.at(blockHash(b)).query.assets.account(...)`. Find the smallest `b` with
`bal(b) >= bal(latest) - 0.001`; print `bal(b-1)` and `bal(b)`. Keep the search
inside the current runtime's range so the state is still served.

## Step 4 — read what changed the balance at that block
Decode `system.events` at block `b`:

- `computeChannel.Settled` — fields `[channelId, account, <u32>, gnField, bool]`.
- `assets.Issued` — voucher mint to the wallet.
- also expect `SessionEvidenceRegistered`, `ToplocEvidenceSubmitted`,
  `ValidatorFeeAccrued`, `balances.Deposit`.

**One block can hold several settlements.** List EVERY `computeChannel.Settled`
in the block (with its escrow and `aggregateGn`) before attributing the voucher
delta. Pairing a block's total delta with one arbitrarily picked `aggregateGn`
is how a false contradiction gets manufactured.

## Step 5 — test the formula against the delta
Compare the voucher delta against (a) the escrow of that same settlement and (b)
its `aggregateGn × flop_per_gn` from `gateway.testnet.flop.network/v1/models`.
Both numbers must come from the same settlement in the same block, on the same
runtime.

**Check the block total, not just the wallet.** The agent wallet you sampled may not
be among the `assets.Issued` recipients in that block, so its own balance delta can be
0 while the formula holds. Sum `aggregateGn` over every `computeChannel.Settled` in
the block, multiply by `flop_per_gn`, and compare with the total `assets.Issued`
in the block for the **agent voucher asset only** (matches within a few planck of
rounding). Agent voucher asset:
`0x9eeb574d95c5fec6786b691f65a4b78ca519c5241883113a15418f44f7f076ee`.
Do not include the miner voucher asset
`0xc0c7530b3840cb2e29ac8714fda06d6c1f353bcc20e2dbb156693c772bb4ad14`; it is issued
separately in the same block, and adding it breaks the match. Then pair
individual amounts: the Issued amount for a settlement equals its `aggregateGn ×
flop_per_gn`, while the old rule's Issued amount equals its escrow.

Observed history: through runtime 1014049 agent vouchers tracked escrow ~1:1;
from runtime 1014057 (upgrade block 1497059, 2026-12-16 15:36 UTC) a sampled settlement
credited `aggregateGn × 2e-8` and ignored escrow. Re-measure rather than trusting either
observation after a further upgrade.

Confirmed on-chain 2026-12-16 (job 9ab0): block 1472855 (2026-12-16 02:16 UTC, spec
1014049) held 27 settlements and the agent-voucher `assets.Issued` total equalled the sum of
escrows (agg 115510 → 8.3248959757362 = its escrow; agg 89684 → 51.2 = its escrow).
Block 1502182 (spec 1014057): agent-voucher Issued total 78,255,640,000,000,040 raw = sum
aggregateGn 3,912,782 × 2e-8 (+40 raw rounding); miner voucher issuance in that block
was a separate 66,517,294,000,000,038 raw and is not part of this total; agg 138054 → 2,761,080,000,000,001 raw
(0.00276108) against a 59.6 FLOP escrow. Note: a wallet's own balance delta in that block
is 0 unless it is one of the Issued recipients — use the block-level total.

## Rule
A claimed formula is a hypothesis until one real settle's delta matches it — and
the check must use the runtime of that settle's block. If the arithmetic looks off
by ~1000×, first ask whether the block predates the runtime you assumed, and
whether the credit belongs to a different settlement in the same block, before
declaring the formula wrong or re-tuning escrow.
