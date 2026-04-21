# Operational Security (OpSec) -- SEAL Framework

## Overview

Operational Security is a systematic approach to identifying critical information, analyzing threats, assessing vulnerabilities, evaluating risks, and implementing countermeasures. In Web3 environments, OpSec must address unique challenges like blockchain transparency, irreversible transactions, self-custody responsibility, and decentralized team operations.

## Key Principles

- Defense in depth: multiple overlapping security layers
- Least privilege: minimum access necessary for any function
- Need-to-know: information shared only with those who require it
- Compartmentalization: isolated segments limit breach impact
- Continuous monitoring and improvement: security is never "done"
- Zero trust: verify every access request regardless of origin

## Checklist

- [ ] Critical assets identified and classified (high-value, operational, sensitive, restricted)
- [ ] Threat analysis completed (specific actors, tactics, and capabilities)
- [ ] Vulnerability assessment performed (technical, process, and personnel)
- [ ] Risk evaluation documented with prioritized risk register
- [ ] Layered security controls deployed (preventive, detective, responsive, recovery)
- [ ] Full disk encryption enabled on all devices (FileVault/BitLocker)
- [ ] Hardware security keys used for critical accounts (YubiKeys)
- [ ] Screen lock configured (5 min computer, 30 sec mobile)
- [ ] Endpoint protection software installed
- [ ] Network segmentation implemented
- [ ] Encrypted communications for sensitive discussions (Signal with verified safety numbers)
- [ ] Tiered wallet architecture (hot for operations, cold for reserves)
- [ ] Travel security procedures documented
- [ ] Regular security assessments and penetration tests scheduled
- [ ] Personnel security training conducted regularly

## Best Practices

### Five-Step OpSec Process

1. **Identify critical information**: Map assets that would cause harm if compromised. Classify by sensitivity. Document storage, processing, and transmission.
2. **Analyze threats**: Research relevant threat actors. Consider external, internal, and supply chain threats. Document adversary capabilities and motivations.
3. **Assess vulnerabilities**: Technical scans, process reviews, personnel awareness checks, physical security evaluation, third-party assessment.
4. **Evaluate risks**: Calculate risk (probability x impact). Prioritize by severity. Document acceptable risk thresholds.
5. **Implement countermeasures**: Select technical, administrative, and physical controls. Implement based on risk priority. Test and document.

### Web3-Specific Considerations

**Transparency vs privacy**: Understand on-chain visibility. Use different addresses for different functions. Consider privacy-enhancing technologies. **Immutability**: Robust verification before transactions. Multi-signature requirements. Transaction simulation tools. **Self-custody**: Tiered wallet architecture with clear thresholds ($10k/$100k breakpoints). Separation of duties for transaction approval. **Decentralized operations**: Encrypted comms (Signal, Matrix), hardware security keys, VPN requirements, secure collaboration tools.

### Control Domains

**Technical**: Device hardening, network security, encrypted storage/backups, MFA with hardware keys, cryptocurrency-specific controls. **People**: Social engineering defense (training, simulations, verification procedures), insider threat mitigation (access controls, monitoring, onboarding/offboarding), security culture. **Organizational**: Compliance alignment, supply chain security, governance structure, role definitions. **Physical**: Secure workspace, travel security (no seed phrases, VPN, disable biometrics at borders), tamper-evident measures.

## Tools & Resources

- **YubiKey**: Hardware security keys -- https://www.yubico.com
- **Signal**: Encrypted messaging with safety number verification
- **Little Snitch**: macOS network monitoring -- https://www.obdev.at/products/littlesnitch
- **LuLu**: Free macOS firewall -- https://objective-see.org/products/lulu.html
- **Cryptomator**: Encrypted cloud storage -- https://cryptomator.org

## Common Pitfalls

- Treating OpSec as a one-time implementation rather than continuous process
- Overly permissive access that was "temporary" and became permanent
- No travel security procedures for conferences and events
- Using personal accounts for organizational operations
- Storing seed phrases digitally "just temporarily"
- Single communication channel for all team discussions (no separation by sensitivity)

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/opsec
