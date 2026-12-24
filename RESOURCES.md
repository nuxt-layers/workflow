# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0001 | Capability Repositories and Thin Composition Shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | Composition-Supplied Persistence and Capability-Owned Schemas | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0006 | Polyglot Persistence and Data-Store Security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0007 | Break-Glass Emergency Access | [ADR-0007-break-glass-emergency-access.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0007-break-glass-emergency-access.md) |
| ADR-0008 | Continuous Development and Layer Integration | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless Capability Layers | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0011 | Content, Rich Text, Help and Internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0016 | Controlled Layer Specialisation and Composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0017 | Tenant Hierarchy and Accountable Digital Control | [ADR-0017-tenant-hierarchy-and-accountable-digital-control.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) |
| ADR-0018 | Policy Authority, Governance and Commercial Entitlements | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework-independent software architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0021 | Outcome-directed machine-assisted development | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Cohesive domain architecture and shared information | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Workflow design and standards

| Entry | Governs | Verified reference |
|---|---|---|
| Workflow design | Normative intended responsibility and behaviour | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/workflow/capability-record.md) |
| Workflow descriptor | Normative declared interfaces and dependencies | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/workflow/artefact.json) |
| Architecture Standard | Normative: architecture | [architecture-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/architecture-standard.md) |
| Capability Standard | Normative: public contracts and acceptance | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition Standard | Normative: composition | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Common Engineering Standard | Normative: engineering | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Identity and Access Standard | Normative: identity and access | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Nuxt Layer Standard | Normative: optional nuxt integration | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| Presentation, Internationalisation and Accessibility Standard | Normative: workspace and accessibility | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Privacy Standard | Normative: privacy | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Security Standard | Normative: security | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| TypeScript Package Standard | Normative: package and exports | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| Information architecture | Normative common public meanings | [information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |
| Infrastructure | Normative provider allocation and operational acceptance | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |
| Message Queue design | Informative: basis of the Message Queue facet | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/message-queue/services-record.md) |

## Provider contracts

Normative for the port that binds each provider. Target contracts establish no release, implementation or operational acceptance; where a provider has not published the interface needed, its conceptual design governs until reconciliation.

| Entry | Interfaces used | Verified reference |
|---|---|---|
| Identity contract | Standing and directory queries | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| Authentication contract | Authentication assertion | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) |
| Authorisation contract | Access decision and eligibility | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Clock contract | Current time, arithmetic, validation, zones | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| Configuration contract | Effective settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Cryptographic contract | Digests, encryption, profiles | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| UUID Generator contract | Identifier generation | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Error Normalisation contract | Error projection | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Audit contract | Evidence intake | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Privacy contract | Disclosure and retention | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Legal Compliance contract | Qualified constraints | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Verification contract | Qualified findings | [CONTRACT.md](https://github.com/nuxt-layers/verification/blob/master/CONTRACT.md) |
| Verification design | Interfaces not yet published | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/verification/capability-record.md) |
| Scheduler contract | Registration and dispatch | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Message Queue contract | Handoff | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Notifications contract | Notice intake | [CONTRACT.md](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md) |
| Logging contract | Diagnostic intake | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Integrations contract | Provider operation; callback intake | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |
| Integrations design | Interfaces not yet published | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/integrations/services-record.md) |
| Theme Manager contract | Semantic theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI contract | Components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |

## Consumer contracts

Informative: published consumers of Workflow facets or of procedure evidence that Workflow can supply.

| Entry | Relationship | Verified reference |
|---|---|---|
| Content Security consumption | Content Security procedure facet | [CONTRACT.md](https://github.com/nuxt-layers/content-security/blob/master/CONTRACT.md) |
| Booking consumption | Procedure requirement and outcome | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md) |
| Subscription consumption | Subscription facet | [CONTRACT.md](https://github.com/nuxt-layers/subscription/blob/master/CONTRACT.md) |
| Policy consumption | Policy facet and requirement source | [CONTRACT.md](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md) |
| Privacy consumption | Privacy approval port | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Message Queue consumption | Transport facet | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Storage consumption | Transport facet | [CONTRACT.md](https://github.com/nuxt-layers/storage/blob/master/CONTRACT.md) |
| Scheduler consumption | Transport facet | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Invoice consumption | Procedure evidence | [CONTRACT.md](https://github.com/nuxt-layers/invoice/blob/master/CONTRACT.md) |
| Authorisation consumption | Completion evidence | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Identity consumption | Completion evidence | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| Configuration consumption | Workflow port | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Legal Compliance consumption | Procedure verification | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Notifications consumption | Procedure verification | [CONTRACT.md](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md) |
| Reporting consumption | Completion verification | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Localisation consumption | Procedures port | [CONTRACT.md](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md) |
| Publisher consumption | Approval port | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |

## Technical references

Normative editions named by the contract. They were cited from established editions and were not retrieved again during this preparation.

| Entry | Governs | Verified reference |
|---|---|---|
| RFC 9457 | HTTP problem details | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) |
| RFC 8785 | Canonical JSON for source digests | [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) |
| WCAG 2.2 | Workspace accessibility, level AA | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
