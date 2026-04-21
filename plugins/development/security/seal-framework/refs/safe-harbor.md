# Safe Harbor -- SEAL Framework

## Overview

SEAL Safe Harbor is a legal framework that protects whitehat security researchers who rescue funds during active exploits. It defines clear rules of engagement so that well-intentioned rescuers can act quickly without fear of legal reprisal, while ensuring rescued funds are returned to the protocol.

## Key Principles

- Whitehats must act in good faith and not profit from the vulnerability
- Rescued funds must be returned to a designated asset recovery address
- Protocols should adopt Safe Harbor proactively, before an incident occurs
- On-chain adoption provides the strongest legal standing
- Clear scope and terms prevent ambiguity during emergencies

## Checklist

- [ ] Safe Harbor agreement adopted by the protocol
- [ ] Asset recovery address designated and documented
- [ ] Security contact published and monitored
- [ ] Bounty terms defined for whitehat rescuers
- [ ] Identity verification process established
- [ ] Scope clearly defined (which contracts, what conditions trigger Safe Harbor)
- [ ] DAO governance approval obtained (if applicable)
- [ ] On-chain adoption deployed
- [ ] Terms of Service updated to reference Safe Harbor
- [ ] Public announcement made to inform researchers

## Best Practices

### For Whitehats

**Pre-intervention**: Act in good faith. Do not profit from the vulnerability. Make reasonable efforts to minimize additional harm. Document your actions thoroughly. **Post-intervention**: Return all rescued funds to the designated asset recovery address. Provide full disclosure to the protocol's security contact. Cooperate with the protocol team on post-incident analysis.

### For Protocols (Self-Adoption)

Five-step process: 1) **Scope definition**: Define which contracts are covered and under what conditions Safe Harbor activates. 2) **DAO proposal**: Get governance approval if protocol is DAO-governed. 3) **On-chain adoption**: Deploy the Safe Harbor agreement on-chain for strongest legal standing. Three deployment methods available (registry, direct, proxy). 4) **Update Terms of Service** to reference the Safe Harbor agreement. 5) **Public announcement**: Inform the security research community.

### Eligibility

Protocols should verify they meet eligibility requirements before adoption. The SEAL framework provides a self-checklist for assessment. Key requirements: legitimate protocol with deployed contracts, designated recovery address, monitored security contact, defined bounty terms.

### On-Chain Adoption

Three deployment methods: registry-based (register with SEAL's on-chain registry), direct deployment (deploy agreement contract directly), proxy-based (use proxy pattern for upgradeability). V3 contract addresses are available for multiple chains.

## Tools & Resources

- **SEAL Safe Harbor**: Official framework -- https://securityalliance.org/safe-harbor
- **SEAL 911**: Emergency response coordination -- https://t.me/seal_911_bot
- **Safe Harbor V3 Contracts**: Deployed on multiple EVM chains

## Common Pitfalls

- Not adopting Safe Harbor until after an incident (too late for legal clarity)
- Vague scope that creates ambiguity during emergencies
- No designated asset recovery address (whitehats don't know where to send funds)
- Unmonitored security contact (can't coordinate with rescuers)
- No bounty terms (disincentivizes whitehat action)

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/safe-harbor
