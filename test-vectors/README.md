<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
# ARSIA Protocol — Test Vectors

1587 test vectors (625 schema-valid, 387 expected-invalid, 552 runtime-only, 23 raw parse vectors — validator classification) for
validating ARSIA Protocol implementations. Vectors with a `crypto` block use real Ed25519,
ES256 (ECDSA P-256), and RS256 (RSASSA-PKCS1-v1_5) signatures, and declare the expected
verification outcome (`crypto.expect_signature`). Signatures outside a crypto block verify with the
catalog key of their `kid` unless the vector declares a signature negative (see
[Signatures outside a crypto block](#signatures-outside-a-crypto-block)).

## Files

| File | Description |
|------|-------------|
| [arsia-test-vectors.json](arsia-test-vectors.json) | 1587 test vectors. Header: `version` `2.0.0` (the Draft-02 corpus, for wire 2.0; the Draft-01 corpora were 1.0.x) and `generated`, the instant this revision was prepared |
| [keypairs.json](keypairs.json) | 55 test signature keypairs: 50 Ed25519, 2 ES256 (P-256), 3 RSA, and one X25519 encryption keypair in `encryption_keypairs`, declared by `use`/`kty`/`crv` and never used for signing (NOT secrets — committed intentionally). Of the 55 signing keypairs, 17 are listed under `draft-02`, 35 were imported from Draft-01.1, and 3 are listed under `generated`. The `provenance` member gives the key IDs and SHA-256 digest for each group, including the separate `encryption` group. One of the generated keys, `agent:arsialabs.demo.arbitrator#key1`, signs the dispute notification ITV-746. `agent:acme.legacy-system#rsa1024` is an RSA key of 1024 bits, deliberately below the 2048-bit minimum of Core §5.1, for the key-size negative ITV-425 only. Derivations are stated in the file |

## Vector Formats

Each vector matches exactly one of four discriminated formats defined by the
meta-schema (`schemas/arsia-test-vectors.meta.json`); the meta-schema excludes the
fields of every other format, both ways:

| Format | Count | Description |
|--------|-------|-------------|
| `message-only` | 461 | Full message validated against `arsia-message.schema.json`. Uses `message` + `valid` fields. |
| `schema-ref` | 1099 | Data payload validated against a named schema. Uses `schema_ref` + `data` + `expected` fields. |
| `hybrid` | 4 | Full message validated against a named schema. Uses `schema_ref` + `message` + `expected` fields. |
| `raw` | 23 | Exact received bytes, checked only by the Core §5.2 pipeline steps 2–4. Uses `raw_hex` + `expected_parse` fields. |

**Raw parse vectors (Core §5.2 steps 2–4).** `raw_hex` holds the exact received bytes
(lowercase hex, an even number of digits); `expected_parse` is `accept` or `reject`,
and a rejection carries `expected_error: "invalid_request"`. A consumer decodes the
bytes as UTF-8 (step 2: UTF-8 and JSON, `NaN`/`Infinity` rejected), checks I-JSON
(step 3: no surrogate outside a valid pair and no noncharacter, in any member name or
string, literal or escaped, at any depth — [RFC 7493] §2.1) and then duplicate member
names at any depth after escape processing (step 4, [RFC 7493] §2.3), in that order.
Accepting a raw vector establishes only well-formed I-JSON text: it is not a valid,
authenticated or authorized message, and the steps add no limit on JSON numbers (an
integer beyond a library's default digit limit is still a number, CTV-16). This
is a test-corpus format, not an ARSIA envelope. The descriptions write escapes as they
are in the bytes (`\ud83d` is the six ASCII characters of the escape); `raw_hex` is
authoritative. The repository tools also load every artifact through these steps
(`strict_load` in `scripts/validate_vectors.py`): a duplicate member name in the corpus
itself stops the tools.

## ID Prefixes

| Prefix | Category | Count |
|--------|----------|-------|
| `ITV-` | Cross-spec (identity, state, routing, assets, actions, core) | 1013 |
| `INV-` | Invalid (all specs) | 536 |
| `CTV-` | Core (envelope, intents, compliance, raw parsing) | 20 |
| `STV-` | State (operations, audit records) | 7 |
| `ATV-` | Assets (receipts, reversals, escrow) | 6 |
| `ACTV-` | Actions (explainability, rollback) | 3 |
| `RTV-` | Routing (broker relay) | 2 |

Next available ID: **ITV-1014** / **INV-537** / **CTV-21**

## Runtime-Only Vectors

All signed vectors use the **Draft-02 (wire 2.0) signing profile**: the signing input
is the RFC 8785 canonical form of the envelope with `security` present and only the
`security.sig` property removed (Core §5.1). After editing a signed valid vector,
re-sign it under the same profile and verify with
`scripts/validate_vectors.py --check-crypto`.

**Presented tokens (Core §4.3.9).** A vector whose envelope carries `authorization` and
whose `test_metadata.input` has no `presented_token` binds the UTF-8 string
`synthetic-token:<ID>` (its own vector ID): `authorization.token_hash` is
`"sha-256:"` + the SHA-256 of those octets. The binding shows that the token hash
holds, not that the vector's message is accepted (the vector may be invalid for another
reason). `token_binding` and `attestation` scenarios state the
presented token explicitly.

552 vectors have `skip_schema: true` with a corresponding `skip_reason`.
These test runtime constraints (e.g. signature verification, temporal
checks) that cannot be validated by JSON Schema alone. A skip exempts only the
runtime expectation: every runtime-only vector is still validated structurally
against its schema. The `skip_reason` of each one states the runtime rule and the
section that defines it. `scripts/validate_vectors.py` does not evaluate the runtime
expectation: an implementation exercises it. 467 of the 552 carry a scenario with an
`input` and an `expect` in `test_metadata` (below); 69 carry no `test_metadata`.

ITV-337 illustrates the structure of an audit record. It carries the `message_id` of
ITV-336, but its `payload_hash` is a fixture value and is not the hash of that message's
payload. Do not use the pair as a reference for computing `payload_hash`.

ATV-01, ATV-02, ITV-366, ITV-367, ITV-368, ITV-369, ITV-377 and ITV-403 illustrate the
structure of a receipt that ends a transfer or a reversal. They have no
`payload.obligation_resolution`, which Assets §3.2.1 requires of such a receipt: the
message schema, against which they are validated, does not express that requirement,
and the corpus does not give the request of most of them. Do not use them as references
for it. The `transfer_outcome`, `escrow_answers` and `outbound_request` scenarios state
which messages carry the resolution, and whose it is.

ITV-923 to ITV-926 carry a receipt that no conformant agent issues: it reports a transfer or a
reversal as submitted and carries a resolution that rejects its request. They state what the
requester of such a receipt concludes (Assets §3.2.1), and are not examples of a receipt to
issue. INV-494 to INV-496 carry a subsequent receipt with a `correlation_id`, which a new
`request` does not have.

CTV-05, ITV-282, ITV-284, ITV-285, ITV-289, ITV-290, ITV-311, ITV-315, ITV-316, ITV-372, ITV-378,
ITV-383, ITV-388, ITV-393, ITV-396, ITV-472 and ITV-486 are the 17 earlier `forbidden` errors with
the two capability arrays that the exact 2.0 schema accepts. They illustrate the structure of the
details. The corpus gives neither their request nor their token, so they do not show that the arrays
state them (Core §11.2). The `correlation_id` of CTV-05 is also the `id` of the request of CTV-01,
and that of ITV-311 the `id` of the `approval_decision` of ITV-309: in both, the parties of that
message are not those of the message that the error would answer. In ITV-282, ITV-311 and ITV-388
`provided_capabilities` is empty: a valid token has a scope that is not empty (Core §6.1), so do not
use them as references for the content of that array. In CTV-05, ITV-284, ITV-285, ITV-315, ITV-316,
ITV-372, ITV-472 and ITV-486 the provided array is not empty and does not cover the required one. In
ITV-289, ITV-290, ITV-378, ITV-383, ITV-393 and ITV-396 the provided capabilities satisfy every
required one: their descriptions state another cause, and the arrays do not prove that cause. Two
more vectors carry the two arrays in a message of the 2.1 minor: ITV-675, valid under the
compatibility procedure, and INV-80, invalid. Both are examples of the version rule (Core §4.1.1).
ITV-927 and INV-507 to INV-510 state the arrays against a request and a scope.

### Version handling (Core §4.1.1)

`scripts/validate_vectors.py` validates a message under the procedure its own `v`
selects:

- `"2.0"` (or an absent or malformed `v`) — the exact published schema (rule 1);
- a newer 2.x minor — the major-2 compatibility schema: derived from the 2.0 schema,
  it accepts any 2.x `v` and unknown top-level and payload fields, keeps every known
  field, conditional and format, and keeps the content fields mutually exclusive
  (rules 2-3, §4.4.7);
- another major — rejected with `not_implemented` (rule 6).

### Scenarios in `test_metadata`

A runtime vector may state, in `test_metadata`, a `scenario` with its `input` and
hand-written `expect`. An implementation runs the scenario with its own code and
compares its result with `expect`. The kinds are described below. A `timing` scenario
gives the recipient's clock (`input.recipient_time`); the expected result follows from
the clock-skew tolerance (the profile's `clock_skew_seconds`, else 300 s), the `ts`
offset and expiry, with temporal causes reported apart from compliance causes. A `state`
scenario gives an operation sequence on one key (`input.ops`, with an optional
`retention` on a SET and `override` on a PURGE); the data of the vector (ITV-677..681,
ITV-683..687) is what a conformant store produces for that sequence. A `token_binding`
scenario gives the presented token (`input.presented_token`); an `attestation` scenario
gives the received envelope,
the presented token, the broker entry, a simulated JWKS, the recipient's clock and the
attestations already seen (`input.envelope`, `presented_token`, `broker_entry`, `jwks`,
`now`, `seen`), and expects `accept` or `unauthorized` with the Routing §7.4.1 step. A
vector whose `data` is the delivered envelope (schema `arsia-message.schema.json`) states the
`ARSIA-Relay-Attestation` header as received in `input.attestation_header` (`null` = absent);
an attestation vector without it is delivered with the base64url (no padding) encoding of its
compact `data`. Such scenarios also expect `service_unavailable` at step 1 (header absent,
with its `details`) or `not_required` (no `data_residency`); a header negative names in
`input.permissive` the decoder that tolerates its single defect. In
an `execution` scenario with approvals, each approval step may override the
approver's signed access token (`issuer`, `scope`, `sub`, `aud`, `token_lifetime`,
`token_tamper`, `token_drop`) or the decision (`capabilities`, `approver_id`,
`correlation_id`, `root_request_id`, `tamper`, `alg`), pre-fill the executing agent's JWKS cache
(`input.jwks_cache`), remove a key before verification (`remove_keys`), verify later
than receipt (`verify_at`, also on a review decision event) or stay queued until the
deadline timer (`queued`); the
result lists the rejected decisions (`rejections`) and the verification evidence of the
records (`evidence`: `verified_kid`, `jwks_fetched_at`). A `revocation` scenario
gives the senders' published keys (`input.publishers`) and timed steps — `fetch`,
`remove`, `publish`, `receive`, `verify` (a kid), `verify_message` (the vector's own
signed message) and `event` (the vector's message as a key-revocation event, Identity
§2.5) — and expects each step's result, including `invalidated` for an event. Two
scenarios sit on schema-valid audit records: `assets_audit_chain` gives the
`compliance` object the record's `obligation_resolution` is resolved from and, on the
reversal record, the vectors of the original record and of the reversal receipt
(`input.original`, `input.receipt`); `ict_incident_record` gives the incident event the
record must mirror, as a vector ID (`input.event`) or as an explicit payload
(`input.event_payload`). A schema-valid vector may also carry a scenario.

A `proof_presentation` scenario gives the method and the URL of a request that carries the DPoP
proof in `data`; `expect` gives the error code and the failed check of Identity §3.3.

A `protected_request` scenario states how an agent answers requests without an envelope (Core §6.7).
It is the side of the agent that serves the resource:

| Member of `input` | Content |
|---|---|
| `agent`, `origin` | The agent that serves the resources, and its origin |
| `issuers` | The trusted issuers (Core §6.5): the `kid` of the key of each one in `keypairs.json`, and the audiences accepted from it |
| `revoked` | The `jti` of the tokens that the agent knows to be revoked |
| `nonce` | When the agent requires a nonce: those that it accepts, and the one that it gives in a challenge |
| `operations` | For each operation: the request (`request_id`, `from`, `capabilities`), its `status_url` and `result_url`, its `state` (`running`, `ended` or `expired`; `ended_at` gives the instant at which it ends), the `form` of Core §8.1, and `clock_skew_seconds` when the profile of the request sets it |
| `audit` | Whether the endpoint is `served`, the agents that policy admits, its `restrictions` for each agent — lists of values, or an instant in `after` and `before`, under the names of the filters of State §7.4 — and the `entries` of the audit trail, reduced to the members that the authorization, the filters and the pages read. An entry without `record_id` is a tombstone. Their chain values are not given: these scenarios do not verify a chain When the trail has records from before the migration of the agent (State §7.1), `migration` gives the migration position of each chain in `chains`, the list of those without chain fields in `record_ids`, and in `outside` the records of transfers for which the agent determined that no condition of Assets §6.1 holds |
| `actions` | Whether the action registry requires `authentication`, and the agents and capabilities that policy admits |
| `requests` | The HTTP requests, in order: instant, method, URL and headers. A token and a proof, where a request has them, are real JWTs, signed with the keys of `keypairs.json` |

`data` is the payload of one of these tokens or proofs. `expect.responses` gives the answer to each
request: its status; what it `returns` (`status`, `result`, `records`, `actions`, or `null` for a
refusal, whose body is never an ARSIA envelope); `cache_control`; `allow` in a 405; and, for an
audit query, the `record_id` of each entry returned (`null` for a tombstone), `total`, `has_more` and
`next_cursor`, with `migration_chain_seq`, `migration_record_ids` and `former_records` when the answer has them. `www_authenticate` gives, for each challenge of a 401, a 403 or a 404, its `scheme` and
its `error`, which is `null` when the challenge carries none. It is not the HTTP field: the other
parameters are not stated, and a `Bearer` challenge without `error` needs one, such as `realm`
(RFC 6750 §3). A 400 answers an audit query that is not valid (State §7.4) and states no challenge. The
body of a refusal is not given.

A `former_records_reading` scenario states what a client finds when it reads records written before the
migration of an agent (State §7.1, §7.4). `input` gives the `pages` of one answer, as they were
received (for a query with `chain_id`, those of the whole chain), the `chain_id` of the query or
`null`, and in `covered` the `payment_reference` of each
transfer to which the client knows that Assets §6.1 applies. `data` is the last page. `expect.problems`
lists what is wrong, in order, and is empty when nothing is.

A `transfer_records` scenario states which audit records an agent writes for one transfer (Assets
§3.2.1, §4.3, §6.1; State §7.1), and `data` is one of them, complete:

| Member of `input` | Content |
|---|---|
| `request` | The AssetTransferRequest, reduced to `id`, `from`, `to`, `compliance` and `payload` |
| `regulated_entity` | For each agent whose IdentityRecord has the declaration, its `regulated` value. An agent that is not listed declares nothing |
| `investment_service` | Whether the operator determined that the transfer relates to investment services (Assets §6.1, third condition) |
| `operator_id`, `record_ids` | The owner of the log, and the identifiers that its records receive, in order |
| `events` | What reaches the agent or leaves it, in order, as the next table states. Each one has `at`, the instant at which it is processed |

| `event` | Meaning |
|---|---|
| `held` | The agent asks for an approval. `record` states whether it writes the optional record |
| `decision` | An approval or a denial, in `decision`, with the approver in `from` and the instant of its message in `ts`. `record` states whether the agent writes the optional record of an approval |
| `expired` | The approval expired without a decision |
| `receipt` | The agent issues or delivers a receipt of the transfer |
| `refused` | The agent refuses a valid request with an `error` and issues no receipt |
| `disputed`, `released`, `returned` | A transition of the escrow. `message` is the one that causes it; a timeout has none, and a cancellation has `cancellation_reason` |
| `reversal` | The agent issues a receipt of the reversal in `message` |

`receipt` gives the `id` of its message and its `result`, without `audit_id`, and, when the scenario
depends on it, its `idempotency_key`, which is `receipt:` and the `audit_id` that the receipt gets. The same `id` or the same key again is another delivery of one
receipt. `error` gives the `id` of the `error` message. An event whose `message` is an
AssetTransferReversal concerns that reversal, and any other the transfer.

`expect` gives the `conditions` of Assets §6.1 that hold, by their number; for each record the
members that tell its stage, its links and its retention, where a member that is not listed is absent; and,
in `audit_ids`, the `audit_id` of each receipt, in the order of their deliveries.

A `transfer_outcome` scenario states what an agent answers about a transfer, an escrow creation or
the reversals of a transfer, from what its provider answers (Assets §3.1.1, §3.2.1, §3.3; Core
§8.1, §10.2, §10.3), and the records that it writes; `data` is one of them, complete. `input` has
`request`, `operator_id` and `record_ids` as in a `transfer_records` scenario, and:

| Member of `input` | Content |
|---|---|
| `prior` | Events of the transfer before the operation, as in a `transfer_records` scenario: the completed receipt of a transfer that a reversal names, and its earlier reversals, each with the `payment_reference` of its receipt |
| `operation`, `operations` | The AssetTransferReversal that the steps concern, or several ones of the same transfer; without either, the operation is the request |
| `refuse` | The code with which the agent refuses the operation before submitting it, when it does |
| `executor` | The policy of the agent when the scenario starts, when its resolution depends on one: its `descriptor` (the ActionDescriptor of the operation) and, when it has them, the `claim` of the token and its risk `assessment` (Core §4.3.10.2). Without it the agent has no source that demands prior approval |
| `resolution_in_every_receipt` | `true` for an agent that gives `payload.obligation_resolution` also with a receipt that does not end the operation, where it is optional |
| `window` | The days of the provider's windows for a full reversal (`full_days`) and for a partial one (`partial_days`), counted from the `settled_at` of the transfer (Assets §3.3.2); a scenario without it has no window |
| `eligibility` | What the provider answers each time the agent asks it whether a reversal is within its window, which the agent does when the receipt of the transfer has no `settled_at`: `eligible`, `expired`, `unavailable` (it cannot be asked for the moment) or `undetermined` (a condition of the transfer that will not change keeps it from establishing it) |
| `provider` | The provider's answers, one at each contact, in order: `unreachable` (nothing reached it), `lost` (its answer is lost, and the agent does not know what it did), or the outcome that it confirms — `completed` with the `amount` processed and, when the provider states it, the `settled_at`; `failed` with its `reason`; `escrowed`. An agent that asks no more leaves the last ones unused |
| `steps` | What happens, in order, each at its `at`: `request`, the operation; `repeat`, the same request again, with the same idempotency key; `reconcile`, the agent asks the provider about the same operation; `deliver`, the agent delivers again, in a new message, the receipt that a new request delivered; `policy`, the policy of the agent changes to the `executor` that the step gives. With several `operations`, `of` gives the `id` of the one that the step concerns. `issues` gives the `id` of the message that the agent issues at that step, when it issues one |

`expect.answers` gives the answer to each step: `error` with its `code` and, for a reversal outside
its window, its `details`; `receipt` with its
`status`, `payment_reference`, `amount`, `initiated_at`, `settled_at` and `failure_reason` when it
has them, and its `delivery` — the direct `response`, a new `request` (the subsequent-receipt
delivery), or the `stored` terminal response that a repetition receives; `acknowledgment`, the
asynchronous answer of Actions §4.3 item 1; `conflict`; or `none`. A receipt delivered in a new
request also has its `original_request_id`, its `capabilities` and its `idempotency_key`. The
`payment_reference` of a reversal is in the form that Assets §3.3.2 recommends; another valid one,
distinct from that of the transfer, conforms too. `expect.status_url` gives what the status URL of
the operation answers after each step: 202, 200 with the receipt that ended it, or `null` when the
operation was answered synchronously. `expect.submissions` gives the amount of each submission to
the provider, in order. `records` and `audit_ids` are as in a `transfer_records` scenario.

A receipt and an `error` also have `resolution`: the `id` of the request whose resolution the message
carries in `payload.obligation_resolution`, or `null` when it carries none (Core §4.4.8; Assets
§3.2.1). `expect.resolutions` gives each of those resolutions, by the `id` of its request, as the agent
computed it at the step that accepted that request: a receipt that is issued later, delivered again or
returned to a repetition carries that same object. A `conflict`, an `acknowledgment` and `none` have
no such member: the agent of these scenarios gives no resolution with the first two, on which the
member is optional, and `none` is no message. The acknowledgment is stated without its form: an
envelope, which can carry the resolution, or an HTTP 202 with `Location` alone, which has no payload.

An `error` with `rejected: "compliance"` is that of a request that the resolution rejects (Core
§4.3.10.6): it has the `details` of the first diagnostic and no `resolution`, since the scenario does
not state whether that error carries the member. Nothing of such a request is submitted, and it has no
receipt and no record of a transfer. `expect.rejections`, present when a request is rejected so, gives
the record of each rejection (State §7.1): the message that it documents and is correlated with, its
`event_type`, its `rejection_cause` and its first diagnostic. An `error` whose `resolution` is `null`
rejects a message that the agent did not resolve: a request that is rejected while it is validated.

ITV-895 to ITV-901 state it for each case: the direct response, completed and failed; a subsequent
receipt, its other delivery and the stored envelope; a reversal, whose resolution is its own; an agent
that gives the resolution where it is optional; a change of policy after the acceptance; and a later
retention anchor. ITV-916 states a request that the resolution rejects, and ITV-917 an escrow creation
that is rejected while it is validated. INV-467 to INV-473, INV-488 and INV-489 each show, in
`test_metadata.observed.answers`, what another agent answered: the same answers, each with the
`obligation_resolution` that its message had in the place of `resolution`. Two questions are kept apart
in them: whether a message has to carry the member, and, whenever a message has it, whether it is the
resolution of the request that the message answers, whole. The second holds also where the member is
optional (INV-489). `expect.problems` states what is wrong in them, and `data` is a record of a
conformant agent for the same scenario: a record of the transfer; for a request that the resolution
rejects, the record of its rejection; and for one rejected while it is validated, its EscrowConditions.

An `escrow_answers` scenario states what the holder of one escrow, and its arbitration agent, answer
to the sender of each message, and which receipts of the transfer the holder delivers (Assets §4.1,
§4.2); `data` is a record of the holder, complete; for a request that the resolution rejects, which
creates no escrow, the record of its rejection; or the EscrowConditions of a request that is rejected
while it is validated. `input` has `request`, the AssetTransferRequest that creates the escrow, and
`created_at`. Each message is given without the envelope members that the scenario does not vary (`v`,
`ts`, `expires_at`, `security`); its `intent` is `request` unless the message states another one. The
senders are taken as authorised for the capabilities that their messages declare. `steps` are, in
order, each at its `at`: `message`, a message that the holder receives and decides — a release, whose
`payload.type` is the trigger, a cancellation or a dispute notification, each a `request`, or a message
of another intent that has one of those types; `dispute`, the dispute message of a party to the
arbitration agent; `timer`, the timeout check of the holder; and `provider`, whose `lose` is the number
of the coming answers of the provider that are lost.

`expect.creation` is the answer to the request: the `escrowed` receipt, or the `error` with which it
is rejected. `expect.answers` gives, in order, what is answered to the sender of each message: `to`,
the `request` that it answers, and `response` with its `type`, `acknowledgment` — the asynchronous
answer of Actions §4.3 item 1, while the outcome at the provider is not confirmed —, `error` with
its `code`, or `none` for a message that is no request, which asks for no operation; a `response` that
follows an acknowledgment has `terminal`. A message that the resolution rejects is answered with the
`error` that has `rejected: "compliance"`, and `expect.rejections` gives the records of the rejections
in the order of the steps, both as in a `transfer_outcome` scenario. `expect.receipts` gives the
receipts of the transfer that follow the creation, each with its status (`receipt`), its addressee and
its `delivery`, and `disputed` for the one of a dispute. Both have `resolution` as in a
`transfer_outcome` scenario: an answer carries the resolution of the message that it answers, and the
receipt that ends the transfer carries that of the AssetTransferRequest. `expect.effects` lists the
financial effects at the provider, `expect.state` is the state of the escrow, and `expect.records`
gives, for each record, its `sub_type`, the message that it documents, its `transfer_status`, its
`cancellation_reason` when it has one, and the message whose resolution it holds. INV-484 to INV-487
and INV-491 to INV-493 show in `observed` what another holder answered, in the form of `creation`,
`answers` and `receipts`, all three, with `obligation_resolution` in the place of `resolution`, and
`expect.problems` states what is wrong in it. As in a `transfer_outcome` scenario, a message that has
the member where it is optional is compared too (INV-493).

A `transfer_content` scenario states what an agent keeps of the payload of the requests and reversals that its
`asset_transfer` records document, and what the recovery procedure of its operator answers (Assets §6.1.5); `data` is
one of its records, complete. The procedure is not an interface of the protocol: the scenario states its answers, and an
implementation maps them to the procedure that its operator provides. `input` has `operator_id` and:

| Member of `input` | Content |
|---|---|
| `transfers` | The transfers that the agent processes, each with its `request`, its `record_ids` and, when they apply, `regulated_entity` and `investment_service`, as in a `transfer_records` scenario. A message that is sent encrypted is a complete signed envelope whose `payload` is a JWE for the encryption key of its recipient in `keypairs.json` (Core §5.3). A request whose payload Assets §3.1.1 does not admit is one that the agent rejects while it validates the message (Core §5.2): it is not a transfer |
| `chain_id` | The chain of the records, when they carry the chain fields of State §7.2. Position 1 is the first record that the scenario writes |
| `parties` | For each party that asks: whether the operator authorises it to recover payloads (`payloads`), the audit capabilities of its token (`scope`) and the `restrictions` of policy on the records that it may read, under the names of the filters of State §7.4, each with the list of the values that it admits, or with an instant for `after` and `before`. A `scope` that Core §6.1 does not admit authorises nothing, and neither does a restriction that cannot be applied: a name that is not one of those filters, or a value that is not one of its filter |
| `steps` | What happens, in order, as the next table states |

| `step` | Meaning |
|---|---|
| `event` | A fact of the transfer of index `transfer`, the first one when absent, with the members of an event of a `transfer_records` scenario. A request that the agent rejected has one event, `refused` with the `error` with which the agent answers it, and that event writes no `asset_transfer` record |
| `migrate`, `adopt` | The migration of the agent (State §7.1) and its adoption of Assets §6.1.5, which are two moments. Before its migration the agent wrote its records without the members that were added later. Before its adoption it kept only the hash of a payload, and wrote no `plaintext_hash`. `held` names the messages whose whole payload it holds when it adopts the section. Each of the two is fixed once: a repetition changes nothing of what was fixed |
| `rotate`, `restart` | The keys with which the messages were signed and encrypted are replaced, and the agent no longer holds the earlier ones. The agent is started again |
| `outage`, `restore` | What is kept cannot be given for a time |
| `lose`, `alter` | The payload of the record is destroyed in every form in which the agent holds it, or another one is found in its place, with the members of `with` changed, in the forms that `forms` names (`payload`, `message`) or in every one when it names none: facts of a storage, without a determination of the operator |
| `erase` | The operator erases the payload of the record under a determination, with its instant `at`, its `reason` and its `reference`. A determination erases a payload that the agent holds: it changes nothing of one that was lost, of one that was already erased, or of an earlier message of which only the hash was kept |
| `archive`, `delete` | The record is archived at `at`, not before its `retained_until`, and deleted permanently at `at`, not before the end of the further period of State §7.3. A chained record leaves its tombstone |
| `recover` | The `party` asks for the payload of the record `record_id` |
| `chain` | The `party` retrieves the chain whole and verifies it against the head that it holds from its first retrieval |

`expect.records` gives, for each entry of the trail at the end, the members that identify the record and its message,
its `payload_hash`, its `plaintext_hash` when it has one, and its position and its chain value when it is chained;
`{"tombstone": n}` stands for the tombstone at position n. `expect.answers` gives the answer to each `recover` and
`chain` step, in order. A recovery ends as `recovered`: the procedure gives the record whole, the member of that record
that verifies the payload, and the whole payload. The vector names the record by its `record_id` and gives the member in
`verified_by` and the `payload`. The members of that record are in `expect.records` or, when the scenario deletes the
record afterwards, in `expect.deleted`, which gives each record that the scenario deletes as it was, in the form of
`expect.records` and in the order of the deletions; `data` gives one record of the scenario complete. The other outcomes
are `refused`, which carries nothing else; `unavailable`; and `erased`, with the `at`, the `reason` and the `reference`
of the determination. Two answers are not outcomes of Assets §6.1.5. `earlier` is the answer for a message accepted
before the adoption, in its two historical treatments: with `kept` `hash` when only the hash was kept, and with
`shown_by`, the record up to the adoption that documented the message, only when that record still exists and the party
may read it; or with `kept` `payload` and `verified` `false` when the payload is given and the record that is asked for
cannot verify it. `lost` is the statement of a loss, which is a failure of the agent, and stays the answer while what is
kept cannot be given. A `chain` answer gives `chain`, the HTTP status of the query of State §7.4; the number of
`entries`; the positions of the `tombstones`; whether the chain `verifies` against the held head; and, from the second
retrieval on, whether the records are `unchanged`. `expect.kept` lists the `id` of the messages whose payload the agent
holds at the end, and `expect.rejected`, when there is one, the `id` of each message that the agent rejected while it
validated it: no `asset_transfer` record documents it, and nothing of its payload is kept. `expect.erasures` gives the
evidence that it keeps of each erasure: the `message_id` whose payload was erased, the records of that message, a later
one included, and the `at`, the `reason` and the `reference`. `expect.migration` and `expect.adoption` give the evidence
that the agent fixed at each of the two moments, when the scenario has them: the position of the chain and the records
without chain fields and, for the adoption, `messages`, which states for each earlier message what was kept of it
(`hash` or `payload`) and the `record_id` of the record that documented it.

What the agent keeps is the payload of the message, once: a record that it writes later for the same message keeps
nothing again, and an erasure or a loss holds for every record of that message. After a `restart` the agent has what it
keeps and nothing else: the later stages of an operation are processed without the texts of its messages.

An invalid vector of this scenario states, in `observed`, the records and the answers of an agent that lacks one rule,
in the form of `expect` above. Its `expect.problems` states what is wrong in them, and its `data` is a record as that
agent shows it.

An `explanation_content` scenario states which audit records an executing agent writes for its executions, what it keeps
of the payload of the messages in which it gives an explanation, and what the recovery procedure of its operator answers
(Actions §5.3, with the provisions of Assets §6.1.5 that it applies). Every record of a scenario is chained (State
§7.2), and `data` is the first record of that chain, complete. The procedure is not an interface of the protocol: the
scenario states its answers, and an implementation maps them to the procedure that its operator provides. `input` has
`operator_id`, `executor` (the executing agent) and:

| Member of `input` | Content |
|---|---|
| `executions` | The executions, each with its `request`; the facts of the ActionDescriptor of its action that count here (`descriptor`: `action_id`, `risk_level`, `audit_required`, `explainability_required`, `human_oversight_required`); the identifiers of the records that the agent can write for it (`record_ids`: `request`, `pending`, `decisions`, `expired`, `acknowledgment`, `terminal`); and `retained` when another section already had the messages of the execution retained (Assets §6.1.2) |
| `chain_id` | The chain of the audit trail of the agent. It is always given: each record that the agent writes has `chain_id`, `chain_seq`, `chain_format` and `hash_chain` |
| `parties` | As in a `transfer_content` scenario. A party reads the records of this scenario with `arsiaprotocol.audit.read`: `arsiaprotocol.assets.audit.read` does not reach them |
| `steps` | What happens, in order, as the next table states |

| `step` | Meaning |
|---|---|
| `receive` | The request of the execution of index `execution` arrives, and its obligations are resolved (Core §4.3.10) |
| `pending` | The agent sends the `pending_approval` given in `message` |
| `decide` | The `approval_decision` given in `message` is admitted to the flow (Actions §3.4) |
| `expire` | The approval deadline is reached |
| `acknowledge` | The agent sends the acknowledgment of the asynchronous pattern given in `message` (Actions §4.3) |
| `respond` | The agent sends the terminal result given in `message`: a `response` or an `error` |
| `adopt` | The adoption of Actions §5.3, fixed once. Before it the agent kept the hash of a message, and wrote no `plaintext_hash`. `held` names the messages whose whole payload it holds when it adopts the section, and `explanations` those of which it holds the explanation alone |
| `rotate`, `restart`, `outage`, `restore`, `lose`, `alter`, `erase`, `archive`, `delete`, `recover`, `chain` | As in a `transfer_content` scenario. A `restart` can come before a later `receive`: a request that has not arrived is not something that the agent keeps. `outage` and `lose` also concern an explanation that the agent kept apart from its payload |

A message that the agent sends encrypted is given as the complete signed envelope that was sent, whose `payload` is a
JWE for the encryption key of its recipient in `keypairs.json` (Core §5.3), together with `payload`, the object that the
agent encrypted. The other messages are given with the members that count here. The `at` of a step is the instant at
which the agent processes it, which is the `processed_at` of a record that it writes then; the `ts` of the message is
the `timestamp` of that record. In a valid vector each message that the agent sends is as the protocol requires it: a
terminal `response` has the explanation that is required of it (Actions §5.1), and each `pending_approval` and each
terminal result reports the resolution of its request, with the same members and the same JSON values (Core §4.4.8).

No record is written by default. The agent writes the four records of an oversight cycle (Actions §3.5); the record of
the request and that of the terminal response or error when the effective audit obligation is true (Actions §3.7, item
4) or the ActionDescriptor has `audit_required` (Actions §2.1); the record of the terminal response alone when an
explanation is required of it and no other rule requires that record (Actions §5.3); and a record that it writes by its
own option, when the step has `record` `true`. A message that the agent sends with an explanation is a message of
Actions §5.3 once one of its records documents it.

`expect` is that of a `transfer_content` scenario, with the records of this one: `expect.records` gives of each record
its `event_type`, its `intent`, its `payload_type`, its `correlation_id` and its `timestamp`, with the two hashes, the
instants and the four chain members. `expect.unrecorded` lists the `id` of the messages that the agent sent with an
explanation and that no record documents: Actions §5.3 requires nothing to be kept of them, and what the agent keeps of
them under another section is not given by this procedure. `expect.adoption` states for each earlier message what was
kept of it: `payload`, `explanation` or `hash`. Besides the answers of a `transfer_content` scenario, an `earlier`
answer can have `kept` `explanation` and `verified` `false`, with the `explanation` that was kept apart from its
payload; and a `lost` answer has `of` `explanation` when what is lost is an explanation: one that already had to be
preserved and of which nothing was kept, or one that the agent kept apart and no longer holds, when no determination
erased it.

An invalid vector of this scenario states, in `observed`, the records and the answers of an agent that lacks one rule,
in the form of `expect` above; its `expect.problems` states what is wrong in them, and its `data` is the first record of
the chain as that agent wrote it. In INV-463 the fault is in a message that the scenario gives, and `observed` is what a
conformant agent would show for the rest.

An `outbound_request` scenario states which requests may leave an implementation (Core §6.6,
§8.4). It is the side of the requester. Unless an answer of the scenario says otherwise, each `GET` of a
protected resource (Core §6.7) is authorised, with a token and, when the token is bound, a new proof, and is listed without its
credentials. The discovery document, the IdentityRecord, the JWKS and the other public resources need
none. ITV-787 to ITV-789, ITV-796, ITV-797, INV-361 to INV-364, INV-368 and INV-369 state a nonce
challenge or a refusal and what the requester does then. Headers and bodies are abbreviated: a scenario gives those that it
uses, and an answer that omits `Cache-Control` does not say that the header is absent. In an onboarding,
`operation.conformance_level` is the level that the external agent claims, when the meaning of a 404
depends on it: it is context of the scenario, and not a member of the protocol. `input` gives a simulated network and the implementation's configuration; nothing
in it is contacted:

| Member of `input` | Content |
|---|---|
| `self` | The agent that sends the requests |
| `directory` | The origin of each agent in the agent directory (Core §6.6) |
| `registry` | A broker registry: its `url`, and whether the operator configured it (Routing §7.2) |
| `issuers` | For each issuer, the configured metadata URL or token endpoint (Core §6.5) |
| `internal_addresses` | For each origin, the address ranges that the operator authorised (Core §8.4 rule 2) |
| `translation_prefixes` | The network-specific IPv6 translation prefixes that the implementation knows (Core §8.4 rule 2) |
| `addresses` | For each host, the address of each successive connection; the last one repeats. A host that is not listed has a globally reachable address |
| `cached` | A document held in the cache, used when the answer is 304 |
| `answers` | For each request, its answer, or the list of its successive answers |
| `request` | The request envelope that the sender transmits, when the scenario states its transmissions |
| `token` | The access token that the sender holds, a synthetic string, and its expiry; `null` when it no longer has one. Without this member, the scenario does not cover authorization |
| `operation` | What the implementation does: `deliver`, `acknowledged`, `relay`, `agent_key`, `issuer_key`, `token`, `onboard` or `renew`. `request_type` is the payload type of the original request, and `escrow_release` states that the request is the release of an escrow, which its type, one of an application, does not show (Assets §4.2). `at` and `resend_at` are the instants of the delivery and of the first repetition; `retrieve_at` is the instant of the retrieval, or `poll_at` lists that of each poll |

`"$message"` and `"$data"` in an answer stand for the vector's own `message` and `data`. Each
request opens one connection. `expect.requests` is the complete list of requests that leave, in
order: a request that is permitted appears in it, and one that is prohibited does not, also
when an earlier request of the same operation was permitted. `expect.sent`, in a scenario with
a `request`, lists each transmission of that envelope: its `id`, its `idempotency.key` and the
instant, and `expect.stopped` says why the requester sends nothing more: `no_key`, `expired`
(after `expires_at` plus the clock-skew tolerance), `token` (the access token to which the
envelope is bound has expired or is not available), `answer` (an answer that does not
authorise a repetition), or `null`. The network has no latency: an answer is received at the
`ts` of the envelope it carries, or at the instant of the request when it carries none, and
`Retry-After` counts from there. `expect.accepted_id` is the `id` of the terminal envelope
from which the outcome is taken, or `null`; `expect.outcome` is then `completed`, `failed`,
`not_executed` (a prior approval denied or expired) or `error` (an error that does not say
whether the action had started). When that envelope is a receipt that ends its operation,
`expect.provenance` says what it shows of the resolution of the request: `shown`; `absent`; or
`contradicted`, for a resolution that is present and valid and whose `outcome` is `rejected`, in a
receipt that reports the operation as submitted. In the last two cases `expect.sender_failure` states
what its sender failed (Assets §3.2.1). The outcome is the one that the receipt reports in the three
cases, and nothing is sent again because of the resolution. These two members belong to the
scenarios: the protocol defines no member for them.
`expect.refused` is the first refusal, or `null`: the URL or address, and its
`rule` — `url` (not an endpoint URL), `destination`, `address`, `redirect`, `divergent`
(`Location` and `status_url` differ) or `envelope` (the envelope obtained is not the terminal
envelope of the request). The documents of the onboarding scenarios are reduced to what the rules on
connections need: their content is not under test. Hosts use the reserved `.example` names, and
the globally reachable addresses belong to 192.31.196.0/24, a special-purpose block that the
IANA registry marks as globally reachable.

A `forbidden_details` scenario states which rule refuses one request with the code `forbidden`, and
judges the `details` of the error that the vector carries in `message` against that request (Core
§11.2). `input.request` is the request, without the envelope members that the scenario does not vary,
`input.at` the instant at which it is received, and `input.scope` the `scope` claim of the token
presented with it, which is a valid token. The error is the one that answers that request: its
`correlation_id`, its `from` and its `to`, and its `root_request_id`, which is the `id` of a request
that initiates the interaction (Core §4.2.4, §11.1). Its `ts` is not before `input.at`: both are
instants of the clock of the agent that answers.

A scenario also gives what its rule needs:

- `policy`, the CapabilityPolicy that the infrastructure router applies, with `descriptor`, the
  ActionDescriptor of the invoked action (Identity §7.7). The token is issued for the lifetime that
  the policy states. The capability of these scenarios is one that the policy allows, so that the
  limit is what they show: a capability that the policy marks `oversight_required` needs the
  `arsia_oversight` claim in the token (Identity §7.7, §9.1), which the scenarios do not give. A
  policy of another limit has another `policy_version` (Identity §8.1).
- `approval`, with the `approval_deadline` of the `pending_approval`, the `decision` that the
  executing agent admitted before it (`approver_id`, `decision`, `reason`), or `null`, and `at`, the
  instant of its answer (Actions §3.4). The scenario gives the `descriptor` of the action, whose
  `human_oversight_required` is the source of the prior approval. The executing agent resolved the
  request before it asked for the approval, so the error carries that resolution in
  `payload.obligation_resolution` (Core §4.4.8). An error that reports an expiry has a `ts` that is
  not before the deadline.
- `entry`, the state entry of a DELETE (State §3.1.3): its `key`, which is the key that
  `payload.args` names, and its `owner`, which is the owner read from that key
  (State §2.1.1). The request lists `arsiaprotocol.state.write`, and its token covers it. The state
  service validates the token and the capability, resolves the request, and then refuses the
  DELETE of an agent that is not the owner of the entry. The right is decided from the key
  (State §3.5): a scenario can give no `entry`, and the refusal and the resolution that it
  carries are the same.

`expect.answer` is `forbidden`, or `null` when no rule refuses the request with that code.
`expect.causes` names what refuses it: `capability` (the token does not cover every capability that
the message lists), `risk-level`, `denied`, `expired`, or `rule` for a rule that requires no member
of the details. `expect.details` has the members that the cause requires, and no other. When
nothing refuses the request, `expect.causes` is empty and `expect.details` is `null` (INV-511,
INV-512). In the approval and DELETE scenarios, the executing agent resolved the request before
reporting the refusal. The error carries that resolution in `payload.obligation_resolution`. The
scenario records the same value in `expect.resolution`. In the other scenarios, `expect.resolution`
is `null` and the scenario does not check this member. `expect.problems` states, in order, what is
wrong with the error of the vector. A valid vector has none, and may carry members beside those of
`expect.details`: the two capability arrays beside a diagnostic, or `localized_description`. An
invalid one (`skip_schema`) is an envelope that the message schema accepts and that the operation
does not admit; its `expected_error` is its first problem.

The two are kept apart. The schema decides what the message alone shows: that `details` is present,
that the two arrays come together, the two values of `oversight_decision` with the members of each,
and the three members of the risk-level diagnostic with their types and range. The scenario states
what depends on the operation: the cause of the refusal, and each member against the message, the
scope, the decision, the deadline, the descriptor and the policy. A level that equals the limit is
not above it (INV-511). Neither the order nor the repetition of an element of an array is compared.
These members of `expect` belong to the scenarios: the protocol defines no member for them.

A `state_key` scenario states what the text of a state operation and its sender give, before any
entry is consulted (State §2.1.1, §3.1.2, §3.3.1). The `data` of the vector is the operation.
`input.operation` is `get`, `set`, `delete`, `purge` or `grant`, `input.from` the agent that sends
it, `input.key` its key — `input.key_pattern` for a GRANT — and `input.scope` the scope of a SET.
`expect.reading` is the one reading of the key: its `owner`, its `scope` and its `local_key`. For a
GRANT it has the `owner`, the `scope` and the `local_prefix` of the pattern, and `exact` says whether
the pattern is a whole key. It is `null` for a text that is not a key or not a pattern.
`expect.sender_is_owner` says whether the sender is the owner that was read, compared whole; it is
`null` when there is no reading. `expect.error` is the error that the text alone determines, or
`null`: `invalid_request` for a text that is not a key or not a pattern, and `invalid_request` with
the details `scope_mismatch` and `existing_scope` for a SET whose `scope` is not the scope read from
its key (INV-525, INV-526); and `forbidden`, with an empty `details`, for a GRANT whose pattern is
admitted and whose owner is another agent (ITV-947), which is told apart from a pattern that is not
admitted. The scenario states no error for the SET of a sender that is not the owner (ITV-941,
ITV-942): what that SET is answered depends on more than its text. The reading is the same whoever
the sender is: ITV-940 and ITV-941 are one key with two senders.

A vector of this scenario is `expected` `valid` or `invalid` as the operations schema accepts or
refuses its `data`. The schema verifies the form of a key and of a pattern, the scope at its
position and the reserved prefix at the beginning of the local key. The length of the owner, at
most 256 characters (Core §3.3), is verified when the key is read: ITV-944 has the form of a key,
is accepted by the schema, and is not a key. These members of `expect` belong to the scenarios: the
protocol defines no member for them.

A `state_access` scenario states how a state store answers a sequence of requests (State §3.5).
`input.steps` are the requests, in order. Each has `at`, the instant at which it is processed,
`from`, its sender, `scope`, the `scope` claim of the token presented with it, which is a valid
token, `operation` — `get`, `set`, `delete`, `purge`, `query`, `snapshot`, `grant` or `revoke` — and
`args`, the arguments of the operation. A GRANT step gives `grant_id`, the identifier that the store
assigns to the grant, and a PURGE step can give `idempotency_key`. The SET that creates a
session-scoped entry can give `session_with`: the other agent of the session, which the store
established from the exchange. The scenario gives that fact; the protocol defines no member for it.
The store begins empty, so the entries, the grants and the revocations of a scenario are those of
its earlier steps. `input.audit_required` is `true`: every request of a scenario carries
`compliance.audit_required: true`, so that each change has its audit event, also that of a
session-scoped entry (State §8.3, rule 4). The `data` of the vector is the operation of the last
step.

`expect.answers` has one answer for each step. `answer` is `response`, or the code of the error.
`details` has the details of an error, or is `null`. `result` is what a response carries, or `null`:
an entry is shown by its `key`, `owner_agent_id`, `scope`, `value`, `generation`, `version` and
`deleted`. The result of a SNAPSHOT has `as_of`, `entries`, `timestamp` — the instant of its step —
and `hash`, computed as State §3.2.1 states over the entries as the scenario shows them. `resolved`
says whether the store had resolved the request when it answered. When it had, the answer reports
the outcome of a request that its executing agent resolved, and `payload.obligation_resolution` is
required of it (Core §4.4.8): an answer for the lack of a right over the key is one, with an entry
under the key and without one (ITV-951, ITV-952, ITV-962). When it had not — a key that is not a
key (INV-533), arguments that are not those of the operation (INV-534), a capability that the token
does not cover (ITV-974) — the member is not required, and stays optional. `expect.state` is what
the store holds at the end: `keys`, with the `owner` of each key that has a generation, its
`generations` and whether one is `live`; `events`, the audit events in the order in which they are
generated; and `grants`, with whether each grant is revoked. The event of a change of an entry has
`event_type`, `key`, `owner_agent_id` and `actor_agent_id`; that of a grant and of a revocation has
`event_type`, `grant_id`, `grantor_agent_id` and `grantee_agent_id`.

A refusal for the lack of a right is the same whether or not an entry exists: ITV-951 and ITV-952
are one GET, with an entry and with none. A DELETE by the owner of a key never written changes
nothing and has no event (ITV-964), and a PURGE of such a key is answered with `not_found`
(ITV-965). A PURGE that removes values revokes the grants that cover the key, each with its event
after that of the PURGE (ITV-985, ITV-986); within the retention of the entry, without the
determination of the operator, it is refused and removes nothing (ITV-987, ITV-988). A session key
that is created again in another session shows which generation each agent is returned (ITV-983,
ITV-984). These members of `input` and of `expect` belong to the scenarios: the protocol defines no
member for them.

A `state_residency` scenario states which data residency applies to each version that a sequence of
SETs writes, and when the compliance warning of State §2.1.10 is due. `input.steps` are the SETs, in
order. Each has `at`, the instant at which it is processed, `from`, its sender, which is the owner
read from the key, and `args`, the arguments of the SET. `compliance` is the `compliance` object of
the envelope; a step without it is a message whose envelope has none. A step can give
`idempotency_key`, the `idempotency.key` of its message: a later step with the same key is the same
message received again, which Core §10.3 admits. `input.served_zones`, when present, lists the
country codes in which the implementation has storage; without it the implementation can serve every
zone. The store begins empty, so no entry has a zone of its own before the first step that gives it
one. The `data` of the vector is the SET of the last step.

`expect.answers` has one answer for each step. `answer` is `response`, or the code of the error, and
`details` has the details of an error, or is `null`. `written` says whether the step wrote a
version: a SET that the store accepts for its residency is still refused by another rule, and then
writes none. `version` is the version written, or the version of the stored answer that a repetition
returns. `residency` has the `zone` that applies to the version and its `source`: `own` for the zone
of the entry itself, declared in the arguments or kept from an earlier version; `inherited` for the
filled value of the message of that step, a profile default included; `none` when no geographic
constraint applies. `residency_warning` says whether the warning of State §2.1.10 is due for the
step: the section requires it for each version that is written in that situation.
`audit_override_warning` says whether the resolution of the message overrode `audit_required`, which
is the condition of another compliance warning, the one that Core §4.3.8 Rule 7 recommends; it
stands when a later rule then refuses the SET, and is not stated of a SET that is refused before its
resolution or by it. `expect.state` is what the store holds at the end: `entries`, with the versions
of each key, each with its `pii_classification`, its `zone`, its `source` and its
`residency_warning`; and `residency_warnings`, the warnings in the order in which they are due, each
with its `key` and its `version`. The zone that applies to a version is stated apart: an inherited
zone is not a member of a StateEntry. These members of `input` and of `expect` belong to the
scenarios: the protocol defines no member for them.

The absence of `data_residency` in the arguments decides nothing by itself. A version with a zone of
its own (ITV-993, ITV-999) or with an inherited one (ITV-994, ITV-995) has no warning, and a version
of personal or sensitive data to which no zone applies is written with it (ITV-996, ITV-997,
ITV-998). An inherited zone is that of each message (ITV-1000). ITV-999 shows which zone is selected
for an entry; the restrictions of each message stay in force. The warning is of each version, and a
repetition gives none (ITV-1001, ITV-1002). Pseudonymised data have none, and a session-scoped
entry, which inherits no zone from its message, is outside the recommendation and the warning
(ITV-1003, ITV-1004). A SET that another rule refuses writes no version and gives no such warning: a
zone outside the restriction of the message (ITV-1005), a zone that the implementation cannot serve
(ITV-1006, and ITV-1013 with the audit override of its message), a missing legal basis whatever
`pii_involved` states (ITV-1007 to ITV-1010), an update that the retention of the generation refuses
(ITV-1012), and arguments that the operations schema refuses (INV-535, INV-536).

The validator checks the `data` of each vector, a SET, against the operations schema, and nothing of
the scenario: the `compliance` objects, the answers and the final state are for an implementation to
exercise. The `compliance` object of ITV-1009 states `pii_involved` true without `legal_basis`: the
compliance schema refuses that object, and the scenario gives it on purpose, as the message whose
SET is rejected with `missing_legal_basis`. The scenarios show one cause of refusal at a time, and
state no order among the rules. They do not show a repetition of a request that wrote nothing, a
session-scoped entry together with `served_zones`, or an entry classified `personal` whose
`legal_basis` is none of the six of State §5.2. ITV-202 is the operation alone: it is valid, and
decides no warning. ITV-540 and ITV-559 are messages whose SET has the warning when the entry has no
earlier zone of its own and the SET writes the version; neither vector states those two conditions.

### Signatures outside a crypto block

A signed object (a `message`, or the `data` of an `arsia-message` or
`arsia-relay-attestation` schema-ref) that carries `security.sig` but no `crypto` block
has a signature that verifies mathematically, under the Draft-02 profile, with the key
`keypairs.json` publishes for its `kid`. The exception is a vector that declares
`signature_expectation`:

```json
"signature_expectation": { "result": "invalid", "cause": "kid", "condition": "binding" }
```

It may appear only on a vector without `crypto` whose signed object carries
`security.sig` as a string; the meta-schema enforces both conditions. It does not change
`valid`, `expected` or `expected_error`. Every `security.sig` outside a crypto block, declared
or not, is canonical base64url without padding (the URL-safe alphabet only, no `=`, unused
trailing bits zero), so a declared negative never carries an additional encoding defect.
The causes are these; a vector carries the declared one while every other condition holds:
- `kid`: `binding`, where the kid's agent differs from `from` (or, for an attestation, from
  `broker_id`) while the signature verifies; or `unresolved`, where no key is published;
- `alg`: `not-allowed`, outside the allowlist; or `incompatible` with the key;
- `key`: `size`, an available RSA key below 2048 bits, under which the signature verifies;
- `signature`: `length`, a validly encoded signature of the wrong decoded length; or
  `mismatch`, a well-formed signature that does not verify.

A missing key does not prove a weak one, and a malformed signature does not prove a
wrong binding. The declared negatives are INV-11 and ITV-445 (`kid`/`binding`), ITV-425
(`key`/`size`), ITV-426 (`signature`/`length`, 32 bytes), ITV-550 (`alg`/`not-allowed`) and
INV-302 (`signature`/`mismatch`).

### Encrypted payloads (Core §5.3)

Six vectors carry in `payload` a JWE Compact Serialization encrypted to the catalog's
encryption key, `agent:acme.echo-client#enc1` (X25519, in `encryption_keypairs` of
[keypairs.json](keypairs.json)): ITV-742, INV-249, INV-250, INV-251, INV-253 and INV-254.
Their `test_metadata.scenario` is `encrypted-payload`. The other vectors with
`security.encrypted` `true` and a string payload (ITV-12, ITV-13, ITV-63, ITV-64, ITV-163,
ITV-427, ITV-429) carry a string in JWE shape that is not a ciphertext for this key.

Two more envelopes are encrypted to the same key. They are not the `message` of a vector:
they are messages of the `transfer_content` scenarios, in `test_metadata.input`. One is the
AssetTransferRequest of ITV-874, the `request` of its transfer, which INV-443, INV-445 and
INV-451 use again unchanged. The other is the AssetTransferReversal of ITV-875, the
`message` of its reversal step. Both are signed, and their signatures verify with the
catalog keys of their `kid`.

Six more are messages of the `explanation_content` scenarios, which an executing agent
sends encrypted: the `pending_approval` and the `response` of ITV-890, which INV-453 and
INV-454 use again unchanged, and, in ITV-893, the `response` of its third execution and
the `pending_approval` of its fourth, of its fifth and of its sixth, which INV-465 uses
again unchanged.
Each is given in the `message` of its step, with the object that the agent encrypted in
the `payload` of that step. They are signed by the executing agent, and their signatures
verify with the catalog key of their `kid`.

This note is informative. It states how the fourteen strings were built, so that an
implementation can rebuild them and compare the output of its JOSE library with the
corpus byte for byte. `<ID>` stands for a vector ID, for example `ITV-742`.

| Element | Value |
|---------|-------|
| Ephemeral key | X25519 private key ([RFC 7748]): the 32 octets of the SHA-256 of the UTF-8 string `arsia-test-vectors jwe ephemeral <ID>` |
| IV | The first 12 octets of the SHA-256 of the UTF-8 string `arsia-test-vectors jwe iv <ID>` |
| Protected header | The octets of `{"alg":"ECDH-ES","enc":"A256GCM","epk":{"kty":"OKP","crv":"X25519","x":"<x>"}}`: the members in this order, no whitespace, `<x>` the base64url encoding of the ephemeral public key |
| Content encryption key | ECDH-ES in Direct Key Agreement mode ([RFC 7518] §4.6): the X25519 shared secret of the ephemeral private key and the recipient's public key, then the Concat KDF with SHA-256 for 256 bits of output, with algorithm ID `A256GCM` and empty PartyUInfo and PartyVInfo (the header has no `apu` or `apv`) |
| Content encryption | A256GCM ([RFC 7518] §5.3) over the plaintext octets stated below. The additional authenticated data is the ASCII of the base64url-encoded protected header |
| Serialization | Five base64url segments without padding, joined by `.`: protected header, an empty encrypted key, IV, ciphertext and the 16-octet authentication tag ([RFC 7516] §7.1) |

The ciphertext depends on the exact octets of the plaintext. Each vector uses these:

| Vector | `<ID>` in the two strings | Plaintext |
|--------|---------------------------|-----------|
| ITV-742 | `ITV-742` | Its `test_metadata.plaintext` (252 octets) |
| INV-250 | `INV-250` | Its `test_metadata.plaintext` (82 octets) |
| INV-251 | `INV-251` | Its `test_metadata.plaintext` (96 octets) |
| INV-253 | `INV-253` | The `test_metadata.plaintext` of ITV-742 (252 octets). The protected header is the one above; the defect of the vector is the `security.enc_alg` of its envelope |
| INV-254 | `INV-254` | The literal text below (175 octets) |
| INV-249 | none | Not encrypted anew: the JWE of ITV-742 with the first octet of its ciphertext XORed with `0x01`. The protected header, the IV and the tag are those of ITV-742 |
| ITV-874, the request | `ITV-874` | The RFC 8785 form of its payload, which is the `payload` of the first answer in `expect.answers` (393 octets) |
| ITV-875, the reversal | `ITV-875` | The RFC 8785 form of its payload, which is the `payload` of the first answer in `expect.answers` (256 octets) |
| ITV-890, the `pending_approval` | `ITV-890 pending_approval` | The RFC 8785 form of the `payload` of its step (2429 octets) |
| ITV-890, the `response` | `ITV-890 response` | The RFC 8785 form of the `payload` of its step (2397 octets) |
| ITV-893, the `response` of its third execution | `ITV-893 response 3` | The RFC 8785 form of the `payload` of its step (1806 octets) |
| ITV-893, the `pending_approval` of its fourth execution | `ITV-893 pending_approval 4` | The RFC 8785 form of the `payload` of its step (2429 octets) |
| ITV-893, the `pending_approval` of its fifth execution | `ITV-893 pending_approval 5` | The RFC 8785 form of the `payload` of its step (2429 octets) |
| ITV-893, the `pending_approval` of its sixth execution | `ITV-893 pending_approval 6` | The RFC 8785 form of the `payload` of its step (2429 octets) |

A `test_metadata.plaintext` object is serialized as JSON text with its members in the
order they have in the corpus, at every depth, and no whitespace. The texts are ASCII
and need no escape. This is not the RFC 8785 form: the member order differs.

The two plaintexts of the `transfer_content` scenarios are the RFC 8785 form of the payload,
whose members are in the order that RFC 8785 gives. The `reversal_reason` of ITV-875 has
one character outside ASCII, which that form writes in UTF-8.

So are the six plaintexts of the `explanation_content` scenarios. For them the second
column gives the whole text that takes the place of `<ID>` in the two strings.

INV-254 encrypts this text as it is, without a final newline:

```text
{"type":"com.acme.billing/create-invoice","error":{"code":"forbidden","description":"Insufficient capabilities for requested action"},"type":"com.acme.billing/create-invoice"}
```

Encrypt its octets directly. Loading the text into a JSON object first can drop the
repeated `type` member.

The deterministic derivation exists only to reproduce these fixtures. Conformance is
assessed on the behavior Core §5.3 defines, not on these bytes: a sender can produce
another valid JWE for the same content.

### Posture

A vector whose expected outcome rests on an option the protocol permits but does not
require — a MAY, or an optional configuration such as strict mode — declares the
option it assumes in `posture`: the specification, section, `basis` (`MAY` or
`configuration`), the verbatim `text` that grants the option, and what the
expectation `assumes`. The expectation holds for an implementation that takes that
option. An implementation that does not take it is not non-conformant for failing
the vector; a conformance runner should report such a vector as not applicable.

## Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Vector identifier (`^[A-Z]+-[0-9]+$`) |
| `description` | string | yes | Human-readable description |
| `expected_error` | string \| null | yes | Expected error for invalid vectors, `null` for valid |
| `category` | string | no | Spec area: core, identity, actions, state, routing, assets |
| `valid` | boolean | format-dep | Whether the vector is valid (message-only format) |
| `expected` | string | format-dep | `"valid"` or `"invalid"` (schema-ref and hybrid formats) |
| `message` | object | format-dep | Full ARSIA message envelope (message-only, hybrid) |
| `data` | object | format-dep | Data payload (schema-ref) |
| `schema_ref` | string | format-dep | Schema file or JSON Pointer reference (schema-ref, hybrid) |
| `crypto` | object | no | Key material, canonical bytes and signature (Ed25519, ES256, or RS256), with `expect_signature`: `valid` (the signature MUST verify), `invalid` (it MUST fail — a signature negative) or `absent` (the message deliberately has no `security` object; only the canonical bytes are checked). Independent of `valid`/`expected`/`expected_error` |
| `req_ids` | array | no | Linked requirement IDs (`req:hex`) |
| `skip_schema` | boolean | no | If `true`, validate structure only; the runtime expectation is evaluated separately |
| `skip_reason` | string | dep | Required when `skip_schema` is `true` |
| `test_metadata` | object | no | Auxiliary context for runtime-only vectors (e.g., token scope, authorization context, reference requests, scenarios) |
| `posture` | object | no | Option the expectation assumes (see Posture) |
| `signature_expectation` | object | no | Declared signature negative of a vector without `crypto` (see Signatures outside a crypto block) |

## Validation

### Schema validation (all formats)

```bash
# TAP output (default)
python3 scripts/validate_vectors.py --format tap

# Summary table
python3 scripts/validate_vectors.py --format summary

# JUnit XML (for CI)
python3 scripts/validate_vectors.py --format junit

# Include meta-schema check
python3 scripts/validate_vectors.py --check-meta --format summary

# Filter by vector ID glob
python3 scripts/validate_vectors.py --filter 'ITV-*'

# Filter by schema name
python3 scripts/validate_vectors.py --schema arsia-state-operations

# Verify invalid vectors fail for the expected reason
python3 scripts/validate_vectors.py --check-errors --format summary
```

### Verify signatures (Python)

The Python snippets below run from the `test-vectors/` directory.

```python
import json, base64
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec, padding
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey
from cryptography.hazmat.primitives.asymmetric.utils import encode_dss_signature
from cryptography.hazmat.primitives.serialization import load_der_public_key

data = json.load(open('arsia-test-vectors.json'))
for v in data['vectors']:
    c = v.get('crypto')
    if not c or c['expect_signature'] != 'valid':
        continue
    env = v['message'] if isinstance(v.get('message'), dict) else v['data']  # the signed object
    alg = env['security']['alg']
    pub = bytes.fromhex(c['public_key_hex'])
    sig = base64.urlsafe_b64decode(c['signature_base64url'] + '==')
    canonical = bytes.fromhex(c['canonical_bytes_hex'])
    if alg == 'EdDSA':
        Ed25519PublicKey.from_public_bytes(pub).verify(sig, canonical)
    elif alg == 'ES256':  # raw r||s -> DER
        der = encode_dss_signature(int.from_bytes(sig[:32], 'big'), int.from_bytes(sig[32:], 'big'))
        ec.EllipticCurvePublicKey.from_encoded_point(ec.SECP256R1(), pub).verify(der, canonical, ec.ECDSA(hashes.SHA256()))
    else:  # RS256, DER public key
        load_der_public_key(pub).verify(sig, canonical, padding.PKCS1v15(), hashes.SHA256())
    print(f'{v["id"]}: VALID')
```

### Verify canonical bytes (Python, requires `rfc8785`)

```python
import json, rfc8785

data = json.load(open('arsia-test-vectors.json'))
for v in data['vectors']:
    if 'crypto' not in v:
        continue
    env = v['message'] if isinstance(v.get('message'), dict) else v['data']  # the signed object
    msg = json.loads(json.dumps(env))
    msg.get('security', {}).pop('sig', None)  # Draft-02 profile: only security.sig is removed
    canonical = rfc8785.dumps(msg)
    expected = bytes.fromhex(v['crypto']['canonical_bytes_hex'])
    assert canonical == expected, f'{v["id"]}: MISMATCH'
    print(f'{v["id"]}: canonical OK')
```

## CI

Vector validation runs automatically via `.github/workflows/validate-vectors.yml`
on push and PR to `main`. The workflow validates all vectors against their schemas
(with meta-schema check), verifies error paths and signatures, and uploads a JUnit XML
report as a build artifact.

---

*ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs](https://arsialabs.ai)*
