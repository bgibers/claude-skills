---
description: "Comprehensive security assessment using the SEAL (Security Alliance) framework. Use when performing protocol security assessments, organizational security posture reviews, security checklists, incident response planning, opsec reviews, or when user asks about SEAL best practices. Covers 30+ security domains including smart contracts, DevSecOps, wallet security, multisig operations, infrastructure, governance, AI security, and incident management. Triggers: SEAL, security assessment, security posture, security checklist, incident response plan, opsec review, organizational security, protocol security review, security framework."
allowed-tools:
  - Read
  - Grep
  - Glob
  - Agent
  - WebFetch
---

# SEAL Security Framework

The Security Alliance (SEAL) framework is a comprehensive, technology-agnostic set of security best practices for Web3 projects. It covers 30+ domains from smart contract testing to organizational governance, incident management, and operational security.

**Source:** https://github.com/security-alliance/frameworks
**Emergency contact:** SEAL 911 Telegram Bot -- https://t.me/seal_911_bot

## Role of This Skill

This is the **umbrella security framework** skill. It provides holistic, organizational-level security guidance that complements code-level security skills (Trail of Bits methodology, vulnerability scanners, entry-point analysis). When an assessment identifies code-level work, this skill delegates to those specialized tools.

## How to Use

This skill operates in three modes, auto-detected from context. Users can also force a mode explicitly.

---

## Mode: Assess

**Trigger:** "Run a SEAL assessment", "security assessment", "evaluate security posture", or any broad security review request.

### Process

1. **Identify project type**: Protocol, dApp, infrastructure, or organization
2. **Select relevant domains** from the Domain Index based on project type
3. **Evaluate each domain** against the embedded Tier 1 checklists below
4. **Read reference files** only for domains needing deeper findings -- use `Read` tool on files in the `refs/` directory relative to this skill
5. **Rate each domain**: Compliant / Partial / Non-Compliant / Not Applicable
6. **Delegate code-level findings** to other skills (see Cross-References)
7. **Produce structured report** using the Assessment Output Template

### Domain Selection by Project Type

| Project Type | Always Evaluate | Also Consider |
|-------------|----------------|---------------|
| **DeFi Protocol** | Security Testing, Secure Software Dev, External Reviews, DevSecOps, Wallet Security, Multisig, Incident Mgmt, Monitoring, Vuln Disclosure, Threat Modeling | Supply Chain, Infrastructure, Governance, Treasury Ops |
| **dApp / Frontend** | DevSecOps, Wallet Security, Incident Mgmt, Monitoring, Frontend/Web App | Supply Chain, Infrastructure, Community Mgmt |
| **Infrastructure** | Infrastructure, DevSecOps, IAM, Monitoring, Incident Mgmt | OpSec, Encryption, Governance |
| **Organization** | OpSec, IAM, Governance, Incident Mgmt, Awareness, DPRK IT Workers | All Tier 1 + Supply Chain, Treasury Ops |

---

## Mode: Checklist

**Trigger:** "SEAL checklist for X", "security checklist", "what should we check for X", or requests for specific domain requirements.

### Process

1. **Identify scope**: Specific domain or project type
2. **Load relevant reference files** from `refs/` directory using `Read` tool
3. **Present checklist items** grouped by domain
4. **Track status** interactively as user confirms each item
5. **Output summary** with gaps identified and recommendations

---

## Mode: Reference

**Trigger:** "What does SEAL say about X?", "SEAL best practices for X", or any question about security best practices in a domain SEAL covers.

### Process

1. **Parse question** to identify relevant domain(s) from the Domain Index
2. **Read reference file(s)** from `refs/` directory using `Read` tool
3. **Answer citing SEAL framework** with specific section references
4. **Provide source link**: `https://github.com/security-alliance/frameworks/tree/develop/docs/pages/{domain}`
5. **Recommend related skills** if the question touches code-level concerns

---

## Domain Index

Reference files are in the `refs/` subdirectory relative to this SKILL.md file.

### Tier 1 -- Core Domains

Checklists embedded below. Full content in reference files.

| Domain | Ref File | Complements |
|--------|----------|-------------|
| Security Testing | `refs/security-testing.md` | `property-based-testing`, `foundry-solidity` |
| Secure Software Development | `refs/secure-software-dev.md` | `sharp-edges` |
| External Security Reviews | `refs/external-security-reviews.md` | `audit-prep-assistant`, `audit-context-building` |
| DevSecOps | `refs/devsecops.md` | -- |
| Wallet Security | `refs/wallet-security.md` | -- |
| Multisig Operations | `refs/multisig-operations.md` | -- |
| Incident Management | `refs/incident-management.md` | -- |
| Threat Modeling | `refs/threat-modeling.md` | -- |
| Monitoring | `refs/monitoring.md` | -- |
| Vulnerability Disclosure | `refs/vulnerability-disclosure.md` | -- |

### Tier 2 -- Extended Domains

Loaded on demand when relevant.

