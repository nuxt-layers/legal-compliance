# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundary

Legal Compliance owns qualified legal interpretation, applicability, constraints, legal-hold instructions, obligation-to-control mapping, competent review and corrective requirements. It does not enforce or perform another owner's action and does not own privacy rights decisions, policy management, access decisions, approval procedures, evidence custody, transport, scheduling, provider connections or published content. It never certifies compliance. Never read another owner's store, import its private code or move a responsibility across this boundary. Entry *Legal Compliance conceptual design* in [RESOURCES.md](RESOURCES.md) is the design authority.

### Implementation responsibilities

- Implement [CONTRACT.md](CONTRACT.md) in full. It and the conceptual design are the canonical records from which the code is built. Change the contract first, with approval, when behaviour must differ.
- Keep the [published consumer facets](CONTRACT.md#published-consumer-facets) compatible; they are relied on by other artefacts' contracts.
- Keep the core framework-independent TypeScript. Nuxt and Vue belong only to the optional presentation entry.
- Keep `capability.json`, `infrastructure-requirements.json`, `toolchain.json`, package exports, help and en-GB messages consistent with the contract.
- Create `STORAGE-REGISTER.md` with the first persisted record class.
- Do not invent a provider interface whose contract is unpublished. Depend on the port in the contract and record what needs reconciliation.
- Ship no legal rule, jurisdiction coverage or retention period as fact. Qualified legal content is deployment data needing competent approval; test corpus is synthetic and marked.

### Conventions

- Concise British English; summary first. Operation names, paths, codes and grammar operators are part of the contract.
- Fail closed: unknown, unsupported, stale or unavailable is never `permitted`, `not-applicable` or "compliant". No default permission, in-memory store or provider substitute outside the test entry point.
- Approved legal content, decisions and evidence assertions are immutable. No dossier content or fact values in logs, errors, events or caches.
- Never call Legal Compliance from the access, time, settings or audit providers it depends on.

### Verification

Acceptance follows the *Acceptance* section of [CONTRACT.md](CONTRACT.md): real PostgreSQL, conforming providers, negative, isolation, concurrency, recovery and workload evidence, and an independent consumer within the 50-line composition limit. A substitute or fixture is not acceptance evidence. Run tests or builds only when authorised.
