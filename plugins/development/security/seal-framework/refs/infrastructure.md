# Infrastructure -- SEAL Framework

## Overview

Infrastructure security is often overlooked in Web3, but most frontends and services run on centralized infrastructure. A compromised DNS record, cloud misconfiguration, or DDoS attack can be as damaging as a smart contract exploit -- and in Web3, domain hijacking leads to irreversible fund theft through wallet drainers.

## Key Principles

- Infrastructure is part of the attack surface even for "decentralized" protocols
- Default deny: block all incoming traffic unless explicitly needed
- Zero trust: verify every access request regardless of origin
- DNS is the highest-risk infrastructure component in Web3
- Redundancy across providers reduces single-point-of-failure risk

## Checklist

- [ ] Cloud infrastructure secured with RBAC, MFA, and encryption (transit + rest)
- [ ] VPCs configured with firewalls and traffic monitoring
- [ ] Comprehensive logging enabled (CloudTrail, Azure Monitor, GCP Logging)
- [ ] Network segmentation implemented with default-deny incoming rules
- [ ] DDoS protection active (cloud-native + external like Cloudflare)
- [ ] Zero trust: MFA, micro-segmentation, JIT access, continuous monitoring
- [ ] Enterprise-grade domain registrar used (MarkMonitor, Route53, Cloudflare)
- [ ] Registry Lock (EPP) enabled on all critical domains
- [ ] Hardware security keys for registrar MFA (not SMS, not TOTP)
- [ ] DNSSEC implemented and verified
- [ ] CAA records configured to restrict certificate issuance
- [ ] Email security: SPF, DKIM, DMARC, MTA-STS configured
- [ ] DNS monitoring and alerting active (nameserver changes, record modifications)
- [ ] Certificate Transparency monitoring enabled
- [ ] Domain auto-renewal enabled with current payment methods

## Best Practices

### Cloud Security

Implement RBAC and MFA for all cloud access. Encrypt data in transit and at rest. Configure VPCs with firewalls. Enable comprehensive logging. Set up high availability and disaster recovery. Ensure regulatory compliance (GDPR, MiCA). Use provider hardening guides: AWS Security, Azure Best Practices, GCP Security.

### Network Security

Default deny all incoming traffic. Segment networks to limit breach impact. Never expose SSH, RDP, or database ports to the internet. Use IDPS for breach detection. Require VPN for remote access. Encrypt all sensitive data in transit. Conduct regular security audits.

### Zero Trust

Verify every user and device regardless of location. Implement JIT/JEA access. Use micro-segmentation. Enforce endpoint compliance checks. Deploy continuous monitoring and anomaly detection.

### DNS and Domain Security

**Critical in Web3**: Domain hijack = wallet drainer = irreversible fund loss. Notable incidents: Curve Finance ($575k in 2022, domain hijack in 2025), Galxe ($270k, 1100+ wallets drained in 2023). Use enterprise registrars (MarkMonitor, Route53, Cloudflare Registrar) -- avoid consumer registrars (GoDaddy has a history of social engineering vulnerabilities). Enable Registry Lock with full EPP status codes. Use hardware security keys for registrar MFA. Implement DNSSEC. Configure CAA records. Set up email security (SPF, DKIM, DMARC, MTA-STS). Monitor DNS records continuously. Enable Certificate Transparency monitoring.

### DDoS Protection

Use cloud-native protection (AWS Shield, Azure DDoS, Google Cloud Armor) plus external providers (Cloudflare, Akamai, Imperva). Distribute traffic globally. Implement WAF rules.

## Tools & Resources

- **CloudSploit**: Cloud security scanning -- https://github.com/aquasecurity/cloudsploit
- **Prowler**: AWS/Azure/GCP security assessment -- https://github.com/prowler-cloud/prowler
- **Cloudflare**: DNS, DDoS, CDN -- https://cloudflare.com
- **MXToolbox**: DNS monitoring -- https://mxtoolbox.com
- **SecurityTrails**: DNS intelligence -- https://securitytrails.com
- **DNSViz**: DNSSEC validation -- https://dnsviz.net

## Common Pitfalls

- Using consumer domain registrars (GoDaddy, Namecheap) for critical domains
- No Registry Lock enabled (domain can be transferred via social engineering)
- SMS-based MFA on registrar accounts (SIM swap vulnerability)
- DNSSEC not implemented or DS records not published
- No DNS monitoring (attackers change records undetected)
- Expired domains due to failed auto-renewal (payment method expired)
- Single infrastructure provider with no failover plan

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/infrastructure
