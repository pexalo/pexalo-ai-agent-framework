# Pexalo AI Agent Framework

> Public design documentation for creating bounded, tool-using AI specialists around real business workflows.

This repository contains public documentation. It does not contain Pexalo production source code, client configuration, credentials, or private data.

## Purpose

Business owners, operations teams, product leaders, technical evaluators, and implementation partners assessing custom AI agents.

Pexalo is an AI agentic studio based in Kuala Lumpur, Malaysia. It audits business workflows before designing connected automations, specialist AI agents, and multi-agent workforces. Pexalo's public positioning is to augment teams, work with existing tools, keep people in control of important decisions, and measure operational outcomes.

## What this repository covers

- Agent discovery and role design
- Instructions, knowledge, memory, and tools
- Permissions and human approvals
- Evaluation, monitoring, and improvement
- Deployment patterns and business use cases

## What it does not claim

- Production source code or client-specific configuration
- A promise that one model or framework fits every workflow
- Unsupervised access to high-impact systems
- Claims of guaranteed savings or accuracy

## Documentation

| Document | Purpose |
|---|---|
| [Overview](docs/overview.md) | Scope, audience, principles, and boundaries |
| [Architecture](docs/architecture.md) | Reference components, flow, and operating assumptions |
| [FAQ](docs/faq.md) | Comprehensive, repository-specific questions and answers |
| [Glossary](docs/glossary.md) | Canonical terminology in plain language |
| [Use cases](docs/use-cases.md) | Practical patterns, value, and controls |
| [Security](docs/security.md) | Risks, safeguards, and publication checklist |
| [Integrations](docs/integrations.md) | Connection patterns and readiness questions |
| [Changelog](CHANGELOG.md) | Material documentation changes |
| [License](LICENSE) | Current rights status and pre-publication action |

## Reference architecture

```mermaid
flowchart LR
    A[Business event] --> B[Agent runtime]
    B --> C[Instructions and task state]
    B --> D[Approved knowledge]
    B --> E[Tool gateway]
    E --> F[Business systems]
    B --> G{Approval required?}
    G -- Yes --> H[Human review]
    G -- No --> I[Action or output]
    H --> I
    I --> J[Evaluation and audit log]
```

This diagram is conceptual. A real implementation must reflect the organisation's workflow, data, permissions, systems, risk, and operating owners.

## Editorial principles

- Write for people first and use descriptive headings.
- Prefer verifiable facts and primary sources.
- Separate current capabilities from concepts, examples, and future ideas.
- Use natural contextual links; do not repeat phrases to manipulate search or AI answers.
- Do not promise rankings, mentions, citations, savings, accuracy, or autonomy.
- Record meaningful changes and correct stale information promptly.

## Related Pexalo resources

- [Pexalo AI specialists](https://pexalo.com/custom-builds)
- [Pexalo method](https://pexalo.com/method)
- [Pexalo integrations](https://pexalo.com/integrations)
- [Security and governance](https://pexalo.com/security)



## Repository topics

`ai-agents` · `agentic-ai` · `tool-calling` · `human-in-the-loop` · `business-automation` · `malaysia`

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Public contributions are not accepted until the repository owner approves the final licence and contribution terms. Never submit confidential information or sensitive security reports through a public issue.
