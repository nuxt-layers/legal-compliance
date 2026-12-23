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

| Entry | Reviewed commit | Verified reference |
|---|---|---|
| authorisation | `606578c0c4dfc6529250abbdbf23afc2cb9ffc48` | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/606578c0c4dfc6529250abbdbf23afc2cb9ffc48/CONTRACT.md) |
| caching | `951557e9422d896197339d1c8ab1858ab8050d3b` | [CONTRACT.md](https://github.com/nuxt-layers/caching/blob/951557e9422d896197339d1c8ab1858ab8050d3b/CONTRACT.md) |
| clock | `6c52d96ae960a2c593d60f758b8530ae4d45163b` | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/6c52d96ae960a2c593d60f758b8530ae4d45163b/CONTRACT.md) |
| configuration | `11a3be47e939964ed9c827240ee9a5dc80ed79ae` | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/11a3be47e939964ed9c827240ee9a5dc80ed79ae/CONTRACT.md) |
| cryptographic | `a22f061aae206c504311371201d652353e0d150961278ef29024b197627cb9d5` | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/a22f061aae206c504311371201d652353e0d150961278ef29024b197627cb9d5/CONTRACT.md) |
| error-normalisation | `088f6c790af89357171481287700b4783a7ac263` | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/088f6c790af89357171481287700b4783a7ac263/CONTRACT.md) |
| iam-integration | `80edd255dd30e2f67c6497efc345b709571617c1` | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/80edd255dd30e2f67c6497efc345b709571617c1/CONTRACT.md) |
| integrations | `f35d1099298aae3d1a1c1d391f4c64486e66bbbf` | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/f35d1099298aae3d1a1c1d391f4c64486e66bbbf/CONTRACT.md) |
| scheduler | `1a46d28124fcab1cb50ef0d7bc7d8e6589c8c449` | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/1a46d28124fcab1cb50ef0d7bc7d8e6589c8c449/CONTRACT.md) |
| theme-manager | `0decbacb1c8566ab4e1f9d0b784a27bf4c47115e` | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/0decbacb1c8566ab4e1f9d0b784a27bf4c47115e/CONTRACT.md) |
| ui | `026bf19005e86bcf1496d7839c16570713aee17c` | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/026bf19005e86bcf1496d7839c16570713aee17c/CONTRACT.md) |
| uuid-generator | `ea5f2d390a553a681f04fdc2988d8a438a3995d7` | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/ea5f2d390a553a681f04fdc2988d8a438a3995d7/CONTRACT.md) |

## Consumer contracts reviewed

Informative record of the published consumer expectations checked for compatibility. They do not extend this contract.

| Entry | Reviewed commit | Verified reference |
|---|---|---|
| accounting | `b5a84d8f3189e68114b5ca61f1160e1238c65774` | [CONTRACT.md](https://github.com/nuxt-layers/accounting/blob/b5a84d8f3189e68114b5ca61f1160e1238c65774/CONTRACT.md) |
| assessment | `56fe92503831121d497e8fc285ab3842966a44f7` | [CONTRACT.md](https://github.com/nuxt-layers/assessment/blob/56fe92503831121d497e8fc285ab3842966a44f7/CONTRACT.md) |
| asset | `219dd5f93a77edf1c06c781ed820bf530e623b8d` | [CONTRACT.md](https://github.com/nuxt-layers/asset/blob/219dd5f93a77edf1c06c781ed820bf530e623b8d/CONTRACT.md) |
| attendance | `30e0b21448511631c71760e0cd5a47e801f14293` | [CONTRACT.md](https://github.com/nuxt-layers/attendance/blob/30e0b21448511631c71760e0cd5a47e801f14293/CONTRACT.md) |
| authentication | `89af881802f06a67ba62cc1a63446ddcad4b1524` | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/89af881802f06a67ba62cc1a63446ddcad4b1524/CONTRACT.md) |
| billing | `2c8375439dcfcaa888d18562685ace4822012c30` | [CONTRACT.md](https://github.com/nuxt-layers/billing/blob/2c8375439dcfcaa888d18562685ace4822012c30/CONTRACT.md) |
| booking | `17675651c5c9c0adb3fce2a66e5a8b845af89373` | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/17675651c5c9c0adb3fce2a66e5a8b845af89373/CONTRACT.md) |
| location | `205c3172fba25b7200353be24419016ea098352f` | [CONTRACT.md](https://github.com/nuxt-layers/location/blob/205c3172fba25b7200353be24419016ea098352f/CONTRACT.md) |
| logging | `ade3a6e79ef6055025bcef91811aa21dfb2c312e24b239ec9981081b21179f66` | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/ade3a6e79ef6055025bcef91811aa21dfb2c312e24b239ec9981081b21179f66/CONTRACT.md) |
| message-queue | `2ad327a98b583772390c6f720df25e43939e42a1` | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/2ad327a98b583772390c6f720df25e43939e42a1/CONTRACT.md) |
| privacy | `d8afc4a1a4cd973998114051cb3998c3fefec901` | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/d8afc4a1a4cd973998114051cb3998c3fefec901/CONTRACT.md) |
| profile | `265785813129ae9cd4b729b4ce29c3efa4cf368f` | [CONTRACT.md](https://github.com/nuxt-layers/profile/blob/265785813129ae9cd4b729b4ce29c3efa4cf368f/CONTRACT.md) |
| reporting | `5afdc406adc3e6da14e1dc16d2246330814cb626` | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/5afdc406adc3e6da14e1dc16d2246330814cb626/CONTRACT.md) |
| temporal-gateway | `1ad2913f7569aeedda9f346dddff2d895f95afd2` | [CONTRACT.md](https://github.com/nuxt-layers/temporal-gateway/blob/1ad2913f7569aeedda9f346dddff2d895f95afd2/CONTRACT.md) |

## Standards

Normative where [CONTRACT.md](CONTRACT.md) names the format or target; otherwise informative. **Not retrieved in this review**: confirm each edition and applicability before relying on it. Listing a standard is not a claim of conformity or certification.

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
| ISO 37301:2021 | Compliance management (informative) | [ISO 37301:2021](https://www.iso.org/standard/75080.html) |
| ISO 37302:2025 | Compliance effectiveness (informative) | [ISO 37302:2025](https://www.iso.org/standard/37302) |
| ISO 31000:2018 | Risk management (informative) | [ISO 31000:2018](https://www.iso.org/standard/31000) |

Other external references named by the Legal Compliance conceptual design apply through that entry and are informative here.
