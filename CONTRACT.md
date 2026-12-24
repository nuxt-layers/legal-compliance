# Legal Compliance public contract

**Summary:** Legal Compliance holds qualified interpretations of legal and regulatory duties, decides which apply to a stated activity, supplies qualified constraints and narrow legal holds, maps duties to controls and records what has actually been evidenced. It never enforces another owner's action and never certifies compliance. This document is the only integration handover: consumers, implementers and test substitutes need nothing else.

| Item | State |
|---|---|
| Contract | **Target contract**, contract version 1 (`1.1.0-target`); additive to `1.0.0-target` |
| Implementation | Not started |
| Release | None; nothing is installable |
| Verification | None; no test, build or acceptance evidence exists |
| Legal coverage | None qualified; no deployment may rely on this document as legal advice or coverage |

**Reading this document.** *Must* and *refuses* are mandatory. *Optional* names a port or mode a host may leave out, with the behaviour that then applies. Identifiers, operation names, paths and codes are part of the contract.

## Install

```json
{ "dependencies": { "@nuxt-layers/legal-compliance": "github:nuxt-layers/legal-compliance#master" } }
```

Target form: the dependency follows the accepted `master` and the host lockfile records the commit. Node.js as recorded in `toolchain.json`, ESM with TypeScript declarations, no install scripts. PostgreSQL 18 through a `pg`-compatible pool.

### Entry points

| Import path | Runtime | Offers |
|---|---|---|
| `@nuxt-layers/legal-compliance` | Server | `createLegalCompliance` and every server type |
| `@nuxt-layers/legal-compliance/contracts` | Any | Types, constants, JSON Schemas (Draft 2020-12, closed objects), `legalPermissions`, event types |
| `@nuxt-layers/legal-compliance/client` | Any | `createLegalComplianceClient` |
| `@nuxt-layers/legal-compliance/http` | Server | `createLegalComplianceHttpHandler` |
| `@nuxt-layers/legal-compliance/relay` | Server | `createLegalComplianceAuditOutbox`, `createLegalComplianceEventOutbox` |
| `@nuxt-layers/legal-compliance/migrate` | Server | `migrateLegalCompliance` |
| `@nuxt-layers/legal-compliance/errors` | Any | `legalComplianceErrorCatalogue` |
| `@nuxt-layers/legal-compliance/settings` | Any | `legalComplianceSettingDeclarations`, `validateLegalComplianceSetting` |
| `@nuxt-layers/legal-compliance/testing` | Test only | `createLegalComplianceSubstitute` |
| `@nuxt-layers/legal-compliance/capability` | Any | `capability.json` |
| `@nuxt-layers/legal-compliance/i18n/en-GB.json` | Any | Message catalogue; native help ships in the package `help/` directory |
| `@nuxt-layers/legal-compliance/nuxt` | Nuxt | Optional presentation layer |

Nothing else is public. Only `/nuxt` depends on Nuxt, Vue, `@nuxt-layers/ui` and `@nuxt-layers/theme-manager`, all optional peers.

### Composition

```ts
import { createLegalCompliance } from '@nuxt-layers/legal-compliance'
import { createLegalComplianceHttpHandler } from '@nuxt-layers/legal-compliance/http'
import { migrateLegalCompliance } from '@nuxt-layers/legal-compliance/migrate'

await migrateLegalCompliance({ pool: migrationPool, runtimeRole: 'nl_legal_compliance_runtime' })

export const legal = createLegalCompliance({
  installationId, pool,
  resolveCaller, resolveProducer, resolveScope, decide,
  readTime, cryptography, settings, audit,
})
export const legalHttp = createLegalComplianceHttpHandler({ legal, baseUrl, guard })
export const legalTasks = legal.tasks(workerEvent)
```

The complete Legal Compliance composition must not exceed 50 lines. Composition throws `TypeError` with a message starting `LEGAL_COMPLIANCE_INVALID_` and never substitutes a provider, default policy, legal corpus or in-memory store.

```ts
function migrateLegalCompliance(input: { pool: Pool; runtimeRole: string }): Promise<{ applied: string[]; version: number }>
```

The operator creates the schema `legal_compliance`, owned by the migration role. Migration is transactional with a digest ledger, refuses a changed or unrecorded migration and needs no superuser. The runtime role does not own the schema or tables and does not hold `BYPASSRLS`.

## Settings

No environment variables. Keys are `legal-compliance.` followed by the name. `settings` is one validated effective snapshot, from Configuration when selected and otherwise from composition. Invalid updates never replace a valid snapshot. Settings are operating values: they never establish legal applicability, coverage or retention authority, and no override may weaken a binding legal or security floor.

```ts
interface LegalComplianceSettings {
  revision: string
  unattended?: boolean                 // default false
  sourceReviewDays?: number            // 1–365, default 90
  holdReviewDays?: number              // 1–90, default 30
  assessmentCacheSeconds?: number      // 0–60, default 0
  interactiveTimeoutMs?: number        // 100–2000, default 2000
  factLimit?: number                   // 1–100, default 100
  ruleRowLimit?: number                // 1–500, default 500
  pageSize?: number                    // 1–200, default 50
  batchSize?: number                   // 1–100, default 100
  maxAttempts?: number                 // 1–5, default 5
  leaseSeconds?: number                // 15–60, default 60
  exportRowLimit?: number              // 1–1000, default 1000
  exportBytes?: number                 // 1024–2097152, default 2097152
  reviewRiskThreshold?: number         // 1–25, default 15
  enabledJurisdictionProfiles?: string[]        // default none
  externalSourceConnectionRefs?: string[]       // Integrations references; never credentials
  publicDisclosure?: boolean           // default false: the two public endpoints are closed
  tenants?: Record<string, TenantSettings>
}
type TenantSettings = Partial<Pick<LegalComplianceSettings,
  'sourceReviewDays' | 'holdReviewDays' | 'assessmentCacheSeconds' | 'reviewRiskThreshold' | 'enabledJurisdictionProfiles' | 'externalSourceConnectionRefs'>>
```

