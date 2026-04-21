# Multisig Operations -- SEAL Framework

## Overview

Multisig (multi-signature) wallets require multiple approvals to execute transactions, eliminating single points of failure for high-value assets and critical protocol operations. This domain covers planning, configuration, signer management, emergency procedures, and operational runbooks for protocol-grade multisig security.

## Key Principles

- Eliminate single points of failure: no single key compromise should move funds
- Minimum 3 signers with 50%+ signing threshold
- 7+ signers for multisigs holding $1M+ in assets
- All signers must use hardware wallets with fresh addresses per multisig
- Signer distribution: different hardware, geographic separation, role diversity
- Emergency procedures must be documented and drilled before they're needed

## Checklist

- [ ] M-of-N scheme configured (minimum 3 signers, 50%+ threshold)
- [ ] 7+ signers for high-value multisigs ($1M+)
- [ ] All signers using hardware wallets
- [ ] Fresh address created per multisig (not reused from other purposes)
- [ ] Signer distribution across different hardware models and locations
- [ ] At least 1 external signer for high-value multisigs
- [ ] Timelocks enforced on critical operations (48-72h for admin actions)
- [ ] Veto quorum established for timelock bypass in emergencies
- [ ] Dedicated communication channels set up (Signal with verified safety numbers)
- [ ] Emergency procedures documented (key compromise, lost access, comms compromise)
- [ ] Regular drills scheduled (quarterly comms test, annual full simulation)
- [ ] Active on-chain monitoring for all multisig activity
- [ ] Signer rotation process documented and tested
- [ ] Delegated proposer configured (can prepare txns but cannot sign)
- [ ] Address whitelisting enforced at contract level
- [ ] Self-hosted multisig UI deployed (eliminate supply chain risk)
- [ ] Backup signing infrastructure documented
- [ ] All signers completed training and verification

## Best Practices

### Planning and Classification

Classify multisigs on two axes. **Impact** (what if compromised?): Low (<$100k), Medium ($100k-$1M), High ($1M-$10M), Critical (>$10M). **Operational** (how fast must it respond?): Routine (24-48h), Time-Sensitive (2-12h), Emergency (<2h). Map to thresholds: Emergency Freeze 2/4, Protocol Parameters 4/7, Capital Allocation 3/5, Treasury Large 4/7, Treasury Small 3/5.

### Setup and Configuration

**EVM**: Use Safe (app.safe.global). **Solana**: Use Squads. Self-host the UI to eliminate supply chain risk. Configure a delegated proposer (can prepare transactions for signers but has no signing authority). Modules: Allowance Module for DAO rescue capability, Zodiac Delay Modifier for timelocks. Contract-level controls: address whitelisting (interactions with non-whitelisted addresses revert), invariant enforcement (automatic revert on violated state expectations).

### Signer Composition

Role diversity: mix of executives, developers, and operational roles. Include technically competent signers who understand full transaction effects. External signers (security partners, trusted advisors) for high-value multisigs. Avoid N-of-N schemes (single lost key = permanent fund loss). Verify each signer's address via signed message (proof of ownership).

### Communication and Documentation

Use Signal with verified safety numbers for all multisig communications. Establish out-of-band verification for admin changes (video call + signed message). Document: purpose, operating rules, wallet address, signer addresses. Use code words for identity verification. Maintain backup communication channels.

### Emergency Procedures

**Key compromise** (within 30 min): Stop all operations, notify via all channels, assess scope, escalate to security team, document timeline. Recovery: isolate device, set up fresh hardware wallet, coordinate signer replacement, verify before resuming. **Lost access**: Try backup device, contact team via backup channels, verify identity (video call, social media auth), generate new wallet, coordinate replacement. **Communication compromise**: Assume recent messages are suspect, use backup channels, change passwords, verify all recent requests.

### Operational Runbooks

**Emergency pause**: Alert team, assess threat, prepare pause transaction, streamlined verification (correct multisig, network, target contract, function, hash), sign and execute, confirm pause effective. **Signer rotation**: Document reason, new signer completes onboarding, verify new address, create add/remove transaction (can batch atomically), update documentation. **Token transfer**: Verify recipient via independent source (never just chat), simulate transaction, verify decimals, sign with hash verification, confirm on-chain.

## Tools & Resources

- **Safe**: EVM multisig platform -- https://app.safe.global
- **Squads**: Solana multisig -- https://squads.xyz
- **Safe Watcher**: On-chain monitoring for Safe multisigs -- https://github.com/Gearbox-protocol/safe-watcher
- **Eternal Safe**: Backup Safe UI -- https://eternalsafe.eth.limo
- **safe-tx-hashes-util**: Transaction hash verification -- https://github.com/pcaversaccio/safe-tx-hashes-util
- **OpenZeppelin Safe Utils**: Hash verification -- https://safe-utils.openzeppelin.com
- **Zodiac Delay Modifier**: Timelock module -- https://github.com/gnosisguild/zodiac-modifier-delay

## Common Pitfalls

- N-of-N threshold (one lost key = permanent loss)
- Storing multiple signer keys on the same device or location
- Reusing signer addresses across different multisigs
- No emergency pause capability in protocol contracts
- Untested emergency procedures (first real use during actual incident)
- Single communication channel with no backup
- Not monitoring multisig on-chain activity
- Clicking links in chat instead of using bookmarks for transaction URLs
- No delegated proposer (hash verification tools depend on proposed transactions)

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/multisig-for-protocols
