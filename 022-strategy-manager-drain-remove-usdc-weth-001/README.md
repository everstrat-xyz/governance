# 022 — Remove the UniCL USDC/WETH 0.01% strategy and reweight the remainder

**Status:** ✅ **Executed** — operation `Done` in
[this transaction](https://etherscan.io/tx/0x76df89e108ac7d2db7f374d52daabe083c3888cf6e834bb91fca29eb6028e02f)
at block **26,605,134** (2026-12-11). One earlier send
([`0xe76e273c…15b5`](https://etherscan.io/tx/0xe76e273c3b09ae78ff6dee676f5a9ef4b1aee8ca44a8dad3736a4e7b8e7f15b5))
reverted out of gas — `FailedCall()`, the `setStrategyWeights` tail starved with a 3,185,282 limit —
and rolled back cleanly, leaving the operation `Ready`; the resend landed. Scheduled by DAO Safe
nonce 32 with 3 of 3 confirmations on 2026-12-06 15:01:23 UTC
([scheduling transaction](https://etherscan.io/tx/0x73acd64bffadb6debba3e0f7b45b4a5ef87667f2c249db66ab4dea90bf6e47f6) ·
[Safe transaction](https://app.safe.global/transactions/tx?safe=eth%3A0x1780C78eB50cD28dC349CEA8452eD1F7206D8fF9&id=multisig_0x1780C78eB50cD28dC349CEA8452eD1F7206D8fF9_0x9f1381e57cb6c1d0571fd11488ea3fbc228d7c3f8abd9234d843ad65d84d5de5)).

**Operation id:** `0x7a8f3236a1f877bedfb89c2ca6d198227559a251b2cafa7a30b15f323854e330` — independently computed from the queued bytes and reproduced by the mainnet timelock.

## What it changes

The DAO Safe schedules one five-call batch on the 48-hour timelock. The Controller withdraws
from the UniCL v2 USDC/WETH 0.01% strategy twice, then the batch pauses and deregisters that
strategy. The withdrawn ETH goes to the Controller and is available to the keeper's usual
`DepositExcess` path. The withdrawals cap the maximum request at the strategy's withdrawable
NAV at execution time and settle any pending performance fee.

The final call sets both deposit and withdrawal weights for the two remaining strategies.

| UniCL v2 strategy | Address | Deposit / withdrawal before | Deposit / withdrawal after |
|---|---|---|---|
| USDC/WETH 0.01% | `0x63B68CC99991429CA8a808125e446990Ae7fe669` | 15 / 15 | Deregistered |
| USDC/WETH 0.3% | `0xfbcC73fA67F50D38FB318991C6CAbD5A6f64014A` | 40 / 40 | 47 / 47 |
| WETH/USDT 0.3% | `0xE80bfd65A55855ead8Cb5f7040031426CB718Cc5` | 45 / 45 | 53 / 53 |

## Why

Inferred from the payload, pending the proposer's notes. The batch retires the 0.01% USDC/WETH
position and leaves the remaining allocation close to the existing 40:45 ratio. Normalizing
40 and 45 to a total of 100 gives 47.06 and 52.94 before rounding.

The second withdrawal follows [020](../020-strategy-manager-drain-remove-unicl-v1-strategies/).
The pause and force-removal sequence follows [021](../021-strategy-manager-drain-remove-uni-weth-strategy/).
The fifth call applies the new weights atomically with the removal.

## Transactions

The DAO Safe calls `Timelock.scheduleBatch` (`0x8f2a0bb0`) with zero ETH. The timelock later
uses `executeBatch` (`0xe38335e5`) for the same ordered calls. `S` is the USDC/WETH 0.01%
strategy in the table above.

| # | Target | Value | Call | Selector |
|---|---|---:|---|---|
| 0 | Controller `0x9097868dcbda5a630729015DE1ddeCd66d74052c` | 0 | `withdrawFromStrategy(S, type(uint256).max)` | `0xb53d0958` |
| 1 | Controller `0x9097868dcbda5a630729015DE1ddeCd66d74052c` | 0 | `withdrawFromStrategy(S, type(uint256).max)` | `0xb53d0958` |
| 2 | UniCLStrat `0x63B68CC99991429CA8a808125e446990Ae7fe669` | 0 | `pause()` | `0x8456cb59` |
| 3 | StrategyManager `0x94916ab93C669E7c734f844dB019Ce9449a3b5C9` | 0 | `forceRemoveStrategy(S)` | `0x428ea195` |
| 4 | StrategyManager `0x94916ab93C669E7c734f844dB019Ce9449a3b5C9` | 0 | `setStrategyWeights([0xfbcC…014A, 0xE80b…Cc5], [47, 53], [47, 53])` | `0xd19a58dc` |

### Parameters

| Name | Value |
|---|---|
| Safe transaction hash | `0x9f1381e57cb6c1d0571fd11488ea3fbc228d7c3f8abd9234d843ad65d84d5de5` |
| Timelock | `0xF0911198Ef0a4b4234546fa5F50d6d1D45091774` |
| Safe operation | `0` (Call) |
| Delay | `172800` seconds (48 hours) |
| Predecessor | `0x0000000000000000000000000000000000000000000000000000000000000000` |
| Salt | `0x0b51f7f7db2a82e71bd969945002a097be5ab75959c92eb12be29058f3af19ff` — copied from the queued transaction. Its preimage is unconfirmed. |

[018](../018-controller-upgrade-v1.1.0/) grants the timelock access to the Controller withdrawal
and [019](../019-strategy-manager-register-unicl-v2-strategies/) registers the three strategies.
Both operations were `Done` on the validation block. [021](../021-strategy-manager-drain-remove-uni-weth-strategy/)
was also `Done`, leaving the three strategies listed above. The queued payload uses a zero predecessor.

## Verification performed

Pre-schedule mainnet state pinned at [block 26,571,744](https://etherscan.io/block/26571744) on 2026-12-06.
The Safe reported nonce 32 and threshold 3, and the timelock reported a 48-hour minimum and
operation state `0` (Unset). The Safe contract reproduced the Safe transaction hash.
The raw schedule export matches the Safe Transaction Service bytes. Fresh ABI encoding of the
structured schedule matches the raw schedule. Encoding the same batch fields without the delay
reproduces the raw execution export and the local operation id.

All five proposal-specific Foundry fork checks passed:

| Check | Result |
|---|---|
| Exact 48-hour schedule, sent as the DAO Safe | Five `CallScheduled` events for the documented operation id. State changed from Unset to Waiting and became Ready at the scheduled timestamp. An early execution reverted with `TimelockUnexpectedOperationState` (`0x5ead8eb5`, expected state mask `0x04`). The scheduling call used 61,343 gas measured in the test. |
| Exact execution payload, sent as an unprivileged EOA once Ready on the fork | Five `CallExecuted` events. State became Done, the Controller received **1.080449057796457899 ETH**, and the removed strategy was paused and deregistered with zero reported NAV, ETH, USDC, and WETH. Both weights were 47 for USDC/WETH 0.3% and 53 for WETH/USDT 0.3%. The execution call used 1,911,868 gas measured in the test. Re-execution and re-scheduling both reverted with `0x5ead8eb5`. |
| Target already paused by the Security Safe | Execution reverted with `EnforcedPause()` (`0xd93c0665`). The operation stayed Ready, the strategy stayed registered, and the other weights remained 40 and 45. |
| Direct withdrawal from an unprivileged EOA | Reverted with `RegistryClientCallerHasNoneOfRoles` (`0x958c6bdf`). |
| Cancellation from the Security Safe | Returned the scheduled operation to Unset. |

The fork checked the exact 48-hour schedule separately from execution. The execution test set
the local fork's minimum delay to zero and changed only the scheduling delay word to zero,
keeping the same operation id and exact execution bytes while retaining fresh oracle data.
The gas measurements are for the timelock calls in Foundry and exclude Safe overhead.

The unchanged contracts fork suite returned **35 passed, 1 failed, 0 skipped** at the pinned block
and again at the chain tip. Both full-round-trip withdrawal tests passed. The existing
`UniCLStratUSDTForkTest.test_Fork_Withdraw_PartialSendsExactETHToReceiver` reverted with
`ConverterSwapFailed()`. At the pinned block, the trace showed the test's exact-output swap
requesting **132.956296 USDT** against **130.963793 USDT** of approved input. The proposal drains USDC/WETH and only changes the weights for WETH/USDT.

With `ETHEREUM_RPC_URL` set to a mainnet RPC endpoint, run the existing suite from the contracts repo.

```sh
MAINNET_RPC_URL="$ETHEREUM_RPC_URL" MAINNET_FORK_BLOCK=26571744 forge test --match-path 'test/fork/*'
```

## On-chain schedule

| Field | Verified value |
|---|---|
| Ethereum transaction | [`0x73acd64bffadb6debba3e0f7b45b4a5ef87667f2c249db66ab4dea90bf6e47f6`](https://etherscan.io/tx/0x73acd64bffadb6debba3e0f7b45b4a5ef87667f2c249db66ab4dea90bf6e47f6) |
| Safe nonce and confirmations | 32, 3 of 3 |
| Block | [26,571,919](https://etherscan.io/block/26571919) |
| Scheduled at | 2026-12-06 15:01:23 UTC |
| Executable from | 2026-12-08 15:01:23 UTC |
| `getTimestamp(operationId)` | `1796742083` |
| `getOperationState(operationId)` | `1` (Waiting) |

The Safe's on-chain `execTransaction` contains the exact timelock calldata in
[`01-schedule-raw.json`](01-schedule-raw.json). The receipt contains the Safe's
`ExecutionSuccess`, five `CallScheduled` events for this operation, and one `CallSalt`
with the recorded salt.

## Execution

Executed 2026-12-11 at block **26,605,134** in
[`0x76df89e1…e02f`](https://etherscan.io/tx/0x76df89e108ac7d2db7f374d52daabe083c3888cf6e834bb91fca29eb6028e02f),
gas used 2,527,068. Post-execution reads:

| Read | Result |
|---|---|
| `getOperationState(operationId)` | `3` — **Done** |
| `StrategyManager.strategyCount()` | `2` |
| `isStrategyRegistered(0x63B6…e669)` | `false` |
| `paused()` on the removed strategy | `true` |
| deposit / withdrawal weights, `0xfbcC…014A` and `0xE80b…Cc5` | `47 / 47` and `53 / 53` |
| Controller ETH | `0.0924` → `1.175968 ETH` (+`1.0835`) |
| Removed strategy holdings | `0 ETH`, `0 USDC`, `0.0000000635 WETH` dust (inside `MAX_NAV_RESIDUE` = 10) |

The first send used the estimate-derived limit (3,185,282) and reverted out of gas in the fifth
call; because a failed batch reverts atomically, nothing was applied and the operation stayed
`Ready`. The resend needed less gas (2.53 M), so the shortfall was marginal headroom, not a fixed
cost. Do not reuse the estimate as a limit for this batch.

## Cancelling

The DAO Safe or the Security Safe can call `Timelock.cancel(operationId)` while the operation
is Waiting or Ready.

## Risks

`forceRemoveStrategy` can deregister a strategy with residual inventory. The fork produced no
residue, and market conditions at execution can change the unwind. Replay the full batch close to
execution and check that the strategy is unpaused beforehand, the Controller receives the proceeds,
and the removal leaves no material NAV or token balance. A failed batch rolls back all five calls
and stays Ready. If the strategy was already paused, review or cancel the pending operation.

## Provenance

Reconstructed from the [Safe Transaction Service](https://api.safe.global/tx-service/eth/api/v1/multisig-transactions/0x9f1381e57cb6c1d0571fd11488ea3fbc228d7c3f8abd9234d843ad65d84d5de5/)
and the on-chain state at the validation block. The Safe service reports submission at
2026-12-06 06:39 UTC and three confirmations before Safe nonce 32 executed. The mined Safe
transaction confirms the calldata, salt, and predecessor recorded here.
