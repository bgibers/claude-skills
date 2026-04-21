# Threat Modeling -- SEAL Framework

## Overview

Threat modeling is a structured approach to identifying and mitigating security threats before they are exploited. It involves understanding potential threats, vulnerabilities, and attack vectors, then developing strategies to address them. For Web3 projects, this includes smart contracts, wallets, external interfaces, APIs, third-party integrations, and on-chain interactions.

## Key Principles

- Threat modeling is proactive -- done before deployment, not after incidents
- Use established frameworks (STRIDE) for systematic coverage
- Consider all threat actor types: external attackers, insiders, automated threats, nation-state actors
- Prioritize by likelihood x impact, not just severity
- Threat models are living documents that must be updated as systems change

## Checklist

- [ ] Scope defined (which components, boundaries, interfaces)
- [ ] Critical assets identified and prioritized (funds, data, credentials, infrastructure)
- [ ] Threats enumerated using STRIDE framework
- [ ] Attack surface analyzed (smart contracts, wallets, APIs, integrations, user inputs)
- [ ] Adversary profiles developed (capabilities, goals, motivations)
- [ ] Vulnerabilities identified using databases, past incidents, and assessments
- [ ] Attack scenarios documented with diagrams and flowcharts
- [ ] Risks evaluated and prioritized (likelihood x impact)
- [ ] Mitigation strategies developed for top risks
- [ ] Threat model documented and accessible to team
- [ ] Regular update schedule established (at minimum when system changes)
- [ ] Team trained on threat modeling concepts

## Best Practices

### Creation Process

1. **Define scope**: Identify the contract, system, or component to analyze. Determine boundaries and interfaces.
2. **Identify assets**: List critical assets needing protection (funds, data, credentials, infrastructure). Prioritize by importance and sensitivity.
3. **Identify threats** using STRIDE: Spoofing (can someone pretend to be someone else?), Tampering (can data be modified?), Repudiation (can actions be denied?), Information Disclosure (can data leak?), Denial of Service (can the system be disrupted?), Elevation of Privilege (can someone gain unauthorized access?).
4. **Identify vulnerabilities**: Use vulnerability databases, past incident reports, security assessments.
5. **Create attack scenarios**: Detailed descriptions of how threats exploit vulnerabilities. Use diagrams and flowcharts to visualize attack paths.
6. **Evaluate risks**: Assess likelihood and impact of each threat. Prioritize based on potential damage.
7. **Develop mitigations**: Technical controls, administrative controls, physical controls. Apply defense in depth.
8. **Document**: Create detailed documentation using templates and standardized formats.

### Maintaining Threat Models

Update regularly to reflect system changes, new threats, and emerging vulnerabilities. Implement continuous monitoring for changes in threat landscape. Foster cross-team collaboration (development, security, operations). Provide ongoing training for team members.

### Mitigation Strategies

Apply defense in depth (multiple overlapping controls). Follow least privilege. Integrate security into design from the outset (security by design). Implement continuous monitoring and detection. Develop and maintain incident response plans linked to identified threats.

## Tools & Resources

- **Microsoft Threat Modeling Tool**: Free, STRIDE-based, Windows only
- **OWASP Threat Dragon**: Open-source, web-based, cross-platform -- https://owasp.org/www-project-threat-dragon/
- **MITRE ATT&CK**: Adversary tactics and techniques framework -- https://attack.mitre.org

## Common Pitfalls

- Creating a threat model once and never updating it
- Focusing only on technical threats while ignoring social engineering and insider risks
- Not involving the full team (developers, ops, security)
- Overly generic threat models that don't reflect the specific system
- Analyzing threats without developing concrete mitigations
- Not linking threat model findings to incident response procedures

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/threat-modeling
