# DPRK IT Workers -- SEAL Framework

## Overview

North Korea operates hacking squads that infiltrate crypto companies through fake freelancer identities. In 2024, DPRK stole an estimated $1.34 billion from the cryptocurrency industry; in February 2025, $1.5 billion from Bybit alone. Their goal is to generate revenue, steal intellectual property, and establish persistent access within organizations.

## Key Principles

- DPRK IT workers are a real and active threat to every crypto company
- They use sophisticated techniques: stolen identities, deepfakes, laptop farms
- Prevention starts in the hiring process, not after onboarding
- Post-hire monitoring is essential for early detection
- Immediate isolation and evidence preservation on discovery

## Checklist

- [ ] Background checks performed on all candidates (verify identity independently)
- [ ] Video interviews required (watch for deepfake indicators)
- [ ] References verified through independent contact (not provided numbers)
- [ ] GitHub profiles evaluated (creation date, contribution patterns, fork-heavy profiles)
- [ ] Technical assessments conducted (skills testing in real-time)
- [ ] Least privilege enforced from day one (no broad repository access)
- [ ] Code review required for all contributions
- [ ] Activity monitoring in place (unusual hours, access patterns)
- [ ] Incident response plan covers insider threat scenarios
- [ ] Team trained to recognize social engineering tactics

## Best Practices

### Interview Detection

Watch for: inconsistencies between claimed timezone/location and actual availability, reluctance to appear on camera, overly rehearsed or scripted answers, pressure to start work immediately, requests for remote-only arrangement with no flexibility. Require live coding sessions (not pre-recorded). Ask spontaneous follow-up questions that require real understanding.

### GitHub Profile Evaluation

Red flags: recently created accounts, contribution patterns that don't match claimed experience, fork-heavy profiles with little original work, suspicious endorsements from other questionable accounts, repositories that appear to be templates with minor modifications.

### Hardening the Organization

Enforce least privilege access from day one. Require code reviews for all contributions (no direct push to main). Monitor for unusual access patterns. Separate development environments from production. Use multi-factor authentication everywhere. Implement network monitoring on developer machines.

### Response Procedures

On suspicion: isolate access immediately (don't tip off). Preserve evidence (access logs, communications, code contributions). Contact legal counsel. Report to relevant authorities (FBI IC3). Document complete timeline. Review all code contributions for backdoors or malicious logic.

### Common Attack Vectors

**Fake video conference software**: Impersonate known contacts, send link to fake video app, prompt "error fix" that installs malware. **Fake PDFs**: Download link disguised as report or slide deck, opens legitimate PDF while malware installs silently. **Post-compromise**: Steal private keys, session tokens, passwords from password managers, and cloud storage. Use stolen accounts to target the victim's contacts.

## Tools & Resources

- **SEAL 911**: Report suspected DPRK infiltration -- https://t.me/seal_911_bot
- **FBI IC3**: Report cybercrime -- https://ic3.gov
- **Chainabuse**: Report malicious addresses -- https://chainabuse.com

## Common Pitfalls

- Assuming "it won't happen to us" -- DPRK targets companies of all sizes
- No video interviews (deepfakes are detectable with scrutiny)
- Granting broad access before establishing trust
- Not monitoring contractor access patterns
- No code review requirement for all contributors
- Delayed response when suspicious behavior is noticed (every hour matters)

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/dprk-it-workers
