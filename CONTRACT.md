# Workflow public contract

| Status | Value |
|---|---|
| Version | 1.0.0-target (compatibility identifier 1) |
| Package | `@nuxt-layers/workflow` |
| Scope | Complete target contract for the approved Workflow design, including the facets already consumed by other artefacts |
| Implementation, release, verification | None. This repository holds the contract and declarations only; no export below can yet be installed, and nothing here is an accepted operational dependency |

> **Summary:** Workflow runs human approvals: routes, cases, assignments, delegation, quorum, decisions and qualified outcomes. It establishes whether a required procedure has been fulfilled. It never executes the approved action, evaluates policy or grants access.

This contract is sufficient to implement, consume and substitute Workflow. The approved conceptual design (entry *Workflow design* in [RESOURCES.md](RESOURCES.md)) governs intent; a conflict between the two is a defect to resolve before implementation. **MUST**, **MUST NOT** and **MAY** are normative. An item is mandatory unless marked optional or conditional.

## Purpose and ownership

Workflow owns route definitions and immutable versions; cases, stages, seats, assignments, votes, recusals, delegations, waits, escalations, contests and corrections; qualified completion evidence; history, due checkpoints, command receipts and its outbox; and the `workflow` database schema.

| Not Workflow's | Owner |
|---|---|
| Whether a procedure is required; policy precedence and evaluation | Policy and the designated policy authority |
| The source action, subject revision, domain rules, consumption of approval evidence and final result | The requesting artefact |
| Principals, authentication, permissions | Identity, Authentication, Authorisation |
| Legal competence, holds, privacy decisions, electronic-signature qualification | Legal Compliance, Privacy, specialist providers |
| Accountable work and business process stages | Task, Process |
| Timed execution, transport, notices, external calls | Scheduler, Message Queue, Notifications, Integrations |
| File bytes and safety; evidence custody; diagnostics; reporting and search | Storage, Content Security; Audit; Logging; Reporting, Search |

An approval is attributable human intent. It is not a task completion, signature, permission, bearer token or proof that anything was done. A source with confirmed absence of a procedural condition proceeds without Workflow; unknown required policy blocks the source operation.

## Install

The intended dependency is `@nuxt-layers/workflow`. Nothing is published yet.

| Entry point | Environment | Contents |
|---|---|---|
| `@nuxt-layers/workflow` | Server | `createWorkflow`, every type in this contract, `workflowPermissions`, `workflowSettingDeclarations`, `workflowErrorCatalogue`, `workflowAuditDefinitions` |
| `@nuxt-layers/workflow/contracts` | Server, browser | Types only, and `canonicalSourceBytes` |
| `@nuxt-layers/workflow/client` | Server, browser | `createWorkflowClient`, the typed HTTP client |
| `@nuxt-layers/workflow/nuxt` | Nuxt 4 | Optional layer: HTTP routes and, when enabled, the Approvals workspace and components |
| `@nuxt-layers/workflow/testing` | Test only | `createWorkflowSubstitute` |
| `@nuxt-layers/workflow/i18n/en-GB.json`, `/help/*` | Static | Messages and help resources |

The core has no Nuxt, Vue, Nitro or Temporal dependency. Runtime libraries are declared by the package: the UUID Generator, Cryptographic, Error Normalisation and Clock `/core` functions. `nuxt` and `vue` are optional peers used only by `/nuxt`. No other path is public.

Composition is one call, within the 50-line ceiling:

```ts
import { createWorkflow } from '@nuxt-layers/workflow'

export const workflow = createWorkflow({
  installationId, database: { pool },
  iam, clock, configuration, cryptography, audit, privacy, // host-owned providers
  sources: [bookingSource], // one binding per governed source
})
await workflow.start()
```

`createWorkflow` validates every supplied binding and throws `WorkflowCompositionError { port: string }` for a missing or malformed required one. It opens no connection until `start`. Migrations run only through `workflow.migrate()` with a separately supplied migration pool; `start` refuses an unexpected schema version. Bootstrap never depends on an existing case, creates no default administrator and does not reopen after restart.

### Compatibility and change

Compatibility identifier 1 covers the exports, types, HTTP paths, codes, events, settings, permissions, route export schema and facets here. Within it, changes are additive: new optional fields, operations or event types. Consumers ignore unknown response and event fields; inputs still reject unknown fields. Removing or narrowing anything, or changing its meaning, needs a new identifier, an announced deprecation with the old form kept until consumers have moved, and coordination with each facet consumer. Upgrades keep identifiers, history and evidence, use additive migrations, drain incompatible workers and keep a recovery path.

The only durable stores are the `workflow` schema and short-lived protected export files, all server-side. The workspace sets no cookie and keeps no case data in browser storage. The implementation records these in its storage register.

## Settings

Declared through Configuration by `workflowSettingDeclarations` (owner `workflow`, version 1, visibility `server`, sensitivity `organisational`). Keys are `workflow.` followed by the name below. Values are integers unless stated. Installation sets ceilings and defaults at platform scope; a tenant may only narrow; no account override.

| Key | Default | Bounds | Effect |
|---|---|---|---|
| `max-route-stages` | 32 | 1–64 | New route versions; platform scope only |
| `max-stage-seats` | 20 | 1–50 | New versions and cases |
| `max-active-cases` | 10000 | 1–100000 | Admission per installation or tenant context; lowering removes nothing |
| `max-case-days` | 90 | 1–365 | New cases; expiry is then pinned |
| `max-request-bytes` | 65536 | 4096–262144 | Admission, route and import input |
| `max-reason-chars` | 2000 | 100–4000 | New text |
| `max-evidence-refs` | 20 | 0–100 | Per command or case input |
| `max-page-size` | 100 | 1–100 | All queries |
| `max-export-rows` | 10000 | 1–100000 | Per export job; never silently truncated |
| `max-concurrent-exports` | 2 | 1–10 | Per scope |
| `export-expiry-minutes` | 60 | 5–1440 | Export retrieval |
| `maintenance-interval-seconds` | 30 | 5–60 | Due-work scan |
| `retry-max-attempts` | 8 | 1–20 | Per transient checkpoint |
| `retry-max-delay-seconds` | 900 | 10–3600 | Backoff ceiling |
| `receipt-retention-days` | 365 | 30–3650, not shorter than the replay horizon | Requires a current retention instruction |
| `closed-case-retention-days` | 365 | 30–3650, subject to law and holds | Review and disposition |
| `diagnostic-retention-days` | 30 | 1–365 | Diagnostic lifecycle |
| `workspace-enabled` | `false` (boolean) | Platform scope | Requires Theme Manager and UI |

Workflow reads them with `resolveScopeEffective(..., atomicRequired: true)` and records the revision relied on. An invalid or unavailable safety-relevant value refuses the affected admission or decision; pinned case timing and routes are unaffected. Lifecycle values never weaken legal or privacy constraints.

Fixed limits, not settings: 60 commands a minute per actor and 300 per scope; worker batches of at most 100; 64 route facts; condition depth 8 and 256 nodes per route; search text 128 characters; route names 128 and descriptions 2000 characters; 100 historical replacements or decision attempts per stage (then the stage blocks and escalates).

Composition options that are not settings: `http?: boolean` (default `true`), `presentation?: boolean | PresentationOptions` (default `false`), `requestDeadlineMs?: number` (default 30000, 1000–120000; the deadline applied when a caller supplies none).

## Host passes

Ports are Workflow-owned receiving boundaries. The host binds each to the provider's published interface; it implements no Workflow store, rule, relay or mock. A port that throws, times out or returns malformed, stale or unscoped data is *unavailable*, never permissive.

```ts
export interface WorkflowOptions<E = unknown> {
  installationId: Id
  database: { pool: PgPool }                        // application PostgreSQL 18, runtime role
  iam: IamPort<E>
  clock: { now(): Promise<QualifiedTime | null> }
  configuration: ConfigurationPort
  cryptography: { request(input: CryptoUse): Promise<CryptoBinding> }
  audit: AuditPort
  privacy: PrivacyPort
  sources: readonly SourceBindingRegistration[]     // may be empty: standalone reviews only
  legal?: LegalPort                                 // conditional
  findings?: FindingPort                            // conditional
  scheduler?: { register(tasks: readonly WorkflowTask[]): Promise<void> }
  messageQueue?: { handoff(claim: OutboxClaim): Promise<HandoffReceipt> }
  notifications?: { submit(intent: NoticeIntent): Promise<NoticeReceipt> }
  logging?: { submit(diagnostic: Diagnostic): void }          // must not block or throw
  externalEvidence?: { check(input: ExternalEvidenceQuery): Promise<Qualified<ExternalEvidence>> }
  http?: boolean
  presentation?: boolean | PresentationOptions
  requestDeadlineMs?: number
}
export type Qualified<T> =
  | { status: 'verified'; value: T; revision: string; observedAt: Instant; validUntil: Instant }
  | { status: 'refused' | 'unknown' | 'unavailable'; code: string }
export interface IamPort<E> {
  resolveCaller(event: E): Promise<Caller | null>                    // ADR-0012 shared shape, extended
  decide(caller: Caller, action: WorkflowPermission, resource: AccessResource): Promise<
    { allowed: boolean; reason: string; stepUp?: AssuranceRequirement }>
  qualifies(input: { principalId: Id; action: WorkflowPermission; resource: AccessResource }):
    Promise<'qualifies' | 'not' | 'unknown'>                         // eligibility only, never a permit
  standing(principalIds: readonly Id[]): Promise<Qualified<readonly Standing[]>>
  resolveSelector(scope: Scope, selector: Selector): Promise<Qualified<readonly Id[]>>   // complete set
}
export type Caller = {
  tenantId: Id | null; subjectId: Id | null; assurance: 'aal1' | 'aal2' | 'none'
  kind: 'person' | 'service'; scope: Scope; restriction?: Restriction; phishingResistant: boolean
  authenticatedAt: Instant; phishingResistantAt: Instant | null
}
export type AssuranceRequirement = { level: 'aal2'; phishingResistant: boolean; maxAgeSeconds?: number }
export type Standing = { principalId: Id; active: boolean }
export type AccessResource = { owner: 'workflow'; type: string; id: Id; scope: Scope; restriction?: Restriction; revision?: number }
export type QualifiedTime = { instant: Instant; validUntil: Instant; reference: string }
export interface ConfigurationPort { effective(scope: Scope, keys: readonly string[]): Promise<Qualified<Readonly<Record<string, number | boolean>>>> }
export type CryptoUse = { purpose: 'source-digest' | 'command-digest' | 'cursor'; scope: Scope; resource: Id }
export type CryptoBinding = { request: unknown; provider?: unknown }  // Cryptographic Request / KeyRequest members
export interface AuditPort {                                          // Audit submit and reconcileReceipt
  submit(assertion: AuditAssertion, scope: Scope): Promise<AuditReceipt>
  reconcile(input: { sourceEventId: Id; assertionFingerprint: unknown }, scope: Scope): Promise<AuditReceipt | { status: 'unknown' }>
}
export interface PrivacyPort {
  disclosure(input: { scope: Scope; actorId: Id; operation: string; categories: readonly string[]; resource: Ref; at: Instant }):
    Promise<Qualified<{ allowed: boolean; categories: readonly string[] }>>
  retention(input: { scope: Scope; category: string; resource: Ref; at: Instant }):
    Promise<Qualified<{ action: 'retain' | 'erase' | 'de-identify' | 'restrict'; dueAt?: Instant; holds: readonly Ref[] }>>
}
export interface LegalPort {
  constraints(input: { scope: Scope; action: string; resource: Ref; at: Instant }):
    Promise<Qualified<{ result: 'permitted' | 'restricted' | 'not-applicable' | 'unknown'; holds: readonly Ref[] }>>
}
export interface FindingPort { check(input: { scope: Scope; finding: Ref; purpose: string; at: Instant }): Promise<Qualified<{ satisfied: boolean }>> }
export type OutboxClaim = { event: WorkflowEvent; checkpoint: string; committedAt: Instant; classification: string }
export type HandoffReceipt = { outcome: 'accepted' | 'duplicate'; custodyId: Id } | { outcome: 'refused' | 'unknown'; code: string }
export type NoticeIntent = { kind: 'invitation' | 'reminder' | 'escalation' | 'concluded'; case: Ref
  recipients: readonly Id[]; dedupeKey: string; expiresAt: Instant }   // identifiers and a scoped link only
export type NoticeReceipt = { status: 'accepted' | 'duplicate' | 'refused' | 'unknown'; noticeRef?: Ref }
export type ExternalEvidenceQuery = { scope: Scope; connection: Ref; evidence: Ref }
export type ExternalEvidence = { evidence: Ref; source: Ref; receivedAt: Instant }
export type CryptoDigest = { profile: 'sha256-v1'; version: 1; value: string }   // lower-case hex
export type Diagnostic = { code: WorkflowDiagnosticCode; severity: 'info' | 'warning' | 'error' | 'critical'
  operation: string; sourceVersion: string; occurredAt: Instant; correlationId?: Id; scope?: Scope; durationMs?: number; outcome: string }
export type WorkflowTask = { name: 'workflow-maintenance' | 'workflow-relay'; every: number; run(signal?: AbortSignal): Promise<void> }
```

