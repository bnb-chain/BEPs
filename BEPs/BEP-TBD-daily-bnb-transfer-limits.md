<pre>
  BEP: TBD
  Title: Opt-In Daily BNB Transfer Limits
  Status: Draft
  Type: Standards
  Created: 2026-12-15
</pre>

# BEP-TBD: Opt-In Daily BNB Transfer Limits

## 1. Summary

BNB Smart Chain accounts that have permanently opted out of EIP-7702 delegation can choose how much native BNB they may send per UTC day.

## 2. Motivation

Custodians and cold-wallet operators often apply withdrawal limits in their signing workflows. BSC currently accepts an otherwise valid native BNB transfer regardless of those off-chain policies. An account-level limit gives operators an additional control when a signing workflow is compromised. A public delay before a limit can be raised or removed gives operators time to detect the change.

Accounts set their policy once and continue to send ordinary transactions. Execution clients check the limit and record usage without requiring a wallet to call a contract for every transfer.

## 3. Specification

### 3.1 Activation and eligibility

The activating hard fork installs the `Protector` system contract with empty policy and usage storage before the first transaction of the first fork block. The proposed address is `0x0000000000000000000000000000000000002008`. The fork configuration must confirm that the address is available and that BEP-741's permanent opt-out is active by that block. [BEP-741](https://github.com/bnb-chain/BEPs/pull/741)

To manage a policy, an account sends a zero-value transaction to `Protector`. A write method operates only on `msg.sender` and checks for the exact BEP-741 opt-out marker in that account's current code. Under BEP-741 the marker executes empty code and prevents the account from installing a delegate, so only a signed transaction from the account can initiate its policy changes. Accounts with empty code or an ordinary delegation must complete the BEP-741 opt-out before enrolling. BSC treats direct signed transactions to `Protector` as ordinary user transactions. `Protector` has no administrator that can set or remove another account's limit.

### 3.2 Policy changes

Amounts are unsigned integers in wei. `UNLIMITED` is `2^192 - 1` and denotes the default policy. The finite range is `0` through `UNLIMITED - 1`, inclusive. A limit of zero disallows any covered positive transfer.

| Method | Behavior |
| --- | --- |
| `setDailyBnbLimit(uint192 limitWei)` | Sets a finite limit or requests removal with `UNLIMITED`. |
| `cancelDailyBnbLimitChange()` | Cancels the caller's pending change if the current block's timestamp is below its `readyAt`. Otherwise the call reverts. |
| `getDailyBnbLimit(address account)` | Returns `(uint192 storedLimitWei, uint192 pendingLimitWei, uint64 readyAt, uint64 usageDay, uint192 usedWei)` from the execution state, decoding both limits. The default record is `(UNLIMITED, UNLIMITED, 0, 0, 0)`. `readyAt == 0` indicates no pending change and returns `UNLIMITED` for `pendingLimitWei`. |

For a call to `setDailyBnbLimit` in block `H`, first resolve the caller's policy from the live state and `H.timestamp`. A pending change is effective for this calculation when `readyAt != 0` and `H.timestamp >= readyAt`. Materialize a matured change before comparing the requested limit with the effective limit.

- A requested limit below or equal to the effective limit becomes the stored limit and clears any pending change. This includes first enrollment from the default policy.
- A requested limit above the effective limit schedules that limit with `readyAt = H.timestamp + 259200` seconds (72 hours). Replacing a pending request restarts the delay. If the timestamp sum would exceed `uint64`, the call reverts.

Emit `DailyBnbLimitUpdated(address indexed account, uint192 limitWei)` under the first rule, `DailyBnbLimitChangeScheduled(address indexed account, uint192 limitWei, uint64 readyAt)` under the second rule, and `DailyBnbLimitChangeCancelled(address indexed account)` on successful cancellation. Automatic effect at maturity requires no transaction or event. Setting a limit through the first rule also cancels any pending change as part of the update.

### 3.3 Which policy a block enforces

For every transaction in `H`, read the policy from the post-state of `H`'s actual parent. Resolve it using `H.timestamp`. This makes enrollment, tightening, scheduling and cancellation in `H` visible to enforcement from the next block. A pending change in the parent state takes effect in the first block whose timestamp reaches `readyAt`, even if the contract still stores the pending record. Cancellation in that block is already too late. The activation block uses an empty policy snapshot.

The getter exposes the record in the queried state. To reconstruct the rule enforced for a historical block, use the parent record and the historical block's timestamp. To calculate its reported UTC-day usage, compare `usageDay` with the queried block's day.

### 3.4 Coverage and accounting

A user transaction is a signed transaction in the block body classified as ordinary under Parlia's system-transaction rules. A covered transfer is the positive `value` of a user transaction from a limited sender. This includes plain BNB transfers, payable calls and contract creation endowments. A transaction addressed to its own signer has zero covered value. Gas fees, protocol bookkeeping and system transactions are outside the budget. The rule only measures the outgoing native BNB principal from the enrolled EOA. BEP-20 balances, including wrapped BNB, and BNB held and spent by contracts are outside its scope. [BEP-20](./BEP20.md)

