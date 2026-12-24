# Workflow public contract — Booking and Message Queue target facets

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Approved Workflow interfaces consumed by Booking and Message Queue |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/capabilities/workflow/capability-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/workflow`.

## Common boundary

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

## Procedure requirement and outcome facet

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


## Message Queue target binding (version 1)

Additive server-only owner facet for the approved [Message Queue design](https://github.com/nuxt-layers/architecture/blob/84976b2ffca079744857db5e713bcba56f2c1639/docs/services/message-queue/services-record.md). Existing Booking-facing signatures remain unchanged. This specifies a target interface, not an implementation or operational acceptance. The owner provides the facet through its composed service; no additional browser route, cross-owner store or synchronous call back into Message Queue.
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

## Storage procedure qualification

Use the existing TransportWorkflowFacet.getTransportOutcome for tenant or genuine installation scope; no new approval engine. Storage source submits exact operation (publish, dispose, recovery, reconcile or other required authorised action), source resource, expected revision, canonical sha256-v1 consequential intent digest, participant references, required route and policy revisions through established approval admission. On read supply the identical TransportProcedureBinding; only current approved outcome, verified stage proofs and required Audit receipts with unexpired qualification map to Storage procedureRef. Preserve exact operation, source, scope, actor/participant binding and expiry; missing scope, conflicting revision/digest, revoked authority, pending/contested/withdrawn outcome blocks the effect. Storage/source independently verifies before commit; no approval substitutes for IAM permission, hold clearance, quota or eligibility. No synchronous reverse callback. Workflow does not own file bytes, disposal or technical state; Storage records outcome. Existing callers unchanged.


## Policy-governance procedure outcome facet (compatibility 1)

Additive owner-side server facet for the independently bound Policy approval-outcome and procedure-requirement-evidence relationships. The following structural types match Policy's root target contract; the names are local to this facet. The suite uses verified server/workload authority, not a body assertion.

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

## Scheduler procedure and due-work binding (target version 1)

Reuse TransportWorkflowFacet.getTransportOutcome for Scheduler's qualified procedure evidence; the shared TransportContext and TransportProcedureBinding scopes include genuine installation and tenant. The source owner and Policy independently establish applicability and required routes. Map Scheduler action, exact target/source ref/revision, operation key, intent digest, actor, scope and applicable policy revision without loss; current approved disposition, all mandatory route proofs, unexpired validity and independent Audit evidence qualify only that procedure. Pending, contested, invalid, withdrawn, partial or stale refuse; no reverse call into protected operation. Scheduler does not create or execute Workflow human approvals. Workflow's own declared bounded maintenance handlers may register through Scheduler general Contribution, with owner eligibility, explicit cadence and verified scoped caller, immutable checkpoint and fence. No scheduler dependency for native bounded maintenance; no business decision inferred from delivery.


## Privacy exact approval outcome binding (target, additive)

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

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for stable owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Subscription consumption facet v1 — procedure requirement and approval outcome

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

## Content Security governed procedure binding (compatibility 1, additive target)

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
