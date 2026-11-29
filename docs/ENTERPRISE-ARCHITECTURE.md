# Public architecture overview
**Conceptual scope — not an implemented hardware specification.**

IMPERIAL IPU is intended to complement general-purpose processors and AI accelerators. The research explores hardware assistance for identity, policy enforcement, task execution and evidence collection.

```mermaid
flowchart TB
 A[Enterprise applications] --> B[Federated agent runtime]
 B --> C[IMPERIAL IPU research concept]
 C --> D[Host CPU and AI accelerators]
 C --> E[Policy and identity interfaces]
 C --> F[Execution evidence interfaces]
```

## Architecture principles
- Federated Multi-Orchestrator Architecture and dynamic Universal Nano Core Agents.
- Interoperability with existing computing platforms; no claim of replacement.
- Zero Trust, AI Passport, Enterprise Skills, Guardian Core, Approval Gateway and Audit Ledger.
- Owner authority and Public/Private Boundary, including separation from CRYPTO IMPERIAL.
- Architecture before implementation; evidence before claims.

All interfaces shown are abstract research boundaries. Implementation details, instruction encodings, physical design and unpublished research remain outside the public repository.
