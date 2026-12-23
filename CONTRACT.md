# Workflow public contract — Booking-facing target facet

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Only the approved Workflow interfaces consumed by Booking |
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
