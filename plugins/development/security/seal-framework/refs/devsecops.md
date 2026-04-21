# DevSecOps -- SEAL Framework

## Overview

DevSecOps integrates security into development and operations from the start rather than treating it as an afterthought. It covers code signing, CI/CD pipeline security, repository hardening, IDE security, and isolation/sandboxing to create a secure development lifecycle.

## Key Principles

- Shift security left -- integrate it from the earliest development stages
- Automate security checks in CI/CD pipelines
- Deterministic, reproducible builds for verifiability
- Default-deny access for build environments and infrastructure
- Isolation and sandboxing to contain potential compromises

## Checklist

- [ ] GPG-signed commits required on all repositories
- [ ] MFA with hardware keys (Yubikeys) for all developer accounts
- [ ] CI/CD pipeline includes SAST, dependency audit, and fuzz testing
- [ ] Deterministic / reproducible builds configured
- [ ] Protected branches with required reviews before merge
- [ ] GitHub Actions (or CI runners) hardened: pinned action versions, minimal permissions
- [ ] Repository access follows least privilege (minimal admin accounts)
- [ ] Dependency lockfiles committed and enforced (`npm ci` / `yarn --frozen-lockfile`)
- [ ] Automated dependency vulnerability scanning enabled
- [ ] IDE plugins vetted and restricted to trusted sources
- [ ] Build and test environments isolated (containers or VMs)
- [ ] Secrets managed via environment injection, never hardcoded
- [ ] Key rotation schedule documented and followed
- [ ] Data security upgrade checklist completed for contract upgrades

## Best Practices

### Code Signing

Require GPG-signed PRs. Use MFA with Yubikeys for key protection. Document key rotation procedures. Verify signatures in CI before merge.

### CI/CD Security

Run tests on every PR. Include misconfiguration checks. Configure deterministic builds for reproducibility. Integrate security scanning: SAST (static), DAST (dynamic), IAST (interactive). Run fuzz testing in CI. Use isolated build environments. Restrict CI/CD system access. Pin all action/plugin versions to specific SHAs.

### Repository Hardening

Require MFA for all users. Enable branch protection on main/release branches. Harden GitHub Actions: pin to commit SHAs, use minimal permissions, avoid `pull_request_target` with code checkout. Enforce signed commits. Use CODEOWNERS for sensitive paths. Enable audit logging. Regularly review access and remove stale permissions.

### IDE Security

Use only trusted, verified plugins. Enable restricted mode for untrusted workspaces. Integrate static analysis into the editor. Apply least privilege to IDE extensions. Use environment isolation (containers, remote dev environments) for sensitive projects.

### Upgrade Security

Follow the data security upgrade checklist: backup and disaster recovery plan, secure storage and encryption verification, third-party integration security review, upgrade governance (proxy pattern review, access control verification, storage layout safety, comprehensive testing, audit of upgrade logic, execution monitoring). Learn from real-world upgrade failures: Wormhole (uninitialized proxy), Nomad (misconfigured root), Parity (library self-destruct).

### Isolation and Sandboxing

Let the threat model drive isolation depth. Apply layered controls across: identity, execution, filesystem, network, resources, integrity, and policy. For execution: range from containers (lighter, shared kernel) to full VMs (stronger isolation). For networks: default-deny egress, trust zone separation, DNS and metadata service restrictions, resource limits (CPU, memory, PIDs, time). Use capability-based isolation: replace broad privileges with task-scoped grants. Apply policy enforcement at three checkpoints: pre-execution, runtime, and post-execution.

## Tools & Resources

- **Slither/Aderyn**: Static analysis for CI integration
- **Foundry**: Testing and fuzzing in CI
- **GitHub Actions**: CI/CD with security hardening guides
- **Dependabot/Renovate**: Automated dependency updates
- **npm audit / yarn audit**: Dependency vulnerability scanning
- **GPG**: Commit signing
- **YubiKey**: Hardware-backed MFA and signing
- **Docker/Podman**: Container-based isolation
- **Zodiac Delay Modifier**: On-chain timelock for upgrades

## Common Pitfalls

- Unpinned CI action versions (supply chain attack vector)
- Overly permissive CI/CD service accounts
- Not enforcing lockfiles in CI (allows dependency drift)
- Hardcoded secrets in source code or CI configuration
- Skipping security scanning to speed up pipelines
- Using `pull_request_target` trigger with code checkout (allows arbitrary code execution)
- Running builds with network access to production systems
- Not auditing upgrade logic as thoroughly as initial deployment

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/devsecops
