<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
# ARSIA Protocol — JSON Schemas

JSON Schema Draft 2020-12 validation schemas for all ARSIA Protocol data structures.

## Schemas (34)

| Schema | Spec | Validates |
|--------|------|-----------|
| [arsia-message.schema.json](arsia-message.schema.json) | Core §4, §4.4.8, §8.1, §11.2; Actions §3.2, §3.3, §3.4, §3.9.3, §4.3; Identity §7.7; Routing §2.3.3; Assets §3.2.1 | Full message envelope, including the closed `pending_approval` args, executor provenance (`obligation_resolution`), the post-execution review payloads and the forms of the details of a `forbidden` error |
| [arsia-compliance-field.schema.json](arsia-compliance-field.schema.json) | Core §4.3.6 | Compliance sub-fields |
| [arsia-common.schema.json](arsia-common.schema.json) | Core | Shared definitions for the protocol schema suite |
| [arsia-discovery-response.schema.json](arsia-discovery-response.schema.json) | Core §7.1 | Agent metadata from discovery endpoint |
| [arsia-capability-descriptor.schema.json](arsia-capability-descriptor.schema.json) | Core §7.2 | Single capability exposed by an agent |
| [arsia-jwt-claims.schema.json](arsia-jwt-claims.schema.json) | Core §6.1 | Access token JWT claims (including `arsia_oversight`) and OAuth 2.0 token response |
| [arsia-dpop-proof.schema.json](arsia-dpop-proof.schema.json) | Identity §3.3, Core §6.3, §6.7 | DPoP proof JWT payload per RFC 9449, for the delivery of a message (`POST`) and for a request without an envelope (`GET`) |
| [arsia-jwk-entry.schema.json](arsia-jwk-entry.schema.json) | Core §7.3 | JWK entry in an agent's JWKS |
| [arsia-key-revocation.schema.json](arsia-key-revocation.schema.json) | Identity §2.5, Core §5.2 | Key-revocation event payload (`revoked_kid`, `effective_at`) |
| [arsia-websocket-frame.schema.json](arsia-websocket-frame.schema.json) | Core §8.2 | WebSocket control frames (auth, ping, pong) |
| [arsia-compliance-profiles.schema.json](arsia-compliance-profiles.schema.json) | Core | Compliance profiles registry structure |
| [arsia-identity-record.schema.json](arsia-identity-record.schema.json) | Identity §1.2 | Agent identity record |
| [arsia-capability-policy.schema.json](arsia-capability-policy.schema.json) | Identity §8.1 | Capability policy for onboarding |
| [arsia-onboarding-decision.schema.json](arsia-onboarding-decision.schema.json) | Identity §7.6 | Onboarding decision (approved/denied) payload, with the applied policy's `policy_version` and `policy_sha256` |
| [arsia-action-descriptor.schema.json](arsia-action-descriptor.schema.json) | Actions §2.1 | Action registry entries, including `post_execution_review_period` |
| [arsia-explanation.schema.json](arsia-explanation.schema.json) | Actions §5.2 | Explainability object (EU AI Act Art. 13) |
| [arsia-action-discovery-response.schema.json](arsia-action-discovery-response.schema.json) | Actions §2.3 | Paginated response from action discovery endpoint |
| [arsia-asset-transfer-request.schema.json](arsia-asset-transfer-request.schema.json) | Assets §3.1.1 | Transfer request payload |
| [arsia-asset-transfer-receipt.schema.json](arsia-asset-transfer-receipt.schema.json) | Assets §3.2.1 | Transfer receipt payload |
| [arsia-asset-transfer-reversal.schema.json](arsia-asset-transfer-reversal.schema.json) | Assets §3.3.1 | Transfer reversal payload |
| [arsia-escrow-conditions.schema.json](arsia-escrow-conditions.schema.json) | Assets §4.1 | Escrow conditions |
| [arsia-dora-incident.schema.json](arsia-dora-incident.schema.json) | Assets §6.2.2 | DORA incident event payload |
| [arsia-mifid-audit-record.schema.json](arsia-mifid-audit-record.schema.json) | Assets §6.1 | MiFID II audit record: the audit record of a stage of an asset transfer, with the members of Assets §6.1.1 |
| [arsia-state-entry.schema.json](arsia-state-entry.schema.json) | State §2.1 | State entry |
| [arsia-audit-record.schema.json](arsia-audit-record.schema.json) | State §7.1 | Audit trail record, including the post-execution review records (Actions §3.9.5), rejected decisions (`decision_rejected`) and the verifying key (`verified_kid`, `jwks_fetched_at`) |
| [arsia-audit-chain-tombstone.schema.json](arsia-audit-chain-tombstone.schema.json) | State §7.2 | Tombstone replacing a permanently deleted chained audit record |
| [arsia-obligation-rules.schema.json](arsia-obligation-rules.schema.json) | Core §4.3.10 | Declarative obligation rules artifact (`profiles/arsia-obligation-rules.json`) |
| [arsia-state-operations.schema.json](arsia-state-operations.schema.json) | State §3 | Payload args/result for all 8 state operations |
| [arsia-audit-query-response.schema.json](arsia-audit-query-response.schema.json) | State §7.4 | Paginated response from audit trail query endpoint. It admits the `asset_transfer` records written before the migration to the members of Assets §6.1.1 when the response shows their origin; the schemas of the records do not |
| [arsia-broker-entry.schema.json](arsia-broker-entry.schema.json) | Routing §7.2 | Compliance broker entry |
| [arsia-broker-discovery-request.schema.json](arsia-broker-discovery-request.schema.json) | Routing §7.2 | Broker discovery query parameters |
| [arsia-breach-notification.schema.json](arsia-breach-notification.schema.json) | State §5.7 | GDPR breach notification payload (Art. 33/34) |
| [arsia-relay-attestation.schema.json](arsia-relay-attestation.schema.json) | Routing §7.4.1 | Signed relay attestation (relay evidence) |
| [arsia-test-vectors.meta.json](arsia-test-vectors.meta.json) | Meta | Meta-schema validating the structure of arsia-test-vectors.json |

