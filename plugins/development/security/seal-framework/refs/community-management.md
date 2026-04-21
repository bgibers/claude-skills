# Community Management -- SEAL Framework

## Overview

Community platforms (Discord, Telegram, Twitter/X) are frequent targets for social engineering, impersonation, and phishing attacks in Web3. Securing these platforms protects both the team and community members from scams and account takeovers.

## Key Principles

- 2FA on all community management accounts (hardware keys preferred)
- Cold admin accounts that aren't used for daily activity
- Emergency response plan for compromised accounts
- Educate community members on recognizing scams

## Checklist

- [ ] Discord: 2FA required for moderation, Raid Protection enabled, Auto-Moderation configured
- [ ] Discord: Cold admin accounts used (not daily-use accounts)
- [ ] Discord: Anti-impersonation bot deployed (Wick or similar)
- [ ] Telegram: Two-Step Verification enabled, phone number hidden, passkeys configured
- [ ] Telegram: Secret Chats used for sensitive discussions (E2EE)
- [ ] Telegram: Admin permissions carefully managed
- [ ] Twitter/X: Phone number removed from account, 2FA with authenticator/security key
- [ ] Twitter/X: Password reset protection enabled
- [ ] Emergency response plan for compromised community accounts
- [ ] Team educated on phishing and social engineering tactics

## Best Practices

### Discord

Require 2FA for all moderators. Enable Raid Protection and Auto-Moderation rules. Use cold admin accounts (dedicated accounts not used for daily Discord activity). Deploy anti-impersonation bots. Lock down new member permissions.

### Telegram

Enable passkeys and Two-Step Verification. Hide phone number (use username only). Use Secret Chats for sensitive discussions (regular Telegram chats are not E2EE). Carefully manage admin permissions. Enable chat history visibility for new members.

### Twitter/X

Remove phone number from account recovery options (prevents SIM swap attacks). Enable 2FA with authenticator app or hardware security key (not SMS). Enable password reset protection.

## Tools & Resources

- **Wick Bot**: Discord anti-impersonation -- https://wickbot.com
- **Discord Raid Protection**: Built-in server protection feature
- **YubiKey**: Hardware 2FA for all platforms

## Common Pitfalls

- Using personal accounts for community administration
- SMS-based 2FA on community accounts (SIM swap target)
- No emergency plan for account takeover
- Admins clicking links from community members (phishing)

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/community-management