`AuditAssertion` and `AuditReceipt` are Audit's published types (compatibility 1); `PgPool` is a `pg`-compatible pool.

### Source bindings

A source-linked case needs a registered binding, selected by source owner and scope, never by a client URL. The binding is the `procedure-requirement-evidence` port: Workflow defines it; the source implements it server-side over independently current policy evidence.

```ts
export interface SourceBindingRegistration {
  owner: Id                                   // source artefact identity
  workloadId: Id                              // the only service caller accepted as this source
  scopes: readonly ('installation' | 'tenant')[]
  actions: readonly string[]
  verifyRequirement(input: {
    purpose: 'admission' | 'route-governance' | 'progression' | 'qualification' | 'reconciliation'
    binding: CaseBinding; evaluation: Ref; requirements: readonly Ref[]; signal: AbortSignal
  }): Promise<RequirementVerification>
}
export type RequirementVerification =
  | { status: 'confirmed'; requirements: readonly ProcedureRequirement[]; policyRevisions: readonly Ref[]
      transition: 'unchanged' | 'replace' | 'withdrawn' | 'unknown'; supersededBy?: Ref } & EvidenceProvenance
  | { status: 'not-required' } & EvidenceProvenance
  | { status: 'denied' | 'invalid' | 'conflicting' | 'unavailable'; code: string }
export type EvidenceProvenance = { issuer: Ref; proof: Ref; scope: Scope; integrity: CryptoDigest
  evaluatedAt: Instant; validUntil: Instant }
export type ProcedureRequirement = {
  requirementId: Id; revision: string; route: RouteRef; mandatoryStages: readonly Key[]
  selectors?: Readonly<Record<Key, readonly Selector[]>>   // each stage's selectors must be within these
  minimumQuorum?: Readonly<Record<Key, number>>; distinctApprovers?: number
  vetoSelectors?: readonly Selector[]; exclusions?: readonly Exclusion[]
  minimumWaitSeconds?: number; latestExpiry?: Instant; evidenceTypes?: readonly string[]
}
```

The port is read-only. It MUST NOT execute a business operation, call a source mutation, wait on the case being verified or depend on Workflow to verify its own evidence. A signature, cached answer or validity time alone is insufficient. Workflow checks shape, issuer, scope, exact binding, currentness and route conformity, and never evaluates the policy behind it. `invalid`, `denied`, `conflicting`, `unavailable` and `transition: 'unknown'` never become `not-required`. The same mechanism governs route activation and retirement where a procedure is required, bound to the proposed change and the previous effective revision.

### Provider bindings

