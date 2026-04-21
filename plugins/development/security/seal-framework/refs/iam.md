# Identity and Access Management -- SEAL Framework

## Overview

IAM controls who accesses your systems and data, how they authenticate, and what they're authorized to do. In Web3, IAM extends beyond traditional systems to include on-chain roles, multisig signers, and smart contract admin keys.

## Key Principles

- Hardware security keys (FIDO2/WebAuthn) are the only strongly recommended MFA method
- Never use SMS-based 2FA for any critical account
- Just-in-time access: grant elevated privileges only when needed, revoke automatically
- Regular access reviews prevent privilege creep
- Offboarding must be immediate and complete

## Checklist

- [ ] MFA required for all system access (hardware tokens strongly preferred)
- [ ] SSO implemented where possible
- [ ] Strong password policies enforced (unique, complex, managed by password manager)
- [ ] JIT access configured for administrative functions
- [ ] Access revoked immediately on role change or departure
- [ ] Regular access reviews conducted (quarterly for privileged, semi-annual for standard)
- [ ] Clear onboarding process with minimum initial access
- [ ] Clear offboarding process with immediate full revocation
- [ ] RBAC implemented with roles based on job responsibilities
- [ ] Separation of duties enforced for critical operations
- [ ] No SMS-based 2FA on any account
- [ ] Service accounts audited and minimally scoped

## Best Practices

### Secure Authentication

Require MFA for everything. **Hardware security keys** (YubiKey, Titan) are strongly recommended: immune to phishing, no shared secrets, no SIM swap vulnerability. TOTP apps (Google Authenticator, Authy) are acceptable as backup only. **Never use SMS 2FA** -- vulnerable to SIM swapping, SS7 attacks, and social engineering of mobile carriers. Implement SSO to centralize authentication. Enforce strong, unique passwords via password manager.

### Access Management

Grant just-in-time access for administrative functions. Revoke access immediately when roles change or people leave. Conduct regular reviews: quarterly for privileged accounts, semi-annually for standard users. Automate revocation where possible. Use group-based email addresses (team-security@company.com) rather than personal emails for role-based access.

### Role-Based Access Control

Define roles based on job responsibilities, not individuals. Assign minimum necessary permissions per role. Enforce separation of duties (no single person controls both deployment and treasury). Regularly audit permissions against actual job requirements. Remove permissions that are no longer needed.

## Tools & Resources

- **YubiKey**: Hardware security keys -- https://www.yubico.com
- **1Password / Bitwarden**: Password managers
- **Okta / Auth0**: SSO and identity management

## Common Pitfalls

- SMS 2FA on critical accounts (registrar, cloud provider, exchange)
- "Temporary" elevated access that becomes permanent
- No offboarding checklist (departed member retains access)
- Single admin account shared among multiple people
- Password reuse across services
- Not auditing service account permissions

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/iam
