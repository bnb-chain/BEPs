<pre>
  BEP: TBD
  Title: Per-Account Protection Against EIP-7702 Delegation
  Status: Draft
  Type: Standards
  Created: 2026-12-07
</pre>

# Per-Account Protection Against EIP-7702 Delegation

## 1. Summary

On BNB Smart Chain, an account holder can block new EIP-7702 delegations by signing a standard authorization tuple whose delegation target is `0x000000000000000000000000000000000000dEaD` and can restore delegation after a three-day delay.

## 2. Motivation

Some cold wallets are used only to sign ordinary transfers offline. If the owner mistakenly uses the cold wallet key to sign a separate EIP-7702 authorization naming a delegate, another account can submit that authorization and pay for gas under BEP-441. If the authorization takes effect, the delegate's code can run in the cold wallet's account context. [BEP-441](./BEP-441.md) · [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)

The owner can sign an authorization to the reserved protection target offline. Another account can include it in an ordinary set-code transaction and pay for gas. Restoring the ability to delegate requires a fresh signature from the cold wallet key and a three-day waiting period.

## 3. Specification

### 3.1 Registry and activation

A BSC hard fork installs a system contract, `DelegationProtection`, at a reserved address before user transactions in the activation block. The address and activation point are to be assigned in the network upgrade. All accounts start open. For authorization processing in the activation block, use an empty registry snapshot. Starting with its children, use the parent block's post-state.

The registry exposes two `uint256` words per account, `unlockAt(address)` and `nonces(address)`. For an account `a`, the keys are `keccak256(abi.encode(a, keccak256("bsc.DelegationProtection.unlockAt")))` and `keccak256(abi.encode(a, keccak256("bsc.DelegationProtection.nonces")))`, respectively, with `a` encoded as an ABI `address`. The contract and client use these same keys. Both words default to zero. Times and deadlines use the block header timestamp in Unix seconds.

| Stored word | Meaning at timestamp `t` |
| --- | --- |
| `0` | Open for delegation |
| `type(uint256).max` | Protected until the owner requests release |
| A release timestamp `D` | Protected while `t < D`. Open when `t >= D` |

Expiry requires no transaction or storage cleanup. An expired entry has the same enrollment rights as a new one.

### 3.2 Protection authorization

Starting in the activation block, a valid tuple in `authorizationList` whose `address` is exactly `0x000000000000000000000000000000000000dEaD` enables protection for the recovered authority. This is the `DEAD_ADDRESS` in §3.4. Use the existing tuple fields, signing digest and validation rules in BEP-441. Both the current chain ID and chain ID `0` have their existing validity. A cold wallet should sign for the local chain ID. Any type-`0x04` sender may include the tuple and pay the transaction fees. The transaction's outer destination and calldata follow the ordinary rules. An empty authorization list remains invalid. [BEP-441 set-code format](./BEP-441.md#set-code-transaction)

From the activation block, intrinsic gas equals the ordinary intrinsic cost plus `PROTECTION_AUTH_GAS` for each tuple whose decoded `address` equals `DEAD_ADDRESS`, regardless of tuple validity or duplication. This draft proposes `50000` gas per such tuple for the registry writes and account update. The existing transaction validity check compares the gas limit against the total intrinsic cost. A successful protection tuple qualifies for the ordinary BEP-441 authorization refund when applicable. The surcharge is never refunded as part of that refund.