| Domain | Ref File |
|--------|----------|
| Operational Security (OpSec) | `refs/opsec.md` |
| Supply Chain | `refs/supply-chain.md` |
| Infrastructure | `refs/infrastructure.md` |
| Identity & Access Management | `refs/iam.md` |
| Governance | `refs/governance.md` |
| AI Security | `refs/ai-security.md` |
| Treasury Operations | `refs/treasury-operations.md` |
| DPRK IT Workers | `refs/dprk-it-workers.md` |
| Safe Harbor | `refs/safe-harbor.md` |
| ENS | `refs/ens.md` |

### Tier 3 -- Light Reference

Shorter files, loaded on demand.

| Domain | Ref File |
|--------|----------|
| Privacy | `refs/privacy.md` |
| Encryption | `refs/encryption.md` |
| Community Management | `refs/community-management.md` |
| Awareness | `refs/awareness.md` |
| Certifications | `refs/certifications.md` |
| Frontend / Web App | `refs/frontend-web-app.md` |

---

## Tier 1 Embedded Checklists

Use these for quick assessments without loading reference files. Read the full ref file for detailed guidance, tools, and best practices.

### Security Testing

- [ ] Unit tests with high code coverage (aim 90%+ line, 100% branch on critical functions)
- [ ] Stateful fuzz testing (invariant tests) for all critical system invariants
- [ ] Stateless fuzz tests -- most unit tests should also be fuzz tests
- [ ] Static analysis with Slither and/or Aderyn run on every PR
- [ ] Formal verification for math-heavy or stateless functions
- [ ] Integration / fork tests against real blockchain state
- [ ] Mutation testing to evaluate test suite quality
- [ ] Coverage analysis to identify untested execution paths

### Secure Software Development

- [ ] Input validation using whitelisting (not blacklisting)
- [ ] Output encoding with built-in framework functions
- [ ] Strong authentication mechanisms for all user-facing interfaces
- [ ] Error handling that does not reveal sensitive information
- [ ] Secure libraries and frameworks (vetted, regularly updated, no deprecated deps)
- [ ] Principle of least privilege applied to all code and access
- [ ] Sensitive data encrypted at rest and in transit
- [ ] Regular code reviews integrated into development workflow
- [ ] Continuous security training for developers

### External Security Reviews

- [ ] Audit goals clearly defined before engagement
- [ ] Internal tools run first (Slither, Mythril, Aderyn) -- fix known issues before audit
- [ ] Comprehensive documentation prepared (architecture, threat model, design decisions)
- [ ] Full test suite provided to auditors
- [ ] Code walkthrough session scheduled with audit team
- [ ] Vendor selected based on track record, domain expertise, and methodology
- [ ] Audit report received, reviewed, and all findings addressed
- [ ] Mitigation review completed (auditor verifies fixes)
- [ ] Final report published or shared with stakeholders

### DevSecOps

- [ ] GPG-signed commits required (PRs signed with Yubikeys where possible)
- [ ] CI/CD pipeline includes automated security scanning (SAST, dependency audit)
- [ ] Deterministic / reproducible builds configured
- [ ] Repository hardening: MFA required, protected branches, minimal admin access
- [ ] GitHub Actions (or CI runner) hardened -- pinned action versions, minimal permissions
- [ ] IDE security: trusted plugins only, restricted mode, static analysis integration
- [ ] Dependency management: lockfiles committed, `npm ci` / `yarn --frozen-lockfile` in CI
- [ ] Isolation / sandboxing for build and test environments
- [ ] Secrets management -- no hardcoded secrets, environment-based injection

### Wallet Security

- [ ] Cold storage for significant assets (offline, air-gapped)
- [ ] Hot wallets hold only operational amounts
- [ ] Hardware wallets for all signing operations
- [ ] Seed phrases stored offline only (paper or metal, geographically separated)
- [ ] Seed phrase splitting strategy for organizational wallets (3-piece split)
- [ ] No seed phrases in digital storage (no photos, cloud, messages, clipboard)
- [ ] Token approval hygiene -- exact amounts, regular revocation audits
- [ ] Transaction simulation before execution (Tenderly or similar)
- [ ] MEV protection for DEX trades (Flashbots Protect, MEV Blocker)
- [ ] Supply chain verification for hardware wallets (buy direct from manufacturer)

### Multisig Operations

- [ ] Minimum 3 signers with 50%+ signing threshold
- [ ] 7+ signers for multisigs holding $1M+ in assets
- [ ] All signers use hardware wallets
- [ ] Fresh address created per multisig (not reused)
- [ ] Signer distribution: different hardware, geographic separation, role diversity
- [ ] At least 1 external signer for high-value multisigs
- [ ] Timelocks enforced on critical operations
- [ ] Dedicated communication channels for multisig operations (Signal with verified safety numbers)
- [ ] Emergency procedures documented (key compromise, lost access, comms compromise)
- [ ] Regular drills (quarterly communication tests, annual full simulation)
- [ ] Active on-chain monitoring for all multisig activity
- [ ] Signer rotation documented and tested

