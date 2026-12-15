    BEP: TBD
    Title: BSC Emergency Quiet Mode
    Status: Review
    Type: Standards
    Created: 2026-12-14

# BSC Emergency Quiet Mode

## 1. Summary

Emergency Quiet Mode lets BSC pause ordinary transactions for an initial two hours during a security incident while the network continues to produce and finalize blocks.

## 2. Motivation

As AI technology advances, public blockchains face evolving security challenges. Vulnerabilities may be discovered and exploited faster, and an incident can affect multiple applications that share contracts or assets.

Emergency Quiet Mode temporarily pauses ordinary transactions while BSC continues to produce and finalize blocks. The pause gives responders time to assess which funds are at risk and coordinate protective measures.

## 3. Specification

### 3.1 Activation workflow

![More than half of the active validators authorize first. At least three of the five Guardian Council signers then confirm the request. Activation requires a reserve of at least 100,000 BNB. Successful activation burns 100,000 BNB and starts a two-hour pause on ordinary transactions. The Council can approve up to three two-hour renewals, for a maximum of eight hours. Ordinary transactions resume automatically at expiry.](./assets/bep-emergency-quiet-mode/workflow.png)

### 3.2 Quiet Mode Guardian Council

The Quiet Mode Guardian Council acts through a 3-of-5 multisig wallet with a fixed signer set. BSC governance appoints or replaces the wallet through an on-chain proposal that identifies the wallet address and its five signers.

Votes are weighted by govBNB voting power at the proposal snapshot. The proposal passes when voting power in favor meets the BSC Governor's quorum for that snapshot and represents more than **50% of the voting power cast for or against**. Under current mainnet settings, meeting quorum requires votes in favor representing at least **10% of the total govBNB supply at the snapshot**. Once the governance timelock has elapsed, the appointment takes effect when on-chain execution successfully updates the controller.

### 3.3 Activation requirements

Activation requires all three conditions below.

1. **Validator authorization.** More than half of the active validators must have valid standing authorizations. Validators can grant or revoke this authorization through ordinary transactions. The effective validator set must still meet this threshold at activation.
2. **Council confirmation.** Once the validator threshold is met, at least three of the five signers must confirm the specific activation request through the appointed wallet. The wallet's approval is time-limited and can be used for one successful activation.
3. **Funded reserve.** The controller's reserve must hold at least **100,000 BNB** at activation. The reserve is funded in advance with BNB already earmarked for future burns.

A successful activation brings forward the burn of exactly **100,000 BNB** from the reserve and starts the pause in the same operation. A failed request leaves the current mode and reserve balance unchanged.

### 3.4 Duration and renewal

The activation block is the first quiet block and sets the initial expiry **two hours** after its timestamp. Quiet blocks exclude ordinary transactions, including transfers and application transactions. BSC continues to produce and finalize blocks and to process required protocol operations.

The Guardian Council can approve up to **three renewals** per session. Each renewal requires a separate, time-limited **3-of-5** approval and must take effect in the final 30 minutes before the current expiry. A successful renewal adds **two hours** to the current expiry, up to a total of **eight hours** from activation. The validator authorization threshold is checked and BNB is burned only at activation.

Ordinary transactions are eligible again in the first block whose timestamp reaches or exceeds the final expiry time. At least one block that allows ordinary transactions must separate consecutive quiet sessions.

## 4. Protocol integration

### 4.1 Controller and on-chain state

The `QuietModeController` system contract at `0x0000000000000000000000000000000000002009` holds the reserve and records the appointed Guardian Council wallet address, standing validator authorizations, session timing, and the number of renewals. The recorded activation and expiry times provide applications and node operators with a common view of the pause.

### 4.2 Activation and block validation

A block producer submits the activation request in a Parlia system transaction. Nodes read the appointed multisig wallet address and standing authorizations from the parent block's state. They check that more than half of the validators in the effective set for the activation block have valid authorizations. They also verify that the request carries an unexpired, unused approval from the appointed wallet and that the reserve covers the burn. Successful activation consumes that approval, burns the required BNB, and records the session in a single state transition.

A renewal also uses a Parlia system transaction. Nodes verify the appointed wallet's unexpired, unused approval for the active session and its current expiry. They check that the block timestamp falls within the renewal window and that fewer than three renewals have succeeded. A successful renewal consumes the approval, advances the expiry, and increments the renewal count.

Block producers and validating nodes apply the quiet block rules from the activation block until expiry. Nodes reject a quiet block containing an ordinary transaction. The block timestamp determines when ordinary transactions become eligible again.

### 4.3 Network upgrade

The network upgrade installs the controller and enables the activation, renewal, and block validation rules. Activation is available after BSC governance appoints the Guardian Council wallet and the conditions in [Section 3.3](#33-activation-requirements) are met.

## 5. License

This proposal is licensed under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
