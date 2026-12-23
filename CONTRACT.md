# Legal Compliance public contract — Booking and Message Queue target facets

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Approved Legal Compliance interfaces consumed by Booking and Message Queue |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/capabilities/legal-compliance/capability-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/legal-compliance`.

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

## Qualified constraint facet

```ts
type ConstraintRequest = { subject: Ref; action: string; evidence: readonly Ref[]; at: Instant; purpose: string }
type Constraint = { reference: Ref; action: string; result: 'permitted'|'restricted'|'not-applicable'|'unknown';
  restrictions: readonly Ref[]; holds: readonly Ref[]; retention: readonly Ref[]; procedures: readonly Ref[]; effective: Interval }
interface BookingLegalFacet {
  getQualifiedConstraints(c: Context, input: ConstraintRequest): Promise<QueryResult<Constraint>>
}
```

Requires assess and authorised jurisdiction/activity/subject evidence, exact time and purpose; only current qualified source rule revision and coverage may establish permitted or confirmed non-applicability. Unknown coverage, disputed obligation, stale legal interpretation or hold blocks affected operation/disposal. Legal Compliance owns legal interpretation, constraints and holds; Booking enforces applicable booking rules, no inferred blanket consumer-law exception or execution permit. Qualified constraint is not IAM or workflow approval. Verify unknown jurisdiction, changed rule, historical result, release/hold conflict and missing evidence.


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
type TransportDisposition = { target:TransportRef; targetRevision:string; constraintRevision:string;
  dispositionAuthority:TransportRef; fenceId:string; action:'retire-payload'|'dispose-metadata';
  requestId:string }
type TransportReservation = { id:string; revision:string; binding:TransportDisposition;
  state:'prepared'|'admitted'|'completed'|'cancelled'|'expired'|'uncertain'; expiresAt:string }
type TransportReservationResult = {status:'verified'; reservation:TransportReservation} |
  {status:'restricted'|'unknown'|'unavailable';code:string}
interface TransportLegalFacet {
  qualifyTransportConstraint(c:TransportContext, input:TransportBinding & { at:string;
    authorities:readonly TransportRef[] }):Promise<TransportQualification<{
      disposition:'permitted'|'restricted'|'not-applicable'; holdActive:boolean;
      holds:readonly TransportRef[]; obligations:readonly TransportRef[] }>>
  reserveDisposition(c:TransportContext, input:TransportDisposition):Promise<TransportReservationResult>
  admitDisposition(c:TransportContext, input:{id:string; revision:string; binding:TransportDisposition}):Promise<TransportReservationResult>
  cancelDisposition(c:TransportContext, input:{id:string; revision:string; binding:TransportDisposition}):Promise<TransportReservationResult>
  recordDispositionReceipt(c:TransportContext, input:{id:string; revision:string; binding:TransportDisposition;
    outcome:'committed'|'refused'|'unknown'; evidence?:TransportRef}):Promise<{state:'recorded'|'duplicate'|'gap'|'unknown'}>
}
```

Scope-capable qualified constraint is the existing read semantics; not-applicable requires complete current source qualification, not absence of data. Legal Compliance owns holds and reservation admission; the custodian owns its existing data mutation. Where independent owners cannot commit atomically, the custodian establishes its local preservation/disposition fence, obtains current qualified Privacy disposition or other independent lawful authority, reserves the exact target/revision/fence against constraint revision, then admits before irreversible action. Reservation lifetime ≤30 seconds; conflicting hold invalidates unadmitted reservations, admission serialises against intersecting holds. Revalidate immediately before effect; expired, uncertain, mismatched or non-admitted reservation refuses deletion. Preserve or restrict on unknown. Record actual outcome under the identical reservation and fence, reconcile unknown receipts and never issue a fresh deletion to resolve ambiguous commitment. Release local fence only after safe reconciliation. Permission privacy.coordinate for reservation actions, receipt.submit for actual result; no new rights from a reservation. The same existing conceptual operations support tenant and strictly installation-owned technical records. No backward change to BookingLegalFacet.
