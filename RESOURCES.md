# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Legal Compliance conceptual design | Ownership, behaviour, interfaces and acceptance | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/legal-compliance/capability-record.md) |
| Legal Compliance descriptor | Interface identifiers and relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/legal-compliance/artefact.json) |
| Message Queue design | Technical-record disposition served by the transport facet | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/message-queue/services-record.md) |
| Information architecture | Canonical public shapes | [information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Capability Standard | Contract, declarations, security and dependencies | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition Standard | Declarative composition | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Engineering standard | Applicable requirements | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Nuxt layer standard | Layer structure | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| TypeScript package standard | Package structure | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| Security standard | Applicable requirements | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | Applicable requirements | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Identity and access standard | Callers, roles and assurance | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Presentation standard | Screens | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| ADR-0001 | Capability repositories | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | Persistence and capability-owned schemas | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0005 | IAM suite | [ADR-0005-iam-suite.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0005-iam-suite.md) |
| ADR-0006 | Data stores and security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0008 | Independent delivery | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless capabilities | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, help and localisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Specialisation and composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0017 | Tenant hierarchy and accountable control | [ADR-0017-tenant-hierarchy-and-accountable-digital-control.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) |
| ADR-0018 | Policy governance and entitlements | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework-independent architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0020 | Cryptographic agility | [ADR-0020-cryptographic-agility-and-long-term-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0020-cryptographic-agility-and-long-term-security.md) |
| ADR-0021 | Machine-assisted development | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Shared information | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Infrastructure

Normative.

| Entry | Governs | Verified reference |
|---|---|---|
| Infrastructure contract | Host-owned resources and UTC assurance | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, contribution text, Git, editor and Node configuration | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Development Tools catalogue | Toolchain versions recorded in `toolchain.json` | [toolchain-catalogue.json](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) |

## Provider contracts reviewed

Informative record of what [CONTRACT.md](CONTRACT.md) was reconciled against. Software dependencies themselves follow ADR-0008.

| Entry | Verified reference |
|---|---|
| authorisation | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| caching | [CONTRACT.md](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md) |
| clock | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| configuration | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| cryptographic | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| error-normalisation | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| iam-integration | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| integrations | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |
| scheduler | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| theme-manager | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| ui | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| uuid-generator | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |

## Consumer contracts reviewed

Informative record of the published consumer expectations checked for compatibility. They do not extend this contract.

| Entry | Verified reference |
|---|---|
| accounting | [CONTRACT.md](https://github.com/nuxt-layers/accounting/blob/master/CONTRACT.md) |
| assessment | [CONTRACT.md](https://github.com/nuxt-layers/assessment/blob/master/CONTRACT.md) |
| asset | [CONTRACT.md](https://github.com/nuxt-layers/asset/blob/master/CONTRACT.md) |
| attendance | [CONTRACT.md](https://github.com/nuxt-layers/attendance/blob/master/CONTRACT.md) |
| authentication | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) |
| billing | [CONTRACT.md](https://github.com/nuxt-layers/billing/blob/master/CONTRACT.md) |
| booking | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md) |
| location | [CONTRACT.md](https://github.com/nuxt-layers/location/blob/master/CONTRACT.md) |
| logging | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| message-queue | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| privacy | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| profile | [CONTRACT.md](https://github.com/nuxt-layers/profile/blob/master/CONTRACT.md) |
| reporting | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| temporal-gateway | [CONTRACT.md](https://github.com/nuxt-layers/temporal-gateway/blob/master/CONTRACT.md) |

## Standards

Normative where [CONTRACT.md](CONTRACT.md) names the format or target; otherwise informative. Editions of ISO 8601, 31000, 37301 and 37302, WCAG 2.2, FIPS 180-4 and DMN 1.6 were checked by web search on 2026-12-23, and OWASP ASVS 5.0.0 was read at its source; the standard texts were not reviewed. The RFC and PostgreSQL entries were not checked. Confirm applicability before relying on any entry. Listing a standard is not a claim of conformity or certification.

| Entry | Used for | Reference |
|---|---|---|
| RFC 8785 | Canonical JSON for commitments | [RFC 8785](https://www.rfc-editor.org/info/rfc8785/) |
| FIPS 180-4 | SHA-256 | [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) |
| RFC 3339 | Instants | [RFC 3339](https://www.rfc-editor.org/info/rfc3339/) |
| ISO 8601 | Durations | [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) |
| RFC 9110 | HTTP semantics | [RFC 9110](https://www.rfc-editor.org/info/rfc9110/) |
| RFC 9457 | Problem details | [RFC 9457](https://www.rfc-editor.org/info/rfc9457/) |
| WCAG 2.2 | Screens at level AA | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
| OWASP ASVS 5.0.0 | Security verification level | [OWASP ASVS 5.0.0](https://github.com/OWASP/ASVS/tree/v5.0.0) |
| PostgreSQL 18 | Persistence baseline | [PostgreSQL 18](https://www.postgresql.org/docs/18/) |
| OMG DMN 1.6 | Optional decision interchange named by the design | [OMG DMN 1.6](https://www.omg.org/spec/DMN/1.6) |
| ISO 37301:2021 | Compliance management, with Amendment 1:2024 (informative) | [ISO 37301:2021](https://www.iso.org/standard/75080.html) |
| ISO 37302:2025 | Compliance effectiveness (informative) | [ISO 37302:2025](https://www.iso.org/standard/37302) |
| ISO 31000:2018 | Risk management; a revision is in draft (informative) | [ISO 31000:2018](https://www.iso.org/standard/31000) |

Other external references named by the Legal Compliance conceptual design apply through that entry and are informative here.
