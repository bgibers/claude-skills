# AI Security -- SEAL Framework

## Overview

AI systems embedded in Web3 infrastructure create new attack surfaces beyond traditional software vulnerabilities. Prompt injection, data exfiltration, and execution-path manipulation target how models reason rather than how code executes. In Web3, where AI agents interact with wallets, smart contracts, and governance, a compromised prompt can trigger irreversible on-chain actions.

## Key Principles

- AI inputs are untrusted by default -- including on-chain data and community proposals
- Runtime enforcement at the action point, not just monitoring after the fact
- Prompt injection is the #1 risk (OWASP 2025 LLM Top 10)
- Traditional security controls were not designed for the semantic layer
- Both developer and non-developer AI workflows need distinct security approaches

## Checklist

- [ ] On-chain data treated as untrusted input for all AI systems
- [ ] Runtime prompt injection detection deployed at model ingress/egress
- [ ] Execution-path enforcement: allow/warn/block decisions before actions execute
- [ ] AI browser interactions validated in real-time
- [ ] Data exfiltration controls active for AI systems processing sensitive data
- [ ] Developer AI tools isolated/sandboxed appropriately
- [ ] Non-developer AI tools have transparent, automated guardrails
- [ ] AI system outputs reviewed before on-chain execution (transaction signing, governance votes)

## Best Practices

### Prompt Injection Defenses

Prompt injection targets the fundamental behavior of LLMs: they follow instructions, and instructions cannot be cleanly separated from data. Attacks use Base64 encoding, Unicode obfuscation, ASCII art, multi-turn escalation, and indirect injection via RAG (90% success rate by injecting a few malicious documents). Deploy runtime classification and sanitization at both input and output. Blocklists and simple filtering are insufficient.

### Execution-Path Enforcement

Place controls where actions are taken, not just observed. Intercept and evaluate model inputs and intended outputs (including tool calls) immediately before execution. Apply allow/warn/block decisions. Critical for AI agents that construct transactions, manage keys, or interact with governance.

### Data Exfiltration Prevention

AI systems processing sensitive inputs (documents, logs, wallet metadata) can be coaxed into extracting and exporting data. Deploy real-time behavior constraints. Inspect both input and output modalities. Traditional DLP is insufficient for generative systems.

### AI Browser Security

AI browsers that retrieve web content expand the attack surface. Blockchain explorers, governance forums, and DeFi dashboards can contain manipulated metadata. Require real-time inspection of both retrieved content and outbound actions.

## Tools & Resources

- **CrowdStrike Falcon AI**: Tracks 150+ prompt injection techniques
- **Lakera Guard**: Real-time prompt injection detection
- **Prompt Security**: Runtime enforcement for agentic AI
- **Flashbots Protect**: MEV protection for AI-constructed transactions
- **OWASP Top 10 for LLM Applications**: https://owasp.org/www-project-top-10-for-large-language-model-applications/

## Common Pitfalls

- Treating on-chain data as trusted input for AI systems
- Relying on blocklists for prompt injection defense (easily bypassed)
- No runtime controls on AI agent tool calls (agent can execute anything)
- Assuming public blockchain data is safe because it's public (manipulation is possible)
- Monitoring AI systems after the fact instead of enforcing before execution
- No distinction between developer and non-developer AI security needs

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/ai-security
