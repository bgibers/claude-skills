# Treasury Operations -- SEAL Framework

## Overview

Treasury operations security provides institutional-grade frameworks for managing custodial accounts and large cryptocurrency transfers. Given the irreversibility of blockchain transactions, treasury operations require rigorous classification, verification, and enhanced controls proportional to the value at risk.

## Key Principles

- Classify accounts and operations by risk before applying controls
- Multi-person verification for all significant transfers
- Video verification for high-value transfers
- Anti-duress and anti-social-engineering measures for critical operations
- Document everything with standardized templates

## Checklist

- [ ] All treasury accounts classified by impact and operational requirements
- [ ] Security control matrix mapped to each classification level
- [ ] Multi-person verification required for transfers above defined thresholds
- [ ] Video verification protocol established for high-value transfers
- [ ] Anti-duress procedures documented and practiced
- [ ] Anti-social-engineering verification steps in all transfer procedures
- [ ] Live monitoring active during large transfer execution
- [ ] MPC key management implemented for institutional accounts
- [ ] Dedicated signing devices used for treasury operations
- [ ] Quarterly security reviews conducted with documented results
- [ ] Registration templates completed for all accounts

## Best Practices

### Account Classification

4-step process: 1) **Impact assessment** (financial exposure, operational criticality, reputational risk). 2) **Operational assessment** (transaction frequency, complexity, access patterns). 3) **Security control matrix** (map specific controls to each classification level). 4) **Documentation** (complete registration template for each account).

### Transaction Verification

**Receiving**: Verify sender address through multiple independent channels. Confirm sender identity. Document everything. **Sending**: Multi-person verification for amounts above threshold. Staged sends (small test first). Live monitoring during execution. **Video verification**: Required for high-value transfers -- verify signers are present, not under duress, and confirm transaction details on camera. **Anti-duress**: Predetermined safe words, separation of verification and execution roles, time delays that allow intervention.

### Enhanced Controls

Transaction verification automation. Access security (MFA, IP restrictions, device fingerprinting). Device security (dedicated machines for treasury ops). MPC key management for institutional-grade custody. Zero trust architecture. SIEM monitoring for anomaly detection.

## Tools & Resources

- **Safe**: Multisig treasury management (EVM) -- https://app.safe.global
- **Fireblocks**: Institutional custody with MPC -- https://fireblocks.com
- **Tenderly**: Transaction simulation -- https://tenderly.co

## Common Pitfalls

- No classification system (treating all accounts the same)
- Single-person authorization for large transfers
- No video verification for high-value operations
- Ignoring social engineering risk in transfer approval workflows
- No live monitoring during large transfer execution
- Stale registration documents and access records

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/treasury-operations