A successful protection tuple clears the authority's code as a zero-target authorization would, writes the maximum word to the authority's live `unlockAt` slot, advances its live registry nonce by one, and advances the authority's account nonce as in BEP-441. The registry writes add no EVM access-list entries. This operation enables protection, cancels a pending release, or refreshes an active record. It leaves the authority's other storage intact and transfers no value. The outer transaction proceeds with ordinary execution. If its execution reverts, the successfully applied protection tuple persists along with other successfully applied BEP-441 tuples. [BEP-441 authorization processing](./BEP-441.md#behavior)

### 3.3 Requesting release

The system contract exposes the nonpayable `requestUnlock(address account, uint256 nonce, uint256 deadline, bytes signature)`. Any party may submit it and pay normal transaction gas. A valid call requires a nonzero account, live `unlockAt` equal to the maximum word, the current registry nonce, and an EIP-712 ECDSA signature recovering to the account. It sets `unlockAt = block.timestamp + 259200`, increments the registry nonce, and emits `UnlockRequested(account, unlockAt)`. An invalid call reverts.

The EIP-712 domain uses `name = "BSC Delegation Protection"`, `version = "1"`, the local `chainId`, and the registry address as `verifyingContract`. The primary type is `RequestUnlock(address account,uint256 nonce,uint256 deadline)`. Require canonical low `s` and `block.timestamp <= deadline`. The registry nonce is independent of the account nonce. A successfully applied protection tuple invalidates any outstanding release signature for the previous registry nonce. [EIP-712](https://eips.ethereum.org/EIPS/eip-712)

### 3.4 Processing the authorization list

In block `B`, read protection for ordinary delegation targets from the **post-state of B's parent block**. Evaluate expiry using `B.timestamp`. In the activation block, the registry read returns zero for every authority. Applying a protection tuple and calling the registry contract update the live state. BEP-441 checks each tuple against the authority's live code and nonce as the list is processed. Run the following logic after the existing validations, including recovery, warming, the Nano block list, code and nonce, and before granting the tuple refund or writing code or nonce. [BEP-441 authorization processing](./BEP-441.md#behavior)

```text
if tuple.address == DEAD_ADDRESS:
    apply the protection authorization from §3.2
    continue to the next tuple

if tuple.address != ZERO_ADDRESS:
    word = parentState.storage[DelegationProtection][unlockAtSlot(recoveredAuthority)]
    if word == MAX_UINT256 or (word != 0 and B.timestamp < word):
        continue to the next tuple
apply the tuple under BEP-441
```

The lookup key is the recovered signer, even for sponsored transactions and authorizations with `chain_id = 0`. A tuple skipped by the parent protection check leaves the authority warm, contributes its normal intrinsic gas cost, earns no tuple refund, and performs no code or nonce write. The outer sender's normal nonce increment still applies, including when the same account signs a tuple. The parent registry lookup has no surcharge or EVM warming effect. Other tuples retain list order, and an otherwise valid transaction proceeds to execution even if every tuple is skipped.

A valid zero-target tuple can still **clear** an existing delegation while protection is active. Ordinary transfers, contract calls, and other accounts' ability to use the protected address as a delegation target follow their existing rules.

All authorization lists in block H use the same registry snapshot. A protection tuple applied in H first affects subsequent ordinary delegation checks in H+1, provided the record remains protected at H+1's timestamp. An otherwise valid ordinary tuple processed later in H may still install a delegation, including later in the same authorization list. Block builders and validators bind the read view to the actual parent's state root, including on a replacement branch. An absent registry slot reads as zero. If the parent state is unavailable, validation waits for that state.

For a release requested at time T, an authorization can pass this check once the block timestamp reaches T + 259200, provided the parent record still holds that deadline. An owner can cancel before expiry. A fresh enrollment in the first block at or after the deadline takes effect for authorization processing in the following block.

## 4. Rationale and security considerations

- **Legacy signatures.** The target address is part of the signed BEP-441 message. A pre-fork signature naming that exact target will enable protection if it is still valid when processed after activation. A delegation already installed before activation has ordinary delegated code and does not acquire a registry entry. Wallets should display protection and immediate clearing as the effect of signing for this target on BSC.
- **One registry snapshot per block.** Every authorization in the block sees the same protection status for a given authority. The owner can check both the protection record and account code at the same finalized block. A valid zero-target authorization can clear any delegation installed later in the enrollment block.
- **Three days give the owner time to react.** The owner can monitor release events and cancel a pending release with a new protection authorization. The account key still authorizes ordinary withdrawals. A skipped authorization can take effect after release if its BEP-441 nonce still matches. Protection is per chain.

## 5. Backward compatibility

This rule requires a coordinated BSC execution-layer fork. The existing envelope, authorization format and signature rules apply. Wallets must distinguish the reserved authorization target from ordinary delegates when presenting the action. Transaction pools, RPC validation and gas estimators must account for the additional intrinsic gas. Normal transfers to the designated address use their ordinary rules. Wallets and relayers can verify protection at the registry and verify delegation separately through the account code. The outer transaction's receipt status alone cannot tell whether a tuple applied. [EIP-8476 discussion of reinterpreting a signed target](https://eips.ethereum.org/EIPS/eip-8476#rationale)

## 6. Acceptance cases

| Scenario | Expected result |
| --- | --- |
| Sponsor S includes A's valid protection tuple. A has an existing delegation | The tuple clears A's code, records protection and advances A's account and registry nonces before executing the transaction body. S pays gas. |
| In H, a protection tuple is followed by a valid ordinary delegation tuple for the same authority, using the updated account nonce | If the parent allows delegation, the later tuple installs delegation even in the same list, including in the activation block. H+1 skips a fresh ordinary delegation tuple. |
| A standard authorization signed before activation names `DEAD_ADDRESS` and is still valid after activation | Processing it after activation clears the code and enrolls A. An existing pre-fork delegation to the address, without a newly applied tuple, leaves A's protection record open. |
| Otherwise valid tuples naming `DEAD_ADDRESS` specify the BSC chain ID, zero, or a different nonzero chain ID | BSC applies protection for the first two variants and skips the third under the existing chain ID check. |
| A signs a valid ordinary BNB transfer to `0x000000000000000000000000000000000000dEaD` | The ordinary transfer rules apply. A's registry words are preserved. |
| An empty-list type-`0x04` transaction uses `DEAD_ADDRESS` as its outer destination | The transaction is invalid. |
| A protection tuple fails BEP-441 nonce validation | The tuple is skipped and its surcharge remains part of intrinsic gas. The tuple performs no writes or refund. |
| A valid protection tuple is followed by a revert in the transaction body | The protection record, code clearing and nonce effects persist. |
| A type-`0x04` transaction falls below the total intrinsic gas including the surcharge | The transaction is invalid and makes no state changes. |
| Sponsor S submits valid tuples for protected A and open B | A stays warm with its previous code and nonce and earns no tuple refund. B's tuple applies. S pays the intrinsic cost for both. |
| Protected A is also the outer sender and its only tuple sets a nonzero target | The outer sender nonce increments once. The tuple produces no further increment. The transaction body runs. |
| A is delegated and protected. A valid clear at nonce n is followed by a set at n+1 | The clear succeeds, leaving empty code and nonce n+1. The set is skipped. |
| Owner requests release at T | A set is skipped at T+259199 and permitted at T+259200 if the parent still records the deadline. A cancellation recorded in the parent restores indefinite protection. |
| The parent records a release deadline D. In the first block with timestamp at least D, A enrolls again before another transaction carrying an otherwise valid nonzero-target authorization for A | The authorization applies in that block. The following block uses the new protection record and skips a fresh nonzero-target authorization for A. |
| B signs a protection tuple, or submits an unlock request for A signed by B | B's tuple can enroll only B. The unlock call for A reverts. |
| A release request is signed, then a valid protection tuple for A applies before the request is submitted | The new registry nonce invalidates the outstanding signature. |
| A relay attempts to reuse a processed release signature or submits a release signature for another chain or after its deadline | The call reverts and preserves the account's registry words. |
| A reorganization replaces the parent containing A's enrollment with a parent where A is open | Replay permits an otherwise valid nonzero-target authorization using the replacement parent's post-state. |

## 7. License

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
