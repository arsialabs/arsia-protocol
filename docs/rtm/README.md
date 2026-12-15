<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
# Requirements Traceability Matrix (RTM)

The six Requirements Traceability Matrices (RTMs) trace normative requirements across the six specifications and identify the associated JSON Schemas and test vectors where available.

## Files

| File | Spec | Description |
|------|------|-------------|
| `ARSIA-Core.rtm.md` | Core | Foundation — envelope, signing, discovery, authorization, transport |
| `ARSIA-Actions.rtm.md` | Actions | Capabilities, human oversight, explainability |
| `ARSIA-Routing.rtm.md` | Routing | Message routing, broker topology, data residency |
| `ARSIA-State.rtm.md` | State | State lifecycle, GDPR, compliance profiles, audit trail |
| `ARSIA-Identity.rtm.md` | Identity | Agent identity, certificates, onboarding |
| `ARSIA-Assets.rtm.md` | Assets | Transactions, escrow, MiFID II / DORA / PSD2 |

## Format

Each RTM uses an 8-column table:

| Column | Description |
|--------|-------------|
| ID | Requirement identifier (e.g., `CORE-§4.1.3-01`) |
| § | Spec section reference |
| Modal | BCP 14 keyword (MUST, SHOULD, MAY, etc.) |
| Layer | Implementation layer (sdk, deployment, external, etc.) |
| Kind | Requirement type (structural, behavioural, procedural, etc.) |
| Requirement | Normative text |
| Schema | Schema referenced by the row, or `—` |
| Vector | Test vectors cited by the row (vector IDs only), or `—` |

The matrix links each requirement to the schemas and test vectors available for it. A schema
reference names the schema that describes the structure the requirement applies to: it may
cover only the structure of a behavioural requirement, and it does not assert that the schema
enforces the requirement. A `—` in both columns means that no schema or test vector covers the
row; the requirement binds the implementation, the deployment or the operator all the same.

**Limit.** The matrices support a traceability claim, not a claim of complete behavioural
coverage of the protocol.