Precedence: law and qualified floors, then installation, then tenant, then an explicitly delegated organisation for narrower eligible values. A shorter legally required interval always wins. `retentionProfileRef` and `evidencePolicyRef` are not settings: they are part of an activated [operating profile](#operating-profile), required for every live scope.

## Host passes

| Option | Required | Purpose | When absent or failing |
|---|---|---|---|
| `installationId` | Yes | Binds scope and commitments to one installation | Composition throws |
| `pool` | Yes | Scoped runtime database | `persistence-unavailable`; no fallback |
| `resolveCaller` | Yes | Verified human or service caller | `unauthenticated` |
| `resolveProducer` | Yes | Verified source, custodian or worker identity | `forbidden` |
| `resolveScope` | Yes | Trusted scope and owning group | `scope-denied` |
| `decide` | Yes | Current access decision | Refused; never permission |
| `readTime` | Yes | Time with separate assurance evidence | Consequential decisions, holds and dispositions refused `time-unavailable` |
| `cryptography` | Yes | Digest context and approved profile policy | `dependency-unavailable` |
| `settings` | Yes | Effective settings snapshot | Composition throws |
| `audit` | Yes | Independent custody for operations that require prior evidence | `evidence-unavailable` for those operations; others commit with evidence pending |
| `clock` | No (system clock) | Clock's `ClockPort` | A supplied port that fails: `time-unavailable` |
| `procedures` | For mandated procedures | Revision-bound completion evidence | `procedure-incomplete` |
| `findings` | For verified claims | Current Verification findings | The claim stays `unverified`; dependent results indeterminate |
| `scheduler` | When `unattended` | Registers due-work tasks | Composition throws when `unattended` is true and it is absent |
| `cache` | No | Derived acceleration | Authoritative reads |
| `diagnostics` | No | Bounded diagnostic facts | Health shows degraded; nothing is undone |
| `measurements` | No | Low-cardinality signals | Nothing is measured externally |

```ts
interface Pool { connect(): Promise<{ query(text: string, values?: unknown[]): Promise<{ rows: Record<string, unknown>[] }>; release(): void }> }
type ClockPort = { now(): string }
type MaybePromise<T> = T | Promise<T>

interface Caller {
  tenantId: string | null                  // null only for installation contexts
  subjectId: string | null                 // null never authorises a protected operation
  assurance: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean; authenticatedAt?: string }
}
interface Producer extends Caller {
  source: string                           // registered artefact token, e.g. 'storage', 'message-queue'
  trust: 'verified' | 'unverified' | 'unknown'
  scope: LegalScope                        // bound by the host from authoritative facts
}
interface AccessResource {
  type: string                             // resource part of the permission
  id: string
  owningGroupId: string | null             // null only for installation-owned resources
  attributes?: Readonly<Record<string, string | number | boolean | null>>
}
type Decision = { allowed: boolean; reason: string
  requirement?: { minimumLevel: 'aal1' | 'aal2'; phishingResistant: boolean; maxAuthenticationAgeSeconds?: number } }

type LegalPermission = `legal-compliance.${string}`      // exactly the permissions listed under Permissions
type OperationName = keyof LegalOperations<unknown> | keyof LegalWorkerOperations<unknown>

interface LegalComplianceOptions<E> {
  installationId: string
  pool: Pool
  resolveCaller(event: E): Promise<Caller | null>
  resolveProducer(event: E): Promise<Producer | null>
  resolveScope(event: E, caller: Caller, selection: ScopeSelection): Promise<LegalScope & { owningGroupId: string | null } | null>
  decide(caller: Caller, action: LegalPermission, resource: AccessResource): Promise<Decision>
  readTime(): MaybePromise<{ instant: Instant; quality: 'qualified' | 'degraded' | 'unknown'; validUntil: Instant; reference: string | null }>
  cryptography: { policy: unknown; authority?: unknown }       // Cryptographic's public policy and authority inputs, passed through
  settings: LegalComplianceSettings
  audit: { submit(assertion: LegalAuditAssertion, scope: LegalScope): Promise<{ status: 'accepted'; evidenceId: string } | { status: 'pending' | 'rejected' | 'uncertain' | 'unavailable' }> }
  clock?: ClockPort
  procedures?: { verify(input: ProcedureCheck): Promise<ProcedureOutcome> }
  findings?: { check(input: { finding: LegalRef; purpose: Code; scope: LegalScope; at: Instant }):
    Promise<{ status: 'verified'; validUntil: Instant; trustGrade: TrustGrade } | { status: 'refuted' | 'expired' | 'unknown' }> }
  scheduler?: { register(tasks: readonly LegalTask[]): MaybePromise<void> }
  cache?: { get(key: string): Promise<unknown | undefined>; set(key: string, value: unknown, ttlSeconds: number): Promise<void>; invalidate(prefix: string): Promise<void> }
  diagnostics?: { emit(signal: LegalDiagnostic): void }        // must not block or throw
  measurements?: { record(m: { name: Code; value: number; unit: Code; labels: Readonly<Record<string, Code>> }): void }
}

interface ProcedureCheck { reference: string; operation: OperationName; scope: LegalScope; target: LegalRef | null; intentDigest: string; actorId: string; targetRevision: Revision | null }
type ProcedureOutcome =
  | { status: 'not-required' }
  | { status: 'approved'; reference: string; intentDigest: string; participantIds: string[]; policyRevision: string; validUntil: Instant }
  | { status: 'pending' | 'refused' | 'unavailable' }
```

`not-required` must mean that governing policy confirmably requires no procedure; unknown or unreachable policy is `unavailable`.

A host binding Authorisation registers each permission under `legalPermissions[p].name` and calls its decision function with that name and the `AccessResource`. Scope to `owningGroupId`: organisation, group or personal scope uses the owning group within the tenant; tenant scope uses the tenant's root group from `resolveScope`; installation scope uses `null` and installation-level grants only.

### Contracts consumed

| Provider and interface | Use | Binding | Required |
|---|---|---|---|
| IAM Integration `caller-resolution`, `access-decision-port` (or independent Authentication, Identity, Authorisation) | Caller, standing, decision, assurance | `resolveCaller`, `resolveProducer`, `resolveScope`, `decide` | Yes |
| Clock `current-time`, `temporal-validation`, `temporal-arithmetic` | Canonical and legal time | Package; `clock` override; `readTime` | Yes |
| UUID Generator `generate-uuid`, version 4 | Owned identifiers | Package | Yes |
| Cryptographic `content-digests` (`generateDigest`, `verifyDigest`, profile `sha256-v1` over RFC 8785 bytes) | Commitments | Package; `cryptography` | Yes |
| Cryptographic `authenticated-encryption` | Protection of classified content | Package | Affected content refused if required and unavailable |
| Error Normalisation `normaliseError`, `Catalogue` | Safe error projections | Package | Yes |
| Audit `evidence-intake` | Independent custody | `audit`, `/relay` | Yes |
| Configuration `setting-declaration`, `effective-settings` | Declarations out, snapshot in | `settings` | No |
| Verification `qualified-finding` | Legally decisive claims | `findings` | Where applicable; contract unpublished |
| Scheduler `schedule-registration`, `occurrence-dispatch` | Unattended due work | `scheduler` | Unattended mode; only a Booking-facing Scheduler facet is published |
| Workflow `approval-outcome` | Mandated procedure completion | `procedures` | Where mandated; contract unpublished |
| Caching `cache-read`, `cache-write` | Derived acceleration | `cache` | No |
| Search, Integrations, Localisation, Export | Discovery, external feeds, translation, formatted rendering | Host composition over public functions | No |
| UI, Theme Manager | Components and theme | Nuxt layers | GUI only |

**No circular waiting.** `resolveCaller`, `resolveScope`, `decide`, `readTime`, the settings snapshot, `audit.submit` and admission of Legal Compliance's own evidence must never call Legal Compliance, directly or through a queue or wrapper. A host that binds such a provider refuses that composition. Legal Compliance never calls the domain operation it is qualifying.

### Contracts provided

Legal Compliance owns the information it supplies and never calls back into a consumer.

| Consumer | Interface and information | Security | When unavailable | Ordering and consistency |
|---|---|---|---|---|
| Domain owners (Booking, Accounting, Asset, Billing, Location, Reporting, Configuration and others) | `getQualifiedConstraints`, facets | `assess` for the exact scope | Consumer blocks the affected action or disposal | Re-verified before each consequential commit |
| Message Queue and other custodians | Transport facet, hold and reservation operations | `assess`, `privacy.coordinate`, `receipt.submit` | No destructive action | Fenced reservation, at most 30 seconds |
| Privacy | Qualified constraints, holds, rule qualification, custodian discovery and disposition | `assess`, `hold.read`, `privacy.coordinate` | Privacy blocks affected disclosure or disposition | Holds are cumulative |
| Audit | Source assertions out, custody receipts in | `audit.relay` | Assertions stay pending | Source commit precedes custody |
| Message Queue (relay) | Committed events | `events.relay` | Events stay in the outbox | At least once; per resource revision |
| Reporting, Search, Help, Logging, Observability, Notifications | Report source, search projection, help, diagnostics, signals, notice events | Reauthorised on each use | Native queries and views continue | No reverse dependency |

Interface identifiers declared in `capability.json` resolve as follows.

| Identifier | Public surface |
|---|---|
| `obligation-definition` | `registerObligation`, `reassessRequirements`, `listObligations`, `getObligation`, `assignObligation`, `closeObligation` |
| `applicability-assessment` | `evaluateApplicability`, `getAssessment`, `listAssessments`, `requalifyFromEvent` |
| `qualified-constraint` | `getQualifiedConstraints` and the [published consumer facets](#published-consumer-facets) |
| `control-mapping` | `mapControl`, `reviseControl`, `listControls`, `getControl`, `recordControlReceipt`, `recordFilingOutcome` |
| `obligation-review` | The review operations, `recordManagementReview` |
| `source-register` | `proposeSource`, `reviseSource`, `listSources`, `getSource`, `importSourceCandidates` |
| `coverage-profile` | `describeCoverage`, `listCoverageGaps`, operating profile operations |
| `rule-qualification` | Fact, interpretation and rule operations: `declareFactDefinition` to `simulateRule`, `activateRule`, `withdrawRule` |
| `legal-review` | `submitReview` to `appealDecision`, `manageReviewerQualification`, `listReviewerQualifications` |
| `hold-instruction` | Hold and disposition operations: `requestHold` to `recordHoldReceipt` |
| `control-evidence` | `recordControlReceipt`, `recordFilingOutcome` |
| `improvement-management` | `submitException`, `recordCorrectiveOutcome`, `verifyEffectiveness`, `listImprovements`, `recordManagementReview` |
| `policy-control-map` | `getPolicyControlMap`, `getMapHistory` |
| `legal-compliance-http` | [HTTP and client](#http-and-client) |
| `legal-compliance-events` | [Events](#events), `claimCommittedEvents`, `acknowledgeEventHandoff` |
| `legal-compliance-errors` | [Errors](#errors) |
| `legal-compliance-settings` | [Settings](#settings) |
| `legal-compliance-tasks` | `tasks`, the work and reconciliation operations |
| `legal-compliance-presentation` | [Screens](#screens) |
| `help-resources` | Help contribution of the `./nuxt` entry |
| `internationalisation-resources` | `./i18n/en-GB.json` |
| `report-source` | `queryReportSource` |
| `source-projection` | [Search, report, privacy and help contributions](#search-report-privacy-and-help-contributions) |
| `evidence-assertions` | `claimAuditAssertions`, `recordAuditReceipt` |
| `privacy-custodian` | `discoverOwnedInformation`, `applyDisposition` |
| `operational-signals` | `readiness`, `getHealth`, [Accountability and diagnostics](#accountability-and-diagnostics) |
| `legal-compliance-portability` | `exportSnapshot`, `getExport` |

### Consumer obligations

A consumer must pass server-established scope, actor and purpose; treat every answer other than a current `permitted` or `not-applicable` as blocking the affected action; re-query before a consequential or irreversible commit, never relying on a stored or cached favourable answer; honour holds in its own transaction; report actual custody, control and disposition outcomes with `receipt.submit`; and never present `unknown` as `false`, `permitted` or "compliant".

A host must supply verified ports and scoped connections, register permissions and audit definitions, schedule `tasks()` for unattended operation, expose HTTP only with server-side identity, run the relays and protect and back up the database.

## Client and server functions

```ts
function createLegalCompliance<E>(options: LegalComplianceOptions<E>): LegalCompliance<E>

interface LegalCompliance<E> extends LegalOperations<E>, LegalWorkerOperations<E> {
  facets(resolveEvent: (context: Context | TransportContext | PrivacyBinding.Authority) => Promise<E | null>):
    BookingLegalFacet & TransportLegalFacet & SchedulerLegalFacet & { privacy: PrivacyBinding.LegalPort }
  tasks(worker: E): readonly LegalTask[]
  readiness(): Promise<Readiness>
  stop(input?: { graceMs?: number }): Promise<void>
}
type Readiness = { state: 'ready' | 'degraded' | 'unavailable'; modes: Record<'headless' | 'unattended' | 'http', 'ready' | 'degraded' | 'unavailable'>; reasons: Code[] }
type LegalTask = { name: 'legal-compliance.due-work' | 'legal-compliance.source-currency' | 'legal-compliance.reconciliation' | 'legal-compliance.hold-review'
  every: string; run(signal: AbortSignal): Promise<{ processed: number; failed: number; remaining: number }> }
```

### Start-up and shutdown

`createLegalCompliance` validates options, provider contract versions and the settings snapshot without network or database effects. Before admitting consequential operations the service checks migrations, clock, caller and access ports and selected providers, and reconciles held work and outstanding receipts; until then `readiness()` is not `ready` and affected operations are refused `dependency-unavailable`. `readiness()` never exposes legal dossier information. `stop` refuses new work, waits up to `graceMs` (default 10,000) for commands in flight, records checkpoints and releases leases and connections it holds; it does not close the supplied pool. Work whose outcome is unknown when the grace period ends is left for reconciliation and is never reported as failed. Calling `stop` again is harmless. An upgrade verifies preserved history before reopening; there is no automatic downgrade and an old lease is never replayed.

### Common types

```ts
type Code = string        // ^[a-z][a-z0-9]*([.-][a-z0-9]+)*$, at most 96
type Text = string        // plain UTF-8, at most 4096 bytes
type Revision = string    // positive integer in decimal; compare for equality only
type Instant = string     // RFC 3339 UTC, exactly three fraction digits
type CivilDate = string   // YYYY-MM-DD, meaningful only with a named legal zone
type Duration = string    // ISO 8601 duration, positive
type Digest = { profile: 'sha256-v1'; value: string }   // 64 lower-case hexadecimal
type Jurisdiction = { code: string; extent: string[] }  // e.g. { code: 'GB', extent: ['GB-ENG','GB-WLS'] }

type LegalScope =
  | { kind: 'installation'; installationId: string }
  | { kind: 'tenant'; installationId: string; tenantId: string; ownerGroupId: string; subjectId?: string }   // subjectId: personal scope
type ScopeSelection = { kind?: 'installation' | 'tenant'; tenantId?: string; ownerGroupId?: string; subjectId?: string }  // a request, never authority

interface LegalRef { owner: string; type: string; id: string; scope: LegalScope; revision?: Revision; classification?: Classification }  // grants no access
type Classification = 'public' | 'internal' | 'restricted' | 'privileged'   // default 'restricted'

interface LegalRecord { id: string; installationId: string; scope: LegalScope; ownerRef: LegalRef; creatorRef: LegalRef
  revision: Revision; createdAt: Instant; recordedAt: Instant; disclosureClass: Classification }

interface Read { scope?: ScopeSelection; purpose: Code; correlationId?: string }
interface Paged extends Read { limit?: number; cursor?: string }
interface Page<T> { items: T[]; nextCursor?: string; cutOff: Instant; completeness: 'complete' | 'partial' | 'unknown'; limitations: Code[] }

type Write<T> = Read & { operationKey: string; expectedRevision?: Revision; evidence: readonly LegalRef[]; reason?: Text; input: T }

// QueryResult<T> is defined under Common boundary below and is used unchanged.
type LegalCommandResult<T> =
  | { status: 'committed'; value: T; receipt: LegalRef; revision: Revision; replayed: boolean; custody: 'accepted' | 'pending' }
  | { status: 'rejected'; code: ErrorCode; field?: string; currentRevision?: Revision }
  | { status: 'pending' | 'unknown'; operation: LegalRef; code?: ErrorCode }
```

All objects are closed: unknown members are rejected `invalid-input`. `operationKey` is the command identity (the conceptual design's `commandId`): 1–128 printable ASCII characters, unique per installation and actor. `expectedRevision` is mandatory when an existing record is changed. `reason` is mandatory when the command changes legal authority (activate, withdraw, decide, authorise, release, close, verify), cancels or appeals a review, or cancels or retries work.

### Source and coverage records

```ts
type SourceCategory = 'legislation' | 'delegated-instrument' | 'regulator-obligation' | 'guidance' | 'standard' | 'contractual-requirement'
type SourceStatus = 'candidate' | 'verified' | 'superseded' | 'withdrawn'
interface SourceInput {
  authority: string; officialIdentifier: string; category: SourceCategory; title: Text; jurisdiction: Jurisdiction[]
  officialURI: string; publishedDate?: CivilDate; effectiveFrom?: CivilDate; effectiveTo?: CivilDate
  amendmentRefs: LegalRef[]; sourceDigest?: Digest; licence: Code; disclosureClass: Classification
  provenance: { obtainedFrom: Code; obtainedAt: Instant; method: 'manual' | 'import' | 'feed' | 'extracted' }
  excerpt?: Text                        // only where the licence permits
}
interface LegalSource extends LegalRecord, SourceInput { status: SourceStatus; verificationRef?: LegalRef; verifiedAt?: Instant; reviewBy: Instant; suspect: boolean }

type CoverageStatus = 'supported' | 'limited' | 'stale' | 'unresolved' | 'unsupported'
interface CoverageProfileInput {
  interpretationRefs: LegalRef[]; jurisdiction: Jurisdiction; activity: Code; subjectClass: Code
  supportedOperations: Code[]; exclusions: { operation: Code; reason: Code }[]; sourceLicenceConditions?: Code[]
  assumptions?: Text[]; reviewBy: Instant
}
interface CoverageProfile extends LegalRecord, CoverageProfileInput { qualificationStatus: CoverageStatus; reviewerRefs: LegalRef[]; verifiedAt: Instant }
```

A candidate from any source, feed or extraction never activates a rule. Uniqueness is (authority, officialIdentifier, revision) within the corpus. A verified material source change sets `suspect` on affected interpretations immediately and blocks affected high-risk use until reassessed; unaffected qualifications stay usable. Installation-scope revisions may be read by authorised tenants where licences permit; a tenant cannot amend them.

### Facts and rules

```ts
type ValueType = 'boolean' | 'string' | 'decimal' | 'enumeration' | 'date' | 'instant'
type TrustGrade = 'asserted' | 'source-attested' | 'verified' | 'authoritative'     // ascending
interface FactDefinitionInput {
  key: Code; owner: string; valueType: ValueType; list?: boolean; allowedValues?: string[]; unit?: Code
  sourceResourceType: string; scopeClass: 'installation' | 'tenant' | 'organisation' | 'personal'; relyingPurpose: Code
  sensitivity: Classification; trustMinimum: TrustGrade; maxAge: Duration; nullable: boolean; legalRelevance: Text
}
interface FactDefinition extends LegalRecord, FactDefinitionInput { state: 'candidate' | 'active' | 'retired' }

type Scalar = boolean | string                // decimal: ^-?(0|[1-9]\d{0,17})(\.\d{1,9})?$ ; date and instant as above
type FactValue = { state: 'known'; value: Scalar | Scalar[] } | { state: 'null' } | { state: 'absent' }
interface FactEvidence {
  factKey: Code; value: FactValue; sourceRef: LegalRef; issuerRef?: LegalRef; digest?: Digest
  observedAt: Instant; knownAt: Instant; validFrom: Instant; validTo?: Instant; trustGrade: TrustGrade
  verificationRef?: LegalRef; challengeStatus: 'none' | 'disputed' | 'upheld' | 'rejected'; disclosureClass: Classification
}
```

Grammar `lc-rules/1` is closed. No other operator, implicit conversion, locale comparison, floating-point arithmetic, ambient time, text evaluation, function call, network or database access exists.

```ts
type Expr =
  | { op: 'eq' | 'ne'; fact: Code; value: Scalar }
  | { op: 'in' | 'notIn'; fact: Code; values: Scalar[] }
  | { op: 'lt' | 'lte' | 'gt' | 'gte'; fact: Code; value: string }          // decimal, date or instant
  | { op: 'between'; fact: Code; low: string; high: string }                // both inclusive
  | { op: 'interval'; fact: Code; start: string; end: string }              // start inclusive, end exclusive
  | { op: 'all' | 'any'; of: Expr[] }                                       // 1 or more
  | { op: 'not'; of: Expr }

type Requirement =
  | { kind: 'procedure'; code: Code } | { kind: 'assurance'; level: 'aal1' | 'aal2'; phishingResistant: boolean }
  | { kind: 'evidence'; evidenceType: Code; tier: 'standard' | 'controlled' | 'critical' }
  | { kind: 'notice'; code: Code } | { kind: 'retention'; recordClass: Code; minimumDays?: number; maximumDays?: number; trigger: Code }

type Outcome = {
  dutyKey: Code; applicability: 'applicable' | 'not-applicable'
  effect: 'none' | 'condition' | 'restrict' | 'prohibit'
  restrictionCodes: Code[]; requirements: Requirement[]; reasonCode: Code
  obligation?: { duty: Text; outcomeRequired: Code; trigger: Code; dueRule?: DueRule }
}
type DueRule =
  | { kind: 'absolute'; date: CivilDate; zone: string }
  | { kind: 'after-event'; event: Code; duration: Duration; zone: string; businessCalendar?: LegalRef }
  | { kind: 'recurrence'; calendar: LegalRef; anchor: CivilDate; every: Duration; zone: string }

interface RuleTable { id: Code; hitPolicy: 'unique' | 'collect' | 'priority'
  rows: { id: Code; when: Expr; outcomes: Outcome[]; priority?: number }[]
  precedenceRef?: LegalRef }                                                // mandatory for 'priority'
interface Scenario { id: Code; asOf: Instant; facts: Record<Code, FactValue>; expected: { dutyKey: Code; applicability: Applicability }[] }
interface RuleBundle {
  grammarVersion: 'lc-rules/1'; bundleVersion: string; decisionContractVersion: 1; evaluatorRange: string
  sourceRefs: LegalRef[]; factKeys: Code[]; rules: RuleTable[]; scenarios: Scenario[]
  digest: Digest; approvalRefs: LegalRef[]; supersedes?: LegalRef
}
```

Limits per evaluated bundle: 100 facts, 50 jurisdiction or coverage selectors, 500 rows, depth 32, 10,000 expression nodes, strings 1,024 bytes; request 256 KiB. Over-limit is `rule-limit`; nothing is truncated.

**Evaluation.** Comparisons on a fact that is `null`, `absent`, stale, disputed or below `trustMinimum` yield *unknown* (`eq`/`ne` against an explicit `null` is also unknown). `all` is false if any operand is false, else unknown if any is unknown, else true; `any` is true if any operand is true, else unknown if any is unknown, else false; `not` preserves unknown. `unique`: two or more true rows is `legal-conflict`. `collect`: all true rows apply, obligations de-duplicated by `dutyKey`. `priority`: the true row with the lowest `priority` number wins only under the reviewed precedence; a tie or incompatible binding outcomes is unresolved. There is no first-row-wins behaviour. A row that is unknown and could change an outcome makes that duty `unresolved`.

Approval of a bundle requires valid structure and types, known fact keys, acyclicity, limits, no incompatible overlap, current sources, effective dates and passing scenarios that include at least one positive, negative, unknown and boundary-date case. Approved bundles are immutable; a change of meaning is a new revision, a change of operator meaning a new grammar version; unknown grammar versions are refused.

### Interpretations and review

```ts
type InterpretationState = 'draft' | 'under-review' | 'approved' | 'scheduled' | 'effective' | 'superseded' | 'withdrawn'
interface InterpretationInput {
  sourceRefs: LegalRef[]; jurisdiction: Jurisdiction[]; activity: Code[]; legalSubject: Code
  supportedOperations: Code[]; exclusions: Code[]; rationale: Text; bundle: RuleBundle; coverage: CoverageProfileInput
  effectiveFrom: Instant; effectiveTo?: Instant; reviewBy: Instant; supersedes?: LegalRef
}
interface InterpretationVersion extends LegalRecord, InterpretationInput { state: InterpretationState; knownAt: Instant; approvalRefs: LegalRef[] }

interface ReviewerQualificationInput {
  principalRef: LegalRef; competenceClass: Code; jurisdiction: Jurisdiction[]; specialism: Code[]; mandateRef: LegalRef
  credentialRefs: LegalRef[]; basis: Text; validFrom: Instant; validTo: Instant; revocationStatus: 'valid' | 'revoked' | 'suspended'; conflicts: LegalRef[]
}
interface ReviewerQualification extends LegalRecord, ReviewerQualificationInput {}

type CaseType = 'source' | 'interpretation' | 'evidence-deficiency' | 'legal-conflict' | 'authority' | 'hold' | 'release' | 'dispute' | 'assessment' | 'effectiveness' | 'appeal'
type CaseState = 'open' | 'awaiting-evidence' | 'ready' | 'under-review' | 'decided' | 'cancelled' | 'reopened'
type DecisionCode = 'approve' | 'refuse' | 'request-changes' | 'uphold' | 'overturn' | 'defer'
interface ReviewCase extends LegalRecord {
  caseType: CaseType; subjectRef: LegalRef; reason: Text; evidenceRefs: LegalRef[]; missingFacts: Code[]
  requiredCompetence: Code[]; independentSecondReview: boolean; assignedReviewerRefs: LegalRef[]
  state: CaseState; risk?: { consequence: Rating; likelihood: Rating }; decisions: ReviewDecision[]
  procedureRef?: string; dueAt?: Instant; parentCaseRef?: LegalRef
}
type Rating = 1 | 2 | 3 | 4 | 5 | 'unknown'
interface ReviewDecision { reviewerRef: LegalRef; mandateRef: LegalRef; caseRevision: Revision; subjectRevision: Revision; evidenceRefs: LegalRef[]
  decision: DecisionCode; rationale: Text; decidedAt: Instant; role: 'primary' | 'independent'; procedureRef?: string }
```

Review states: `open` → `awaiting-evidence` ⇄ `ready` → `under-review` → `decided`; any undecided state → `cancelled`; `decided` → `reopened` by appeal or changed evidence. Appeals create a linked case; corrections supersede a decision and never its history.

Repeat evaluation of an approved rule needs no new approval. A new binding interpretation needs a competent decision. An independent second decision by a different eligible principal is required for conflicting cross-border duties, contested corporate authority, prohibitions, high-consequence holds and releases, `consequence × likelihood >= reviewRiskThreshold`, and whenever material consequence is unknown. At decision time the reviewer's qualification, jurisdiction, subject competence, independence, conflicts and the exact case, source and evidence revisions are rechecked. Task assignment or completion never establishes legal authority. An emergency action needs a defined narrow basis, expiry and retrospective review.

### Assessments and constraints

```ts
type Applicability = 'applicable' | 'not-applicable' | 'unresolved' | 'unsupported'
type Clearance = 'clear' | 'restricted' | 'indeterminate'
interface AssessmentInput {
  subjectRef: LegalRef; activity: Code; operation: Code; resourceRef?: LegalRef; jurisdiction: Jurisdiction[]
  asOf: Instant; knownAt?: Instant; facts: FactEvidence[]
}
interface Finding {
  dutyKey: Code; interpretationRef: LegalRef | null; coverageRef: LegalRef | null; jurisdiction: Jurisdiction
  applicability: Applicability; effect: Outcome['effect']; restrictionCodes: Code[]; requirements: Requirement[]
  reasons: Code[]; missingFacts: Code[]; validUntil: Instant | null; limitations: Code[]
}
interface Assessment extends AssessmentInput {
  id: string | null                        // null for a non-persisted evaluation
  revision: Revision | null; knownAt: Instant; evaluatedAt: Instant; ruleRefs: LegalRef[]; coverageRefs: LegalRef[]
  findings: Finding[]; overall: Clearance; reasons: Code[]; holds: LegalRef[]; validUntil: Instant | null; supersedes?: LegalRef
}
```

`overall` covers only the stated operation and assessed scope. `clear` requires supported coverage, complete critical facts, no applicable restriction or prohibition and no hold restricting that operation. Any `prohibit` or `restrict` effect gives `restricted`. Otherwise any `unresolved` or `unsupported` finding for an unsafe action, conflicting binding duties, stale material evidence, unknown territorial reach or an unverified exception gives `indeterminate`. No matching interpretation is `unsupported`, never `clear`. Jurisdictional findings stay separate; there is no override or weakest-rule shortcut. `clear` is not an access permit, proof of performance or a statement of universal legality.

`validUntil` is the earliest fact expiry, rule or coverage boundary, review-by date or authority change. A consequential assessment (`persist: true`) commits, atomically, its snapshot, rule revisions, resulting obligations and control requirements, audit assertion and outbox entry. A late or retroactive legal change creates a linked reassessment; earlier results stay retrievable by legal `asOf` and system `knownAt`. A supplied fact gains no authority from the caller being authenticated: its source, trust, freshness and scope are checked.

```ts
interface ConstraintQuery {
  subjectRef: LegalRef; action: Code; resourceRef?: LegalRef; at: Instant
  activity?: Code; jurisdiction?: Jurisdiction[]; facts?: FactEvidence[]; evidence?: readonly LegalRef[]
}
interface QualifiedConstraint {
  reference: LegalRef; action: Code; result: 'permitted' | 'restricted' | 'not-applicable' | 'unknown'
  restrictions: LegalRef[]; restrictionCodes: Code[]; holds: LegalRef[]; holdActive: boolean
  retention: LegalRef[]; retentionBounds: { minimumDays?: number; maximumDays?: number }
  procedures: LegalRef[]; requirements: Requirement[]; ruleRefs: LegalRef[]
  effective: { start: Instant; end: Instant }; reasons: Code[]; limitations: Code[]
}
```

`permitted` = current `clear`; `restricted` = `restricted`; `not-applicable` = complete current coverage positively establishes that no obligation applies; `unknown` = `indeterminate`. Absence of data, coverage or provider is never `not-applicable`. Where `activity` or `jurisdiction` are omitted they are taken only from current recorded assessments for the same subject and action; if none exist the result is `unknown`.

### Obligations, controls and improvements

```ts
type ObligationState = 'awaiting-evidence' | 'due' | 'submitted' | 'receipt-unconfirmed' | 'fulfilled' | 'overdue' | 'contested' | 'closed'
interface Obligation extends LegalRecord {
  assessmentRef: LegalRef; interpretationRef: LegalRef; legalDutyKey: Code; trigger: Code; periodKey: string
  accountableOwnerRef?: LegalRef; targetAt?: Instant; duty: Text; outcomeRequired: Code; dueRule: DueRule | null; legalZone: string
  dueAt: Instant | null; state: ObligationState; controlRefs: LegalRef[]; evidenceRefs: LegalRef[]; reviewBy: Instant; closureReason?: Code
}
type ControlState = 'not-assessed' | 'required' | 'implementation-reported' | 'evidence-received' | 'effectiveness-verified' | 'deficient'
interface ControlInput { obligationRefs: LegalRef[]; controlOwner: string; controlKey: Code; expectedOutcome: Code
  evidenceType: Code; evidenceCriteria: Text; assurance: TrustGrade; reviewInterval: Duration }
interface ControlRequirement extends LegalRecord, ControlInput { state: ControlState; reviewBy: Instant }
interface ReceiptInput {
  receiptId: string; targetRef: LegalRef; targetRevision: Revision; action: Code
  outcome: 'committed' | 'partial' | 'refused' | 'failed' | 'unknown'
  observedAt: Instant; evidenceRef?: LegalRef; validUntil?: Instant; externalAcceptanceRef?: LegalRef
  affected?: LegalRef[]; remaining?: LegalRef[]
}
type ReceiptState = { state: 'recorded' | 'duplicate' | 'rejected' | 'gap' | 'unknown' }
type ImprovementState = 'open' | 'assigned' | 'action-reported' | 'verification-pending' | 'resolved'
interface ImprovementInput { assessmentRef: LegalRef; controlRef?: LegalRef; deficiency: Text; consequence: Rating; likelihood: Rating
  ownerRef: LegalRef; correctiveOutcome: Text; dueAt: Instant; residualRiskRationale?: Text }
interface Improvement extends LegalRecord, ImprovementInput { state: ImprovementState; priority: number | 'unknown'; remedyRefs: LegalRef[]; verificationRef?: LegalRef }
interface ManagementReviewInput { period: { start: Instant; end: Instant }; cutOff: Instant; coverageSummary: Text; gapRefs: LegalRef[]
  decisionRefs: LegalRef[]; responsibleRefs: LegalRef[]; nextReviewAt: Instant }
interface ManagementReview extends LegalRecord, ManagementReviewInput { approvedBy: LegalRef }
```

Each due period has its own obligation (`legalDutyKey` + `periodKey`). `due` follows the approved trigger and time; `overdue` derives from the original `dueAt`. `submitted` is not `fulfilled`: only evidence meeting the interpretation's completion criteria, including external acceptance where required, gives `fulfilled`. `closed` needs a reviewer disposition (fulfilled, withdrawn or no longer applicable). A contest does not suspend a duty without qualified authority. Uncalculable deadlines have `dueAt: null` and are listed, never defaulted. Receipts are matched on scope, action and revision; conflicting, unauthenticated or out-of-order receipts are refused or recorded as `gap` without advancing state. Improvement states: `open` → `assigned` → `action-reported` → `verification-pending` → `resolved`, returning to `assigned` when verification fails or conditions change. No record or operation produces a compliance score or certificate.

### Holds and dispositions

```ts
type HoldState = 'requested' | 'authority-pending' | 'authorised' | 'effective' | 'under-review' | 'released' | 'refused' | 'withdrawn'
type Enforcement = 'not-requested' | 'requested' | 'accepted' | 'completed' | 'partial' | 'failed' | 'unknown' | 'not-applicable'
interface HoldInput {
  authorityRef: LegalRef; legalBasisRef: LegalRef; requesterRef: LegalRef; targetRefs: LegalRef[]; recordClasses?: Code[]
  custodianRefs: LegalRef[]; purpose: Code; startAt: Instant; reviewBy: Instant; expiryCondition?: { at: Instant; basisRef: LegalRef }
  releaseCondition: Text; urgentTemporary?: { deadline: Instant }
}
interface LegalHold extends LegalRecord, HoldInput {
  state: HoldState; approvalRefs: LegalRef[]; releaseRef?: LegalRef; restrictive: boolean
  enforcement: { custodianRef: LegalRef; holdRevision: Revision; state: Enforcement; affected: LegalRef[]; remaining: LegalRef[]; at: Instant }[]
}

interface DispositionBinding {
  target: LegalRef; targetRevision: string; constraintRevision: string; dispositionAuthority: LegalRef
  fenceId: string; action: Code; requestId: string
}
type ReservationState = 'prepared' | 'admitted' | 'completed' | 'cancelled' | 'expired' | 'uncertain'
interface Reservation { id: string; revision: Revision; binding: DispositionBinding; state: ReservationState; expiresAt: Instant; admittedAt?: Instant; receiptRef?: LegalRef }
type ReservationResult = { status: 'verified'; reservation: Reservation } | { status: 'restricted' | 'unknown' | 'unavailable'; code: ErrorCode }
```

Legal state: `requested` → `authority-pending` → `authorised` → `effective` ⇄ `under-review` → `released`; before effect, `refused` or `withdrawn`. `restrictive` is true while `effective`, `under-review`, or urgently temporary and within its deadline. A missed review, expired reminder or outage never releases preservation; only an approved release or an explicit qualified expiry does. Holds are cumulative; release names one hold version and is not permission to delete. Enforcement is separate per custodian and any incomplete custodian is a visible gap.

**Destructive work.** The custodian (1) establishes its local preservation or disposition fence, (2) obtains a current qualified disposition authority, (3) calls `reserveDisposition`, (4) calls `admitDisposition` immediately before the irreversible step, (5) executes within `expiresAt` under its fence and (6) calls `recordDispositionReceipt`. A reservation lives at most 30 seconds. One live reservation exists per intersecting target. Hold decisions and admissions on intersecting targets are serialised: a hold that becomes effective invalidates every unadmitted reservation and prevents new admission; a hold is never delayed for a reservation. Admission is not destruction, and expiry or cancellation does not prove that admitted work did not commit: reconcile by receipt before any retry. A provider that cannot guarantee this order must refuse destruction. An already committed destruction is recorded as such, never as preserved. No distributed atomicity or exactly-once execution is claimed.

### Operating profile

```ts
interface OperatingProfileInput {
  retentionSchedule: { recordClass: RecordClass; purpose: Code; trigger: Code; duration?: Duration; condition?: Code; disposition: 'delete' | 'minimise' | 'archive'; authorityRef: LegalRef }[]
  evidencePolicy: { revision: string; priorCustody: AuditType[]; procedures: OperationName[]; conditions: { family: AuditType; evidenceType: Code }[] }
  coverageRefs: LegalRef[]; effectiveFrom: Instant; effectiveTo?: Instant; supersedes?: LegalRef
}
interface OperatingProfile extends LegalRecord, OperatingProfileInput { approvalRefs: LegalRef[]; state: 'candidate' | 'approved' | 'effective' | 'superseded' | 'withdrawn' }
type RecordClass = 'source' | 'fact-reference' | 'interpretation' | 'assessment' | 'obligation' | 'control' | 'evidence-reference' | 'hold' | 'reservation'
  | 'reviewer' | 'review-case' | 'improvement' | 'work' | 'command' | 'outbox' | 'export' | 'operating-profile'
```

A live scope needs an effective profile covering every record class. Without it, consequential operations in that scope are refused `policy-unavailable`; candidate registration, review of the profile itself and lawful preservation remain available with minimum retention and durable local evidence. A later profile supersedes prospectively and never silently shortens preservation.

### Operations

Every operation is `(event: E, request) => Promise<result>`. *Q* operations take `Read` or `Paged` plus the listed members and answer `QueryResult<value>`. *C* operations take `Write<input>` and answer `LegalCommandResult<value>`. Paths are relative to `/api/legal-compliance/v1`. Permissions have the prefix `legal-compliance.`. Ordering is (due time, id) for due items and (recorded time, id) otherwise.

```ts
type Filter = { states?: Code[]; ownerId?: string; jurisdiction?: string; activity?: Code; dueFrom?: Instant; dueTo?: Instant; asOf?: Instant; knownAt?: Instant }
type ById = { id: string; revision?: Revision }
```

| Operation | Kind, HTTP | Permission | Request members → value |
|---|---|---|---|
| `describeCoverage` | Q `GET /coverage` | `coverage.read` | `{activity?, jurisdiction?, asOf?, knownAt?}` → `{entries: CoverageProfile[], gaps: CoverageGap[]}` |
| `listSources` / `getSource` | Q `GET /sources`, `GET /sources/:id` | `source.read` | `Filter` / `ById` → `Page<LegalSource>` / `{source, history: LegalSource[]}` |
| `proposeSource` | C `POST /sources` | `source.propose` | `SourceInput` → `LegalSource` (candidate) |
| `reviseSource` | C `POST /sources/:id/revisions` | `source.propose` | `{id, change: 'amendment'\|'correction'\|'withdrawal', source: SourceInput}` → `LegalSource` |
| `declareFactDefinition` | C `POST /fact-definitions` | `rule.propose` | `FactDefinitionInput` → `FactDefinition` |
| `listFactDefinitions` | Q `GET /fact-definitions` | `rule.read` | `Filter` → `Page<FactDefinition>` |
| `proposeRuleRevision` | C `POST /interpretations` | `rule.propose` | `InterpretationInput` → `InterpretationVersion` (draft) |
| `getInterpretation` / `listInterpretations` | Q `GET /interpretations/:id`, `GET /interpretations` | `rule.read` | `ById` / `Filter` → `InterpretationVersion` / `Page<InterpretationVersion>` |
| `validateRule` | Q `POST /rules/validate` | `rule.propose` | `{bundle}` → `{valid: boolean, issues: {path: string, code: ErrorCode}[]}` |
| `simulateRule` | Q `POST /rules/simulate` | `rule.propose` | `{bundle, facts, asOf}` → `{authoritative: false, findings: Finding[], overall: Clearance}` |
| `submitReview` | C `POST /reviews` | `review.request` | `{caseType, subjectRef, reason, evidenceRefs, risk?}` → `ReviewCase` |
| `listReviewCases` / `getReviewCase` | Q `GET /reviews`, `GET /reviews/:id` | `review.read` | `Filter` / `ById` → `Page<ReviewCase>` / `ReviewCase` |
| `assignReview` | C `POST /reviews/:id/assign` | `review.assign` | `{id, reviewerRefs}` → `ReviewCase` |
| `requestEvidence` | C `POST /reviews/:id/evidence-request` | `review.assign` | `{id, missingFacts, evidenceTypes}` → `ReviewCase` |
| `supplyReviewEvidence` | C `POST /reviews/:id/evidence` | `review.contribute` | `{id, evidenceRefs}` → `ReviewCase` |
| `recordReviewDecision` | C `POST /reviews/:id/decisions` | `review.decide` | `{id, decision, rationale, subjectRevision, evidenceRefs, procedureRef?}` → `ReviewCase` |
| `cancelReview` / `appealDecision` | C `POST /reviews/:id/cancel`, `/appeal` | `review.request` | `{id}` / `{id, grounds, evidenceRefs}` → `ReviewCase` |
| `activateRule` / `withdrawRule` | C `POST /interpretations/:id/activate`, `/withdraw` | `rule.activate` | `{id, approvalRefs, effectiveAt}` → `InterpretationVersion` |
| `manageReviewerQualification` | C `POST /reviewer-qualifications` | `reviewer.manage` | `ReviewerQualificationInput & {id?}` → `ReviewerQualification` |
| `listReviewerQualifications` | Q `GET /reviewer-qualifications` | `reviewer.manage` | `Filter` → `Page<ReviewerQualification>` |
| `evaluateApplicability` | Q or C `POST /assessments/evaluate` | `assess` | `AssessmentInput` with `persist: false` → `Assessment`; `Write<AssessmentInput & {persist: true}>` → `LegalCommandResult<Assessment>` |
| `getAssessment` / `listAssessments` | Q `GET /assessments/:id`, `GET /assessments` | `assessment.read` | `ById` / `Filter` → `Assessment` / `Page<Assessment>` |
| `getQualifiedConstraints` | Q `POST /constraints/query` | `assess` | `ConstraintQuery` → `QualifiedConstraint` |
| `registerObligation` | C `POST /obligations` | `obligation.manage` | `{assessmentRef, dutyKey, periodKey}` → `Obligation` |
| `reassessRequirements` | C `POST /reassessments` | `obligation.manage` | `{ruleRef?, sourceRef?, subjectRefs?}` → `WorkItem` |
| `listObligations` / `getObligation` | Q `GET /obligations`, `GET /obligations/:id` | `obligation.read` | `Filter` / `ById` → `Page<Obligation>` / `Obligation` |
| `assignObligation` | C `POST /obligations/:id/assign` | `obligation.manage` | `{id, accountableOwnerRef, targetAt?}` (never later than `dueAt`) → `Obligation` |
| `closeObligation` | C `POST /obligations/:id/close` | `obligation.manage` | `{id, disposition: 'fulfilled'\|'withdrawn'\|'not-applicable', basisRef}` → `Obligation` |
| `mapControl` / `reviseControl` | C `POST /controls`, `POST /controls/:id/revisions` | `control.manage` | `ControlInput` / `ControlInput & {id}` → `ControlRequirement` |
| `listControls` / `getControl` | Q `GET /controls`, `GET /controls/:id` | `control.read` | `Filter` / `ById` → `Page<ControlRequirement>` / `ControlRequirement` |
| `recordControlReceipt` | C `POST /receipts/control` | `receipt.submit` | `ReceiptInput & {appliedDecisionRef}` → `ReceiptState` |
| `recordFilingOutcome` | C `POST /receipts/filing` | `receipt.submit` | `ReceiptInput` → `ReceiptState` |
| `requestHold` | C `POST /holds` | `hold.request` | `HoldInput` → `LegalHold` |
| `listHolds` / `getHold` | Q `GET /holds`, `GET /holds/:id` | `hold.read` | `Filter & {target?: LegalRef}` / `ById` → `Page<LegalHold>` / `LegalHold` |
| `reviewHold` | C `POST /holds/:id/review` | `hold.decide` | `{id, decision: 'authorise'\|'refuse'\|'continue'\|'withdraw', approvalRefs}` → `LegalHold` |
| `releaseHold` | C `POST /holds/:id/release` | `hold.decide` | `{id, approvalRefs, basisRef}` → `LegalHold` |
| `reserveDisposition` | C `POST /disposition-reservations` | `privacy.coordinate` | `DispositionBinding` → `Reservation` |
| `admitDisposition` / `cancelDisposition` | C `POST /disposition-reservations/:id/admit`, `/cancel` | `privacy.coordinate` | `{id, binding}` → `Reservation` |
| `recordDispositionReceipt` | C `POST /receipts/disposition` | `receipt.submit` | `{id, binding, outcome: 'committed'\|'refused'\|'unknown', evidenceRef?}` → `ReceiptState` |
| `recordHoldReceipt` | C `POST /receipts/hold` | `receipt.submit` | `ReceiptInput` (`targetRef` = hold, `action` = `preserve` or `release`) → `ReceiptState` |
| `submitException` | C `POST /improvements` | `improvement.manage` | `ImprovementInput` → `Improvement` |
| `recordCorrectiveOutcome` | C `POST /improvements/:id/outcomes` | `improvement.manage` | `{id, receipt: ReceiptInput}` → `Improvement` |
| `verifyEffectiveness` | C `POST /improvements/:id/verify` | `review.decide` | `{id, result: 'effective'\|'ineffective', evidenceRefs}` → `Improvement` |
| `listImprovements` | Q `GET /improvements` | `improvement.read` | `Filter` → `Page<Improvement>` |
| `recordManagementReview` | C `POST /management-reviews` | `improvement.manage` | `ManagementReviewInput` → `ManagementReview` |
| `getPolicyControlMap` | Q `GET /control-map` | `control.read` | `Filter & {cutOff?}` → `Page<MapRow>` |
| `getMapHistory` | Q `GET /control-map/:id/history` | `control.read` | `ById` → `Page<MapRow>` |
| `listCoverageGaps` | Q `GET /coverage/gaps` | `control.read` | `Filter` → `Page<CoverageGap>` |
| `queryReportSource` | Q `POST /reports/query` | `report.read` | `{cutOff, measures: Measure[], dimensions?, filters?}` → `ReportSnapshot` |
| `exportSnapshot` | C `POST /exports` | `export` | `{format: 'json'\|'csv', dataset: Dataset, filters?, cutOff}` → `ExportResult` |
| `getExport` | Q `GET /exports/:id` | `export` | `ById` → `ExportResult` (authority rechecked) |
| `importSourceCandidates` | C `POST /imports` | `source.propose` | `ImportManifest` → `{results: ImportOutcome[]}` |
| `listWork` / `getWork` | Q `GET /work`, `GET /work/:id` | `operations.read` | `Filter & {kind?}` / `ById` → `Page<WorkItem>` / `WorkItem` |
| `executeDueAssessment` / `reconcileWork` | C `POST /work/execute`, `/work/reconcile` | `operations.manage` | `{kind, limit?}` / `{id}` → `{processed, failed, remaining}` or `WorkItem` |
| `cancelWork` / `retryWork` | C `POST /work/:id/cancel`, `/retry` | `operations.manage` | `{id}` → `WorkItem` |
| `getCommandOutcome` | Q `GET /commands/:id` | The original operation's | `{id: operationKey}` → `{state: 'committed'\|'rejected'\|'pending'\|'unknown', operation: OperationName, receipt?: LegalRef, code?: ErrorCode}` |
| `discoverOwnedInformation` | Q `POST /privacy/discovery` | `privacy.coordinate` | `{instructionRef, subjectRefs}` → `Page<{ref: LegalRef, recordClass: RecordClass, restrictions: Code[]}>` |
| `applyDisposition` | C `POST /privacy/disposition` | `privacy.coordinate` | `{instructionRef, action: 'export'\|'correct'\|'restrict'\|'erase', refs, dispositionAuthorityRef}` → `{results: {ref, result: 'applied'\|'held'\|'refused'\|'unknown'}[]}` |
| `proposeOperatingProfile` | C `POST /operating-profiles` | `settings.manage` | `OperatingProfileInput` → `OperatingProfile` |
| `getOperatingProfile` | Q `GET /operating-profiles/:id` | `settings.manage` | `ById` → `OperatingProfile` |
| `activateOperatingProfile` | C `POST /operating-profiles/:id/activate` | `settings.manage` | `{id, approvalRefs, effectiveAt}` → `OperatingProfile` |
| `getHealth` | Q `GET /health` | `operations.read` | `{}` → `Health` |
| `listPublicSources` | Q `GET /public/sources` | None; public disclosure policy | `{jurisdiction?, limit?, cursor?}` → `Page<PublicSource>` |
| `describePublicCoverage` | Q `GET /public/coverage` | None; public disclosure policy | `{jurisdiction?}` → `Page<{jurisdiction, activity, status: CoverageStatus, verifiedAt, limitations: Code[]}>` |

```ts
type CoverageGap = { jurisdiction: Jurisdiction; activity: Code; operation?: Code; status: CoverageStatus; reason: Code }
type MapRow = { obligationRef: LegalRef; controlRef: LegalRef | null; controlOwner: string | null; evidenceRefs: LegalRef[]
  state: ControlState; qualification: 'complete' | 'partial' | 'not-assessed' | 'stale' | 'conflicting' | 'unavailable' | 'unknown' }
type Measure = 'assessed-scope' | 'outstanding-obligations' | 'overdue-obligations' | 'unassigned-obligations' | 'review-lag'
  | 'control-states' | 'unresolved-conflicts' | 'expired-evidence' | 'hold-enforcement-lag' | 'incomplete-receipts' | 'recurring-deficiencies' | 'corrective-actions'
type ReportSnapshot = { cutOff: Instant; sourceRevision: string; completeness: 'complete' | 'partial' | 'unknown'; coverage: CoverageStatus
  rows: { measure: Measure; dimensions: Record<Code, string>; numerator: number | null; denominator: number | null; missing: number | null }[] }
type Dataset = 'sources' | 'coverage' | 'assessments' | 'obligations' | 'controls' | 'holds' | 'improvements' | 'control-map'
type ExportResult = { id: string; state: 'ready' | 'pending' | 'failed' | 'expired'; format: 'json' | 'csv'; expiresAt: Instant
  manifest?: { schemaVersion: 1; scope: LegalScope; cutOff: Instant; observedAt: Instant; sourceRevisions: string; coverage: CoverageStatus; rows: number; limitations: Code[]; digest: Digest }
  content?: string }
type ImportManifest = { format: 'legal-compliance.sources'; formatVersion: 1; candidates: (SourceInput & { externalKey: string })[] }   // 1–100
type ImportOutcome = { externalKey: string; status: 'accepted' | 'rejected' | 'duplicate' | 'unknown'; ref?: LegalRef; code?: ErrorCode }
type WorkItem = { id: string; revision: Revision; kind: WorkKind; targetRef: LegalRef; inputRevision: Revision; dueAt: Instant
  state: 'pending' | 'running' | 'retry-wait' | 'completed' | 'cancelled' | 'quarantined'; attempt: number; leaseUntil?: Instant; nextAttemptAt?: Instant; checkpoint?: string; resultRef?: LegalRef; lastErrorCode?: ErrorCode }
type WorkKind = 'source-currency' | 'activation' | 'withdrawal' | 'reassessment' | 'obligation-deadline' | 'hold-review' | 'control-review' | 'receipt-reconciliation' | 'export' | 'disposition'
type Health = { readiness: Readiness; backlog: number; oldestDueLagSeconds: number; holdGaps: number; auditReceiptLag: number; outboxBacklog: number; lastSuccessfulRun?: Instant }
type PublicSource = { officialIdentifier: string; authority: string; title: Text; category: SourceCategory; jurisdiction: Jurisdiction[]; officialURI: string; status: SourceStatus; updatedAt: Instant }
```

Exports: synchronous up to `exportRowLimit` rows or `exportBytes`; larger requests become jobs up to 100,000 rows or 100 MiB, beyond which the caller must narrow the scope. Results expire within 24 hours. CSV is UTF-8 with escaped values and formula-injection protection. Release intent is recorded before content is returned; it does not prove download. OSCAL and DMN interchange are not part of contract version 1 and are refused `unsupported-format`; adding them later is additive.

### Worker operations

Server only; no HTTP route. The caller is a verified workload resolved by `resolveProducer`.

```ts
interface LegalWorkerOperations<E> {
  requalifyFromEvent(worker: E, input: { eventId: string; schemaVersion: number; source: LegalRef; revision: string; occurredAt: Instant }): Promise<{ status: 'applied' | 'duplicate' | 'stale' | 'quarantined' }>          // facts.contribute
  acceptFactContribution(worker: E, input: { eventId: string; subjectRef: LegalRef; facts: FactEvidence[] }): Promise<{ status: 'applied' | 'duplicate' | 'rejected' }>   // facts.contribute
  claimCommittedEvents(worker: E, input: { limit?: number }): Promise<{ claimId: string; event: LegalEvent; leaseUntil: Instant }[]>   // events.relay
  acknowledgeEventHandoff(worker: E, input: { claimId: string; eventId: string; status: 'accepted' | 'rejected' | 'unknown' }): Promise<{ status: 'recorded' | 'unknown' }>
  claimAuditAssertions(worker: E, input: { limit?: number }): Promise<{ claimId: string; assertion: LegalAuditAssertion; scope: LegalScope; leaseUntil: Instant }[]>   // audit.relay
  recordAuditReceipt(worker: E, input: { claimId: string; sourceEventId: string; status: 'accepted' | 'pending' | 'rejected' | 'uncertain' | 'unavailable'; evidenceId?: string }): Promise<{ status: 'recorded' | 'unknown' }>
}
```

Only `accepted` with a matching `sourceEventId` and non-empty `evidenceId` checkpoints an assertion. A transport acknowledgement is never custody.

### HTTP and client

```ts
function createLegalComplianceHttpHandler<E extends { request: Request }>(input: {
  legal: LegalCompliance<E>; baseUrl: string; guard(event: E): MaybePromise<void>    // throws to refuse session, origin, CSRF or rate
}): (event: E) => Promise<Response>
function createLegalComplianceClient(input: { baseUrl: string; fetch?: typeof fetch; headers?: () => MaybePromise<Record<string, string>> }): LegalComplianceClient
type LegalComplianceClient = { [K in keyof LegalOperations<unknown>]: (request: Parameters<LegalOperations<unknown>[K]>[1], options?: { signal?: AbortSignal }) => ReturnType<LegalOperations<unknown>[K]> }
```

`LegalOperations<E>` has one method per row of the operations table, with the listed request and value. `GET` members are query parameters holding only codes, identifiers, instants, limits and cursors; anything else uses `POST`. A command body is the `Write` object; `:id` must equal `input.id` or `id`. Requests are `application/json`, at most 256 KiB; responses send `Cache-Control: no-store` except the public endpoints (at most 60 seconds).

| Status | Meaning |
|---|---|
| 200 | Read, or a confirmed or replayed command; includes qualified `unknown` and `restricted` domain answers |
| 201 | Confirmed creation |
| 202 | Durably accepted deferred or pending work |
| 400 / 422 | `invalid` input / valid but unsupported input |
| 401 / 403 / 404 | Unauthenticated / forbidden / absent or not disclosable |
| 409 | Revision, idempotency, receipt or state conflict |
| 429 / 503 | Capacity, with `Retry-After` / mandatory dependency unavailable or outcome uncertain |

Success bodies are `{ contractVersion: 1, result }`; failures are RFC 9457 problem details carrying the normalised `code`, `category`, `messageKey` and `retry`. A timeout or lost response never implies that a command failed: use `getCommandOutcome`. HTTP and typed calls apply identical checks. There is no generic, bulk-approval or bulk-release endpoint and no anonymous write.

### Consistency, idempotency and recovery

- The change, its immutable revision, accountable assertion, command record and outbox entries commit in one local transaction, or nothing does.
- Same `operationKey`, actor, scope and content returns the original outcome after current authority is rechecked (`replayed: true`); different content is `idempotency-conflict`. A key is never reused after disposition.
- A stale `expectedRevision` is `revision-conflict` with `currentRevision`; nothing is partly applied.
- Reads are side-effect free apart from required access evidence. Pages share one `cutOff`; cursors are opaque, bound to caller, scope, filters and order, and expire within 15 minutes.
- An interactive request that cannot finish within `interactiveTimeoutMs` returns `unavailable` or durable work acceptance. An aborted `signal` stops uncommitted work only.
- Due work: batches of at most 100, one fenced execution per work identity, lease 60 seconds, at most 5 attempts with exponential backoff from 30 seconds to 30 minutes, then `quarantined`. Missed work runs at the next opportunity keeping its original due time. Hold alerts precede bulk reassessment.
- Caching covers only immutable approved rules and non-authoritative derived results, keyed by installation, scope, purpose, disclosure and revisions, for at most 60 seconds and never past validity. Permits, reviewer authority, dossiers and disposal clearance are never cached.
- After restore, consequential decisions are refused until access, sources, holds, dispositions, command identities, receipts and outbox checkpoints reconcile; old leases are fenced; erased data and revoked authority are not revived. Target recovery point 15 minutes, recovery time 4 hours.

### Events

```ts
type LegalEventType = `legal-compliance.${string}`       // exactly the event types listed below
interface LegalEvent {
  schemaVersion: 1; source: 'legal-compliance'; eventId: string; type: LegalEventType
  installationId: string; scope: LegalScope; resource: LegalRef; revision: Revision
  occurredAt: Instant; effectiveAt?: Instant; actorRef?: LegalRef; operation: OperationName
  outcome: 'committed' | 'refused' | 'unknown'; correlationId?: string; causationId?: string
  data: Readonly<Record<string, string | number | boolean | null>>; refs: LegalRef[]
}
```

| Type (prefix `legal-compliance.`) | `data` members |
|---|---|
| `source.proposed`, `source.changed`, `source.withdrawn` | `status` |
| `interpretation.approved`, `.activated`, `.withdrawn` | `state`, `effectiveAt` |
| `assessment.requalified`, `coverage.changed` | `activity`, `operation`, `status`, `validUntil` |
| `obligation.created`, `.changed`, `.overdue` | `state`, `dueAt` |
| `control.mapped`, `.receipt-recorded`, `.effectiveness-changed` | `state` |
| `hold.authorised`, `.effective`, `.review-due`, `.released`, `.enforcement-changed` | `state`, `restrictive`, `reviewBy`, `enforcement` |
| `review.requested`, `.decided`, `.reopened` | `state`, `nextAction` |
| `improvement.opened`, `.changed`, `.resolved` | `state`, `dueAt` |
| `management-review.recorded` | `nextReviewAt` |
| `disposition.reserved`, `.admitted`, `.cancelled`, `.completed` | `state`, `expiresAt` |
| `export.release-intended` | `dataset`, `rows` |

Events carry no legal text, fact values or personal detail and confer no authority. Delivery is at least once; consumers de-duplicate by `eventId`, order by resource `revision` and re-query before acting. Unknown schema or producer is quarantined on input.

```ts
function createLegalComplianceEventOutbox<E>(input: { legal: LegalCompliance<E>; worker: E }): { claim(): Promise<{ claimId: string; event: LegalEvent } | null>; checkpoint(claimId: string, status: 'accepted' | 'rejected' | 'unknown'): Promise<{ status: 'recorded' | 'unknown' }> }
function createLegalComplianceAuditOutbox<E>(input: { legal: LegalCompliance<E>; worker: E; resolveEvent(scope: LegalScope): Promise<E | null> }): {
  claim(): Promise<{ claimId: string; event: E; assertion: LegalAuditAssertion } | null>
  checkpoint(claimId: string, receipt: { status: 'accepted'; sourceEventId: string; evidenceId: string }): Promise<{ status: 'recorded' | 'unknown' }> }
```

The audit outbox satisfies Audit's published `SourceOutbox` for `createAuditRelay`. Hand-off through Message Queue is bound by the host; a failed relay leaves entries pending and emits no further event.

### Accountability and diagnostics

```ts
interface LegalAuditAssertion {
  schemaVersion: 1; sourceEventId: string; type: string; version: 1; action: string
  target: { owner: 'legal-compliance'; type: string; id: string; revision: string }
  outcome: 'attempted' | 'denied' | 'authorised' | 'committed' | 'failed' | 'unconfirmed' | 'pending'
  occurrenceTime: Instant; observationTime: Instant; effectiveTime?: Instant; correlationId?: string; causationId?: string
  facts?: Record<string, string | number | boolean>      // policy and procedure revisions, approved reason class
}
type AuditType = string   // an assertion type: every event type above, plus the list below
```

Additional types, prefix `legal-compliance.`: `assessment.consequential`, `review.assigned`, `review.evidence-requested`, `review.appealed`, `reviewer.qualification-changed`, `hold.requested`, `hold.refused`, `obligation.assigned`, `obligation.closed`, `control.receipt-rejected`, `improvement.verified`, `settings.applied`, `access.denied-significant`, `dossier.accessed-sensitive`, `export.requested`, `export.refused`, `disposition.requested`, `disposition.refused`, `work.controlled`, `recovery.reconciled`. The host registers one Audit definition per type under source `legal-compliance`, version 1, mapping facts only to names declared there.

A material commit without its durable local assertion is refused. Where the operating profile requires prior custody for a type, the operation is refused `evidence-unavailable` until `audit.submit` answers `accepted`; otherwise it commits with `custody: 'pending'`. Lawful emergency preservation is never delayed by diagnostics.

Diagnostics use codes `legal-compliance.<name>`: `source-validation-rejected`, `rule-validation-rejected`, `dependency-unavailable`, `authority-unavailable`, `work-retry`, `work-quarantined`, `lease-expired`, `receipt-conflict`, `reconciliation-gap`, `deadline-overdue`, `cache-degraded`, `capacity-limited`, `migration-failed`, `recovery-incomplete`, `evidence-relay-failed`, `service-ready`, `service-stopping`.

```ts
interface LegalDiagnostic { code: string; severity: 'info' | 'warning' | 'error' | 'critical'; component: Code; operation?: OperationName
  observedAt: Instant; outcome?: Code; durationMs?: number; correlationId?: string; workId?: string; dependency?: Code }
```

Never include dossier content, fact values, identities beyond opaque references, provider text, tokens or stacks.

### Errors

Catalogue schema 1, source `legal-compliance`, revision `"1"`; `code` = `messageKey` = `legal-compliance.<suffix>`. `type ErrorCode` is the union of those codes.

| Suffixes | Category, HTTP | Outcome and recovery |
|---|---|---|
| `invalid-input`, `invalid-scope`, `invalid-time`, `invalid-rule`, `rule-limit` | `invalid`, 400 | Rejected; correct the request |
| `unsupported-rule-language`, `unsupported-format` | `invalid`, 422 | Rejected; use a supported version |
| `source-unverified`, `coverage-unqualified`, `fact-missing`, `fact-stale`, `fact-disputed`, `legal-conflict`, `authority-unverified` | `conflict`, 409 | Not qualified; acquire evidence or review |
| `reviewer-ineligible`, `independence-required`, `procedure-incomplete`, `hold-restricted`, `disposition-restricted` | `forbidden`, 403 | Rejected; lawful evidence or approval required |
| `unauthenticated`, `step-up-required` | `unauthenticated`, 401 | Establish assurance, then retry |
| `forbidden`, `scope-denied` | `forbidden`, 403 | No retry without new authority |
| `not-found` | `not_found`, 404 | Absent or not disclosable |
| `revision-conflict`, `idempotency-conflict`, `receipt-conflict`, `invalid-transition` | `conflict`, 409 | Not committed; read and reconcile |
| `capacity-exceeded` | `throttled`, 429 | Retry after the stated delay |
| `dependency-unavailable`, `time-unavailable`, `persistence-unavailable`, `evidence-unavailable`, `policy-unavailable`, `source-unavailable`, `lease-lost` | `unavailable`, 503 | Not committed or uncertain; retrieve the outcome before retry |
| `outcome-uncertain`, `reconciliation-required` | `unavailable`, 503 | Uncertain; reconcile before retry |
| `internal`, `incompatible-contract` | `internal`, 500 | Operator investigation |

Protected resources that the caller may not see answer `not-found`, not `forbidden`. A qualified legal answer (unknown, unsupported, restricted, partial enforcement, `receipt-unconfirmed`) is a result, not an error. Messages take only approved codes, safe field names and bounded counts.

### Search, report, privacy and help contributions

Search receives only public source-catalogue metadata and explicitly authorised private projections (reference, scope, revision, locale, classification, title, jurisdiction, state) with withdrawal; never privileged advice, reviewer identities or case evidence. Every result and link is reauthorised. Without Search, use exact retrieval, the `Filter` members and paging. Reporting consumes `queryReportSource` and owns cross-domain aggregation. Privacy consumes `discoverOwnedInformation` and `applyDisposition`; holds and qualified retention restrict only the incompatible disposal. Notifications consumes events and owns delivery.

## Published consumer facets

These three sections are the surface published as `1.0.0-target`. Their names, signatures and behaviour are unchanged. They are projections of the native operations, obtained with `legal.facets(resolveEvent)`; `resolveEvent` returns the trusted event for a context, and a context whose scope or actor differs from what the ports resolve is refused.

Later additive bindings are specified at the end of this document: [Storage](#storage-disposal-and-hold-qualification-files-2), [Policy](#policy-custodian-binding-compatibility-1), [Scheduler](#scheduler-target-binding) and [Privacy](#privacy-legal-qualification-binding-target-additive). The same `facets` result carries the Scheduler and `privacy` members.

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

## Facet projection rules

| Facet member | Native behaviour |
|---|---|
| `getQualifiedConstraints` | Native `getQualifiedConstraints` with `subjectRef` = `subject`, `action`, `at`, `evidence`; value is `Constraint` (the listed members of `QualifiedConstraint`, plus the optional additions below). Status `verified` with `result: 'unknown'` when evaluation completed but is indeterminate; `unknown` or `unavailable` when it could not be established. Both block |
| `qualifyTransportConstraint` | The same evaluation for `binding.target` and `action`. `permitted`, `restricted` and `not-applicable` map unchanged; indeterminate is `unknown`. `obligations` are the applicable requirement references |
| `reserveDisposition`, `admitDisposition`, `cancelDisposition`, `recordDispositionReceipt` | The native operations of the same names; `dispositionAuthority`, `constraintRevision`, `targetRevision`, `fenceId`, `action` and `requestId` carry unchanged. A repeated identical call returns the same reservation. `rejected` hold or authority results are `restricted`; a `rejected` receipt is `gap` |

A facet `Scope` is `LegalScope` kind `tenant`; a `TransportScope` of kind `installation` is kind `installation`. A facet `Ref` and `TransportRef` are `LegalRef` without `kind`, added by the facet. Members of `Constraint` beyond its declared type (`restrictionCodes`, `holdActive`, `retentionBounds`, `requirements`, `reasons`, `limitations`) are optional additions; consumers and substitutes written for `1.0.0-target` remain valid.

## Adapting consumer ports

Consumers publish their own receiving ports. The host adapts them from these operations; the adapter maps vocabulary only, decides nothing and passes every failure through. A positive answer is produced only from a current `permitted` or `not-applicable`.

| Consumer port | Source operation | Mapping |
|---|---|---|
| Booking `legalCompliance.qualify` | `getQualifiedConstraints` | `permitted: true` only for `permitted` or `not-applicable` with no hold on the operation; `validDuring`, `validUntil`, `sourceRevision` from the constraint; otherwise refused or unknown |
| Accounting `LegalQualificationPort.qualify` | `getQualifiedConstraints` (`action` = `subject`) | `permitted` → `qualified`; `restricted` → `refused`; `not-applicable`; `unknown`. `ruleRef`, `ruleVersion` from `ruleRefs`; `constraints` = `restrictionCodes` |
| Reporting `ConstraintPort.constraints` | `getQualifiedConstraints` | Same result vocabulary; `validUntil` = `effective.end` |
| Billing `qualified-constraint`, `hold-instruction` | `getQualifiedConstraints`, `listHolds` | `permitted`/`not-applicable` → `allowed`; hold → `held`; otherwise `forbidden`. `procedureRequired`, `noticeRequired`, `evidenceTier` from `requirements`; hold events become `DispositionInstruction` `hold` or `release` |
| Billing `privacy-custodian`, subscription custodians | `recordControlReceipt`, `recordHoldReceipt` | Custodian reports its actual outcome |
| Configuration `ConfigurationConstraintPort.check` | `getQualifiedConstraints` (`action` = `disclose`, `change` or `dispose`) | `allowed` only for `permitted`/`not-applicable`; `holds`, `requirements` → `assurance`; `retentionBounds` → minimum and maximum days; otherwise `'unavailable'` |
| Location `LegalCompliancePort.qualify`, Asset `constraints` | `getQualifiedConstraints` | `allow`, `deny` or `not-applicable` with `hold`, `retainUntil`; `unknown` is a provider failure |
| Message Queue `qualifyLegal`, `MqLegalDisposition` | Transport facet | Convert `MqScope` to `TransportScope` |
| Authentication legal-hold port, Profile and other custodians | `listHolds`, hold events, `recordHoldReceipt` | Restrictive holds on the exact target block disposal; unavailability refuses it |
| Audit `admit` (other sources) | `getQualifiedConstraints` | Refuse admission on `restricted` or `unknown` where policy requires qualification. Never bound for source `legal-compliance` |
| Consumers naming `rule-qualification` | `describeCoverage`, `getInterpretation`, `evaluateApplicability` | Read qualified coverage and rule revisions; never copy rules |

Where a consumer's port cannot be produced losslessly from these operations, that is a cross-contract reconciliation item, not a licence to weaken the answer.

## Permissions

Each is a distinct grant. Every permission is denied unless the current decision allows it; read rights give no write, review, export or disclosure rights. A role title, parent tenancy, group membership, creator reference, credential or infrastructure access grants nothing. `legalPermissions[p]` is `{ name, resourceType, risk, effect }`; `name` replaces the last dot with a colon (`assess` → `legal-compliance:assess`).

| Permission (prefix `legal-compliance.`) | Registration name | Risk, effect | Extra assurance |
|---|---|---|---|
| `coverage.read` | `legal-compliance.coverage:read` | low, view | |
| `source.read` | `legal-compliance.source:read` | low, view | |
| `source.propose` | `legal-compliance.source:propose` | medium, change | |
| `rule.read` | `legal-compliance.rule:read` | medium, view | |
| `rule.propose` | `legal-compliance.rule:propose` | high, change | |
| `rule.activate` | `legal-compliance.rule:activate` | critical, change | Step-up |
| `review.request` | `legal-compliance.review:request` | medium, change | |
| `review.read` | `legal-compliance.review:read` | high, view | |
| `review.assign` | `legal-compliance.review:assign` | high, change | |
| `review.contribute` | `legal-compliance.review:contribute` | medium, change | |
| `review.decide` | `legal-compliance.review:decide` | critical, change | Step-up and current reviewer qualification |
| `reviewer.manage` | `legal-compliance.reviewer:manage` | critical, change | Step-up |
| `assess` | `legal-compliance:assess` | medium, view (change when persisted) | |
| `assessment.read` | `legal-compliance.assessment:read` | high, view | |
| `obligation.read` | `legal-compliance.obligation:read` | medium, view | |
| `obligation.manage` | `legal-compliance.obligation:manage` | high, change | |
| `control.read` | `legal-compliance.control:read` | medium, view | |
| `control.manage` | `legal-compliance.control:manage` | high, change | |
| `receipt.submit` | `legal-compliance.receipt:submit` | high, change | Verified producer, own actions only |
| `hold.request` | `legal-compliance.hold:request` | high, change | |
| `hold.read` | `legal-compliance.hold:read` | high, view | |
| `hold.decide` | `legal-compliance.hold:decide` | critical, change | Step-up and reviewer qualification |
| `improvement.read` | `legal-compliance.improvement:read` | medium, view | |
| `improvement.manage` | `legal-compliance.improvement:manage` | high, change | |
| `report.read` | `legal-compliance.report:read` | high, view | |
| `export` | `legal-compliance:export` | critical, view | Step-up for restricted content |
| `privacy.coordinate` | `legal-compliance.privacy:coordinate` | critical, change | Workload or step-up |
| `operations.read` | `legal-compliance.operations:read` | medium, view | |
| `operations.manage` | `legal-compliance.operations:manage` | high, change | |
| `events.relay` | `legal-compliance.events:relay` | high, service | Workload only |
| `audit.relay` | `legal-compliance.audit:relay` | high, service | Workload only |
| `facts.contribute` | `legal-compliance.facts:contribute` | high, service | Verified source only |
| `search.contribute` | `legal-compliance.search:contribute` | medium, service | Workload only |
| `settings.manage` | `legal-compliance.settings:manage` | critical, change | Step-up |

*Step-up* is current phishing-resistant authentication within 300 seconds, or a stricter decision requirement; failure is `step-up-required`. Independent second review is a different eligible person, never a second sign-in. Unattended work uses a narrowly scoped workload identity and never manufactures human assurance. Lists, counts, cursors, totals and links never reveal inaccessible records. Installation operators see service health and aggregate counters only. External counsel receives a narrow review grant, not membership. A commercial entitlement may limit service availability but never disables a legal duty, authorises processing or releases preservation. Authorisation is rechecked on every operation and result retrieval; decisions are not cached.

## Screens

Optional. Headless operation is complete without them. Disable by omitting the Nuxt layer or set `legalCompliance: { presentation: false }`; `legalCompliance.pages.enabled: false` keeps components only; `legalCompliance.pages.paths` moves pages. Default base path `/legal-compliance`; one navigation entry, Compliance → Legal Compliance.

```ts
export default defineNuxtConfig({ extends: ['@nuxt-layers/ui', '@nuxt-layers/theme-manager', '@nuxt-layers/legal-compliance/nuxt'] })
```

| Page | Component | Shows and does | Permissions |
|---|---|---|---|
| `/` | `LegalOverview` | Coverage, overdue and unassigned duties, hold gaps, review queue, freshness | `coverage.read`, `obligation.read`, `hold.read`, `review.read`, as applicable |
| `/coverage` | `LegalCoverage` | Activity and jurisdiction facts, supported and excluded operations, evaluate, request review | `coverage.read`, `assess`, `review.request` |
| `/sources` | `LegalSources` | Filter, provenance and versions, propose, import, amend | `source.read`, `source.propose` |
| `/interpretations` | `LegalInterpretations` | Compare sources and dates, fact catalogue, rule editor, validate, simulate, activate, withdraw | `rule.read`, `rule.propose`, `rule.activate`, `review.*` as applicable |
| `/reviews` | `LegalReviewWorklist` | Cases, risk, deadlines, assignment, evidence, decision, sign-off, appeal | `review.read`, `.request`, `.assign`, `.contribute`, `.decide` |
| `/reviewers` | `LegalReviewers` | Competence, mandate, expiry, conflicts, revocation | `reviewer.manage` |
| `/obligations` | `LegalObligations` | Duty, owner, jurisdiction, due, evidence, submitted versus fulfilled, assign, close | `obligation.read`, `.manage`; `receipt.submit` for an authorised source only |
| `/controls` | `LegalControlMap` | Obligation → control → owner → evidence table with history and gaps; optional equivalent graph; read-only map | `control.read`, `.manage`; the map is read-only |
| `/holds` | `LegalHolds` | Target, authority, legal state and per-custodian enforcement, request, review, release | `hold.read`, `.request`, `.decide` |
| `/improvements` | `LegalImprovements` | Deficiencies, risk, corrective outcome, verification, management review | `improvement.read`, `.manage`, `review.decide` |
| `/reports` | `LegalReports` | As-of and known-at measures, coverage, preview, bounded export | `assessment.read`, `report.read`, `export` |
| `/operations` | `LegalOperations` | Readiness, due work, receipt lag, quarantine, retry, reconcile, cancel | `operations.read`, `.manage` |
| `/settings` | `LegalSettings` | Effective values, origin, revision; operating profile selection | `settings.manage` and Configuration authority |

Every component takes `client: LegalComplianceClient`, `selection: ScopeSelection`, `purpose: Code` and optional `locale`, `timeZone`; emits `navigate` `{ page: string; id?: string }` and `scope-change` `ScopeSelection`; exposes no slots. `LegalConditionPanel` is the embeddable contextual panel: props `client`, `purpose`, `query: ConstraintQuery`, `reviewHref?`; emits `change` with the `QueryResult<QualifiedConstraint>`. It shows reason, validity, required action and review link, never privileged content, and is not a permit.

Screens call only these operations, use Theme Manager vocabulary and UI components, meet WCAG 2.2 AA and keep legal source language distinct from translation. They distinguish loading, empty within assessed scope, denied, not assessed, partial, stale, conflict, unavailable, successful, failed and uncertain, without relying on colour. High-consequence actions need explicit confirmation of scope, revision, reason, requirements and effect. Drafts are held in memory only and cleared on context change. A stale revision shows a comparison and is never resubmitted automatically.

Message namespace `legal-compliance`; families `screen.*`, `field.*`, `action.*`, `status.*`, `validation.*`, `error.*`, `reason.*`, `confirmation.*`, `help.*`; complete `en-GB` initial and fallback. Help topics, prefix `legal-compliance.`: `overview`, `coverage`, `source-curation`, `rule-validation`, `assessment`, `reviewer-competence`, `review-and-appeal`, `obligations`, `control-evidence`, `policy-map`, `holds-and-release`, `privacy-and-retention`, `improvement`, `reports-and-export`, `operations-and-recovery`, `settings`, `integration-and-errors`.

## Headless surface

Any screen built by a host must: call the same operations and never infer a decision client-side; show `unknown`, `unsupported`, `limited`, `stale`, partial enforcement and `receipt-unconfirmed` as such; keep submission, evidence, effectiveness and external acceptance distinct; keep hold legal state distinct from custodian enforcement; show operation identity and retrieve outcomes for pending or uncertain commands; and never offer a "compliant" badge or score.

## You will hit this

- No operating profile: consequential operations refuse `policy-unavailable`, even for an administrator.
- No approved interpretation and coverage: every assessment is `unsupported` or `unknown`. The package ships no legal corpus.
- `not-applicable` needs positive current coverage; missing data never produces it.
- A favourable answer expires at `effective.end` and must be re-queried before commitment.
- Activation, decisions, holds, qualification changes and privileged export need step-up within 300 seconds; significant decisions need a second person.
- Disposition reservations last at most 30 seconds and need your own fence first.
- `operationKey` must be kept and reused for retries; a new key after a timeout may duplicate intent.
- `readTime` with quality other than `qualified` refuses decisions, holds and dispositions.
- Your `decide`, time, settings and audit providers must not call Legal Compliance.

## Conformance and compatibility

### Contract substitute

```ts
import { createLegalComplianceSubstitute } from '@nuxt-layers/legal-compliance/testing'
function createLegalComplianceSubstitute<E>(options: Omit<LegalComplianceOptions<E>, 'pool'> & {
  test: true
  faults?: (operation: OperationName) => 'none' | 'unavailable' | 'uncertain-committed' | 'uncertain-not-committed' | 'timeout'
}): LegalCompliance<E> & {
  load(fixture: { interpretations: InterpretationInput[]; facts?: FactDefinitionInput[]; holds?: HoldInput[]; profile?: OperatingProfileInput; scope: LegalScope }): Promise<void>
  reset(): void
}
```

It keeps state in memory and throws unless `test: true` and the runtime is not in production mode. `load` installs synthetic corpus as already approved and marks every answer with limitation `substitute`. It must otherwise reproduce validation and limits; decisions before every protected operation; scope isolation and indistinguishable absence; rule evaluation including three-valued logic and hit policies; every state transition; expiry against the supplied time; idempotency and revision conflicts; hold and reservation ordering; refusal, unknown and degraded paths; events with at-least-once redelivery; error codes and HTTP mapping; and each injected fault. It never claims durability, legal coverage, independent custody or performance, is not a second contract and gives no production bypass. A consumer's own substitute must follow this section.

### Versioning

Semantic versioning of the package; capability contract version 1. Removing or renaming a member, changing its meaning or shape, adding a required input or port, or narrowing accepted input is breaking. Envelope `schemaVersion`, grammar, bundle, decision-contract, export `formatVersion` and error catalogue revision are versioned separately; unknown versions are refused. Approved revisions and historical results keep their meaning across upgrades. Migrations only add. Deprecations are announced here with their replacement before removal. No earlier implementation or release exists, so there is no earlier runtime surface to retain.

### Workload

On a 4 vCPU, 8 GiB service with provisioned PostgreSQL, 100,000 obligations, 10,000 active cases and 10 active tenants: 50 bounded evaluations a second for 15 minutes with p95 ≤200 ms; p95 scoped list ≤500 ms; p95 command ≤1 s excluding human and provider time; 1,000 affected reassessments within 10 minutes. Excess work is refused with retry guidance and hold work keeps priority. These are engineering targets, not legal deadlines.

### Security, privacy and storage obligations

Apply ASVS 5.0 Level 2, and Level 3 for critical actions. Treat sources, rules, demands, advice, facts and provider responses as untrusted: bounded parsing, no execution, provenance and licence checks, replay and self-approval protection. Store minimal references; never source records, credentials or unlicensed text. Data lives only in the PostgreSQL schema `legal_compliance` (the record classes above), with row security, encrypted transport and storage, and application-level protection where classification requires. No cookies or browser persistence. No automatic expiry without an approved schedule; missing disposition authority restricts deletion and raises the conflict, and never authorises unrestricted retention or access. Tenant closure revokes ordinary access, keeps justified records under restricted custodian authority, disposes of the rest with a recorded outcome and leaves no cross-tenant reuse; backups expire under the approved schedule. The implementation publishes `STORAGE-REGISTER.md`.

### Acceptance

A conforming implementation demonstrates, with real PostgreSQL and conforming providers: every operation, HTTP mapping, permission and error; every grammar operator, three-valued logic, hit policy, bound and deterministic replay; two organisations with different facts receiving distinct results without shared dossiers; unreviewed or stale activation refused and history preserved after retroactive change; missing, stale, disputed and hostile input never producing clearance; narrow hold, conflicting disposal, partial enforcement, competing hold and release and fence ordering; submission, evidence, effectiveness and external acceptance kept distinct; duplicate, late and replayed events, missed and interrupted work; isolation across account, personal group, organisation, two tenants, parent tenant, operator and external reviewer, with revocation, step-up and self-approval refusal; JSON and CSV round trip and per-item import receipts; restart and independent restore against the recovery targets; independent audit custody, pending and refusal; the stated workload; composition within 50 lines with no circular calls; a host adapter for each published consumer port; and, when selected, accessible screens, messages and help. Representative legal deployment additionally needs competent qualification evidence. Fixtures and the substitute are not acceptance evidence.

### Outstanding reconciliation

Unpublished providers, depended on through the ports above: a general IAM `resolveCaller`/`decide`, Verification, Workflow, a general Scheduler registration, Search, Integrations connectivity, Localisation and Export. Published consumer ports not yet confirmed by their owners: each row of *Adapting consumer ports*. The Policy, Scheduler and Privacy bindings below are also unconfirmed: the matching types are not yet in those owners' contracts. Consumers that declare a Legal Compliance dependency and publish no receiving type reconcile against this contract when they next change.

## Storage disposal and hold qualification (Files 2)

The existing ConstraintQuery/QualifiedConstraint supplies the required legal projection for Storage, including true installation scope. Query exact source object/resource, owner, operation dispose/restrict/recover, current qualified instant, activity, applicable jurisdiction and current fact evidence. Only permitted or positively established not-applicable with complete current coverage, holdActive false, no conflicting restriction and effective interval covering effect maps to holdOutcome clear; restrictions or active hold map held/blocked, unknown, stale or missing coverage maps unknown. Effective.end bounds validity. Preserve reference, revision, rule/hold refs and applicable retention/requirement evidence; sources translate retentionBounds against qualified reference date, never against guessed dates. DisposalInstruction remains source-owned, must bind same object, operation and current policy revision, validate procedure/evidence and both Privacy and Legal Compliance constraints. Legal Compliance does not order object removal or certify erasure; Storage returns qualified stages; owner reconciles independent backups and restoration exclusions. A release of hold is not disposal authorisation by itself. Prior consumer facets unchanged.

## Policy custodian binding (compatibility 1)

This binding is made by the host: the package exports no Policy type and takes no Policy dependency.

Policy's approved owner boundary includes source-authenticated custodial dispositions, including qualified hold and release. Legal Compliance is the specialist authority, not the owner of Policy's records. Dispatched instructions use Policy's existing applyCustodialInstruction; its input/output shapes are shared as structural target types only:

~~~ts
import type { CustodialInstruction, Disposition as PolicyDisposition, Result } from '@nuxt-layers/policy'
export interface PolicyCustodian<C> {
  applyCustodialInstruction(c:C,input:CustodialInstruction):Promise<Result<PolicyDisposition>>
}
~~~

Map the qualified hold or release to the exact scoped Policy record/revision. instructionId identifies the stable source instruction and revision, issuer identifies the authenticated Legal Compliance source, issuerEvidence is the current qualified decision reference, basis is the scoped hold/disposition authority reference, and expiresAt only caps valid instruction use; it never silently releases an existing hold. Release must identify the original instruction and current authority. Only applied with the matching receipt confirms Policy's local enforcement; restricted, refused and unknown retain a gap. No source legal assertion or browser status overrides local scope, rule, record revision or evidence checks.

For archive/erase involving irreversible disposal, use the existing native reservation/admission/receipt interfaces. Policy supplies its local fence, exact target/revision, constraint revision, dispositionAuthority, action and stable requestId through DispositionBinding; use reserveDisposition, admitDisposition, cancelDisposition and recordDispositionReceipt as specified above. Legal Compliance independently verifies the scope and current constraints; Policy holds its owner-local fence through the admitted action and records the outcome before retrying. A hold/release message is not authority to destroy; expired, superseded, unqualified or intersecting unadmitted reservation refuses destruction. No synchronous reverse call to a Policy mutation, no claim of distributed atomicity. Source authority does not require a reverse package import; the trusted host binds the independently available reservation contract for the selected destructive mode only. Policy native reads/evaluation and non-destructive operations remain independent.

## Scheduler target binding

Extend the existing scope-capable TransportLegalFacet operation semantics to Scheduler, without changing Booking or MQ signatures. Legal's general qualified constraint operation receives exactly the Scheduler subject/resource, current verified installation/tenant and owner group where applicable, action, purpose, policy/source revision, operation identity, qualified time, and required evidence. The same existing version-1 qualification envelope and explicit restrictions/holds/retention/procedure references apply; no fabricated tenant for installation-owned records. A permitted or verified not-applicable result qualifies only the matching legal constraint, not access or procedure; restricted, incomplete, unknown, disputed, stale or held results forbid affected effect or disposition until independently resolved. Caller must enforce all applicable conditions, and retain only permitted references. LegalTask contributions use Scheduler general Contribution, preserve unchanged name/every/run(signal); the owner supplies verified source checks and maps Invocation.signal to run, interprets elapsed ISO duration under Scheduler's bounded syntax, retains owner checkpoints, and classifies definitive technical outcomes. Unknown/ambiguous failure remains unknown. No host domain logic or reverse source query. This is target-only reconciliation.

```ts
interface SchedulerLegalFacet {
  qualifySchedulerConstraint(c:TransportContext,input:TransportBinding & {at:string;authorities:readonly TransportRef[]}):Promise<TransportQualification<{disposition:'permitted'|'restricted'|'not-applicable';holdActive:boolean;holds:readonly TransportRef[];obligations:readonly TransportRef[]}>>
}
```
This target alias projects the same Legal Compliance qualification engine and scope/operation binding as qualifyTransportConstraint; for disposition subject to a reservation use the existing reserve/admit/record disposition lifecycle with exact Scheduler target/action, never treat qualification as permission to bypass a required reservation. All existing public methods remain unchanged.

## Privacy legal qualification binding (target, additive)

The existing qualified-constraint, rule-qualification and hold-instruction contracts provide this server-only projection from the composed Legal Compliance service. The consumer binds the projection to its LegalPort. It uses the same qualified assessment and hold records; no new policy engine or HTTP route. Map scope/controller/activity/operation/jurisdictions/categories/purpose/effective time/recipient and evidence to the actual qualified assessment and constraint query. All inputs must be currently attributed; unknown, obsolete, disputed or incomplete coverage returns unknown, not permissive/non-applicable. Deadline and retention bounds are absolute UTC instants calculated by Legal Compliance from the applicable jurisdiction, trigger and qualified rule (including lawful pauses/extensions); if a required fact is missing refuse qualification. Rule references and exceptions name the actual current legal requirements; a condition does not itself grant IAM or procedure authority. A verified empty hold list is permitted only after complete current coverage of the exact custodian target and disposition. A hold projection contains Legal Compliance's instruction only, not Privacy's owner enforcement state. Release of one hold does not release another. Apply the existing disposition reservation/admit/receipt contract with the actual custodian's fence and restriction ordering for irreversible effect; never infer effect from reservation, due date or absence of response.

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
  export type CopyKind = 'live'|'replica'|'index'|'cache'|'backup'|'processor'
  export type TargetScope = { subject?: SourceRef; subjectClass?: string; activityRef: SourceRef;
    categories: readonly string[]; targets: readonly SourceRef[]; copyKinds: readonly CopyKind[] }
  export type Disposition = 'review'|'retain'|'restrict'|'anonymise'|'erase'
  export type LegalRequest = { controller:SourceRef; activity:SourceRef; operation:string;
    jurisdictions:readonly SourceRef[]; categories:readonly string[]; purpose:string;
    effectiveAt:Instant; evidence:readonly SourceRef[]; target?:TargetScope; recipient?:SourceRef;
  receivedAt?:Instant; triggerAt?:Instant; deadlineChange?:SourceRef }
  export type LegalQualification = { permitted:'permitted'|'restricted'|'not-applicable';
    conditions:readonly SourceRef[]; prohibitions:readonly SourceRef[];
    exceptions:readonly SourceRef[]; procedureRefs:readonly SourceRef[];
    deadline?:Instant; earliestRetention?:Instant; latestRetention?:Instant; reviewAt?:Instant }
  export type QualifiedHold = {ruleRef:SourceRef; ownerRef:SourceRef; targetScope:TargetScope;
    instructionRef:SourceRef; startAt:Instant; reviewAt:Instant; releasedAt?:Instant}
  export interface LegalPort {
    qualify(c:Authority,x:LegalRequest):Promise<ExternalResult<LegalQualification>>
    holds(c:Authority,x:{target:TargetScope; action:Disposition; at:Instant}):
      Promise<ExternalResult<readonly QualifiedHold[]>>
  }
}
```

The composed provider exposes the matching PrivacyBinding interface via its server-only `privacy` facet (or typed binding adapter for direct-source composition). Only authorised registered owner operations are admitted. Provider-specific data and receipts remain provider-owned; mapping must preserve all negative and uncertain outcomes. Independent substitutes assert exact reference/scope/identity, refusal, stale/unknown evidence and idempotency where applicable; production activation requires accepted compatible implementation and evidence.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for core operation. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(4)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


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
export interface ProcessLegalFacet<E> {
  qualifyProcessConstraints(c: ProcessBindingCall<E>, i: { resource: ProcessSourceRef; activity: ProcessSourceRef; operation: string; categories: readonly string[]; at: string }): Promise<ProcessQualification<{ outcome: 'permitted'|'not-applicable'|'restricted'|'held'|'unknown'; constraints: readonly ProcessSourceRef[]; holds: readonly ProcessSourceRef[] }>>
}
```

Use getQualifiedConstraints and current hold qualifications, true controller, activity, jurisdiction, actual resource and scope. No inference of no obligation from empty or stale answer; not-applicable only qualified with complete coverage. Irreversible disposition follows native legal reservation/receipt where required, with exact source fence and qualified holds; never infer erasure or transfer regulatory ownership.
