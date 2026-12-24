# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Workflow runs human approvals and records qualified completion. It never executes the approved action, decides whether a procedure is required, grants access, or takes over Task, Process or Scheduler responsibilities. The repository currently holds documentation and declarations only; [CONTRACT.md](CONTRACT.md) is the specification to build from, with [capability.json](capability.json), [infrastructure-requirements.json](infrastructure-requirements.json) and [toolchain.json](toolchain.json).

Implementation responsibilities:

- Deliver every entry point, operation, type, facet, permission, setting, event, error, screen and substitute in the contract. Keep published facet signatures unchanged; an incompatible change needs a new version and coordination with its consumers.
- Own only the `workflow` schema, through versioned migrations with separate migration and runtime grants. Depend on other artefacts only through their published contracts and the host-bound ports; keep the core free of Nuxt, Vue and Nitro.
- Fail closed: no cached or in-memory fallback for authority, eligibility, time, source evidence or qualification, no local approval shortcut and no default administrator.
- Keep substitutes test-only and refused in production. They enforce the same scope, permission, quorum, separation, lifecycle, idempotency and failure rules as the implementation.
- Where the contract and the conceptual design disagree, or a provider port cannot be satisfied, resolve it at the owning source before writing code.

Verification required before any release claim, run only with authorisation: contract conformance of the implementation and substitute from one suite; tenant and group isolation and negative permission cases; quorum, veto, delegation, deadline and concurrency cases; duplicate, uncertain-outcome, restart and recovery cases; provider unavailability; migration; accessibility and internationalisation of the workspace; independent headless and Nuxt consumers; and an `examples/minimal-host` that CI runs.