## Conventions

- `$schema`: `https://json-schema.org/draft/2020-12/schema`
- `$id`: `https://arsiaprotocol.org/schemas/v2.0/{file}` (the file name, e.g. `arsia-state-entry.schema.json`); cross-schema `$ref`s use the relative file name
- `additionalProperties: false` unless the spec explicitly allows extension
- Every property has a `description` referencing the spec section
- Conditional required fields use `if/then` inside `allOf`
- Agent ID, UUID, timestamp, and country code patterns are shared across all schemas
- Patterns are ECMA-262 regular expressions (ARSIA-Core.md §2.3): `$` matches only the end of the value and digits are written `[0-9]`. A validator built on a library with other defaults — Python's `re`, where `$` also matches before a final line feed — must apply these semantics; `scripts/validate_vectors.py` does so in `arsia_validator`, also for schemas reached through `$ref`
- `rfc3339-ms-utc` (arsia-common) carries the ARSIA timestamp profile in its pattern and `format: date-time` for the calendar: a day that does not exist (`2026-02-30`) is rejected only by a validator that asserts formats
- `endpoint-url` (arsia-common) is the form of every URL at which an agent, a broker, a broker registry or an Authorization Server is contacted (ARSIA-Core.md §6.6). Whether a URL is at the origin resolved for its agent is not expressible in a schema: an implementation checks it at runtime (ARSIA-Core.md §8.4)
- `oauth-scope` (arsia-common) is the RFC 6749 §3.3 scope grammar, shared by the token claims, the token request and the token response

## Validation

```bash
# With jsonschema (Python)
pip install jsonschema
python -c "
import json, jsonschema
schema = json.load(open('arsia-message.schema.json'))
vector = json.load(open('../test-vectors/arsia-test-vectors.json'))['vectors'][0]
jsonschema.validate(vector['message'], schema)
print('Valid')
"
```

---

*ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs](https://arsialabs.ai)*
