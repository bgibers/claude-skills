# Wallet Security -- SEAL Framework

## Overview

Wallet security is the foundation of crypto asset protection. The security of digital assets is directly tied to how control over private keys is managed. This domain covers the full spectrum from wallet type selection to seed phrase management, multisig configuration, transaction verification, and protection against common attack patterns.

## Key Principles

- Cold storage for significant assets; hot wallets only for operational amounts
- Seed phrases must never exist in digital form
- Hardware wallets for all signing operations
- Transaction verification before every signature
- Token approval hygiene is ongoing, not one-time
- Supply chain matters: buy hardware direct from manufacturer

## Checklist

- [ ] Cold storage configured for long-term / high-value assets
- [ ] Hot wallets hold only operational amounts needed for daily use
- [ ] Hardware wallets used for all signing operations
- [ ] Seed phrases stored offline only (paper or metal, geographically separated)
- [ ] Seed phrase splitting strategy implemented for organizational wallets
- [ ] No seed phrases in any digital storage (photos, cloud, messages, clipboard)
- [ ] Token approvals set to exact amounts (not unlimited)
- [ ] Regular approval revocation audits conducted (revoke.cash)
- [ ] Transaction simulation performed before execution
- [ ] MEV protection enabled for DEX trades
- [ ] Hardware wallets purchased direct from manufacturer
- [ ] Wallet firmware kept up to date
- [ ] Emergency access plan documented with trusted contacts
- [ ] Succession plan established for key access

## Best Practices

### Cold vs Hot Wallets

**Cold wallets** (hardware, paper, air-gapped devices) store keys offline. Use for long-term storage and high-value assets. Sign transactions offline, broadcast via connected device. **Hot wallets** (browser extensions, mobile apps) are always online. Use for daily transactions and small amounts. Higher risk from malware and phishing. Most setups need both: cold for reserves, hot for operations.

### Seed Phrase Management

This is the single most important aspect of self-custody. Store offline immediately upon creation using paper or durable metal (steel/titanium). For enhanced security, use 3-piece splitting: Piece 1 (words 1-16), Piece 2 (words 9-24), Piece 3 (words 1-8 and 17-24). Store pieces in different secure locations. Use tamper-evident bags. **Never**: photograph, upload to cloud, send via message, store in plain text, share with anyone. For organizations: implement disaster-resistant, theft-resistant, and operator-loss-resistant storage. Optional Shamir's Secret Sharing for advanced splitting. Establish succession planning for incapacitation or death.

### Multisig Fundamentals

M-of-N scheme: minimum 3 signers, 50%+ threshold, 7+ signers for $1M+. All signers must use hardware wallets with fresh addresses per multisig. Distribute signers across different hardware models, geographic locations, and organizational roles. Include at least one external signer for high-value multisigs. Enforce timelocks on critical operations. Monitor all on-chain activity.

### Account Abstraction (ERC-4337)

Smart contract accounts with programmable security: social recovery (trusted guardians can restore access), gas sponsorship (gasless UX), batch transactions, customizable policies (spending limits, whitelists, time-based rules). Key risks: smart contract bugs in account logic, guardian selection and independence, EntryPoint contract centralization.

### Smart Contract Interaction Security

**Approval hygiene**: Set exact approval amounts, not `type(uint256).max`. Revoke unused approvals regularly via revoke.cash. **Permit risk (EIP-2612)**: Off-chain signatures can authorize token transfers -- if a signature has `spender`, `value`, `nonce`, `deadline` fields, you're signing a permit, not a login. **MEV protection**: Use 0.5-1% slippage for liquid pairs. Route through Flashbots Protect or MEV Blocker. Set transaction deadlines. Inspect multi-hop routes.

### Common Attack Patterns

**Address poisoning**: Attacker sends tiny transactions from look-alike addresses to pollute history. Always verify full address, never copy from "recent activity". **Clipboard malware**: Replaces copied addresses. Verify pasted address character-by-character. **Fake airdrops**: Unknown tokens appear in wallet -- interacting triggers malicious approve(). Ignore unknown tokens. **Ice phishing**: Victim signs approve() setting attacker as spender. Social engineering, not technical exploit.

## Tools & Resources

- **revoke.cash**: Token approval management -- https://revoke.cash
- **Tenderly**: Transaction simulation -- https://tenderly.co
- **Flashbots Protect**: MEV protection -- https://protect.flashbots.net
- **MEV Blocker**: Private transaction routing -- https://mevblocker.io
- **Safe**: Multisig wallet (EVM) -- https://app.safe.global
- **Squads**: Multisig wallet (Solana) -- https://squads.xyz
- **Etherscan Token Approval Checker**: Approval auditing

## Common Pitfalls

- Using the same seed phrase across multiple wallets or purposes
- Storing seed phrases digitally "just temporarily"
- Setting unlimited token approvals and never revoking
- Not simulating transactions before signing
- Copying addresses from transaction history (address poisoning target)
- Buying hardware wallets from third-party marketplaces (tampered devices)
- Traveling with seed phrases
- No succession plan for key access

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/wallet-security
