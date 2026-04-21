# ENS (Ethereum Name Service) -- SEAL Framework

## Overview

ENS maps human-readable names to blockchain addresses, content hashes, and metadata. Security considerations include normalization attacks (homoglyphs, confusable characters), resolver integrity, cross-chain compatibility, and ensuring on-chain resolution for financial transactions where incorrect resolution means irreversible fund loss.

## Key Principles

- Always normalize names using ENSIP-15 before resolution
- Use on-chain resolution for financial transactions, never cached/off-chain data
- Verify forward resolution matches reverse records
- Implement EIP-165 for interface detection
- Test cross-chain resolution thoroughly

## Checklist

- [ ] ENSIP-15 normalization applied to all name inputs
- [ ] Homograph attack defenses implemented (visually similar character detection)
- [ ] Emoji and special character handling tested
- [ ] EIP-165 interface detection implemented for resolvers
- [ ] Custom resolver capabilities properly signaled
- [ ] Cross-chain cointype resolution tested for all supported chains
- [ ] CCIP-Read (EIP-3668) support implemented where needed
- [ ] Reverse records configured per chain
- [ ] On-chain resolution used for all financial transactions
- [ ] Forward resolution verified against reverse records

## Best Practices

### Name Handling and Normalization

Always use ENSIP-15 normalization to prevent homograph attacks (characters that look similar but are different Unicode code points). Validate emoji handling. Reject or flag names with confusable character combinations. Test edge cases with international character sets.

### Smart Contract Integration

Use ENS as infrastructure for naming contracts and services. Resolve names on-chain for any operation involving fund transfers. Never trust cached resolution for financial transactions.

### Interface Compliance

Implement EIP-165 for interface detection. Signal custom resolver capabilities correctly. Stay updated with ENS Improvement Proposals (ENSIPs) as the standard evolves.

### Cross-Chain Compatibility

Support cointype-based resolution for multi-chain addresses. Implement CCIP-Read (EIP-3668) for off-chain data when appropriate. Test resolution across all supported chains. Configure reverse records per chain for complete resolution coverage.

### Data Integrity

For financial transactions, always resolve on-chain (not from cache, API, or off-chain source). Verify that forward resolution (name -> address) matches reverse resolution (address -> name) to detect spoofing.

## Tools & Resources

- **ENS Documentation**: https://docs.ens.domains
- **ENSIP-15**: Name normalization standard
- **EIP-3668 (CCIP-Read)**: Cross-chain interoperability protocol

## Common Pitfalls

- Not normalizing names before resolution (homograph vulnerability)
- Using cached or off-chain resolution for financial transactions
- Not implementing EIP-165 interface detection
- Ignoring cross-chain resolution requirements
- Not verifying forward/reverse resolution consistency

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/ens
