# Encryption -- SEAL Framework

## Overview

Encryption protects data at rest and in transit. For Web3 teams, this covers full disk encryption on all devices, secure communication channels, and email encryption for sensitive correspondence.

## Key Principles

- Encrypt all devices (full disk encryption is non-negotiable)
- Use E2EE for all sensitive communications
- Know which tools actually provide E2EE and which don't
- Implement secure boot alongside disk encryption

## Checklist

- [ ] Full disk encryption enabled on all devices (FileVault on Mac, BitLocker on Windows)
- [ ] Secure boot implemented
- [ ] E2EE messaging used for sensitive discussions (Signal, Matrix/Element, Wire)
- [ ] Email encryption available for sensitive correspondence (PGP/GPG or S/MIME)
- [ ] Cloud storage encrypted (provider-managed or client-side with Cryptomator)

## Best Practices

### Full Disk Encryption

Enable FileVault (macOS) or BitLocker (Windows) on every device. Implement secure boot. Use strong unlock credentials. This protects data if a device is lost or stolen.

### Communication Encryption

**E2EE systems** (messages encrypted on your device, decrypted on recipient's): Signal, Matrix/Element, WhatsApp, Wire. **NOT E2EE by default**: Telegram (regular chats), Discord, Zoom, Slack, Microsoft Teams. Use the right tool for the sensitivity of the conversation.

### Email Encryption

S/MIME (certificate-based, good Outlook/Apple Mail integration) or PGP/GPG (key-based, works with Thunderbird, ProtonMail has built-in). ProtonMail provides the easiest setup for encrypted email.

## Tools & Resources

- **Signal**: E2EE messaging -- https://signal.org
- **ProtonMail**: Encrypted email -- https://proton.me
- **Cryptomator**: Client-side cloud encryption -- https://cryptomator.org
- **GPG**: Email and file encryption -- https://gnupg.org

## Common Pitfalls

- Assuming all messaging apps are encrypted (Telegram, Discord, Slack are not E2EE by default)
- Not enabling full disk encryption on portable devices
- Sending sensitive information via unencrypted email

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/encryption
