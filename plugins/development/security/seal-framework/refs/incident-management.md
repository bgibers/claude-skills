# Incident Management -- SEAL Framework

## Overview

Incident management covers preparing for, detecting, responding to, and recovering from security incidents. In Web3, this is especially critical: on-chain actions are often irreversible, networks operate 24/7, and incidents can mean immediate irrecoverable fund loss. Without a plan, teams waste critical time figuring out who does what while exploits drain funds.

## Key Principles

- When in doubt, escalate -- treating a P2 as P1 creates noise; treating a P1 as P2 costs millions
- Document as you go -- you won't remember details later
- Blameless post-mortems focused on systems, not individuals
- Keep it current -- stale contacts and outdated procedures create false confidence
- Temporary fix first, permanent fix later

## Checklist

- [ ] Severity levels defined (P1-P5 scale)
- [ ] Incident Response Team roles assigned (Leader, Scribe, Comms Manager, SMEs, Decision Makers)
- [ ] Secure communication channels established (encrypted messaging)
- [ ] SEAL 911 contact info documented
- [ ] Runbooks exist for: smart contract exploit, key compromise, frontend compromise, DNS hijack, dependency attack
- [ ] Post-mortem template ready (blameless, action items with owners and deadlines)
- [ ] Incident log template ready (UTC timestamps, real-time updates)
- [ ] Communication templates prepared (acknowledgment, funds status, resolution)
- [ ] Tabletop exercises scheduled (quarterly minimum)
- [ ] Lessons learned process feeds back into runbooks, alerts, and procedures
- [ ] On-call rotation defined (if team size warrants it)
- [ ] Emergency contacts maintained and verified quarterly

## Best Practices

### Severity Levels

**P1 Critical**: Loss of funds, active exploit, critical systems down. Immediate response, core team, Decision Makers involved. **P2 High**: Potential fund loss under specific conditions, major vulnerability not actively exploited. Immediate response. **P3 Moderate**: Medium impact, no fund loss likely. Response within hours. **P4 Low**: Minor bugs, display issues. Can be scheduled. **P5 Info**: Expiring certificates, resource spikes. No immediate action.

### Roles

**Detector**: Identifies incident, notifies responders, hands off. **Incident Leader**: Coordinates response, assigns tasks, makes decisions, escalates to Decision Makers. **Scribe**: Documents everything in incident log with UTC timestamps. Focused role -- don't also assign fixes. **Communication Manager**: Handles internal/external updates, coordinates with PR. **SMEs**: Technical specialists by domain. **Decision Makers**: Senior leadership for high-stakes decisions.

### 6-Step Response Process

1. **Detection**: Via monitoring alerts, community reports, bug bounties, team members, partner notifications. Detector's job: get the right people involved fast.
2. **Coordination**: Start a call, create private channel, alert responders, hand off to Incident Leader. For P1: keep group minimal, alert Decision Makers immediately.
3. **Investigation**: Collect logs, identify affected services, confirm severity, determine mitigation options. One task per person.
4. **Resolution**: Temporary fix first if faster (rollback, pause, disable). Verify it works. Notify stakeholders. Plan permanent fix.
5. **Monitoring**: Verify fix immediately and for at least a week. Add new alerts or tests. Document monitoring in place.
6. **Post-Incident Review**: Schedule within a week. Scribe prepares draft. Team reviews timeline, identifies root causes (5 Whys). Define action items with owners and deadlines. Share with team and community as appropriate.

### Communication

Appoint spokesperson. Use pre-approved templates. Provide regular updates on a fixed schedule (even if update is "no new info"). Be factual, avoid speculation. Include: what happened, user funds status, what users should do/not do, when next update comes. Channel-specific: Twitter (short, use threads), Discord (@everyone for P1 only, dedicated thread), Telegram (pin critical messages).

### Playbooks

**DPRK attack**: Fake video conference software or fake PDFs delivering malware. Immediately: disconnect internet, turn off computer, follow malware guide from clean device, secure crypto, notify colleagues, secure accounts, notify authorities, get new computer. **Wallet drainer**: Approval-based, permit-based, 7702 delegation, or key theft. Revoke approvals immediately. **ELUSIVE COMET**: Zoom remote control social engineering -- impersonate investor/journalist, pressure to share screen, request remote control from user named "Zoom". **Malware**: Disconnect, prioritize high-value wallets, create new wallet on clean device, move assets, notify team.

### SEAL 911 War Room

Contact via Telegram bot (https://t.me/seal_911_bot). Create incident channel, assign key roles (Operations, Scribe, Strategy Lead, Protocol Lead, Web Lead, Comms). Gather: transactions involved, affected addresses, funds movement, attacker information. Actions: pause contracts, execute defensive scripts, disable UI, notify downstream protocols, label attacker addresses on block explorers.

## Tools & Resources

- **SEAL 911**: Emergency response coordination -- https://t.me/seal_911_bot
- **Rekt News**: Learn from other projects' incidents -- https://rekt.news
- **PagerDuty IR Guide**: Incident response methodology -- https://response.pagerduty.com
- **Phalcon Tx Explorer**: Transaction analysis for incidents
- **Tenderly**: Transaction debugging and simulation
- **White-hat frontrunning script**: Rescue compromised wallets via Flashbots -- https://github.com/pcaversaccio/white-hat-frontrunning

## Common Pitfalls

- No incident response plan until after the first incident
- Stale emergency contacts (person left 6 months ago)
- Untested runbooks -- first use during a real emergency
- Speculating about root cause in public communications
- Not documenting timeline during the incident (reconstructing later is unreliable)
- Skipping post-mortem because "we already fixed it"
- Action items from post-mortem without owners or deadlines
- Single communication channel that goes down during incident

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/incident-management
