# Supply Chain Security -- SEAL Framework

## Overview

Supply chain security addresses risks from dependencies, third-party components, and external providers in Web3 projects. A compromised npm package, tampered compiler, or hijacked CDN can be as devastating as a smart contract bug -- and often harder to detect.

## Key Principles

- Every dependency is an attack surface
- Lockfiles are security artifacts -- commit and enforce them
- Web3 supply chains extend beyond code to infrastructure, oracles, and hardware
- Vendor trust must be verified continuously, not assumed
- Supply chain incidents require different response patterns than direct attacks

## Checklist

- [ ] Lockfiles committed and enforced in CI (`npm ci` / `yarn --frozen-lockfile`)
- [ ] Dependency vulnerability scanning automated (npm audit, Dependabot, Snyk)
- [ ] Version pinning for critical packages (exact versions, not ranges)
- [ ] Install scripts reviewed for suspicious behavior
- [ ] OIDC / trusted publishers configured where available
- [ ] Packages verified against typosquatting risks
- [ ] Frontend delivery integrity verified (SRI hashes, CSP)
- [ ] RPC providers, oracles, and block explorers assessed for reliability
- [ ] Third-party vendor security reviewed and documented
- [ ] Supply chain incident response plan in place

## Best Practices

### Dependency Management

Use lockfiles and enforce them in CI. Review install scripts (postinstall hooks are common attack vectors). Pin exact versions for security-critical packages. Verify packages against typosquatting (check for one-character-off names). Use OIDC and trusted publishers to ensure packages come from verified sources. Scan for known vulnerabilities regularly.

### Web3-Specific Threats

**Frontend**: npm package compromise (wallet connector libs are high-value targets), CDN compromise, build artifact tampering. **Smart contracts**: Compiler tampering, malicious libraries, unverified deployments. **Governance**: Attacks through proposal injection. **Infrastructure**: RPC provider compromise, oracle manipulation, block explorer spoofing. **Hardware**: Tampered devices from unofficial sources.

### Risk Classification (SLSA-inspired)

**Critical**: Core protocol contracts, signing libraries, wallet connectors. **High-Risk**: Authentication, cryptographic libraries, deployment scripts. **Moderate-Risk**: Utility libraries, testing frameworks. **Low-Risk**: Development tooling, documentation generators. Apply security controls proportional to classification level.

### Vendor Risk Management

Categories: infrastructure providers, security service providers, human supply chain (contractors, freelancers). Establish ongoing monitoring cadence. Assess: security posture, incident history, compliance certifications, financial stability. Common pitfall: evaluating vendor security once and never revisiting.

### Incident Response

Supply chain incidents differ: the compromised component may still look legitimate. Detection signals: unexpected behavior after update, security advisory for a used package, lockfile changes you didn't make, unusual network activity from build process. Response: take down affected deployments, identify the malicious component, pin to last known good version, rebuild from clean environment, audit impact window.

## Tools & Resources

- **npm audit / yarn audit**: Dependency vulnerability scanning
- **Dependabot**: Automated dependency updates -- GitHub built-in
- **Snyk**: Dependency and code scanning -- https://snyk.io
- **Socket.dev**: Supply chain attack detection -- https://socket.dev
- **Renovate**: Automated dependency updates -- https://github.com/renovatebot/renovate

## Common Pitfalls

- Not committing lockfiles to version control
- Using `npm install` instead of `npm ci` in CI (allows dependency drift)
- Ignoring postinstall scripts in dependencies
- Trusting packages solely based on download count
- No plan for responding to supply chain compromises
- Using unverified RPC providers for production

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/supply-chain