| Port | Provider interface to bind | Required | When absent or unavailable |
|---|---|---|---|
| `iam.resolveCaller` | Authentication `authentication-assertion`; scope and standing through IAM Integration or the host's trusted context | Yes | Deny |
| `iam.decide`, `iam.qualifies` | Authorisation `authorise`, `authorisationQualifies` | Yes | Deny; block eligibility |
| `iam.standing` | Identity `getIdentityDirectory().resolveActor` with `consistency: 'strong'` | Yes | Block eligibility |
| `iam.resolveSelector` | Identity memberships and owners queries; Authorisation assignment queries, under a service principal granted those view permissions. A partial or paged-incomplete answer is unavailable | Yes, for non-person selectors | Block the stage |
| `clock` | Clock `current-time` with infrastructure UTC assurance. Arithmetic, validation and zone interpretation use Clock `/core` | Yes | Refuse time-dependent commands; nothing is decided or expired on local time |
| `configuration` | Configuration `resolveScopeEffective` | Yes | Refuse new work |
| `cryptography` | Cryptographic `generateDigest`, `verifyDigest`, `validateProfile`, `encrypt`, `decrypt` | Yes | Refuse binding, cursors and exports |
| `audit` | Audit `submit`, `reconcileReceipt` | Yes | Evidence stays pending; see [Accountability](#audit-and-diagnostics) |
| `privacy` | Privacy `resolveDisclosure`, `resolveRetention` | Yes | Restrict disclosure; hold disposition |
| `legal` | Legal Compliance `getQualifiedConstraints` | Where a legal constraint applies | Block the affected operation |
| `findings` | Verification `qualified-finding` | Where required evidence applies | Block qualification |
| `scheduler` | Scheduler contribution registration | No | Workflow's own maintenance loop runs |
| `messageQueue` | Message Queue `handoff` | No | Events stay in the outbox; no delivery claim |
| `notifications` | Notifications `submitNotice` | No | Worklist only |
| `logging` | Logging `submit` | No | Bounded health counters |
| `externalEvidence` | Integrations `provider-operation`, `callback-intake` | No | Refuse external-evidence operations |
| Presentation | Theme Manager `SemanticPresentationTheme` 1; UI components | Workspace only | Workspace disabled; headless unaffected |

Legal and findings ports may be omitted only when no configured source, route or requirement needs them; a requirement that needs an unbound port refuses. No provider's administrative change may make its query port wait on Workflow: a composition with such a cycle is refused.

## Client and server functions

### Common types

```ts
export type Id = string                  // opaque safe ASCII, 1–128; new Workflow IDs are lower-case UUIDs
export type Key = string                 // ^[a-z][a-z0-9-]{0,63}$
export type Instant = string             // canonical UTC, millisecond precision
export type Revision = number            // positive safe integer
export type Scope =
  | { installationId: Id; kind: 'installation' }
  | { installationId: Id; kind: 'tenant'; tenantId: Id; ownerGroupId?: Id }   // present only where a group really owns
export type Restriction = { kind: 'group' | 'organisation' | 'personal'; groupId: Id }  // narrows, never widens
export type Ref = { owner: Id; type: Id; id: Id; scope: Scope; revision?: string }      // grants no access
export type RouteRef = { routeId: Id; version: Revision }
export type CallContext<E = unknown> = { event: E; scope: Scope; purpose: string
  correlationId?: Id; deadline?: Instant; signal?: AbortSignal }
export type Command<T> = { commandId: Id; expectedRevision?: Revision } & T      // commandId is a UUID
export type WorkflowPermission = `workflow.${'route.read' | 'route.manage' | 'route.activate' | 'case.request' |
  'case.read' | 'assignment.read' | 'vote' | 'delegate' | 'case.manage' | 'case.review' | 'source' |
  'outcome.read' | 'history.read' | 'export' | 'report.read' | 'operate' | 'disposition' | 'worker'}`
export type WorkflowErrorCode = `workflow.${'invalid-input' | 'invalid-route' | 'invalid-import' | 'unauthenticated' |
  'denied' | 'step-up' | 'ineligible' | 'separation' | 'scope-invalid' | 'not-found' | 'stale-revision' |
  'stale-subject' | 'duplicate-conflict' | 'quorum-impossible' | 'delegation-invalid' | 'contested' | 'terminal' |
  'deadline' | 'policy-unavailable' | 'source-unavailable' | 'legal-unavailable' | 'time-unavailable' |
  'audit-pending' | 'dependency-unavailable' | 'store-unavailable' | 'limit' | 'outcome-unknown' | 'internal'}`
export type Receipt = {
  commandId: Id; outcome: 'committed' | 'rejected' | 'pending' | 'uncertain'
  resource?: Ref; revision?: Revision; state?: string; issues?: readonly Issue[]
  error?: WorkflowError; correlationId: Id; next: 'none' | 'await-evidence' | 'reconcile' | 'refresh'
}
export type Result<T> =
  | { ok: true; value: T; asOf: Instant; coverage: 'complete' | 'partial'; nextCursor?: string }
  | { ok: false; error: WorkflowError }
export type Issue = { field: string; token: string }        // approved tokens only, no input echo
export type ListQuery = { cursor?: string; limit?: number; sort?: 'updated' | 'due' | 'created'; direction?: 'asc' | 'desc'
  search?: string; state?: readonly string[]; action?: string; source?: Id; routeId?: Id; assignee?: Id
  from?: Instant; until?: Instant }
```

Context is established on the server from `event`. A scope, actor, assurance or permission supplied by a client is a selector to verify, never authority. `context.scope` must equal or be authorised by the caller's verified scope. Deadlines bound waiting; passing one is not proof that nothing happened.

### Routes

```ts
export type FactType = 'boolean' | 'integer' | 'token' | 'instant' | 'identifier'
export type FactValue = boolean | number | string
export type Condition =
  | { op: 'eq' | 'lt' | 'lte' | 'gt' | 'gte'; fact: Key; value: FactValue }
  | { op: 'in'; fact: Key; values: readonly FactValue[] }
  | { op: 'all' | 'any'; of: readonly Condition[] }
  | { op: 'not'; of: Condition }
export type Selector =
  | { kind: 'person'; principalId: Id }
  | { kind: 'role'; roleId: Id }
  | { kind: 'group'; groupId: Id }
  | { kind: 'membership'; groupId: Id; membership: 'member' | 'guest' | 'owner' }
export type Exclusion = { kind: 'requester' | 'beneficiary' | 'affected' | 'other-stage-voters' }
  | { kind: 'principals'; principalIds: readonly Id[] } | { kind: 'selector'; selector: Selector }
export type Quorum = { kind: 'all' } | { kind: 'any' } | { kind: 'n-of-m'; n: number }
export type ApprovalStage = {
  kind: 'approval'; selectors: readonly Selector[]; minSeats: number; maxSeats: number; quorum: Quorum
  vetoSelectors?: readonly Selector[]; exclusions?: readonly Exclusion[]; delegation: boolean
  alternateSelectors?: readonly Selector[]; assurance: 'high' | 'critical'
  dueAfterSeconds?: number; escalateAfterSeconds?: readonly number[]; expireAfterSeconds?: number
}
export type WaitStage = { kind: 'wait'; until:
  | { durationSeconds: number }
  | { localDateTime: string; timeZone: string; disambiguation?: 'reject' | 'earlier' | 'later' } }   // default reject
export type Stage = { key: Key; name: string; predecessors: readonly Key[]; condition?: Condition
  exclusiveGroup?: Key; otherwise?: boolean } & (ApprovalStage | WaitStage)
export type RouteDefinition = { name: string; description?: string; visibility: 'private' | 'shared'
  subjectTypes: readonly string[]; actions: readonly string[]
  facts: Readonly<Record<Key, FactType>>; stages: readonly Stage[]; maxCaseDays?: number }
export type RouteState = 'draft' | 'validated' | 'active' | 'superseded' | 'retired'
export type Route = { routeId: Id; scope: Scope; version: Revision; state: RouteState; revision: Revision
  definition: RouteDefinition; policyRefs: readonly Ref[]; createdAt: Instant; activatedAt?: Instant; retiredAt?: Instant }
export type Preview = { selected: readonly Key[]; skipped: readonly Key[]; feasible: boolean; issues: readonly Issue[] }
export type RouteExport = { schema: 'nuxt-layers.workflow.route'; schemaVersion: 1
  definition: RouteDefinition; selectorRefs: readonly string[] }   // selectors appear as named placeholders
```

Validation rules, all enforced by `validateRoute` and again at activation:

- One acyclic graph with a single entry, every stage reachable, every selectable path ending in completion.
- Stage keys unique; at most `max-route-stages`; `1 ≤ minSeats ≤ maxSeats ≤ max-stage-seats`; `1 ≤ n ≤ maxSeats`; possible quorum.
- Conditions use only declared facts with matching types. Missing, mistyped or unknown facts block evaluation, including under `not`. No scripts, expressions, loops or remote calls.
- Independent matching branches run in parallel. An `exclusiveGroup` must match exactly one condition or its single `otherwise` stage; zero or several without it block the case.
- A join waits for every selected predecessor. Unselected stages are skipped.
- A supplied requirement's mandatory stages lie on every selected path and satisfy its constraints.
- The route name is unique within its owning context.

Stages are evaluated once each, in topological order. A `private` route is visible to its managers and the sources that use it; a `shared` route may be copied within the authorised scope, which needs both disclosure of the original and creation authority in the target. Copying never moves cases or authority.

`draft → validated → active → superseded | retired`. Editing creates a draft version. At most one active version per route and scope. Activation is revision-conditioned and, where governed, requires completion evidence against the previous effective route and policy, never the draft itself. Cases pin their version; retirement stops new admission only. Only unreferenced drafts can be deleted; referenced versions are immutable. A condition selects stages; it never grants authority or replaces a required vote.

### Cases, votes and outcomes

```ts
export type CaseState = 'pending' | 'active' | 'blocked' | 'paused'
  | 'approved' | 'rejected' | 'expired' | 'withdrawn' | 'cancelled' | 'contested'
export type StageState = 'pending' | 'open' | 'waiting' | 'satisfied' | 'rejected' | 'skipped' | 'expired' | 'cancelled'
export type AssignmentState = 'offered' | 'accepted' | 'delegated' | 'recused' | 'revoked' | 'decided' | 'expired'
export type VoteValue = 'approve' | 'reject' | 'abstain'
export type CaseBinding = { source: Ref; operationKey: string; requestId: Id; action: string; subject: Ref  // subject.revision required
  digest: CryptoDigest; participants: { requester: Id; beneficiaries: readonly Id[]; affected: readonly Id[] } }
export type Admission = {
  requestId: Id; operationKey: string; action: string; subject: Ref; route: RouteRef
  facts: Readonly<Record<Key, FactValue>>; evidence: readonly Ref[]; validUntil?: Instant; correlationId?: Id
} & (
  | { kind: 'review'; purpose: string }                            // standalone, voluntary; digest computed by Workflow
  | { kind: 'governed'; binding: CaseBinding; evaluation: Ref; requirements: readonly Ref[] }
)
export type CaseSummary = { caseId: Id; scope: Scope; restriction?: Restriction; kind: 'review' | 'governed'
  state: CaseState; revision: Revision; source: Id; action: string; subject: Ref; route: RouteRef
  escalated: boolean; blockedReason?: WorkflowErrorCode | 'seat-selection-required'
  dueAt?: Instant; expiresAt: Instant; createdAt: Instant; updatedAt: Instant }
export type CaseDetail = CaseSummary & { binding: CaseBinding; predecessor?: Id; stages: readonly StageView[]
  qualification: Qualification; allowedActions: readonly string[] }
export type StageView = { key: Key; state: StageState; openedAt?: Instant; dueAt?: Instant; closedAt?: Instant
  quorum?: Quorum; seats: readonly SeatView[]; tally?: { approve: number; reject: number; abstain: number; required: number } }
export type SeatView = { assignmentId: Id; actorId?: Id; state: AssignmentState; veto: boolean
  delegateId?: Id; expiresAt: Instant; revision: Revision; allowedActions: readonly string[] }
export type Assignment = SeatView & { caseId: Id; stage: Key; source: Id; action: string; subject: Ref }
export type Qualification = 'valid' | 'invalid' | 'pending' | 'unavailable'
export type CaseOutcome = {
  case: Ref; disposition: CaseState; qualification: Qualification; binding: CaseBinding; route: RouteRef
  requirements: readonly Ref[]; policyRevisions: readonly Ref[]
  votes: readonly { assignmentId: Id; actorId: Id; stage: Key; value: VoteValue; castAt: Instant; counted: boolean }[]
  stageProofs: readonly Ref[]; audit: readonly Ref[]; effectiveAt?: Instant; validUntil?: Instant
}
export type HistoryEntry = { eventId: Id; type: string; at: Instant; actorId?: Id; assignmentId?: Id
  reason?: string; evidence?: readonly Ref[] }        // fields omitted where not disclosable
```

```ts
export type Json = null | boolean | number | string | readonly Json[] | { readonly [key: string]: Json }
export function canonicalSourceBytes(content: Readonly<Record<string, Json>>): Uint8Array
```

It returns the RFC 8785 canonical UTF-8 JSON of `{ version: 1, purpose: 'workflow.source', content }`; `sha256-v1` is SHA-256 over those bytes. A governed source computes `binding.digest` over its own consequential inputs, documents what `content` holds and MAY use this helper; Workflow compares digests and never recomputes a source's domain payload. For a `review`, Workflow is the source: `content` is `{ action, subject, facts, evidence, purpose }` as admitted.

### Service

```ts
export interface WorkflowService<E = unknown> {
  listRoutes(c: CallContext<E>, q: ListQuery): Promise<Result<readonly Route[]>>
  getRoute(c: CallContext<E>, q: { routeId: Id; version?: Revision }): Promise<Result<Route & { allowedActions: readonly string[] }>>
  createRouteDraft(c: CallContext<E>, i: Command<{ definition: RouteDefinition }>): Promise<Receipt>
  reviseRoute(c: CallContext<E>, i: Command<{ routeId: Id; baseVersion: Revision; definition: RouteDefinition }>): Promise<Receipt>
  validateRoute(c: CallContext<E>, i: Command<{ routeId: Id; version: Revision }>): Promise<Receipt>
  previewRoute(c: CallContext<E>, q: { routeId: Id; version: Revision; facts: Readonly<Record<Key, FactValue>> }): Promise<Result<Preview>>
  activateRoute(c: CallContext<E>, i: Command<{ routeId: Id; version: Revision; procedure?: ProcedureProof }>): Promise<Receipt>
  retireRoute(c: CallContext<E>, i: Command<{ routeId: Id; reason: string; procedure?: ProcedureProof }>): Promise<Receipt>
  deleteDraft(c: CallContext<E>, i: Command<{ routeId: Id; version: Revision }>): Promise<Receipt>
  exportRoute(c: CallContext<E>, q: { routeId: Id; version: Revision }): Promise<Result<RouteExport>>
  importRoute(c: CallContext<E>, i: Command<{ document: RouteExport; selectorMapping: Readonly<Record<string, Selector>> }>): Promise<Receipt>

  requestApproval(c: CallContext<E>, i: Command<{ admission: Admission }>): Promise<Receipt>
  listCases(c: CallContext<E>, q: ListQuery): Promise<Result<readonly CaseSummary[]>>
  getCase(c: CallContext<E>, q: { caseId: Id }): Promise<Result<CaseDetail>>
  listAssignments(c: CallContext<E>, q: ListQuery): Promise<Result<readonly Assignment[]>>
  selectSeats(c: CallContext<E>, i: Command<{ caseId: Id; stage: Key; principalIds: readonly Id[]; reason: string }>): Promise<Receipt>
  acceptAssignment(c: CallContext<E>, i: Command<{ assignmentId: Id }>): Promise<Receipt>
  vote(c: CallContext<E>, i: Command<{ assignmentId: Id; value: VoteValue; reason?: string; evidence?: readonly Ref[] }>): Promise<Receipt>
  recuse(c: CallContext<E>, i: Command<{ assignmentId: Id; reason: string }>): Promise<Receipt>
  delegate(c: CallContext<E>, i: Command<{ assignmentId: Id; recipientId: Id; expiresAt: Instant; reason: string }>): Promise<Receipt>
  resolveDelegation(c: CallContext<E>, i: Command<{ assignmentId: Id; action: 'accept' | 'decline' | 'revoke'; reason?: string }>): Promise<Receipt>
  reassign(c: CallContext<E>, i: Command<{ assignmentId: Id; replacementId: Id; reason: string }>): Promise<Receipt>
  withdrawCase(c: CallContext<E>, i: Command<{ caseId: Id; reason: string }>): Promise<Receipt>
  controlCase(c: CallContext<E>, i: Command<{ caseId: Id; action: 'pause' | 'resume' | 'escalate' | 'cancel'; reason: string }>): Promise<Receipt>
  contestCase(c: CallContext<E>, i: Command<{ caseId: Id; evidence: readonly Ref[]; reason: string }>): Promise<Receipt>
  openSuccessor(c: CallContext<E>, i: Command<{ caseId: Id; admission: Admission; reason: string }>): Promise<Receipt>
  correctRecord(c: CallContext<E>, i: Command<{ caseId: Id; target: Id; correction: Readonly<Record<string, string>>; reason: string }>): Promise<Receipt>
  observeSource(c: CallContext<E>, i: Command<{ caseId: Id; status: 'changed' | 'withdrawn' | 'executed' | 'abandoned'
    sourceRevision: string; provenance: readonly Ref[] }>): Promise<Receipt>
  getOutcome(c: CallContext<E>, q: { caseId: Id; expected: CaseBinding }): Promise<Result<CaseOutcome>>
  getHistory(c: CallContext<E>, q: { caseId: Id; cursor?: string; limit?: number; types?: readonly string[] }): Promise<Result<readonly HistoryEntry[]>>
  getReceipt(c: CallContext<E>, q: { commandId: Id }): Promise<Result<Receipt>>
  exportCases(c: CallContext<E>, i: Command<{ query: ListQuery; format: 'json' | 'csv'; purpose: string }>): Promise<Receipt>
  getExport(c: CallContext<E>, q: { exportId: Id }): Promise<Result<ExportView>>
  getMeasures(c: CallContext<E>, q: MeasureQuery): Promise<Result<Measures>>
  getOperationalStatus(c: CallContext<E>, q: { cursor?: string; status?: string }): Promise<Result<OperationalStatus>>
  reconcile(c: CallContext<E>, i: Command<{ target: { kind: 'checkpoint' | 'receipt' | 'case'; id: Id }; reason: string }>): Promise<Receipt>
  applyDisposition(c: CallContext<E>, i: Command<{ instruction: Ref; targets: readonly Ref[]
    action: 'hold' | 'release' | 'restrict' | 'erase' | 'de-identify' }>): Promise<Receipt>
}
export type ProcedureProof = { case: Ref; expected: CaseBinding } | { evaluation: Ref; requirements: readonly Ref[] }
export type ExportView = { exportId: Id; state: 'accepted' | 'running' | 'ready' | 'failed' | 'expired'
  format: 'json' | 'csv'; expiresAt: Instant; rows?: number; omissions: readonly string[]; stream?: AsyncIterable<Uint8Array> }
export type MeasureQuery = { from: Instant; until: Instant; groupBy?: readonly ('disposition' | 'route' | 'action' | 'source' | 'scope')[] }
export type Measures = { snapshotAt: Instant; watermark: string; coverage: 'complete' | 'partial'
  rows: readonly { group: Readonly<Record<string, string>>; cases: number; unknown: number; overdue: number; blocked: number
    escalations: number; reassignments: number; invalidations: number; evidenceLag: number
    firstDecisionSeconds: number | null; completionSeconds: number | null; pausedSeconds: number }[] }
export type OperationalStatus = { ready: boolean; degraded: readonly string[]; oldestDueSeconds: number
  oldestRelaySeconds: number; blocked: number; unknownReceipts: number; exhausted: number; recoveryWatermark: string }
```

The runtime returned by `createWorkflow`:

```ts
export interface WorkflowRuntime<E = unknown> {
  service: WorkflowService<E>
  booking: BookingWorkflowFacet; transport: TransportWorkflowFacet; policy: PolicyWorkflowFacet<Context>
  privacy: PrivacyBinding.PrivacyApprovalPort; subscription: SubscriptionWorkflowFacetV1.Service
  contentSecurity: ContentSecurityProcedureV1.Service
  http?: (request: Request, event: E) => Promise<Response>
  tasks: readonly WorkflowTask[]
  workers: WorkflowWorkers
  migrate(input: { pool: PgPool }): Promise<void>
  start(): Promise<void>; stop(deadline: Instant): Promise<void>
  liveness(): { alive: boolean }
  readiness(): Promise<{ ready: boolean; missing: readonly string[]; degraded: readonly string[] }>
}
export interface WorkflowWorkers {   // registered service callers only; no HTTP, never a human command
  processDue(i: { checkpointId: Id; generation: number; scheduledAt: Instant }): Promise<'done' | 'deferred' | 'superseded' | 'unknown'>
  relayCommitted(i: { after: string; limit: number }): Promise<{ events: readonly WorkflowEvent[]; watermark: string }>
  acknowledgeCustody(i: { eventId: Id; receipt: HandoffReceipt }): Promise<'recorded' | 'duplicate' | 'refused'>
  receiveSourceChange(i: { source: Id; eventId: Id; scope: Scope; subject: Ref; sourceRevision: string
    change: 'revised' | 'withdrawn' | 'revoked' | 'policy-changed' }): Promise<'recorded' | 'duplicate' | 'refused'>
}
```

### Behaviour

**Admission.** Requires trusted scope, request identity, route version and subject revision. A `governed` admission comes only from the registered source workload, over server calls; a browser caller can create only a `review`. Workflow verifies the requirement through the source binding before accepting; a confirmed `not-required` result is rejected (`workflow.invalid-input`, token `procedure-not-required`). One case fulfils one route: the requirements named must all resolve to `route`, and a source needing distinct routes submits one request per route, each with its own `requestId`. At most one live case per source, `requestId`, `operationKey` and scope; a changed subject revision needs a new request or a successor. An identical replay returns the original receipt; different content is `workflow.duplicate-conflict`. Impossible eligibility or quorum is rejected. Where a governed condition applies to requesting a review itself, its completion evidence is obtained independently before acceptance; a case never approves its own admission. A contested request has at most one active successor. Acceptance is a receipt, not approval.

**Seats.** Candidates are resolved when a stage opens, after exclusions, and the selector and decision provenance recorded. If candidates are within `minSeats`–`maxSeats`, all are seated. Above the maximum the case is `blocked` with `seat-selection-required` until `selectSeats`. Below the minimum the stage blocks and escalates. One assignment per principal per stage; one vote per human per stage, whatever their roles. A replacement fills the vacated seat, adds no vote and never lowers the threshold; reassignment and escalation draw only from the stage's selectors or `alternateSelectors`. Escalation happens at each configured checkpoint and for unfilled seats, conflicts and approaching deadlines; a notice never changes an outcome.

**Voting.** `vote` on an offered assignment accepts and decides atomically. The voter must be a person, currently eligible, in scope, at the stage's assurance, and not excluded. `high` is AAL2; `critical` is phishing-resistant AAL2 within 900 seconds; a stronger governing requirement prevails. A vote is immutable. `reject` and `abstain` need a reason. Service identities never vote, and no operator votes for another person.

**Quorum.** The denominator is the seats recorded at opening; recusal, revocation and abstention do not reduce it. `all` needs every seat to approve, `any` one, `n-of-m` n distinct approvals. A qualified veto-seat rejection rejects at once; every veto seat must approve before the stage is satisfied, and its approval counts. Other rejections are non-approvals. When the threshold becomes impossible: reject if no replacement is permitted, otherwise block and escalate. Before closing, every counted approval and veto is rechecked against current standing, authority and constraints; invalidated votes stay in history uncounted.

**Delegation.** Only where the stage allows it. The recipient is a different eligible person for the same seat, must accept before acting, and ends no later than the assignment or case. The original seat is disabled meanwhile. No chains and no transfer of IAM permission. Decline, revocation or expiry before a vote returns the seat if the original actor is still eligible. Recusal is irrevocable for that stage.

**Time.** All instants come from the qualified clock and are fixed at admission or stage opening; later time-zone or setting changes do not move them. Ambiguous or nonexistent local times are rejected unless disambiguated. A vote at or after a deadline is `workflow.deadline`; expiry is applied before approval. Deadlines are checked on every consequential command and query, independently of maintenance. Pausing does not extend them.

**Transitions.**

| From | To | Cause |
|---|---|---|
| — | `pending` | Admission |
| `pending`, `blocked` | `active` | A stage opens or waits; missing prerequisite confirmed |
| `pending`, `active` | `blocked` | Evidence, authority or eligibility unavailable or conflicting; seats to select |
| `pending`, `active`, `blocked` | `paused` | `controlCase` pause; `resume` revalidates first |
| `active` | `approved` | Every selected stage satisfied and the closure conditions met |
| `active`, `blocked` | `rejected` | A rejected stage |
| any open state | `expired`, `withdrawn`, `cancelled` | Deadline; requester or source; authorised operator |
| any terminal state | `contested` | `contestCase`; reconsideration needs a successor |

`approved`, `rejected`, `expired`, `withdrawn`, `cancelled` and `contested` accept no votes. A rejected stage rejects the case and a missed stage or case deadline expires it. A terminal disposition is never rewritten; contest and correction are appended. Escalation is an attribute, not a state or a favourable result. Withdrawal and cancellation do not reverse a committed source action. A decision-changing correction is a contest.

**Closure and qualification.** Favourable closure needs every selected stage satisfied, waits elapsed, current source and requirement evidence, current legal constraints, accepted Audit custody and no unresolved contest or revocation. `getOutcome` rechecks these live and reports the historical `disposition` separately from current `qualification`. `valid` is the only usable favourable value, and only with disposition `approved`. A changed subject, policy, revocation or constraint makes it `invalid` or `pending`; a different required route means a fresh case and fresh votes. The source rechecks authority, policy, revision and digest immediately before its own single commit and owns replay protection. A source report that the action was executed or abandoned is recorded as an observation and changes no decision. Workflow never migrates votes between route versions or cases.

**Commands, concurrency and recovery.** State, revision check, receipt, due checkpoint, evidence intent and outbox commit in one local transaction; no transaction spans a remote call. Every mutation of an existing record needs `expectedRevision` (`workflow.stale-revision`). The same `commandId`, actor, scope and input returns the original receipt after disclosure is rechecked; other input conflicts. Votes, closure and deadlines are serialised per case. There is no bulk vote, activation or cancellation; a batch is separate commands with separate receipts. Cursors are opaque, authenticated and bound to caller, scope, filter and expiry. An `uncertain` receipt is reconciled with `getReceipt` using the same identity; `not-found` is not proof of rollback. Transient dependencies are retried with capped exponential backoff and jitter; exhausted work stays visible. `stop` refuses new commands, finishes or fences claims and leaves unfinished work recoverable. Restart reconciles uncertain receipts and overdue checkpoints before readiness. Without Scheduler, maintenance runs at start and every `maintenance-interval-seconds`; with it, due handlers are idempotent and late triggers re-evaluate current state. Restore never revives stale qualification or erased data.

**Degraded operation.** A required provider failure refuses the affected commands and labels affected queries unavailable; accepted cases are kept and may be `blocked`. There is no in-memory or cached fallback for decisions, eligibility, qualification or status. Optional delivery failures expose lag and stop nothing else.

**Exports.** JSON keeps authorised history and provenance. CSV is case summaries only, states its omissions and neutralises spreadsheet formulae. Jobs are checkpointed and chunked; disclosure is rechecked for every page and download. Imports validate the schema, reject unknown fields and versions, need explicit selector mapping and create a draft only. Nothing imports live cases, votes or authority.

**Retention.** Current Privacy and Legal Compliance instructions govern. Referenced route versions and evidence outlive dependent obligations; a hold or unknown applicability blocks deletion. Erasure or de-identification removes derived projections, notifies consumers through events and leaves only a lawful non-identifying tombstone.

**Reporting and discovery.** Measures and lists are read from current owner state, with explicit period boundaries and denominators; unknown outcomes are counted separately and small or identifying groups suppressed. Reporting and Search build only from authorised queries and events, recheck disclosure with Workflow before showing a result, and remove revoked or erased items. A derived copy never qualifies an outcome. Workflow keeps no shared index or cache.

**External and signature evidence.** An external review system may supply evidence references through Integrations. A provider acknowledgement or callback never casts or replaces a person's vote. Ordinary votes are not qualified electronic signatures; where a signature is required and cannot be verified, qualification blocks.

**Readiness and operation.** Readiness checks schema version, connection isolation, effective settings, required providers, qualified time and outstanding recovery. Operators can see case and stage counts, oldest due and relay age, blocked and unknown work, retries, latency, pending evidence, throttling and the recovery watermark; they can reconcile, retry the same claim, fence and drain, and cannot force an approval.

**Capacity targets.** With 100 tenants, 100000 historical and 10000 active cases, 100 concurrent callers and 20 commands a second for 15 minutes: p95 lists and detail at most 500 ms, local command receipt at most 1 s, due work within 60 s, no tenant starvation, duplicate vote or dropped accepted command. Recovery targets are RPO 15 minutes and RTO 60 minutes where the infrastructure supports them.

### HTTP

Present when `http` is not `false`. Base `/api/workflow`. JSON, `Cache-Control: no-store`, authenticated only; no anonymous or public case route. `GET` never mutates. Commands require `Idempotency-Key`, equal to `commandId` if the body has one, and `If-Match` or `expectedRevision` where a revision applies. Browser writes require CSRF protection. Unknown, repeated and trusted-context fields are rejected. The selected scope comes from the server session and is verified.

| Operation | Method and path | Permission |
|---|---|---|
| listRoutes, getRoute | `GET /routes`, `GET /routes/:id` (`?version`) | `workflow.route.read` |
| createRouteDraft, reviseRoute | `POST /routes`, `POST /routes/:id/versions` | `workflow.route.manage` |
| validateRoute, previewRoute | `POST /routes/:id/validate`, `POST /routes/:id/preview` | `workflow.route.manage` |
| activateRoute, retireRoute | `POST /routes/:id/activate`, `POST /routes/:id/retire` | `workflow.route.activate` |
| deleteDraft | `DELETE /routes/:id/versions/:version` | `workflow.route.manage` |
| exportRoute | `GET /routes/:id/export` (`?version`) | `workflow.export` |
| importRoute | `POST /routes/import` | `workflow.route.manage` |
| requestApproval | `POST /cases` | `workflow.case.request` |
| listCases, getCase | `GET /cases`, `GET /cases/:id` | `workflow.case.read` |
| listAssignments | `GET /assignments` (defaults to the caller) | `workflow.assignment.read` |
| selectSeats | `POST /cases/:id/stages/:stageKey/seats` | `workflow.case.manage` |
| acceptAssignment, vote, recuse | `POST /assignments/:id/accept`, `/vote`, `/recuse` | `workflow.vote` |
| delegate, resolveDelegation | `POST /assignments/:id/delegate`, `/delegation` | `workflow.delegate` |
| reassign | `POST /assignments/:id/reassign` | `workflow.case.manage` |
| withdrawCase, openSuccessor | `POST /cases/:id/withdraw`, `/successor` | `workflow.case.request` |
| controlCase | `POST /cases/:id/control` | `workflow.case.manage` |
| contestCase, correctRecord | `POST /cases/:id/contest`, `/corrections` | `workflow.case.review` |
| observeSource | `POST /cases/:id/source-observations` | `workflow.source` |
| getOutcome | `GET /cases/:id/outcome` (`expected` as base64url canonical JSON) | `workflow.outcome.read` |
| getHistory | `GET /cases/:id/history` | `workflow.history.read` |
| getReceipt | `GET /receipts/:id` | The original action's |
| exportCases, getExport | `POST /exports`, `GET /exports/:id` | `workflow.export` |
| getMeasures | `GET /measures` | `workflow.report.read` |
| getOperationalStatus, reconcile | `GET /operations`, `POST /operations/reconcile` | `workflow.operate` |
| applyDisposition | `POST /dispositions` | `workflow.disposition` |

A command body is the operation's input without path identifiers; `commandId` travels as `Idempotency-Key` and may be repeated in the body. Scope and actor are never body fields. Query inputs are query-string parameters, except `previewRoute` facts, which are a body. Responses are the `Receipt` or `Result`.

```ts
export function createWorkflowClient(options: { fetch: typeof fetch; prefix?: string   // default /api/workflow
  headers?: () => Promise<Record<string, string>> | Record<string, string> }): WorkflowClient
export type WorkflowClient = {
  [K in keyof WorkflowService]: (input: Parameters<WorkflowService[K]>[1], options?: { signal?: AbortSignal }) => ReturnType<WorkflowService[K]>
}
```

The client returns server rejections as `Receipt` or `Result` errors. A transport failure or timeout on a command returns an `uncertain` receipt carrying the same `commandId`; on a query it returns `workflow.dependency-unavailable`.

Status: 201 committed creation; 200 other success; 202 `pending`; 400 invalid; 401 unauthenticated; 403 denied or step-up; 404 absent or not disclosable; 409 conflict; 429 throttled with `Retry-After`; 503 unavailable or uncertain, with the command identity to reconcile; 500 internal. Errors are RFC 9457 problem documents carrying `code`, `messageKey`, `retry`, `correlationId` and `outcome`. A status code alone never proves commitment.

### Errors

```ts
export type WorkflowError = { code: WorkflowErrorCode; messageKey: WorkflowErrorCode; category: string
  retry: 'no' | 'conditional' | 'unknown'; outcome: 'rejected' | 'pending' | 'committed' | 'uncertain'; correlationId: Id }
```

Codes are `workflow.` plus the suffix; `messageKey` equals the code. `workflowErrorCatalogue` is an Error Normalisation schema 1 catalogue (source `workflow`, revision `1`). Unknown or malformed provider errors become the generic `unclassified` projection, with no provider text, stack, facts or secrets. Protected existence is concealed.

| Suffixes | Category | Retry |
|---|---|---|
| `invalid-input`, `invalid-route`, `invalid-import` | invalid | No |
| `unauthenticated` | unauthenticated | Conditional |
| `denied`, `step-up`, `ineligible`, `separation` | forbidden | Conditional |
| `scope-invalid` | forbidden | No |
| `not-found` | not_found | No |
| `stale-revision`, `stale-subject`, `duplicate-conflict`, `quorum-impossible`, `delegation-invalid`, `contested` | conflict | Conditional |
| `terminal`, `deadline` | conflict | No |
| `policy-unavailable`, `source-unavailable`, `legal-unavailable`, `time-unavailable`, `audit-pending`, `dependency-unavailable`, `store-unavailable` | unavailable | Conditional |
| `limit` | throttled | Conditional |
| `outcome-unknown` | unavailable | Unknown: reconcile the same command |
| `internal` | internal | Conditional after reconciliation |

`Retry: conditional` means correct the prerequisite, refresh the revision or reconcile the same command first.

### Events

```ts
export type WorkflowEvent = { eventId: Id; source: 'workflow'; type: WorkflowEventType; schemaVersion: 1; scope: Scope
  aggregate: { type: 'route' | 'case' | 'assignment' | 'disposition'; id: Id; revision: Revision }
  occurredAt: Instant; recordedAt: Instant; correlationId: Id; causationId: Id
  from?: string; to?: string; disclosure: 'restricted' }
export type WorkflowEventType = `workflow.${
  'route.drafted' | 'route.validated' | 'route.activated' | 'route.retired' | 'case.accepted' | 'case.state-changed' |
  'stage.opened' | 'stage.closed' | 'assignment.changed' | 'vote.recorded' | 'delegation.changed' | 'case.escalated' |
  'case.concluded' | 'case.contested' | 'outcome.qualification-changed' | 'record.corrected' | 'source.observed' |
  'disposition.completed'}`
```

Emitted only for committed changes, with no reasons, facts, digests, personal details or evidence content. Ordered by aggregate revision; delivery at least once when transport is bound; deduplicate by source and `eventId` and detect gaps by revision. Replay never executes a business action. Events never qualify an outcome: read `getOutcome`.

### Audit and diagnostics

`workflowAuditDefinitions` registers source `workflow`, version 1. Types: `workflow.` plus `route.create`, `route.validate`, `route.activate`, `route.retire`, `route.import`, `route.export`, `case.request`, `case.withdraw`, `case.control`, `case.contest`, `case.successor`, `assignment.select`, `assignment.accept`, `assignment.reassign`, `assignment.recuse`, `delegation.offer`, `delegation.resolve`, `vote.decide`, `outcome.qualify`, `outcome.invalidate`, `history.access`, `case.export`, `source.observe`, `operation.reconcile`, `disposition.apply`, `access.denied`.

Each assertion carries a stable `sourceEventId`, action, target and revision, outcome and certainty, applicable policy and procedure references, correlation, qualified time and a minimal reason category, never reason text or subject payload. Actor, scope and assurance are resolved by Audit from the trusted producer. Votes, route activation and retirement, qualification and disposition use capture tier `critical`; other state changes, access and exports `controlled`; health events `standard`. Where custody is required, the change stays non-effective or unqualified (`workflow.audit-pending`) until an accepted matching receipt; retries reuse the same identity and assertion.

```ts
export type WorkflowDiagnosticCode = `workflow.${'validation-failed' | 'dependency-unavailable' | 'claim-retry' |
  'receipt-unknown' | 'relay-lag' | 'capacity-rejected' | 'recovery-started' | 'recovery-completed' |
  'invariant-failed' | 'readiness-changed'}`
```

Diagnostics carry no personal details, secrets or provider errors and are never evidence.

## Permissions

`workflowPermissions` declares these for Authorisation under owner `workflow`, scopes `installation` and `tenant`, never public or guest eligible. Authorisation uses `resource:action` names; the mapping is one-to-one and `iam.decide` receives the logical name. Role names (requester, approver, route manager, reviewer, operator) are suggested groupings only. No parent tenant, group, administrator, payer or installation operator gains case access by default.

| Permission | Authorisation name | Effect, risk and constraints |
|---|---|---|
| `workflow.route.read` | `workflow.route:read` | View; low |
| `workflow.route.manage` | `workflow.route:manage` | Change; high; no activation authority |
| `workflow.route.activate` | `workflow.route:activate` | Change; critical; governed evidence where required |
| `workflow.case.request` | `workflow.case:request` | Change; medium; requester or responsible source |
| `workflow.case.read` | `workflow.case:read` | View; medium; requester, seat holder or granted reviewer; field-level disclosure |
| `workflow.assignment.read` | `workflow.assignment:read` | View; low for own, explicit grant for others |
| `workflow.vote` | `workflow.assignment:vote` | Change; high or critical per stage; own seat; persons only |
| `workflow.delegate` | `workflow.assignment:delegate` | Change; high; route permits it |
| `workflow.case.manage` | `workflow.case:manage` | Change; high, critical to cancel where required; never a vote |
| `workflow.case.review` | `workflow.case:review` | Change; high, critical to contest a decision |
| `workflow.source` | `workflow.source:observe` | Change; registered source service only |
| `workflow.outcome.read` | `workflow.outcome:read` | View; responsible source or qualified reviewer |
| `workflow.history.read` | `workflow.history:read` | View; high; field-level checks |
| `workflow.export` | `workflow.export:create` | View; high, critical for sensitive evidence; rechecked at retrieval |
| `workflow.report.read` | `workflow.report:read` | View; medium; no cross-scope inference |
| `workflow.operate` | `workflow.operations:operate` | Change; high; no customer disclosure |
| `workflow.disposition` | `workflow.disposition:apply` | Change; critical; verified instruction |
| `workflow.worker` | Producer trust, not a role permission | Registered service and bounded scope for due, relay and source-event work |

`workflowPermissions` is `readonly { id: WorkflowPermission; resource: string; action: string; resourceType: string; scopes: readonly ('installation' | 'tenant')[]; risk: 'low' | 'medium' | 'high' | 'critical' }[]`, without `workflow.worker`. `risk` is the highest value in the table; `resource` and `resourceType` are the part of the Authorisation name before the colon.

Every protected operation, worker, count, history and export independently uses trusted standing, authentication and a current access decision. View never implies export. Cross-tenant work checks each scope separately. Revocation applies at once.

### Security and privacy

Browser, source claims, external providers, transport, database, operators and derived views are all untrusted boundaries. Validate bounded structured input, escape content, fetch no caller-supplied URL and execute no condition as code. Apply CSRF and session protection, rate limits and per-scope quotas, encryption in transit and at rest under approved profiles, and separate owner credentials; meet ASVS 5 level 2 and applicable level 3 controls. Case data is restricted and reasons and evidence references confidential. Collect references, not documents, profile details or secrets. Errors, timing, counts and exports never reveal that a protected record exists. Personal cases stay within an authorised tenant or installation context; there is no anonymous or public case.

## Screens

Optional; enabled by `presentation` and `workflow.workspace-enabled`, with Theme Manager and UI.

```ts
export type WorkflowPage = 'dashboard' | 'inbox' | 'case' | 'requests' | 'history' | 'routes' | 'route-design' | 'operations'
export type PresentationOptions = { basePath?: string; pages?: Partial<Record<WorkflowPage, boolean>>
  messages?: Record<string, Record<string, string>> }
```

 The host chooses placement, navigation and branding, and supplies the Help entry. Components: `WorkflowInbox`, `WorkflowCaseSummary`, `WorkflowDecisionPanel`, `WorkflowRouteDesigner`; each takes `client`, `scope` and, where applicable, `caseId` or `routeId`, and emits `navigate { page, id? }` and `changed { receipt }`.

| Page (`WorkflowPage`) | Default path | Content and actions |
|---|---|---|
| `dashboard` | `/workflow` | Waiting on me, my requests, overdue, blocked, completed; freshness and scope |
| `inbox` | `/workflow/inbox` | Worklist with search, filter, sort and paging |
| `case` | `/workflow/cases/:id` | Stages, quorum, seats, history, qualification; select seats, accept, vote, recuse, delegate, with confirmation and step-up |
| `requests` | `/workflow/requests` | Requests and new review form; withdraw, successor |
| `history` | `/workflow/history` | Review, historical against current validity, contest, correct, export |
| `routes` | `/workflow/routes` | Inventory and versions; create, import, export |
| `route-design` | `/workflow/routes/:id/design` | Form and textual graph editing, validate, preview, activate, retire, delete draft |
| `operations` | `/workflow/operations` | Health, blocked and uncertain work, lag, reconcile, control, reassign, disposition |

Every screen shows loading, empty, stale, unavailable, denied, validation, pending, uncertain and success states, never an optimistic approval. After a mutation it refreshes permitted actions; on timeout it reconciles by `commandId`; on conflict it keeps non-sensitive input; on a change of scope or session it clears sensitive view state. It meets WCAG 2.2 AA: keyboard and touch operation, no drag-only action, labelled fields, error summary, focus restoration, live status, non-colour cues, responsive light and dark, right-to-left and expansion.

Messages are namespace `workflow`, complete in en-GB, with validated deterministic fallback: `workflow.screen.<page>.<kind>.<id>`, `workflow.case.state.<state>`, `workflow.stage.state.<state>`, `workflow.assignment.state.<state>`, `workflow.vote.<value>`, `workflow.qualification.<value>`, `workflow.action.<operation>`, `workflow.permission.<suffix>`, `workflow.event.<suffix>`, `workflow.help.<topic>` and the error codes. Parameters are bounded tokens, safe integers and booleans; no reason or evidence text. User-authored text is never translated.

Help topics `workflow.<topic>`: `dashboard`, `inbox`, `case`, `decisions`, `delegation`, `requests`, `history`, `exports`, `routes`, `route-design`, `operations`, `recovery`, `scope-and-permissions`, `errors`, `privacy-and-retention`, `source-integration`, `policy-and-procedure`. Restricted help is not placed in public bundles.

## Headless surface

Everything a screen does is available through `WorkflowService`, the facets and HTTP. A custom screen MUST show scope, subject revision, qualification and freshness; confirm consequential decisions; handle step-up, pending and uncertain receipts; never infer approval from case state alone or from local state; and use only `allowedActions` as a hint while the server remains authoritative. Help and messages ship in headless use; their optional display services never block an action.

### Test substitute

Consumers develop against `@nuxt-layers/workflow/testing` before an implementation exists. It is delivered with the package; until then a consumer's own substitute MUST behave as below.

```ts
export function createWorkflowSubstitute(options: {
  installationId: Id
  callers: Readonly<Record<string, Caller & { permissions: readonly WorkflowPermission[] }>>
  routes?: readonly Route[]
  sources?: readonly SourceBindingRegistration[]
  startAt?: Instant
}): WorkflowRuntime<{ caller: string }> & { control: SubstituteControl }
export interface SubstituteControl {
  advance(seconds: number): Promise<void>                       // moves substitute time and runs due work
  setStanding(principalId: Id, active: boolean): void
  revoke(principalId: Id, permission: WorkflowPermission): void
  setMembers(selector: Selector, principalIds: readonly Id[]): void
  failProvider(port: 'iam' | 'clock' | 'configuration' | 'cryptography' | 'audit' | 'privacy' | 'sources' | 'legal' | 'findings' | 'database',
    mode: 'none' | 'unavailable' | 'denied' | 'timeout'): void
  loseNextResponse(): void                                      // commits, then answers `uncertain`
  events(): readonly WorkflowEvent[]
  reset(): void
}
```

It is in-memory and isolated per instance, starts with no grants, callers or routes beyond those supplied, and throws `WorkflowCompositionError` when `NODE_ENV` is `production`. It applies the same validation, permissions, scope isolation, separation, quorum, delegation, deadlines, revisions, idempotency, states, errors, events and facet mappings as the implementation, and offers no operation or option that skips one. It proves consumer behaviour only, not persistence, security or operational acceptance. The same conformance suite MUST run against it and the implementation.

## You will hit this

- A governed case needs a source binding, an active route and current requirement evidence. None can be supplied by a browser.
- Route activation may itself need a completed procedure under the *previous* route; bootstrap the first route through an independent evaluation.
- `approved` is not enough: require qualification `valid` for your exact binding, then recheck your own rules before committing.
- A stage with more candidates than `maxSeats` waits for `selectSeats`.
- Distinct required routes mean distinct requests with distinct `requestId` values.
- `rejected` receipts are certain; `uncertain` ones must be reconciled, not retried with a new `commandId`.
- Dotted permission names must be registered through the mapping above, or Authorisation denies.

## Published consumer facets

These server-only facets are already consumed by other contracts. Their signatures are unchanged. Each is a projection of the service above, adds no rule, route or HTTP surface and MUST enforce every rule above. Type names declared in this section are local to the facet concerned and do not redefine the common types above; `PolicyWorkflowFacet<C>` is bound by the runtime to the facet `Context` of the common boundary.

| Facet | Runtime member | Consumer | Maps to |
|---|---|---|---|
| `BookingWorkflowFacet` | `booking` | Booking | `requestApproval`, `getOutcome` |
| `TransportWorkflowFacet` | `transport` | Message Queue, Storage, Scheduler | `getOutcome` |
| `PolicyWorkflowFacet` | `policy` | Policy | `getOutcome`; admission through `requestApproval` |
| `PrivacyBinding.PrivacyApprovalPort` | `privacy` | Privacy | `getOutcome` |
| `SubscriptionWorkflowFacetV1.Service` | `subscription` | Subscription | `requestApproval`, `getOutcome` |
| `ContentSecurityProcedureV1.Service` | `contentSecurity` | Content Security | `getOutcome`; admission through `requestApproval` |

Common mapping:

| Native | Facet |
|---|---|
| Receipt `committed`, `rejected`, `pending`, `uncertain` | Command result `committed`, `rejected`, `pending`, `unknown`. `operation` references the Workflow command receipt |
| Command identity | Source, scope and `operationKey`; Workflow allocates the `commandId` |
| Facet `SourceBinding` | `source`, `subject` and `participants` map to `CaseBinding`; `digest` with `profile` must be `sha256-v1`; `requester` is the verified actor |
| Facet `RequirementEvidence` | `proof` is `evaluation`; `requiredRoutes` supplies `requirements` and must name exactly the one route of this case. Applicability is confirmed through the source binding, never taken from the facet |
| Facet `case` | A `Ref` with owner `workflow`, type `case` |
| Qualification `valid` | `current` |
| Disposition `expired`, `cancelled` | `invalid` in `TransportWorkflowFacet` and `ContentSecurityProcedureV1`, with qualification `invalid` |
| Open case | Disposition `pending`, qualification `pending`; `effectiveAt` in the transport projection is then the admission instant |

A `verified` query result means the fact was observed, including a negative one; only disposition `approved` with current qualification supports the protected action. A facet binding that does not equal the stored binding is refused. An installation-kind facet scope maps to installation. An owning group is never invented: facets whose tenant scope requires one reach only cases that have one, and a facet without one reaches only tenant cases without one, except where IAM resolves the single authorising group. For `ContentSecurityProcedureV1`, `groupId` maps to `ownerGroupId`, `organisationId` to an organisation restriction and `accountId` to a personal restriction only where IAM resolves that account's personal group; any identifier that cannot be matched exactly refuses.

Other published consumers declare their own receiving ports. They map as follows; where the port cannot carry what admission requires, it is not yet satisfiable and is listed for reconciliation.

| Consumer port | Mapping | Position |
|---|---|---|
| Metadata `ProcedurePort` | `open` → `requestApproval` as the registered source; `outcome` → `getOutcome`; `verifyRequirement` through Metadata's source binding | Satisfiable; the route comes from the Policy requirement |
| Invoice `ProcedureEvidence` | `procedure` is the case, `decision` its outcome proof; verified with `getOutcome` | Satisfiable through a source binding |
| Authorisation, Identity, Configuration completion evidence | `getOutcome`: command, digest, scope, revisions, participants from `votes`, expiry | Satisfiable through a source binding |
| Configuration `ConfigurationWorkflowPort` | `open` → `requestApproval`; `status` → `getOutcome`; `decide` → `vote` on the caller's seat from `getCase`; `cancel` → `withdrawCase` | Needs a route chosen by the source binding |
| Legal Compliance `procedures`, Notifications `ProcedurePort`, Reporting `verifyCompletion` | `getOutcome` | Verification only; `not-required` comes from Policy, never Workflow |
| Localisation `Procedures`, Publisher `approval` | `requestApproval`, `getOutcome`, `observeSource` | Their inputs lack route or requirement references; reconcile with the owner |
| Booking `BookingBindings.workflow.qualify` | An obligation qualification, carrying no case or expected binding; Booking also consumes `BookingWorkflowFacet` | Reconcile with Booking; `getOutcome` is the only source of a favourable answer |
| Reporting `procedureFor` | Whether a procedure is required is Policy's decision, not Workflow's | Reconcile with Reporting; only `verifyCompletion` maps here |

Two provider interfaces Workflow consumes are not yet published: Verification `qualified-finding` and Integrations `callback-intake`. The `findings` and `externalEvidence` ports above are Workflow's side; until the providers publish, their conceptual designs govern and the dependent modes refuse.

### Common boundary

```ts
type ID = string
type Instant = string // canonical UTC
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type Interval = { start: Instant; end: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

### Procedure requirement and outcome facet

```ts
type SourceBinding = { source: Ref; operationKey: string; requestId: ID; subject: Ref; digest: string; profile: string; participants: readonly Ref[] }
type RequirementEvidence = { binding: SourceBinding; issuer: Ref; policyRevisions: readonly Ref[]; requiredRoutes: readonly Ref[];
  applicability: 'required'|'not-required'|'denied'|'unknown'|'conflicting'; evaluatedAt: Instant; validUntil: Instant; proof: Ref }
type ProcedureOutcome = { case: Ref; binding: SourceBinding; disposition: string; qualification: 'current'|'invalid'|'pending'|'unavailable';
  stageProofs: readonly Ref[]; policy: readonly Ref[]; audit: readonly Ref[]; effectiveAt?: Instant; validUntil?: Instant }
interface BookingWorkflowFacet {
  requestApproval(c: Context, input: { binding: SourceBinding; requirement: RequirementEvidence; command: Command }): Promise<CommandResult<Ref>>
  getOutcome(c: Context, input: { case: Ref; expectedBinding: SourceBinding }): Promise<QueryResult<ProcedureOutcome>>
}
```

workflow.case.request and workflow.outcome.read, source owner independently qualifies facts and designated Policy authority establishes applicability. Exact operation, scope, digest, subject revision and current requirement/route must match. No unqualified favourable outcome, local approval engine, conclusion from case status, expired/contested proof or held stage. Independently verify required approvals, separation, quorum, authority, expiry and Audit evidence; positive current favourable outcome proves only procedure, not domain action or access. Booking enforces it immediately before effect; source revision changes require requalification. Pending case never confirms a booking. No reverse waiting on Booking's initiating operation.

### Message Queue target binding (version 1)

Additive server-only owner facet for the approved Message Queue design (entry *Message Queue design* in [RESOURCES.md](RESOURCES.md)). Existing Booking-facing signatures remain unchanged. This specifies a target interface, not an implementation or operational acceptance. The owner provides the facet through its composed service; no additional browser route, cross-owner store or synchronous call back into Message Queue.
```ts
type TransportScope = { installationId:string; kind:'installation' } |
  { installationId:string; kind:'tenant'; tenantId:string; ownerGroupId:string }
type TransportRef = { owner:string; type:string; id:string; scope:TransportScope; revision?:string }
type TransportContext = { scope:TransportScope; actor:TransportRef; purpose:string;
  correlationId?:string; deadline:string }
type TransportBinding = { target:TransportRef; action:string; purpose:string;
  policyRevision:string; operationId:string; recipient?:TransportScope; intentDigest?:string }
type TransportQualification<T> = { status:'verified'; binding:TransportBinding; evidence:TransportRef;
  observedAt:string; validUntil:string; revision:string; value:T } |
  { status:'refused'|'unknown'|'unavailable'; code:string }
```

Scope, actor and purpose are verified from trusted server/workload context; requested scope never grants authority. Tenant and group identify actual ownership; installation uses no invented tenant/group. Resource and recipient scopes must be same installation, and tenant data cannot be presented as installation-owned. Recheck current authority, exact immutable binding and source revision before a consequential operation; partial, conflicting, expired or unknown results cannot permit. UTC canonical millisecond instants, bounded IDs/references (maximum 512 characters), purpose/action codes (maximum 96), operation identity stable; deadline is not proof of cancellation. Only positive complete qualification can be projected. No cross-owner transaction or recursive MQ dependency.

```ts
type TransportProcedureBinding = TransportBinding & {
  source:TransportRef; requestId:string; targetRevision:string; intentDigest:string;
  profile:'sha256-v1'; subject:TransportRef; requiredRoutes:readonly TransportRef[];
  policyRevisions:readonly TransportRef[]; participants:readonly TransportRef[]
}
interface TransportWorkflowFacet {
  getTransportOutcome(c:TransportContext, input:{case:TransportRef; expectedBinding:TransportProcedureBinding}):
    Promise<TransportQualification<{case:TransportRef; binding:TransportProcedureBinding;
      disposition:'approved'|'rejected'|'pending'|'contested'|'withdrawn'|'invalid';
      qualification:'current'|'invalid'|'pending'|'unavailable';
      stageProofs:readonly TransportRef[]; audit:readonly TransportRef[]; effectiveAt:string}>>
}
```

This is a scope-capable projection of getOutcome (workflow.outcome.read), not a new approval engine or vote. The source and designated Policy authority establish exact request, operation, target revision/digest, participants and applicable routes before the case; use existing approval-case admission for required procedure. The read does not create a case, infer non-applicability or accept a client-supplied case status. Only a current approved result covering every mandatory route, with independently validated stage proofs, separation/authority and Audit evidence and unexpired validity, qualifies the matching action. Multiple required routes must each qualify; no substitution of approval for MQ permission. Withdrawal, contest, superseded target or policy, pending stage and expiry block the action. Approval scope may be tenant or genuinely installation-owned according to the approved workflow model.

### Storage procedure qualification

Use the existing TransportWorkflowFacet.getTransportOutcome for tenant or genuine installation scope; no new approval engine. Storage source submits exact operation (publish, dispose, recovery, reconcile or other required authorised action), source resource, expected revision, canonical sha256-v1 consequential intent digest, participant references, required route and policy revisions through established approval admission. On read supply the identical TransportProcedureBinding; only current approved outcome, verified stage proofs and required Audit receipts with unexpired qualification map to Storage procedureRef. Preserve exact operation, source, scope, actor/participant binding and expiry; missing scope, conflicting revision/digest, revoked authority, pending/contested/withdrawn outcome blocks the effect. Storage/source independently verifies before commit; no approval substitutes for IAM permission, hold clearance, quota or eligibility. No synchronous reverse callback. Workflow does not own file bytes, disposal or technical state; Storage records outcome. Existing callers unchanged.

### Policy-governance procedure outcome facet (compatibility 1)

Additive owner-side server facet for the independently bound Policy approval-outcome and procedure-requirement-evidence relationships. The following structural types match Policy's root target contract; the names are local to this facet. The imported names are Policy's published definitions, needed only to type this facet: the root entry point MUST NOT require the Policy package, and structurally identical local declarations serve until it is installable. The suite uses verified server/workload authority, not a body assertion.

~~~ts
import type { Ref, Scope, ProcedureBinding, ProcedureQualification, ResolvedRequirements,
  OperationBinding, RevisionReference, Evaluation, EvaluationInput, Result, Qualification } from '@nuxt-layers/policy'
export type PolicyCaseInput = { binding:ProcedureBinding; caseRef:Ref }
export type PolicyCaseProof = ProcedureQualification & {caseRef:Ref;
  covered:ResolvedRequirements; stageProofs:readonly Ref[]; audit:readonly Ref[]; evaluatedAt:string}
export interface PolicyWorkflowFacet<C> {
  getPolicyOutcome(c:C,input:PolicyCaseInput):Promise<PolicyCaseProof>
}
export interface PolicyRequirementSource<C> {
  qualifyEvaluation(c:C,input:EvaluationInput & {prior:Evaluation;binding:OperationBinding}):Promise<Result<Qualification>>
}
~~~

These are structural compile-time descriptions of the coordinated target, not a Workflow-to-Policy runtime dependency or import cycle. Map getPolicyOutcome to the owner getOutcome operation, requiring workflow.outcome.read. Case admission uses requestApproval and its existing versioned procedure requirement evidence; map commandId to requestId, operation.operationKey to operationKey, operation.operation to source/subject target, operation.subjectRevision (or exact expectedRevision on Policy-owned target) to subject revision, operation.proposalDigest profile/value/version to digest, actor and independently verified participant/route constraints to existing source binding. Resolve case participant references from the source-owned bound proposal and approved route, never invent empty participation to qualify. Previous RevisionReference entries and ResolvedRequirements (requirement parameters, exact definition and route revision) are preserved and verified against independently current Policy evaluation. Scope selectors map to actual IAM installation or tenant/personal group ownership, never an invented tenant. The Policy source owner supplies the current representation/qualification through the read-only source port; Workflow does not call a Policy mutation, evaluate an unrelated definition, wait on its own case, or infer approval from case state.

Exact case, route revision, scope, action, command UUID, digest, actor, previous revisions and applied requirement parameters must match. Every approved case proves current required constraints and stage proofs; only positive current qualification plus complete matching stage/audit evidence can return approved. Each distinct route must be satisfied by a separate case where required; Policy combines coverage only after individually current proofs of every applicable requirement. Return covered requirements for that case; no favourable proof for missing route, absent evidence, mismatch, expired, revoked or contested proof. Invalid/refusal/pending/unavailable are distinct and have no usable affirmative completion. Effective validity is the earliest applicable proof deadline. Policy checks authority, required route coverage, local revision and time again at commit. Workflow completes procedure only and never commits Policy's mutation. Substitutes cover changed policy/revision/digest, multi-route gaps, stale, pending and failed qualification.

### Scheduler procedure and due-work binding (target version 1)

Reuse TransportWorkflowFacet.getTransportOutcome for Scheduler's qualified procedure evidence; the shared TransportContext and TransportProcedureBinding scopes include genuine installation and tenant. The source owner and Policy independently establish applicability and required routes. Map Scheduler action, exact target/source ref/revision, operation key, intent digest, actor, scope and applicable policy revision without loss; current approved disposition, all mandatory route proofs, unexpired validity and independent Audit evidence qualify only that procedure. Pending, contested, invalid, withdrawn, partial or stale refuse; no reverse call into protected operation. Scheduler does not create or execute Workflow human approvals. Workflow's own declared bounded maintenance handlers may register through Scheduler general Contribution, with owner eligibility, explicit cadence and verified scoped caller, immutable checkpoint and fence. No scheduler dependency for native bounded maintenance; no business decision inferred from delivery.

### Privacy exact approval outcome binding (target, additive)

This is the scope-capable approval-outcome projection of getOutcome/getTransportOutcome and the existing approval-case contract. Map procedure to the actual case, source to the verified Privacy operation, target/revision/action/operationKey/requestId/digest/profile/requiredRoutes/policyRevisions/participants to the exact immutable source binding. Source and applicable Policy supply required routes independently before admission. Do not infer completion from a case ID, stage receipt, absence of a route, stale policy, or another approval. Only a current approved result with all required stages, valid qualification, matched digest/revision and independent evidence becomes completed:true; otherwise return completed:false for a verified non-complete outcome or refusal/unknown/unavailable. Use the existing scope-capable TransportWorkflowFacet for installation and tenant scope; no second workflow engine, case, vote or HTTP route. Existing approval-case admission remains unchanged.

The following structural types are owned by this provider's public contract and need no reverse dependency on Privacy. Bind the declared facet to Privacy's matching consumer port. No context field is a credential: re-establish and check registered caller/workload, precise purpose, scope, resource, revision and expiry at the provider boundary. Reference revision is source-owned and opaque; UTC time is canonical. A verified result establishes only the observed provider fact (including verified negative states); expired, incomplete or contradictory results cannot support positive downstream use. All proposed exports are target specifications and do not claim implementation, operational acceptance or release. Existing signatures and compatibility versions remain unchanged; no alternate production fallback.

```ts
export namespace PrivacyBinding {
  export type Identifier = string
  export type Instant = string
  export type Scope = { installationId: Identifier; kind: 'installation' }
    | { installationId: Identifier; kind: 'tenant'; tenantId: Identifier; ownerGroupId: Identifier }
  export type SourceRef = { owner: string; type: string; id: Identifier; scope: Scope; revision?: string }
  export type Authority = { scope: Scope; controller: SourceRef; actor: SourceRef;
    purpose: string; assurance?: SourceRef; correlationId: Identifier; deadline: Instant;
    kind: 'person'|'representative'|'guest'|'workload'|'public-intake'; proof?: SourceRef }
  export type ExternalResult<T> = { status:'verified'; value:T; source:SourceRef;
    observedAt:Instant; validUntil:Instant; revision:string } |
    { status:'refused'|'unknown'|'unavailable'; code:string }
  export type ApprovalBinding = { procedure:SourceRef; source:SourceRef; subject:SourceRef; target:SourceRef; action:string; operationKey:string;
    requestId:Identifier; targetRevision:string; intentDigest:string; profile:'sha256-v1';
    requiredRoutes:readonly SourceRef[]; policyRevisions:readonly SourceRef[]; participants:readonly SourceRef[] }
  export interface PrivacyApprovalPort {
    status(c:Authority, binding:ApprovalBinding):Promise<ExternalResult<{completed:boolean; outcomeRef:SourceRef}>>
  }
}
```

The composed provider exposes the matching PrivacyBinding interface via its server-only `privacy` facet (or typed binding adapter for direct-source composition). Only authorised registered owner operations are admitted. Provider-specific data and receipts remain provider-owned; mapping must preserve all negative and uncertain outcomes. Independent substitutes assert exact reference/scope/identity, refusal, stale/unknown evidence and idempotency where applicable; production activation requires accepted compatible implementation and evidence.

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for stable owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

### Subscription consumption facet v1 — procedure requirement and approval outcome

The approved Workflow conceptual design governs this projection. The existing Booking and other facets are preserved. The owner maps the same requestApproval and getOutcome operations to Subscription's scoped composing service, not an alternative workflow or new HTTP API. The source establishes binding and qualified requirement; Workflow independently validates source authority, applicability, digest, routes, participant eligibility, quorum, separation, assurance, deadlines and evidence. Permissions workflow.case.request and workflow.outcome.read. The projection supports installation scope only when independently authorised for the exact installation resource; tenant/group/personal scope is never inferred or promoted. No action is approved on pending, stale, contradictory or missing proof. Source owns the final action and rechecks evidence immediately before effect; no reverse blocking dependency. Invoke the originally identified case for uncertain results and preserve idempotency. Times and revisions are qualified; no positive evidence from unverifiable facts. A committed result is case custody, not favourable approval. Same scope, authority, operation key and canonical binding reconcile; conflicting reuse is refused. No private data leakage or unapproved execution.

```ts
export namespace SubscriptionWorkflowFacetV1 {
export type Instant = string
export type Decimal = string
export type Scope = {installationId:string;authorityDomain:'installation'|'application'} & (
 {scopeKind:'installation-system';tenantId?:never;ownerGroupId?:never} |
 {scopeKind:'tenant';tenantId:string;ownerGroupId?:never} |
 {scopeKind:'group'|'personal-tenant';tenantId:string;ownerGroupId:string} |
 {scopeKind:'personal-installation';tenantId?:never;ownerGroupId:string})
export interface Ref {owner:string;type:string;id:string;scope:Scope;revision?:string}
export interface Context {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:Instant}
export type Result<T> = {status:'verified';value:T;revision:string;observedAt:Instant;validUntil:Instant} | {status:'refused'|'unknown'|'unavailable';code:string}
export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:string} | {status:'pending'|'unknown';operation:Ref;code:string} | {status:'rejected';code:string}
export interface SourceBinding {source:Ref;operationKey:string;requestId:string;subject:Ref;digest:string;profile:string;participants:readonly Ref[]}
export interface RequirementEvidence {binding:SourceBinding;issuer:Ref;policyRevisions:readonly Ref[];requiredRoutes:readonly Ref[];applicability:'required'|'not-required'|'denied'|'unknown'|'conflicting';evaluatedAt:Instant;validUntil:Instant;proof:Ref}
export interface ProcedureOutcome {case:Ref;binding:SourceBinding;disposition:string;qualification:'current'|'invalid'|'pending'|'unavailable';stageProofs:readonly Ref[];policy:readonly Ref[];audit:readonly Ref[];effectiveAt?:Instant;validUntil?:Instant}
export interface Service {
 requestApproval(ctx:Context,input:{binding:SourceBinding;requirement:RequirementEvidence;command:{operationKey:string;expectedRevision?:string;evidence:readonly Ref[]}}):Promise<CommandResult<Ref>>
 getOutcome(ctx:Context,input:{case:Ref;expectedBinding:SourceBinding}):Promise<Result<ProcedureOutcome>>
}
}
```

Conformance: scope and grant denial, changed operation digest, stale/expired route, pending case, invalid proof, exact duplicate and conflicting request inputs, unavailable Workflow, and independent read-back. Target documentation only.

### Content Security governed procedure binding (compatibility 1, additive target)

Use the existing scope-capable Subscription/Transport workflow outcome semantics for actual installation, tenant or owning group. The compatibility-1 ContentSecurityProcedure projection below is structurally independent of consumer implementation; it maps to existing requestApproval and getOutcome, not a new procedure engine, browser route or permission. True tenant scope without an owning group is supported, never fabricate one.

~~~ts
export namespace ContentSecurityProcedureV1 {
 export type Scope = {installationId:string;kind:'installation'} |
  {installationId:string;kind:'tenant';tenantId:string;organisationId?:string;groupId?:string;accountId?:string}
 export type Ref = {owner:string;type:string;id:string;scope:Scope;revision?:string}
 export type Context = {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:string}
 export type Binding = {source:Ref;operation:string;operationKey:string;requestId:string;
  target:Ref;targetRevision:string;intentDigest:string;profile:'sha256-v1';
  participants:readonly Ref[];requiredRoutes:readonly Ref[];policyRevisions:readonly Ref[]}
 export type Qualification = {status:'verified';value:{case:Ref;binding:Binding;
  disposition:'approved'|'rejected'|'pending'|'contested'|'withdrawn'|'invalid';
  qualification:'current'|'invalid'|'pending'|'unavailable';stageProofs:readonly Ref[];
  audit:readonly Ref[];effectiveAt:string};revision:string;observedAt:string;validUntil:string} |
  {status:'refused'|'unknown'|'unavailable';code:string}
 export interface Service {
  getContentSecurityOutcome(c:Context,x:{case:Ref;expectedBinding:Binding}):Promise<Qualification>
 }
}
~~~

Policy and the source establish current applicable requiredRoutes and policyRevisions before using existing case admission; the source retains exact request/operation identity and expected revision plus canonical SHA-256 intent commitment. This is read-only qualification through workflow.outcome.read. Project the actual source-bound Workflow case against every field; only current approved with matching qualified all mandatory routes, verified participant separation, stage proofs and required Audit receipt plus current validity meets the requirement. Missing/stale/contradictory or pending proof refuses; no implicit non-applicability from missing case, no grant or domain commitment. Do not synchronously call back into Content Security.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export type ProcessApprovalBinding = { requestKey: string; target: ProcessSourceRef; stageRun?: ProcessSourceRef; operationKey: string; digest: string; route: ProcessSourceRef;
  evaluation?: ProcessSourceRef; requirements: readonly ProcessSourceRef[]; participants: readonly ProcessSourceRef[] }
export type ProcessApprovalOutcome = { case: ProcessSourceRef; binding: ProcessApprovalBinding; disposition: 'approved'|'rejected'|'cancelled'|'pending'|'unknown'; qualification: 'current'|'contested'|'expired'|'unknown'; evidence: readonly ProcessSourceRef[] }
export interface ProcessWorkflowFacet<E> {
  validateRoute(c: ProcessBindingCall<E>, route: ProcessSourceRef): Promise<ProcessQualification<{ route: ProcessSourceRef; eligible: boolean }>>
  requestProcessApproval(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { binding: ProcessApprovalBinding }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
  readProcessApproval(c: ProcessBindingCall<E>, i: { case: ProcessSourceRef; expected: ProcessApprovalBinding }): Promise<ProcessQualification<ProcessApprovalOutcome>>
  withdrawProcessApproval(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { case: ProcessSourceRef; reasonCode: string }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
}
```

Map to requestApproval/getOutcome/withdrawCase and SourceBindingRegistration.verifyRequirement. Provider registration is in the actual installation/tenant realm; preserve group restrictions and actual immutable source reference; a personal scope is supported only if Workflow route, approval participants and independently checked owner authority can be represented without widening; otherwise validation refuses. Workflow's own scope is distinct from Process scope. Definition-required approvals use exact route and bound current digest; governed operations carry exact Policy evaluation and every mandatory requirement, selectors, quorum, exclusions and validity checked by native Workflow source-bound case. Process supplies read-only requirement evidence independently without calling Workflow again; use the existing complete SourceBindingRegistration.verifyRequirement signature (no parallel case engine). A case ID is not approval; qualified approved current result binds exact source/operation/stage/digest, required routes and evidence; change invalidates; pending/contested/expired/unknown holds. Withdrawal uses unfinished case only. Allow two independently qualified scope contexts only with verified source association and grant, never grant by matching IDs.