### Incident Management

- [ ] Severity levels defined (P1-P5 scale)
- [ ] Incident Response Team roles assigned (Leader, Scribe, Comms, SMEs)
- [ ] Secure communication channels established for incident response
- [ ] SEAL 911 contact info documented (https://t.me/seal_911_bot)
- [ ] Runbooks exist for: smart contract exploit, key compromise, frontend compromise, DNS hijack, dependency attack
- [ ] Post-mortem template ready (blameless, systems-focused)
- [ ] Incident log template ready
- [ ] Communication templates prepared (acknowledgment, funds safe/at risk, resolution)
- [ ] Tabletop exercises scheduled (quarterly minimum)
- [ ] Lessons learned process feeds back into runbooks, alerts, and procedures

### Threat Modeling

- [ ] Scope defined (which components, boundaries, interfaces)
- [ ] Critical assets identified and prioritized
- [ ] Threats enumerated using STRIDE or equivalent framework
- [ ] Vulnerabilities analyzed (technical, process, personnel)
- [ ] Attack scenarios documented with diagrams/flowcharts
- [ ] Risks evaluated (likelihood x impact) and prioritized
- [ ] Mitigation strategies developed for top risks
- [ ] Threat model documented and accessible to team
- [ ] Regular updates scheduled (at minimum when system changes)
- [ ] Team trained on threat modeling concepts

### Monitoring

- [ ] On-chain monitoring active for protocol contracts
- [ ] Alert thresholds defined based on baseline normal activity
- [ ] Multi-layered alerts (warning, critical, emergency)
- [ ] Anomaly detection for unusual transaction patterns
- [ ] Monitoring tools deployed with redundancy
- [ ] Alerts route to on-call personnel with clear escalation
- [ ] Regular review of alert effectiveness (false positive rate, missed events)
- [ ] Monitoring covers: large transfers, token minting, governance actions, admin operations

### Vulnerability Disclosure

- [ ] SECURITY.md file in repository with reporting instructions
- [ ] Dedicated security email monitored by qualified team
- [ ] .well-known/security.txt deployed on website
- [ ] Bug bounty program active (Immunefi, HackerOne, or equivalent)
- [ ] Bounty scope clearly defined (in-scope and out-of-scope assets)
- [ ] Competitive rewards based on severity
- [ ] Triage process with prompt acknowledgment (24h target)
- [ ] Safe Harbor provisions for good-faith researchers
- [ ] Responsible disclosure timeline defined

---

## Skill Cross-References

When SEAL assessment identifies code-level work, delegate to these skills:

| Finding Area | Delegate To | When |
|-------------|-------------|------|
| Smart contract code review | `audit-context-building` | Deep line-by-line code analysis needed |
| Audit preparation | `audit-prep-assistant` | Preparing codebase for external security review |
| Solidity development & testing | `foundry-solidity` | Writing or reviewing Foundry tests |
| Property-based testing | `property-based-testing` | Designing invariant/fuzz tests |
| Chain-specific vulnerabilities | `solana-vulnerability-scanner`, `cosmos-vulnerability-scanner`, etc. | Scanning for known vulnerability patterns |
| API / config footguns | `sharp-edges` | Reviewing API design for misuse potential |
| Secure development workflow | `secure-workflow-guide` | Setting up 5-step Trail of Bits dev security process |
| Code maturity assessment | `code-maturity-assessor` | Trail of Bits 9-category maturity framework |
| Token integration review | `token-integration-analyzer` | Checking for weird ERC20/ERC721 patterns |
| Spec-to-code compliance | `spec-to-code-compliance` | Verifying code matches whitepaper/spec |

---

## Assessment Output Template

Use this structure when producing assessment reports in Assess mode.

```
## SEAL Security Assessment: {Project Name}

**Date:** {date}
**Project Type:** {protocol / dApp / infrastructure / organization}
**Domains Evaluated:** {count}
**Source Framework:** SEAL (Security Alliance) -- https://github.com/security-alliance/frameworks

### Executive Summary

{2-3 sentences: overall posture, critical gaps, top recommendations}

### Domain Ratings

| Domain | Rating | Items Met | Key Findings |
|--------|--------|-----------|-------------|
| {domain} | Compliant / Partial / Non-Compliant / N/A | X/Y | {brief} |
| ... | ... | ... | ... |

### Critical Findings

{Numbered list of the most important issues, ordered by severity}

### Detailed Findings

#### {Domain Name}
**Rating:** {Compliant / Partial / Non-Compliant / N/A}
**Checklist:** {X/Y items met}

**Findings:**
- {finding 1}
- {finding 2}

**Recommendations:**
- {recommendation 1}
- {recommendation 2}

**For deeper analysis:** invoke `{skill-name}` skill

### Recommendations Summary

| Priority | Recommendation | Domain | Effort |
|----------|---------------|--------|--------|
| Critical | ... | ... | ... |
| High | ... | ... | ... |
| Medium | ... | ... | ... |
```
