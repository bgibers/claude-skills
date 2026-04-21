# Monitoring -- SEAL Framework

## Overview

Continuous monitoring detects anomalies, unauthorized actions, and potential exploits in real-time. For blockchain protocols, on-chain monitoring is critical because transactions are irreversible -- detecting an exploit in progress can mean the difference between pausing contracts to save funds and losing everything.

## Key Principles

- Know what you're monitoring -- define clear objectives before deploying tools
- Act on alerts -- monitoring without response capability is just logging
- Monitor with redundancy -- don't rely on a single tool or provider
- Baseline normal activity before setting thresholds
- Alerts must route to people who can act, with clear escalation paths

## Checklist

- [ ] On-chain monitoring active for all protocol contracts
- [ ] Baseline normal activity patterns established
- [ ] Alert thresholds defined at multiple levels (warning, critical, emergency)
- [ ] Anomaly detection configured for unusual transaction patterns
- [ ] Monitoring tools deployed with redundancy (multiple providers)
- [ ] Alerts route to on-call personnel with clear escalation
- [ ] Regular review of alert effectiveness (false positive rate, missed events)
- [ ] Monitoring covers: large transfers, token minting, governance actions, admin operations
- [ ] Transaction simulation monitoring (detect unusual contract interactions)
- [ ] Monitoring infrastructure itself is monitored for availability

## Best Practices

### Setting Objectives

Define what matters: large fund movements, unexpected minting, governance proposal creation, admin key usage, contract upgrades, unusual gas patterns. Map each objective to specific alerts and response procedures.

### Threshold Configuration

Start by understanding normal activity patterns (baseline). Set multi-layered thresholds: **Warning** (unusual but not immediately critical -- investigate within hours), **Critical** (significant deviation -- investigate immediately), **Emergency** (clear threat -- trigger incident response). Adjust thresholds based on experience. Track false positive rates and refine. Use anomaly detection for patterns that don't fit predefined rules.

### Alert Management

Route alerts to on-call personnel. Include context in alerts (what triggered, what contract, current values vs thresholds). Define escalation paths for unacknowledged alerts. Keep alert fatigue in check -- too many false positives lead to ignored real alerts.

### Reliability

Don't rely on a single monitoring tool. Use multiple sources with different approaches. Consider self-hosting critical monitoring. Monitor the monitoring infrastructure itself. Have fallback alerting channels (if Slack is down, do alerts still reach you?).

## Tools & Resources

- **BlockScout**: Open-source blockchain explorer -- https://www.blockscout.com
- **Prometheus + Grafana**: Open-source metrics and dashboards
- **Etherscan**: Explorer with alerting capabilities -- https://etherscan.io
- **Guardrail**: On-chain security monitoring
- **Hexagate**: Real-time threat detection
- **Hypernative**: Proactive security monitoring
- **Tenderly**: Transaction simulation and monitoring -- https://tenderly.co
- **OpenZeppelin Defender**: Automated security operations
- **Safe Watcher**: Multisig-specific monitoring -- https://github.com/Gearbox-protocol/safe-watcher

## Common Pitfalls

- Deploying monitoring without defining what "normal" looks like (leads to noise)
- Single monitoring provider (single point of failure)
- Alerts that go to a channel nobody watches
- No escalation path for unacknowledged alerts
- Alert fatigue from too many false positives
- Monitoring only on-chain activity while ignoring infrastructure (DNS, frontend, API)
- Not testing monitoring during tabletop exercises

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/monitoring
