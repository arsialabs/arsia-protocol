<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->

# ARSIA Protocol

**EU regulatory compliance as a protocol primitive for AI agents.**

[![Spec License](https://img.shields.io/badge/spec-CC%20BY--NC--ND%204.0-brightgreen.svg)](licenses/LICENSE-SPEC.md)
[![Artifacts License](https://img.shields.io/badge/artifacts-PolyForm%20NC%20%7C%20Free%20Trial-green.svg)](licenses/LICENSE-ARTIFACTS.md)
[![Scripts License](https://img.shields.io/badge/scripts-BUSL--1.1-blue.svg)](licenses/LICENSE-CODE.md)
[![Version](https://img.shields.io/badge/version-Draft--02-orange.svg)](CHANGELOG.md)
[![Status](https://img.shields.io/badge/status-draft-yellow.svg)](spec/ARSIA-Core.md)

---

AI agents are being deployed across finance, agriculture, healthcare, and government — negotiating contracts, processing claims, and making decisions that affect real people. But no existing agent protocol handles EU regulatory compliance at the wire level.

ARSIA Protocol embeds compliance into the message envelope — the same way TLS moved encryption to the transport layer. Every message carries identity, audit obligations, data residency, human oversight mode, and regulatory basis as first-class fields. The protocol sits above [MCP](https://modelcontextprotocol.io/) and [A2A](https://google.github.io/A2A/) as a compliance layer — it doesn't replace them, it makes them audit-ready.

```json
{
  "v": "2.0",
  "from": "agent:acme.risk-assessor",
  "to": "agent:acme.compliance-checker",
  "intent": "request",
  "authorization": { "token_hash": "sha-256:…", "proof_type": "dpop" },
  "compliance": {
    "profile": "MIFID-II",
    "retention": "P1827D",
    "data_residency": "EU",
    "human_oversight": "required_before_execution",
    "audit_required": true,
    "pii_involved": true,
    "legal_basis": "contract"
  },
  "security": {
    "alg": "EdDSA",
    "kid": "agent:acme.risk-assessor#key-1",
    "sig": "..."
  }
}
```

## Quick Start by Role

### For Developers

**New here?** Start with the [Getting Started guide](docs/getting-started.md) — zero to a validated, signed message in 15 minutes. Then explore the [specifications table](#specifications) below for the full protocol design. Validate your implementation against [34 JSON Schemas](schemas/) (Draft 2020-12) and [846 test vectors](test-vectors/) — including real Ed25519, ES256, and RS256 cryptography. Use the [validation scripts](scripts/) to check envelopes and crypto locally.

ARSIA defines three [conformance levels](spec/ARSIA-Core.md#12-conformance-levels) — pick the one that fits your deployment:

| Level | Name | What it covers |
|-------|------|----------------|
| 1 | **Core** | Message envelope, EdDSA signing, discovery, direct routing |
| 2 | **Compliance** | Core + compliance profiles, audit trail, human oversight |
| 3 | **Full** | Compliance + all five primitives, WebSocket, payload encryption |

**Python SDK:** `pip install arsia-protocol` — [arsialabs/arsia-protocol-sdk](https://github.com/arsialabs/arsia-protocol-sdk)

### For Compliance Officers

Start with the [7 compliance profiles](profiles/) that map EU regulation directly to protocol fields — see the [profiles table](#compliance-profiles) below. The [FAQ](docs/FAQ.md) covers common compliance questions, including profile selection, retention semantics, and audit requirements.

Key protocol sections for regulatory review: human oversight workflow ([Actions §3](spec/ARSIA-Actions.md#3-human-oversight-signaling-eu-ai-act-art-14)), audit trail requirements ([State §7](spec/ARSIA-State.md#7-audit-trail)), and data residency enforcement ([Routing §5](spec/ARSIA-Routing.md#5-data-residency-in-routing)). For a deeper understanding, read the full spec sections on oversight, audit, and data residency.

### For Regulators

The six [Requirements Traceability Matrices (RTMs)](docs/rtm/) (2,288 rows) trace normative requirements across the six specifications and identify the associated JSON Schemas and test vectors where available. [Core §12](spec/ARSIA-Core.md#12-conformance-levels) defines three conformance levels; [Core §13](spec/ARSIA-Core.md#13-security-considerations) covers the threat model and security considerations.

All specifications follow [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) / [BCP 14](https://www.rfc-editor.org/info/bcp14) normative language. The [1368 test vectors](test-vectors/) provide machine-verifiable conformance validation with real cryptographic operations. The security model — threat model, cryptographic foundation, authorization, and data protection — is defined in [ARSIA-Core.md §13](spec/ARSIA-Core.md), which also states the residual risks the protocol does not remove.

---

## Specifications

The protocol follows a **5+1 architecture**: one foundational spec — Core — and five domain primitives that spell the name.

| Spec                                         | Domain       | Description                                                                            |
| -------------------------------------------- | ------------ | -------------------------------------------------------------------------------------- |
| **[ARSIA-Core](spec/ARSIA-Core.md)**         | Foundation   | Message envelope, EdDSA signing, discovery, authorization, compliance field, transport |
| **[ARSIA-Actions](spec/ARSIA-Actions.md)**   | **A**ctions  | Capabilities, human oversight, explainability, action registry                         |
| **[ARSIA-Routing](spec/ARSIA-Routing.md)**   | **R**outing  | Message routing, broker topology, data residency enforcement                           |
| **[ARSIA-State](spec/ARSIA-State.md)**       | **S**tate    | State lifecycle, GDPR obligations, compliance profiles, audit trail                    |
| **[ARSIA-Identity](spec/ARSIA-Identity.md)** | **I**dentity | Agent identity, certificates, trust levels, 6-phase onboarding                         |
| **[ARSIA-Assets](spec/ARSIA-Assets.md)**     | **A**ssets   | Transaction validation, escrow, MiFID II / DORA / PSD2 controls                        |

## Compliance Profiles

Seven normative profiles map EU regulation directly to protocol fields:

| Profile                  | Regulation                      | Retention minimum        | Human Oversight           | Audit    |
| ------------------------ | ------------------------------- | ------------------------ | ------------------------- | -------- |
| `GDPR-STANDARD`          | GDPR Art. 5, 6                  | Per operator             | Not required              | Optional |
| `EU-AI-ACT-HIGH-RISK`    | EU AI Act Art. 13, 14, 17, 26   | `P6M` (6 calendar months)| Required before execution | Required |
| `EU-AI-ACT-LIMITED-RISK` | EU AI Act Art. 50               | `P90D` (90 days)         | Not required              | Required |
| `MIFID-II`               | MiFIR Art. 25(1), MiFID II Art. 16(7), DORA, PSD2 | `P1827D` (profile floor) | Required before execution | Required |
| `PAC-AGRICULTURE`        | CAP Reg. 2021/2116              | `P1096D` (3 years)       | Required post-execution   | Required |
| `DSA-VLOP`               | DSA Art. 15, 34, 37, 40, 42     | `P1096D` (3 years)       | Required within 24h       | Required |
| `DORA`                   | DORA Art. 5, 17, 19, 28         | `P1827D` (conservative policy) | Required within 24h       | Required |

Source: [arsia-compliance-profiles.json](profiles/arsia-compliance-profiles.json) — defined normatively in [ARSIA-State §6](spec/ARSIA-State.md).

## Artifacts

The protocol is fully machine-verifiable:

| Directory | Content |
|-----------|---------|
| [`spec/`](spec/) | 6 specification documents |
| [`schemas/`](schemas/) | 34 JSON Schemas (Draft 2020-12) |
| [`profiles/`](profiles/) | 7 compliance profiles |
| [`test-vectors/`](test-vectors/) | 1368 test vectors (537 schema-valid, 358 expected-invalid, 450 runtime-only, 23 raw parse) |
| [`docs/rtm/`](docs/rtm/) | 6 Requirements Traceability Matrices (2,288 rows) |
| [`scripts/`](scripts/) | Test-vector validator |

55 test signature keypairs and one test encryption keypair are published in [`keypairs.json`](test-vectors/keypairs.json), with real Ed25519, ES256, and RS256 signatures and real JWE payload encryption.

- [`docs/FAQ.md`](docs/FAQ.md) — Frequently Asked Questions: design rationale and decision explanations

## Ecosystem

ARSIA Protocol is not a competitor to MCP or A2A — it's a complement.

```
┌─────────────────────────────────────────────────┐
│  Your Application                               │
├─────────────────────────────────────────────────┤
│  ARSIA Protocol — compliance, identity, audit   │
├─────────────────────────────────────────────────┤
│  A2A — agent-to-agent communication             │
├─────────────────────────────────────────────────┤
│  MCP — tool & data access                       │
├─────────────────────────────────────────────────┤
│  Infrastructure — LLMs, cloud, databases        │
└─────────────────────────────────────────────────┘
```

## Contributing

The specification is in draft. We welcome contributions — see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines and [CLA.md](CLA.md) for the Contributor License Agreement. Feedback via [GitHub Issues](https://github.com/arsialabs/arsia-protocol/issues).

## License

The terms of a file follow its path. [LICENSE.md](LICENSE.md) is the license
map.

- **Specification and documentation** — `spec/`, `docs/`, the root
  Markdown except `LICENSE.md` and
  `CODE_OF_CONDUCT.md`, and the README files of `schemas/`, `profiles/`,
  `test-vectors/` and `scripts/`: Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0), with additional
  permissions for noncommercial development, education, research and testing, for contributions to this repository, and for internal evaluation by organizations. See
  [LICENSE-SPEC.md](licenses/LICENSE-SPEC.md).
- **Schemas, profiles and test vectors** — the JSON files in `schemas/`,
  `profiles/` and `test-vectors/`: two public licenses offered in parallel,
  the PolyForm Noncommercial License 1.0.0 and the PolyForm Free Trial
  License 1.0.0. See [LICENSE-ARTIFACTS.md](licenses/LICENSE-ARTIFACTS.md).
- **Scripts and CI workflows** — `scripts/` except `scripts/README.md`, and
  `.github/`: Business Source License 1.1, converting to MPL-2.0. See
  [LICENSE-CODE.md](licenses/LICENSE-CODE.md).
- [Code of Conduct](CODE_OF_CONDUCT.md) — incorporated Contributor Covenant 2.1 text retains CC BY 4.0. Arsia Labs’ own copyrightable additions are under CC BY-NC-ND 4.0.

If a use requires rights in Arsia Labs materials beyond those already granted
to you, obtain prior written authorization from Arsia Labs.

These terms apply from the transition revision identified in the licensing
history of [LICENSE.md](LICENSE.md). Licenses offered for earlier revisions
continue for that material. [LICENSING-FAQ.md](licenses/LICENSING-FAQ.md)
explains the licenses in plain language.

---

ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs](https://arsialabs.ai)
