# Frontend / Web Application Security -- SEAL Framework

## Overview

Frontend and web application security addresses the user-facing attack surface of Web3 projects. Compromised frontends are a major attack vector -- attackers can inject wallet drainers, redirect transactions, or steal credentials through XSS, CSRF, and other web vulnerabilities.

## Key Principles

- Frontend compromise = wallet drainer opportunity (irreversible fund loss)
- Defense in depth: CSP, CORS, input validation, SRI all work together
- Mobile apps have additional attack surface (local storage, reverse engineering)
- Keep dependencies updated and audited

## Checklist

- [ ] Content Security Policy (CSP) configured and enforced
- [ ] CORS properly configured (not wildcard for sensitive endpoints)
- [ ] All user inputs validated server-side
- [ ] HTTPS enforced everywhere
- [ ] Rate limiting implemented on APIs
- [ ] Secure session management configured
- [ ] Subresource Integrity (SRI) for external scripts
- [ ] Dependencies scanned for vulnerabilities (npm audit, Snyk)
- [ ] Mobile: certificate pinning implemented
- [ ] Mobile: sensitive data encrypted in local storage
- [ ] Mobile: jailbreak/root detection for sensitive operations

## Best Practices

### Web Application Security

Implement Content Security Policy (CSP) to prevent XSS and code injection. Configure CORS to restrict cross-origin access. Validate all inputs server-side (client-side validation is for UX, not security). Use HTTPS everywhere. Implement rate limiting. Secure session management with proper expiration and invalidation.

### Common Vulnerabilities

**XSS**: Inject malicious scripts via user input. Prevent with CSP and output encoding. **CSRF**: Force authenticated users to perform unintended actions. Prevent with anti-CSRF tokens. **Injection**: SQL, NoSQL, command injection through unvalidated input. **Clickjacking**: Overlay invisible frames. Prevent with X-Frame-Options and frame-ancestors CSP.

### Mobile Application Security

Use platform encryption APIs. Implement certificate pinning to prevent MITM attacks. Secure local storage (never store keys or tokens in plaintext). Obfuscate sensitive code. Implement jailbreak/root detection for operations involving signing or sensitive data.

## Tools & Resources

- **OWASP ZAP**: Web application security scanner -- https://www.zaproxy.org
- **Burp Suite**: Web security testing -- https://portswigger.net/burp
- **ESLint Security Plugins**: Static analysis for JavaScript
- **npm audit**: Dependency vulnerability scanning
- **Snyk**: Dependency and code scanning -- https://snyk.io

## Common Pitfalls

- No CSP or overly permissive CSP (allows XSS)
- Wildcard CORS (allows any origin to access APIs)
- Client-side-only input validation
- No SRI on external script tags (CDN compromise vector)
- Storing sensitive data in browser localStorage without encryption

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/front-end-web-app