Use `day = floor(H.timestamp / 86400)`, where `H.timestamp` is the block header timestamp in whole Unix seconds. Read the sender's usage from the live state before executing the transaction. Usage from an earlier day is treated as zero. The first covered success in a new day writes the new day and its usage. Inbound funds and refunds sent back by a successful transaction do not replenish the budget. A policy change leaves recorded usage intact. Transfers made while unlimited do not accrue usage.

After the existing transaction prechecks and before processing any BEP-441 authorizations or entering the top-level call or creation, apply the quota check below. A quota violation makes the transaction invalid for this block. A builder must omit it and validators must reject a block that includes it, even if the destination would have reverted. A quota rejection creates no receipt and commits no nonce, fee or state changes. [BEP-441](./BEP-441.md#behavior) · [BSC state transition](https://github.com/bnb-chain/bsc/blob/master/core/state_transition.go)

```text
countUsage = false
if user transaction and tx.value > 0 and (tx.to is absent or tx.to != sender):
    limit = effectiveLimit(parentPostState, sender, H.timestamp)
    if limit != UNLIMITED:
        day = H.timestamp // 86400
        used = readUsage(liveState, sender, day)  # zero for a different day
        if used >= limit or tx.value > limit - used:
            reject transaction for this block
        countUsage = true

result = execute normally
if countUsage and result succeeded:
    writeUsage(liveState, sender, day, used + tx.value)
```

`tx.to` is absent for contract creation. A transaction that passes the check and then reverts or fails pays its normal execution fees and adds zero usage. A successful transaction writes usage before the transaction state is finalized. Include the write in normal state journaling, state-root computation and replay. A replacement branch uses its own parent policy, timestamps and usage. Txpool policy may defer an over-limit transaction, since its eligibility can change across blocks.

### 3.5 Storage and gas

`Protector` uses three `mapping(address => uint256)` slots. A mapping entry for address `a` at slot `p` is stored at `keccak256(abi.encode(a, uint256(p)))` in the contract's storage. The contract and execution client share this layout.

| Slot | Word |
| --- | --- |
| `0` | Encoded stored limit. Zero means `UNLIMITED`. A finite limit `L` is encoded as `L + 1`. |
| `1` | `readyAt` in the high 64 bits and the pending limit encoded as in slot `0` in the low 192 bits. A zero word means no pending change. |
| `2` | UTC day in the high 64 bits and `usedWei` in the low 192 bits. The execution client is the sole writer. |

Ordinary EVM gas rules apply to calls to `Protector`. Native policy reads and usage writes add no transaction gas and do not alter EVM warmness or refunds. Zero-value, self and system transactions can skip the quota lookup. For a sender with an empty slot `0`, the native check needs only that lookup, since a pending increase requires a finite stored limit. Benchmark the extra state access for non-enrolled and enrolled senders before setting the activation point.

## 4. Backward compatibility

This is a BSC consensus change that requires a hard fork. The transaction format and gas schedule are unchanged. Existing wallets can continue to submit ordinary signed transfers and need the new ABI only to manage or inspect limits. Block producers, validators and external builders must use the same quota check when constructing or validating fork blocks.

## 5. Security considerations

The budget applies per UTC day, so spending near midnight can draw from two adjacent days within a short period. Account operators can monitor proposed increases and removals on-chain. The 72-hour delay provides a response window, while the spending key retains authority over policy requests and spending within the current budget. The limit bounds transfer principal. Fees can still reduce the account's balance.

## 6. Acceptance cases

| Scenario | Expected result |
| --- | --- |
| An opted-out EOA sets a limit of 100 BNB in `H`. An ordinary delegated EOA calls the same method. | The opted-out EOA is constrained from `H+1`. The delegated EOA's call reverts. |
| A sender with a limit of 100 BNB has used 70 BNB today. A 20 BNB payable call succeeds, then the sender submits 15 BNB and 10 BNB transfers. | Usage reaches 90 BNB. The 15 BNB transfer is invalid in that block. The 10 BNB transfer can use a valid next nonce and fill the budget. |
| An allowed payable call reverts, and a later 1 BNB endowment deploys a contract successfully. | The failed call consumes normal gas and no usage. The creation adds 1 BNB to usage. |
| A sender spends 70 BNB, tightens its limit to 60 BNB and receives 50 BNB. Its next spend is in the same UTC day. | From the block enforcing the new limit, positive outgoing transfers are invalid until the first block of the next UTC day. |
| A sender schedules removal in `H` and submits a cancellation either in a block before `readyAt` or in the first block at `readyAt`. | The earlier cancellation keeps the limit. In the second case, removal applies and the cancellation reverts. |
| A reorganization removes a block containing a successful covered spend or a policy change. | Replacement blocks use the policy and usage on their own branch. |

## 7. License

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
