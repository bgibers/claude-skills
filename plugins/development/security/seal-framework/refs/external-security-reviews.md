# External Security Reviews -- SEAL Framework

## Overview

External security reviews (audits) are critical for smart contracts because deployed code is immutable and directly controls funds. A thorough audit by qualified experts complements internal testing but is not a guarantee -- audits are point-in-time assessments of code at a specific state.

## Key Principles

- Audits complement but do not replace internal security practices
- Preparation dramatically improves audit quality and value
- Run all internal tools and fix known issues before engaging auditors
- Audit findings must be addressed, not just acknowledged
- Public disclosure of audit reports builds community trust

## Checklist

- [ ] Audit goals clearly defined before engagement
- [ ] Internal tools run first (Slither, Mythril, Aderyn) and known issues fixed
- [ ] Comprehensive documentation prepared (architecture, threat model, design decisions)
- [ ] Full test suite provided to auditors with coverage report
- [ ] Code walkthrough session scheduled with audit team
- [ ] Vendor selected based on track record, domain expertise, and methodology
- [ ] Private vs competitive audit format chosen based on needs
- [ ] Audit report received and all findings reviewed
- [ ] All critical and high findings remediated
- [ ] Mitigation review completed (auditor verifies fixes)
- [ ] Final report published or shared with stakeholders
- [ ] Internal security policies reviewed (incident response, access control, change management)

## Best Practices

### Preparation

Set clear goals: what specifically should auditors focus on? Run all available automated tools first and fix the findings -- don't waste auditor time on issues Slither would catch. Prepare documentation: architecture overview, threat model, design decisions and trade-offs, known risks and accepted trade-offs. Provide a complete test suite with instructions to run it. Schedule a code walkthrough so auditors understand intent, not just implementation.

### Vendor Selection

**Private audits** provide deep, focused review by a dedicated team. Best for complex protocols needing thorough analysis. **Competitive/public audits** engage multiple researchers for wider coverage. Best for protocols wanting breadth and community engagement. Evaluate vendors on: track record (past audits, notable findings), domain expertise (DeFi, NFT, L2, etc.), technical capabilities and methodology, team size and availability. Red flags: guarantees of finding all bugs, pressure to rush timelines, no documented methodology, unwillingness to share past work.

### The Audit Process

**Scoping** (1-2 weeks): Auditor reviews codebase size, complexity, and documentation. Provides timeline and cost estimate. **Assessment** (2-6 weeks typical): Automated scanning plus manual review. Includes structural analysis, invariant checking, offensive testing. **Deliverables**: Initial report with findings by severity, mitigation phase where team fixes issues, final report confirming fixes. **Limitations**: Audits are snapshots -- code changes after audit invalidate findings. No audit catches everything. Multiple audits from different firms provide better coverage.

### Security Policies Review

Beyond code, review organizational policies: incident response plan, least privilege enforcement, change management procedures, security training programs, regulatory compliance.

## Tools & Resources

- **Slither**: Static analysis (pre-audit) -- https://github.com/crytic/slither
- **Mythril**: Symbolic execution -- https://github.com/Consensys/mythril
- **Aderyn**: Rust-based analyzer -- https://github.com/Cyfrin/aderyn
- **Immunefi**: Bug bounty platform (competitive audits)
- **Code4rena**: Competitive audit platform
- **Sherlock**: Competitive audit platform
- **Trail of Bits**: Private audit firm
- **OpenZeppelin**: Private audit firm

## Common Pitfalls

- Engaging auditors before code is stable (wasted time on changing code)
- Not fixing internal tool findings before audit (wastes expensive auditor hours)
- Insufficient documentation forcing auditors to guess at intent
- Choosing auditors solely on price rather than expertise
- Not completing the mitigation review (fixes may introduce new bugs)
- Treating the audit report as a marketing asset rather than a security tool
- Assuming one audit is sufficient for the lifetime of the protocol

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/external-security-reviews
