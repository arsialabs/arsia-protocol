<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->

# ARSIA Protocol — Draft-01 → Draft-02 Migration Guide

Draft-02 is a **breaking release**: the wire version moves from `1.0` to `2.0`.
Draft-02 supersedes Draft-01 entirely; there is no dual-version wire. A Draft-02
implementation MAY offer Draft-01 support only as an explicitly configured
**compatibility profile** with an isolated verifier — never as a fallback after a
v2 failure — and states its conformance claims separately ("ARSIA v2 conformant";
"ARSIA v1 compatibility enabled"). See Core §4.1.1.

## 1. Signing (BREAKING — every signature changes)

| | Draft-01 | Draft-02 |
|---|---|---|
| Signing input | JCS(envelope with the whole `security` object removed) | JCS(envelope with `security` present, **only the `sig` property removed**) |
| Protected | everything except `security` | everything except the signature value — including `alg`, `kid`, encryption metadata, `authorization` |

A Draft-01 signature never verifies under Draft-02 and vice versa — deliberate:
there is no silent ambiguity. Verifiers MUST NOT retry a failed v2 verification
under the v1 input (diagnostic-only recomputation for logging is acceptable;
acceptance is not). Verification now follows the staged pipeline of Core §5.2
(minimal pre-signature validation; schema/authorization/compliance only after the
signature verifies) and enforces algorithm/key-type coherence.

**Action:** re-sign everything; regenerate stored fixtures under the new signing
input; update verifiers to remove only `sig`.

## 2. Envelope changes

- `v` is `"2.0"`. Media type parameter becomes `application/arsia+json; v=2`.
- **NEW `root_request_id`** (Core §4.2.4): REQUIRED wherever `correlation_id` is
  required; equals the interaction's initiating request `id`; MUST be absent on
  the initiating request. `correlation_id` is normatively the **immediately
  preceding message** (Core §2.2/§4.2.1) — implementations that read Draft-01
  §2.2 as "always the original request" must change `approval_decision` handling.
- **NEW `authorization`** (Core §4.3.9): `{token_hash, proof_type}`; REQUIRED when
  `compliance.data_residency` is set; hash-binds the signed envelope to the
  sender's end-to-end token.
- `compliance.retention_days` (integer) → **`compliance.retention`** (ISO 8601
  calendar duration): `retention_days: 1827` → `retention: "P1827D"`. Same rename
  on StateEntry (§2.1.8) and the ActionDescriptor override.
- Per-message `ai_system_classification` no longer accepts
  `"unacceptable-risk"` (agent-level classification keeps all four values).
- Exactly one payload content field (`args`/`result`/`data`/`error`) — multiple
  or zero content fields are rejected (`invalid_request`), no warn-and-pick.
- `payload.version` absent now means exactly `"1.0"` (was: "latest known to
  receiver").

- **Idempotency retention (Core §10.2, §10.3).** Reserve the envelope's
  `idempotency.key` atomically before any effect, and keep the association at least
  until the latest of `idempotency.expires_at`, the end of the message's acceptance
  window (`expires_at` plus the clock skew tolerance, that instant included) and
  the determined outcome of the operation. A message without `expires_at` is kept
  for as long as the server would accept it. Store the terminal response, success
  or error; release a reservation for retry only when the attempt has ended, the
  server has established that no effect occurred, no execution remains pending and
  the attempt produced no response or an error response — an undetermined outcome
  keeps the reservation; never after an effect. For an encrypted payload the scope
  uses the `type` of the decrypted payload, taken after the decryption procedure
  (Core §5.3) has succeeded. A duplicate of a reservation without a
  stored response gets `conflict` (a MUST, formerly a SHOULD), and a rejected
  message returns no stored response and releases nothing.
- **Encrypted payloads (Core §5.3).** Any message may be encrypted, errors
  included: the message schema requires the error object only of an unencrypted
  error. After decryption, parse the plaintext strictly and validate the decrypted
  view (the envelope with the decrypted `payload` and `encrypted` taken as
  `false`) against every requirement of an unencrypted message; reject a failed
  decryption with `unauthorized` and an invalid plaintext with `invalid_request`.
  Verify the signature over the received envelope only.
- **Dispute resolution (Core §5.3.1).** Audit records are not individually
  signed; matching hashes show that records identify the same content and do not
  prove transmission or receipt.

## 3. Retention model (BREAKING behaviour)

- Below-floor declarations are **rejected** (`invalid_request` +
  `insufficient_retention` details), never silently clamped — for every profile
  with a `retention_minimum`, not only MiFID-II. Absent `retention` → the profile
  minimum applies. With no declaration and no floor (GDPR-STANDARD, for example), the
  platform default `P90D` applies, recorded as `retention_source: "platform-default"`
  (Core §4.3.10.5; State §7.3).
- Floors are typed calendar durations with calendar arithmetic and an explicit
  anchor (Core §4.3.6.4.1): EU-AI-ACT-HIGH-RISK is `"P6M"` (six calendar months,
  NOT 180 days), MIFID-II/DORA `"P1827D"`, PAC `"P1096D"`, DSA-VLOP `"P1096D"`
  (raised from the Draft-01-era 2-year value after legal triage located the
  retention basis in DSA Art. 34(3), three years), LIMITED `"P90D"`.
- Audit records now carry `compliance_profile_declared` + `compliance_profile_resolved`
  (replacing `compliance_profile`), `declared_retention`, `effective_retention`,
  `retention_anchor`, `retention_source`, and `counterparty_owner_id`. A covered record
  also carries `obligation_resolution`, and its retention fields are derived from it
  (§15). The retention anchor of an audit record is its own `processed_at`, and
  `retained_until` is the anchor plus `effective_retention`.

## 4. Amounts (BREAKING wire type)

All asset amounts (`amount`, `actual_amount`, `reversal_amount` — request,
receipt, reversal, escrow, audit records) change from JSON **number** to
**canonical decimal string**: `1500.00` → `"1500.00"`. Currency amounts use the
**fixed ISO 4217 scale** — exactly the minor-unit digits: EUR `"1500.00"`, JPY
`"1500"`, KWD `"1500.000"`; `"1500"`, `"1500.0"`, `"1500.000"` are all invalid
for EUR. No exponent/sign/leading zeros/thousands separators; no negative
amounts anywhere (reversals are an operation with a positive `reversal_amount`).
Numeric amounts fail schema validation loudly. Process amounts with decimal or
integer minor-unit arithmetic — never binary floats. Declare your ISO 4217
catalog edition via the new discovery field `iso4217_edition`.

## 5. Broker relay (Draft-01 flow was unexecutable — replaced)

- Senders request `arsiaprotocol.broker.use` (new, delegable) — never
  `broker.relay` (broker-only role, like all reserved capabilities now
  non-delegable).
- Sender obtains the normal end-to-end token (sub=sender, aud=recipient), binds
  it into the signed envelope (`authorization.token_hash`), and sends it with
  the message (`ARSIA-Recipient-Token`, optional `ARSIA-Recipient-DPoP`).
- The broker forwards the byte-identical envelope with that token verbatim plus
  a signed **relay attestation** (`ARSIA-Relay-Attestation`,
  `arsia-relay-attestation.schema.json`). Recipient validation of tokens is
  unchanged (sub==from, aud==to).
- Recipients MUST require the attestation for residency-constrained messages —
  direct delivery of a `data_residency` message is now rejected (bypass
  detection).
- The `BrokerRelayAuditRecord` type is retired; relay audit is an
  `ArsiaAuditRecord` with `event_type: "broker_relay"` (Routing §7.4.2).
- RFC 8693 token exchange is an OPTIONAL profile (Routing §2.3.2.1).

## 6. Authorization & identity

- **Scope grammar (Core §6.1, §6.4 step 4).** `scope` follows RFC 6749 §3.3 in the
  token claims, the token request and the token response: tokens of visible ASCII
  characters other than `"` and `\`, separated by exactly one space, with no leading
  or trailing space. A tab, a line break or two spaces between capabilities, accepted
  before, now make the value invalid. Validate the whole value before splitting it —
  a split on white space would turn an invalid value into granted capabilities — and
  reject a token whose `scope` does not conform with `unauthorized`.

- Token validation now validates `iss` against an explicit issuer trust
  configuration (Core §6.5) and resolves keys only from the configured origin.
- Agent-id → origin resolution is an explicit registry mechanism (Core §6.6);
  heuristic DNS guessing is prohibited.
- Capability matching is one algorithm (Actions §1.2, referenced by Core §6.4):
  wildcard scopes never satisfy `arsiaprotocol.` capabilities; `arsiaprotocol.*`
  scope entries satisfy nothing. Reserved names outside the Actions §1.4
  registry (now including `echo`, `health`, `onboarding.evaluate`,
  `broker.use`) are rejected.
- JWKS cache ceiling is 3600 s; key removal is the revocation signal; emergency
  rotation SHOULD emit `arsiaprotocol.identity/key-revocation`, which a recipient
  acts on only after authenticating it (§11).
- The onboarding decision no longer reuses `approval_decision`: it is a `request`
  with payload `arsiaprotocol.onboarding/decision`.
- The unsigned `Idempotency-Key` header no longer overrides the signed
  `idempotency.key` (replay-defence fix).
- Wildcard audiences are removed; new IdentityRecord fields: `regulated_entity`.

## 7. Approval & assets flows

- `pending_approval`/`approval_decision` use only the canonical Actions §3.2/§3.3
  contract (`payload.args`; `approved|denied`; `denied|expired` statuses) — the
  Assets-specific `payload.result` shape and `rejected`/`timeout` values are gone.
- Subsequent receipts (pending→completed/failed; escrow outcomes) are delivered
  as new `request` messages with payload `arsiaprotocol.assets/transfer-receipt`
  and idempotency `receipt:{audit_id}` (Assets §3.2.1; §21 below).
- MiFID audit records are immutable: `updated_at` removed; corrections append. They are no longer a
  separate record (§20).
- The DORA incident event is renamed `ict_incident`
  (`arsiaprotocol.ict/incident`) and fires on incident-candidate criteria, not on
  any single provider timeout.
- MiFID retention constant is uniformly 1827 days (was 1825 in three documents).
- **Asset audit records (Assets §3.2.1, §3.3.2; State §7.1).** Every `asset_transfer`
  record carries `payment_reference`: a plain transfer's own reference, the escrow
  transfer's reference, or, on a reversal record, the original transfer's reference.
  A reversal record is the `asset_transfer` record whose `payload_type` is
  `arsiaprotocol.assets/transfer-reversal`; it also carries `original_audit_id`, the
  `record_id` of the original transfer's record. The reversal receipt keeps its new
  reference (`…-REV-1`), so its `payment_reference` differs from that of the record
  its `audit_id` references. A query by `payment_reference` returns the records of the
  chain, not a single record. `sub_type` stays reserved to escrow.
- **Incident audit records (Assets §6.2.3; State §7.1).** An `ict_incident` record
  carries `incident_type`, `affected_service`, `started_at`, `estimated_impact`,
  `severity` and `original_payment_reference`, with the values, types and limits of
  the event's `payload.data`, and `resolved_at` exactly as in the event (absent, `null`
  or a timestamp).
- **Escrow audit records (Assets §4.3; State §7.1).** Each record's base fields
  (`message_id`, `from_agent`, `to_agent`, `intent`, `payload_type`, `payload_hash`)
  document the message of its transition: the AssetTransferRequest on creation
  (`arsiaprotocol.assets/transfer-request`), the release message on release
  (`payload_type` equal to `release_trigger`), the `escrow-dispute` and `escrow-cancel`
  messages. A timeout has no incoming message: its record documents the request that
  created the escrow and shares its `message_id`, with its own `record_id` and
  `processed_at`. `from_agent`/`to_agent` are envelope agents; the creation record
  carries the payer and payee in the REQUIRED `payer_agent`/`payee_agent`. An
  `escrow_returned` record carries exactly one of `actual_timeout` and
  `cancellation_reason`.
- **Escrow dispute notification (Assets §4.2.3, §4.3.4).** A dispute reaches the
  escrow in two messages. The party sends the dispute to the `arbitration_agent`,
  which checks the signature, that the sender is the payer or the payee and that
  `disputed_by` is the sender. The `arbitration_agent` then notifies the escrow
  holder with a signed request of the same type, carrying the same
  `payment_reference`, `dispute_reason` and `disputed_by`. The escrow becomes
  `DISPUTED` only when the holder has verified that notification. The holder runs
  the Core §5.2 pipeline first (signature and token failures are `unauthorized`,
  an invalid message is `invalid_request`) and looks up no escrow before it; then
  an unknown `payment_reference` is `not_found`, a sender that is not that
  escrow's arbitration agent is `forbidden`, and a `disputed_by` that is no party,
  an escrow that is not `ESCROWED` or a notification received at or after
  `timeout_at` is `invalid_request`. The `escrow_disputed` record documents the
  notification: `from_agent` is the arbitration agent, `to_agent` the holder.
- **Order of escrow events (Assets §4.2, §4.2.1).** While the escrow is
  `ESCROWED`, what counts is the instant at which the holder received a release,
  a cancellation or a dispute notification, on its own clock: received strictly
  before `timeout_at` it precedes the timeout, however long its verification
  takes; received at or after it, it is late. Do not start the return while such
  a message is still being verified. While the escrow is `DISPUTED` the timeout
  is suspended and the arbitration agent may resolve it after the original
  `timeout_at`.
- **Escrow timeout (Assets §4.2.2).** The return is an operation of the holder
  with its payment provider, not an AssetTransferReversal: no reversal message,
  no reversal capability. The 60 seconds bound the timeout check, not the return
  or the receipt. Start the return by one decision that evaluates again that the
  escrow is `ESCROWED`, that `timeout_at` was reached and that every message
  received before it was decided, and reserve it once: a repeated timer or a
  retry after a lost provider answer resumes that same return. Issue the `failed`
  receipt only after the provider has confirmed the return.
- **Escrow release (Assets §4.2.1).** Reserve the release as the escrow's
  financial operation before instructing the provider, and reconcile that same
  operation while its outcome is uncertain: a retry, a cancellation or the
  timeout must not cause a second financial effect, and a return starts only when
  no financial operation is reserved for the escrow. Issue the `completed` receipt
  only after the provider has confirmed the release.

## 8. Compliance profiles

- Extension profiles use reverse-domain names (`com.example.profile`),
  published as catalog documents, advertised via
  `compliance_profiles_supported`. Unknown names: warn+GDPR-STANDARD default, or
  reject under strict mode (`strict_compliance` discovery flag).
- Data-residency codes are a closed set: ISO 3166-1 alpha-2 ∪ `"EU"`; custom
  regional codes are removed.

## 9. State entries: generations and retention-protected PURGE

- **Generations (State §2.1.14, §8.4).** Every StateEntry and every `state_set`,
  `state_delete` and `state_purge` audit record carries `generation`. A SET may
  carry `expected_generation` (a conditional write); a mismatch is rejected with
  the State §8.4 details, including `entry_live: false` when no live entry exists.
  Keep the highest generation of a key while any information of it is held.
- **PURGE and retention (State §3.2.2, §8.4).** A PURGE is evaluated against the
  stored retention of every generation of the entry. Within retention it is
  rejected with the State §8.4 retention details unless the request carries a
  `retention_override`. `state_purge` records carry `within_retention`,
  `entry_retained_until` and, when used, `retention_override`.

- **Entry residency (State §8.3 rule 1; Core §4.3.10.5).** A `data_residency` in the
  SET's `payload.args` is the entry's own zone, and it now has to lie within the
  residency restriction composed for the message: `FR` under a message restricted
  to `EU` is accepted, `FR` under `DE` or `EU` under `FR` is rejected with
  `invalid_request` and `obligation_conflict` on the `residency` axis. The comparison
  uses the composed restriction, which includes a profile default (MIFID-II fills
  `EU`), not only the literal `compliance.data_residency`. Without the argument, an
  entry keeps its own zone, and an entry that has none inherits the message's filled
  value. Session entries are outside this rule (State §1.1). This rejection is not
  `data_residency_violation`, which still reports a permitted zone the store cannot
  serve.
- **Retention is fixed per generation (State §2.1.8, §3.1.2 rule 7, §8.4).** The
  effective retention is resolved when the generation is created, also when it comes
  from a profile floor, and an update never changes it. An update whose retention
  value (`payload.args.retention`, else the envelope's `compliance.retention`)
  produces another instant from `created_at`, or that falls under a floor later than
  the preserved one, is rejected with `invalid_request` and the details
  `retention_fixed`, `entry_retained_until` and `required_retained_until`.
  Equivalent durations are accepted (`P12M` over `P1Y`). An update does not restart
  the period: a version written late is retained only for the remainder of it. A
  different period takes a new generation.
- **SNAPSHOT hash (State §3.2.1; Actions §1.4).** `hash` is `"sha-256:"` followed by
  the lowercase hex SHA-256 of the RFC 8785 form of `{as_of, entries}` as carried in
  the result, in the order carried; `hash` and `timestamp` are not hashed. The prefix
  is `sha-256:` (earlier corpus values used `sha256:` and are now rejected by the
  schema). No order is defined for `entries`, so two implementations may produce
  different values for the same state.
- **QUERY order and pagination (State §3.1.4).** Order results by `created_at`
  and, at equal `created_at`, by `key` as ASCII bytes — a case-sensitive
  comparison, not the collation of the database. Compute `total` and `entries`
  over the same authorised, filtered set and apply `offset` and `limit` after the
  ordering. Each request is evaluated on its own: pages are consistent with each
  other only while the set does not change. For a reading at one instant use
  SNAPSHOT with `as_of`.
- **Keys are not paths (State §10.2).** The key grammar is unchanged and allows
  dots and slashes; `agent:acme.echo-client/agent/../../other/secret` is a valid
  key. A backend that maps keys to paths or object names treats every segment as
  data, keeps each operation inside the storage space authorised for it and maps
  different keys to different objects.

## 10. Broker relay audit and DPoP

- Brokers emit a `broker_relay` audit record for every message received for
  relay. The forwarding fields appear only when forwarding was initiated, and
  `relay_latency_ms` is computed from the two instants (Routing §7.4.2).
- A recipient that requires a DPoP nonce answers with a challenge. The broker
  returns it to the sender as a `recipient_dpop_nonce` relay error and never
  re-sends the message or produces a proof itself; the sender retries with a new
  proof (Routing §2.3.3).
- `relay_id`, in relay receipts and relay errors, and `attestation_id`, in the
  attestation and the `broker_relay` record, are distinct identifiers. No equality,
  inequality or mapping between them is required; do not assume they are equal
  (Routing §2.3.3).
- Receiving agents implement the Identity §3.3 DPoP checks, the nonce challenge,
  and an atomic, shared single-use `jti` store that holds each `jti` until
  `iat` + S.
- **The token's binding decides whether a proof is required (Identity §3.3).** A
  token that carries `cnf.jkt` is DPoP-bound: verify a proof for it and reject it
  with `unauthorized` when it is presented under `Bearer` or without a `DPoP`
  header ([RFC 9449] §7.2). A `cnf` that is present and malformed is rejected,
  never treated as no binding; a token without `cnf.jkt` under the `DPoP` scheme
  is rejected. Identity §7.7 no longer says "Bearer" and no longer leaves the
  verification as a SHOULD.

## 11. Approval decisions and key revocation

- **Verification order (Actions §3.4).** The executing agent verifies an
  `approval_decision`, approved or denied, in the order Actions §3.4 lists. The
  deadline is compared at the instant of receipt, with no clock-skew tolerance.
  Path 3 (deadline expired) applies only while the `pending_approval` is still
  pending.
- **Expiry record (Actions §3.5; State §7.1).** The `approval_expired` audit record
  documents the `pending_approval` whose deadline was reached: it carries that
  message's `message_id`, `timestamp`, `from_agent`, `to_agent`, `intent`,
  `payload_type` and `payload_hash`, its `correlation_id` is the pending's `id`, and
  it is processed no earlier than the `approval_deadline`. `timestamp` is REQUIRED on
  this record.
- **Rejected decisions.** A decision that fails verification, arrives late or is
  a duplicate is logged as a `decision_rejected` audit record, with its
  `rejection_code` (Core §4.2.1; State §7.1). The log is now a MUST; the replies to
  the sender stay SHOULD. Rejected post-execution review decisions are logged the
  same way (Actions §3.9.3).
- **Verification evidence (Core §5.2; State §7.1).** For compliance-relevant
  messages whose signatures the log owner successfully verified, the audit record
  carries `verified_kid` and `jwks_fetched_at`, the instant of the JWKS fetch that
  supplied the key. Records of messages whose signatures were not verified or
  failed verification carry neither.
- **Key revocation (Identity §2.5).** The `arsiaprotocol.identity/key-revocation`
  event has its own payload schema (`arsia-key-revocation.schema.json`). A
  recipient acts on it only after authenticating it: its signature verifies with
  another key of the sender, never the revoked one. An unauthenticated event is
  rejected and invalidates nothing. An authenticated event invalidates the cached
  key at once.
- **Replies that share a parent (Core §4.2.1).** `correlation_id` names the
  message a reply directly answers, not the message most recently exchanged: after
  an `accepted` acknowledgement the terminal result still correlates to the
  request. Do not treat a second reply with the same `correlation_id` as a
  duplicate by that fact alone — a `pending_approval` and the terminal result, an
  acknowledgement and the terminal result, and the decisions of distinct approvers
  share a parent. Apply a reply only as a transition the flow still permits: a
  redelivered `id`, a second terminal result and a second decision of an admitted
  approver change nothing and are logged. Reading the persisted terminal result
  again is not a delivery and is not an error.

## 12. Message parsing and the relay attestation header

- **Strict parsing (Core §5.2 steps 2–4).** A document is valid UTF-8; unpaired
  surrogates and noncharacters, literal or escaped at any depth, are rejected;
  duplicate member names, compared after escape processing, are rejected. A
  failure is `invalid_request`. The steps add no limit on JSON numbers
  ([RFC 7493] is now a normative reference).
- **Nesting depth (Core §5.2 step 2).** A recipient may limit how deeply a document
  nests and rejects the excess with `invalid_request`, in step 2. The limit is never
  lower than 32 levels: each open object or array is one level, the root container
  is level 1 and scalar values add none. Detect the excess before parsing, not
  through a failure of the parser.
- **Patterns (Core §2.3).** Patterns are ECMA-262 regular expressions: `$` matches
  only the end of the value and digits are ASCII (`[0-9]`). With a library whose
  `$` also matches before a final line break (Python's `re`), a value such as
  `"2.0\n"` passed; apply the stated semantics — a full match of an anchored
  pattern — and keep unanchored patterns as searches. A malformed `v` never selects
  the compatibility procedure of a newer minor.
- **Timestamps (Core §4.1.3).** The pattern now limits the month, day, hour, minute
  and second, and the day must exist in its month and year
  (`2026-02-30T00:00:00.000Z` is invalid). ARSIA timestamps admit neither the year
  `0000` nor the second `60` of a leap second. The schema states the calendar rule
  as `format: date-time`: assert that format, or check the calendar yourself.
- **Attestation header (Routing §7.4.1).** A residency-constrained message that
  arrives without the `ARSIA-Relay-Attestation` header is rejected with
  `service_unavailable` (step 1). A present header, even an empty one, goes through
  steps 2–5. The header is non-empty base64url **without padding**; the decoded
  octets pass the Core §5.2 steps 2–4 and the attestation schema before the
  signature is checked. These failures are `unauthorized`, not `invalid_request`.
- **Attestation zone (Routing §7.4.1 step 3).** A broker sets the attestation's
  `residency_zone` to the value of the message's `compliance.data_residency`,
  unchanged. A recipient compares the two as strings and rejects a difference with
  `unauthorized`, before it checks the broker's jurisdiction and capability for that
  zone, which remain required. No containment applies: `"PT"` does not satisfy a
  message that declares `"EU"`, nor the reverse.

## 13. Test vectors and keys (for implementations that use the corpus)

- The corpus header is `version` `2.0.0` (the Draft-01 corpora were 1.0.x).
- `keypairs.json` has 55 signature entries with a `provenance` member: 17 Draft-02
  entries, 35 imported unchanged from the Draft-01.1 catalog, and 3 generated. An
  agent's additional key is indexed by its full `kid`. One X25519 encryption
  keypair is published apart from them, in `encryption_keypairs`, for the
  encrypted-payload vectors (ITV-742, INV-249..251, INV-253, INV-254), whose JWEs
  are real (ECDH-ES direct key agreement, A256GCM).
  The RSA-1024 key `agent:acme.legacy-system#rsa1024` is deliberately below the
  protocol's minimum key size. ITV-425 carries a mathematically valid signature
  that a conformant verifier rejects for insufficient key size.
- A signature outside a `crypto` block verifies with the catalog key of its `kid`,
  unless the vector declares `signature_expectation`. That field declares a
  signature negative, with its cause and condition.
- A vector whose envelope carries `authorization` and no explicit presented token
  binds `synthetic-token:<ID>`.
- In runtime-only schema-ref vectors, `expected` is the structural result and the
  runtime outcome is `expected_error`.
- INV-21 is a schema-ref vector against `#/$defs/set-args`.
- ITV-91 and INV-242 (`escrow_disputed` records) are rebuilt from the dispute
  notification ITV-746, which the arbitration agent signs with the catalog key
  `agent:arsialabs.demo.arbitrator#key1`; their `from_agent`, `to_agent`,
  `message_id`, `payload_hash`, `disputed_by` and retention fields change, and they
  carry `verified_kid` and `jwks_fetched_at`.
- INV-20, INV-22 and ITV-555 are no longer runtime-only: the message schema executes
  the Rule 8 basis and the `pii_special_categories` exclusion on a SET.
- No vector uses an `arsiaprotocol.*` payload type that the specification does not
  define, apart from three declared negatives of the type itself (ITV-265, ITV-266,
  ITV-480) and the declared plaintext of the encrypted negative INV-251. `arsiaprotocol.compliance/check`
  and `arsiaprotocol.onboarding/ping`, which appeared only in examples, are not protocol types: the
  Actions §2.1 example is `com.example.compliance/check`, and CHECK-01 of Identity §7.3 names
  `arsiaprotocol.echo`. An implementation that hard-coded either name as a protocol type drops it.
  No vector uses an `arsiaprotocol.*` capability outside the registry of Actions §1.4, apart from
  the declared negatives ITV-281 and ITV-568. Application payloads use
  non-reserved types (`com.example.*`, `eu.mifid.risk/assess`), and error responses
  carry the type of the original request (Core §11.1).

## 14. Oversight authority and post-execution review

- **Who can require oversight (Actions §3.7; Core §4.3.10.2).** The executing agent
  resolves the effective oversight before any effect of the action, from every
  authenticated and authorized source, including its own `executor-policy` sources: the
  ActionDescriptor, the gateway's CapabilityPolicy and its risk assessment. Whether
  prior approval applies follows that effective set, not the ActionDescriptor alone. A
  `false` in one source no longer cancels a requirement from another.
- **Gateway policy in the token (Core §6.1; Identity §7.4, §8).** When the token scope
  includes a capability the CapabilityPolicy marks `oversight_required`, the token
  carries the `arsia_oversight` claim with the requirement and the policy's
  identification.
- **Executor provenance (Core §4.4.8).** A `pending_approval`, and the `response` or
  `error` that reports the outcome of a resolved action (asynchronous terminal result
  included), carry `payload.obligation_resolution`. So does the receipt that ends a
  transfer or a reversal (§24). A message that carries it must be
  signed by the executing agent, and the receiver treats an unverifiable resolution as
  absent. An approval is bound to the presented request by `request_payload_hash`.
- **Post-execution review (Actions §3.9).** `required_within_24h` and
  `required_post_execution` now have a protocol mechanism:
  - The executing agent needs a review endpoint, an escalation destination and, for
    `required_post_execution`, the ActionDescriptor's `post_execution_review_period`.
    If one is missing, the request is rejected with code `invalid_request` and the
    diagnostic `obligation_conflict` in `details`, before any effect (§3.9.1).
  - Deadlines run from the execution instant: the `ts` of the terminal result, in the
    asynchronous pattern too. The initial acknowledgment (`status: "accepted"`) never
    opens a review. `required_within_24h` is exactly 24 hours; `required_post_execution`
    adds `post_execution_review_period`; when both apply, both obligations are kept
    (§3.9.2).
  - The review uses `event` messages with payload types
    `arsiaprotocol.oversight/review-pending`, `review-decision` and `review-overdue`
    (§3.9.3). An objection starts the operator's remediation procedure but never
    changes the execution's terminal state or its records (§3.9.4).
  - A deadline reached without a verified decision is recorded as a `review_overdue`
    fact, and the overdue notice is escalated separately (§3.9.4).
- **Assets approvals (Assets §5.2).** A denied or expired transfer approval answers with
  the `error` of Actions §3.4 Path 2 or Path 3. No AssetTransferReceipt is issued for a
  transfer that never executed.

## 15. Effective obligation resolution

- **One resolution procedure (Core §4.3.10).** Compliance obligations are resolved per
  axis (oversight, audit, explainability, retention, residency) from identified
  sources. Profile names are never ranked against each other. The obligation rules
  are published in `profiles/arsia-obligation-rules.json`. In the provenance, a rule
  entry or a profile floor is identified by the SHA-256 of its RFC 8785 form, and an
  identity fact by the agent-id and its identity evidence (§4.3.10.2).
- **Composition (Core §4.3.10.5).**
  - Retention floors are compared by the `retained_until` instant each one produces
    from the same anchor.
  - Residency restrictions are intersected; an empty intersection is a conflict.
  - Oversight is a set of modes.
  - A profile default is not an obligation.
  - With no declaration and no floor, retention is the platform default `P90D`.
- **High-risk requests (Core §4.3.8 Rule 3; §4.3.10.3).** The composed oversight set
  must contain a mode other than `"not_required"`. A declared lower classification
  never lowers obligations, because this specification defines no authorized reduction.
- **Provenance in the audit record (State §7.1).** Covered records carry
  `obligation_resolution`. Their `declared_retention`, `effective_retention`,
  `retention_anchor`, `retention_source` and `retained_until` are derived from it and
  must not diverge from it.
- **Rejections (Core §4.3.10.6).** The wire error code stays `invalid_request`, with
  the specific diagnostic in `details`. Every compliance rejection, for any intent,
  produces an audit record with `rejection_cause: "compliance"`, whatever
  `audit_required` the message declares.
- **Rejection details (Core §4.3.10.6, §11.1; State §5.2, §8.4).** Each diagnostic's
  `details` carry exactly the members its rule defines, with the diagnostic member
  `true`, and may add `localized_description`. `missing_legal_basis` details have no
  `message` member; for a SET they may carry the entry's `pii_classification`. The
  closed details of State §8.4 also accept `localized_description`.
- **Onboarding (Identity §7.2 Step 7).** The gateway prepares the agent's authenticated
  context in Phase 1, CHECK-05 verifies it, and it is bound to the admission. It is
  one of the sources of the resolution.

## 16. Audit hash chain and tombstones

- **Construction (State §7.2).** Each chain value is the lowercase hex SHA-256 of the
  RFC 8785 form of `{"previous_chain_value": P, "record": R'}`. `R'` is the complete
  record, chain context included, without its own `hash_chain`; `P` is the previous
  entry's chain value, or `null` for the first entry. The four chain fields
  (`hash_chain`, `chain_id`, `chain_seq`, `chain_format`) are present together or not
  at all.
- **Conformance (State §7.2; Core §12).** Chaining is REQUIRED at the Compliance and
  Full levels and RECOMMENDED at Core.
- **Chains and queries (State §7.4).** A log may hold several chains. The query
  endpoint retrieves a chain by `chain_id`, ordered by `chain_seq`, with
  `after_chain_seq` as the cursor. A response that contains a tombstone is a chain
  response: every entry carries `chain_id` and `chain_seq`, and `next_cursor` is the
  integer `chain_seq`.
- **Permanent deletion (State §7.2, §7.3).** Only an operator-controlled maintenance
  path, separate from application roles, deletes a chained record. It writes a
  tombstone (`arsia-audit-chain-tombstone.schema.json`) carrying only the chain
  context, the position, the deleted record's chain value and the previous value.
- **Onboarding (Identity CHECK-04).** CHECK-04 requires the chain fields and verifies
  each returned chain.
- **Declared limits (State §7.2).** On its own, the chain does not detect a complete
  rewrite by the log owner, write-time omission or forks. Tail truncation goes
  undetected when the verifier holds no later head. A withheld chain can be noticed
  only against the operator's documented chains or an independently held head of
  that chain. A tombstone attests that a deletion occurred, not that it was
  legitimate.

## 17. Outbound requests and the status endpoint (BREAKING behaviour)

- **URLs of an agent (Core §6.6, §7.1).** Every URL at which an agent is contacted — `inbox`,
  `jwks`, the well-known endpoints, the status and result URLs — is at the origin established for
  it: the same scheme, host and port. A URL at another origin, accepted before, is not used. If
  your inbox, your JWKS or your results are on another host, serve them at your origin, for
  example through a reverse proxy, before you publish.
- **Where an origin comes from (Core §6.6 item 6).** The agent directory; for a broker, also a
  registry that your operator configured; for an agent in its onboarding, `agent_base_url`,
  provisionally, and only while no other source has established its origin. A message, a header or
  a document of the agent itself never establishes it. Two origins are compared by scheme, host
  and port: the case of a host name, an implicit port 443 and the text form of an IPv6 address
  make no difference.
- **Two sources that differ (Core §6.6 item 6).** When your directory and a registry that you
  configured give different origins for one agent-id, neither is used and the agent-id is not
  resolved: messages from it are rejected with `unauthorized`, and messages to it fail with
  `service_unavailable`. Correct the configuration before you deploy. Another eligible broker can
  still be selected.
- **An agent that is already registered (Identity §7.1.4 item 4).** An onboarding that states
  another origin for it is denied with `discovery_failed`, no request is sent to that origin, and
  the existing entry does not change. To move an agent to another origin, correct its entry first.
- **Endpoint URL (Core §6.6).** These URLs are absolute, use `https` in lower case, have a valid
  host, port and percent-encoding, and carry no user information and no fragment. The last label
  of a host name is not a number (`host.1`, `host.0x7f`): some URL parsers process such a name as
  an IPv4 address and convert it or reject the URL. A label that only starts with a digit
  (`7server`) is accepted. The schemas enforce the form (`endpoint-url`). The WebSocket endpoint
  keeps the scheme `wss` and is compared by host and port.
- **Connection address (Core §8.4 rule 2).** A connection to an address that is not globally
  reachable — loopback, private, link-local — needs the operator's authorisation for that origin,
  checked on the connection itself. A deployment on an internal network has to configure it:
  without it, agents with internal addresses become unreachable. If your network translates
  between IPv4 and IPv6 with a prefix of its own (NAT64), configure that prefix, unless the
  implementation learns it by a mechanism that you trust, such as Router Advertisements (RFC
  8781). An address under that prefix is then checked, and authorised, as the IPv4 address it
  carries: authorise the IPv4 address, because an authorisation that names only the translated
  IPv6 form gives no access to it.
- **Redirects (Core §8.4 rule 3).** No redirect is followed, on any request to an agent, a broker
  registry or an Authorization Server. Turn off automatic redirection in the HTTP client and
  correct the directory entries that relied on one. A 304 answer to a conditional request keeps
  its meaning.
- **Broker lists (Routing §7.2).** A registry that your operator configured gives the origin of
  the brokers it lists. A list served by another party, such as the recipient, does not: the agent
  directory or a configured registry has to give the origin of each broker.
- **Status endpoint (Core §8.1; Actions §4.3).** It answers 202 while the operation has not ended,
  and 200 when it has: with the terminal envelope (`application/arsia+json; v=2`) or with the
  status object (`application/json`), whose `result_url` returns the same envelope. Accept both
  forms, told apart by `Content-Type`. Verify the signature and the binding of the envelope in
  both — `from`, `to`, `correlation_id` and `root_request_id` — and never take the outcome from
  the status object. An acknowledgment, a `pending_approval`, a `pending` or `escrowed` receipt
  and a relay receipt are not terminal envelopes, the payload of a terminal envelope is an outcome
  of the operation requested, and the result of an action carries `obligation_resolution`,
  whatever its payload type. A receipt that ends a transfer is read apart (§24). A
  `response` with the status `accepted` is always an acknowledgment and now requires `status_url`.
  A terminal `error` returned with 200 is the outcome of the operation, also when its code is
  `conflict`, after the same verification. `result_url` is now required on `completed` and on
  every `failed` object, also for an action that never entered EXECUTING.
- **When the outcome cannot be obtained.** A missing or refused URL, a `Location` that differs
  from `status_url`, or an incomplete answer leaves the outcome unknown, not failed. You can send
  the same envelope again if it has an `idempotency.key` and the recipient would still accept it:
  until `expires_at` plus the clock-skew tolerance, and with the access token to which the
  envelope is bound; when that token is unavailable or no longer admissible, the envelope must not
  be sent again. Read the answer by its status. HTTP 200 with the verified terminal envelope is
  the outcome, `conflict` included. After HTTP 409, repeat only when the answer has a valid
  `conflict` envelope, whose signature you verified and which answers your request, and a valid
  `Retry-After`: a number of seconds counted from the reception of the answer, or a date in one of
  the three formats of RFC 9110. After any other 409 the outcome stays unknown. The protection
  against a second execution is the one of Core §10.2 and §10.3, within the retention of the key
  (Core §8.4 rule 5, §11.3). Do not use this recovery for a request without an `idempotency.key`.
- **Over WebSocket (Core §8.2, §8.4 rule 5, §11.3).** A frame has no HTTP status and no
  `Retry-After`. An `error` that answers a repeated request, whatever its code, can be the
  rejection of the repetition or the stored outcome of the operation. When it does not show which,
  the outcome is unknown: do not report a failure, and do not repeat the request because of that
  error alone. This includes `internal_error` and `service_unavailable`: their backoff still
  applies to an error that answers the first transmission, and to errors over HTTP. A verified
  `response` is the outcome, and so is an `error` with content that only the outcome can have,
  such as `oversight_decision`. Use another recovery that is available, such as the status URL.
  The protocol defines no signal that tells the two cases apart.
- **Transfer receipts (Assets §3.2.1).** A `pending` or `escrowed` receipt gives the status URL,
  in `Location` or, over a transport without HTTP status semantics, in the new optional
  `status_url`. The subsequent receipt is retrievable there and is accepted after its
  `expires_at`, once its signature and its binding to the transfer are verified.
- **Onboarding (Identity §7.1.4).** Every connection to the external agent, in every phase, goes
  to the origin of `agent_base_url`. A decision that cannot be delivered there is recorded and not
  sent elsewhere.

## 18. Requests without an envelope (BREAKING behaviour)

- **What changes (Core §6.7).** The status URL, `result_url`, the audit trail and an action
  registry that the operator restricts are read with `GET`. Every such request now presents an
  access token, and a DPoP proof when the token is bound. An implementation that answers them
  without authentication does not conform. Discovery, capabilities, JWKS, the IdentityRecord and
  the unrestricted action registry keep their access rules.
- **The method.** `GET` is the only method of these resources. Verify it first: answer 405 with
  `Allow: GET` to another method that your server implements, whatever the credentials and whether
  or not the operation exists. This protocol says nothing about a method that your server does not
  recognise or implement, for which RFC 9110 §9.1 recommends 501.
- **The proof (Identity §3.3).** `htm` is the method of the request: `POST` for the delivery of a
  message, `GET` for these requests. `htu` is the URI requested, without query and fragment.
  Accept `GET` proofs only for `GET` requests. With a bound token, present a new proof in every
  poll, page, repetition and retrieval from `result_url`: turn off the automatic repetition of
  `GET` in the HTTP client, which would send the same proof again.
- **Who reads a status or a result.** The agent that made the request (`sub` equal to its `from`),
  with a token for the agent that serves the URL (`aud`) whose scope satisfies the `capabilities`
  of the request. A token issued later is accepted. Keep, with each operation, its requester, its
  capabilities and its clock skew tolerance. When the query of the URL identifies the operation,
  look for it with the whole URL, and keep each `jti` for the largest tolerance used at that path.
- **The answers.** 401 without a valid token or proof; 404 for an operation that does not exist or
  that another agent requested, without a difference between the two; 403 for the scope; 410 for
  an expired resource. A 401, a 403 and this 404 carry `WWW-Authenticate`, with
  `insufficient_scope` in the 403 that another scope would avoid. A refusal is never an ARSIA
  envelope, and every response carries `Cache-Control: no-store`.
- **The requester.** A refusal does not state the outcome of the operation. Answer a nonce
  challenge with a new proof, or obtain another token, and retrieve again. Do not conclude that
  the operation failed, and do not send the request again because of a refusal (Core §8.4 rule 5).
- **The audit trail (State §7.4).** `arsiaprotocol.assets.audit.read` is now accepted, for the
  records with `event_type` `asset_transfer`. Apply the authorization, and the restrictions of
  policy, before the filters, the count and the pages. Refuse a query with `chain_id` with 403
  unless the request may read every entry of the chain; a chain that it may read whole is returned
  in pages as before. Do not use 404 to refuse a query: it means that the endpoint is not served.
- **The action registry (Actions §2.3).** A registry served without authentication keeps its
  caching headers. A restricted one is served with `no-store`, to the agents that the operator's
  policy admits.
- **The infrastructure router (Identity §7.7).** It verifies the token and the authenticated
  context in a request without an envelope too. The obligations, the risk level and the forwarding
  were decided for the original request, and a retrieval does not execute the action again.
- **Onboarding (Identity §7.3, §7.5).** The gateway presents a probe token also in CHECK-01, in
  the audit queries of CHECK-04 and in Phase 4, each with only the capabilities that it needs. It
  retrieves every page of each chain, and a chain that it does not obtain whole fails CHECK-04. As
  the agent that answers, send `next_cursor` while `has_more` is true, and a `total` on every page
  that counts the tombstones and does not go down during the retrieval. A refusal fails CHECK-04,
  after a nonce challenge is answered; in Phase 4 it leaves `provenance_verified` `false`.
- **Authorization Servers.** No new capability, claim or token format. An Authorization Server
  that issues probe tokens needs a policy for `arsiaprotocol.audit.read` and for the capability of
  the CHECK-01 message, and the external agent has to trust that issuer for its own audience
  beforehand (Core §6.5).
- **Not covered.** The content of the DPoP proof in the WebSocket `auth` frame is not defined yet.
  How a sender reads a result directly from the recipient of a message with a data residency zone
  is not changed (§17). The queries of the audit trail are in §19.

## 19. Queries of the audit trail (BREAKING behaviour)

- **What changes (State §7.4, Core §6.7).** An agent refuses an audit query that is not valid with
  HTTP 400. An agent that ignored an unknown or repeated parameter, corrected a value or answered
  with an empty page does not conform.
- **Reading the query.** Verify the query before your framework decodes it: many decoders read a
  literal `+` as a space, keep one of two repeated parameters and accept an invalid `%`. Refuse a
  literal `+`, separate the parameters at `&` and `=`, decode each name and value once, as UTF-8,
  and look for repeated names after the decoding: `limit` and `%6Cimit` are the same name.
- **Values.** Refuse an unknown name, a parameter without a value, a value out of the domain of
  its parameter, an `after` later than `before`, and `chain_id` with a filter or with
  `after_record_id`. A valid value that no record has is different: it receives 200, no records
  and a `total` of 0.
- **Identifiers.** `chain_id` and `after_record_id` are UUID v4, compared by value: their case does
  not count. Compare the `chain_id` of the entries in the same way when you retrieve and verify a
  chain, and compute each chain value over the text that the record has (State §7.2).
- **Instants.** Compare instants, with every digit of the fraction. A leap second is later than the
  second before it and earlier than the next midnight. Many date libraries move `23:59:60` to
  midnight or refuse it, and cut a long fraction.
- **`limit`.** 100 by default. Reduce a value above 1000 to 1000. Refuse 0, a sign, a fraction and
  leading zeros.
- **Clients.** Write `+` as `%2B`, also in the offset of a timestamp, and a space as `%20`.
  Encoders of HTML forms, such as `urlencode` of Python or `URLSearchParams` of JavaScript, write
  a space as `+`: replace it by `%20`. Send no parameter that is not in the table.
- **Order and cursor.** Order the records by `processed_at` and then by the value of the UUID in
  `record_id`, in every page. Refuse with 400 an `after_record_id` that identifies no record that
  the request may read, with one answer whether it never existed, was deleted or is not
  accessible. A client that receives it starts the query again, or continues with `after`, one
  millisecond before the last `processed_at` that it has, and discards what it already obtained.
- **More pages.** A response with `has_more` `true` has at least one entry and a `next_cursor`. The
  response schema now requires both.
- **Positions in a chain.** `after_chain_seq` accepts 0, which gives the chain from its first
  entry. The last position, or a greater value, gives no entries and the same `total`.
- **Chains that do not exist.** An agent without unrestricted general access receives the 403 of a
  chain that it may not read whole: same status, header fields and body. With
  `arsiaprotocol.audit.read` and no restriction of policy, it receives 200, no entries and a
  `total` of 0.
- **Order of the answers.** 405 for another method, 401 for the token and the proof, with the
  nonce challenge, 403 for the agent, the capability and the policy, 400 for the query, and then
  403 for the chain. A 400 carries no `WWW-Authenticate`, and carries `Cache-Control: no-store`.
- **No snapshot.** Each page is evaluated on its own. Between two pages the trail and the
  authorization can change, and `total` with them (State §7.4, Consistency between pages).

## 20. Audit records of financial transfers (BREAKING shape)

- **What changes (Assets §6.1; State §7.1).** The MiFID II audit record is no longer a separate
  structure. It is the `ArsiaAuditRecord` with `event_type` `asset_transfer`, the record that the
  receipt of the transfer references, with the financial members of Assets §6.1.1. The audit query
  endpoint returns it, and the chain value commits to it. `arsia-mifid-audit-record.schema.json`
  is now a specialisation of `arsia-audit-record.schema.json`.
- **Names.** `audit_id` is `record_id`, `created_at` is `processed_at`, `status` is
  `transfer_status`, and `compliance_profile` is `compliance_profile_resolved`, next to
  `compliance_profile_declared`. The payer and the payee are `payer_agent` and `payee_agent`;
  `from_agent` and `to_agent` are the sender and the recipient of the message. The other members
  keep their names.
- **When it applies.** The three conditions of Assets §6.1 do not change, and they do not depend
  on the profile that the record shows. A currency transfer of an entity that declares itself
  regulated needs these members under any profile, or without a `compliance` field.
- **One record for each stage.** Write a record for every receipt, and reference it in the
  `audit_id` of that receipt: a `pending` receipt and the `completed` one that follows reference
  two records. Link the later records with `original_audit_id` (Assets §3.2.1). Never rewrite a
  record. A receipt that you deliver again keeps its `audit_id` and adds no record, also when a
  new message carries it with the same `idempotency.key`.
- **An identifier for each record.** The creation and the timeout of an escrow document the same
  request. Do not derive `record_id` from the message alone: the two records would have one
  identifier, and the second would reference itself.
- **Denied and expired transfers.** Their record has no `transfer_status`, `initiated_at`,
  `provider_reference` or other member of an execution. Do not record them as `failed`: `failed`
  is the status of a receipt. `approver_id` names the agent that approved or denied, and is absent
  when the approval expired. `approval_timestamp` exists only for an approval.
- **Refusals.** When you refuse a valid request with an `error`, write its record with
  `error_message_id`, the `id` of that `error`. Without it, an auditor cannot tell a transfer that
  was approved and refused from one that was approved and waits.
- **Reversals.** A reversal that is held, denied, expired or refused has a record of its own, which
  documents the AssetTransferReversal and references the completed record of the original transfer.
  One that names no completed transfer has none.
- **Amounts.** `amount` keeps the requested amount, also after a partial execution.
  `actual_amount` is the processed one, and only the record of a completed transfer has it.
- **Units.** `currency_or_unit` follows the pattern of its `asset_type` (Assets §3.1.1) in the
  records, and one of the two patterns in the receipts. The schemas now verify it.
- **Retention.** A MiFID II audit record is kept for at least 1827 days from its `processed_at`,
  whatever its profile. Under another profile, or none, the retention fields keep the result of
  the resolution and only `retained_until` is later.
- **New filters (State §7.4).** `payer_agent`, `payee_agent`, `payer_agent_prefix`,
  `payee_agent_prefix`, `transfer_status`, `initiated_after`, `initiated_before`,
  `currency_or_unit`, `amount_min` and `amount_max`. Every agent that serves the endpoint supports
  them; one without asset transfers returns no records. Compare amounts as decimals, never as
  binary floating point, and prefixes by whole segments.
- **Results are historical.** A filter selects records, not transfers. `transfer_status=pending`
  also returns the first record of a transfer that was completed later. Use `payment_reference` to
  obtain every stage.
- **Who can read the financial data.** An agent that already holds `arsiaprotocol.audit.read` will
  also read the parties, the amounts and the references of the transfers, and so will the probe
  token of an onboarding gateway. Review these grants before the migration. Give
  `arsiaprotocol.assets.audit.read` to the agents that need only the transfers, and restrict the
  others by policy. Do not remove members from a record: its chain value would not verify. To let
  an agent retrieve a chain whole without the financial data, keep the records of transfers in
  chains of their own.
- **Existing records (State §7.1, §7.4).** Do not change the records that were already written, do
  not add members to them, and do not change or replace their chain values: compute a chain value
  again only to verify it. When you start to write the
  new shape, fix for each chain the `chain_seq` of its last entry, and write these positions in
  the audit policy. For records without chain fields, fix the list of their `record_id`s. Do this
  before you write the first new record: later, the members of a record do not tell when it was
  written.
- **Writing and reading.** Verify each record that you write with
  `arsia-audit-record.schema.json`, and with `arsia-mifid-audit-record.schema.json` where Assets
  §6.1 applies by any of its conditions. The former shape is an exception for reading alone:
  `arsia-audit-query-response.schema.json` admits it in a response that shows the origin of the
  record, `migration_chain_seq` in a query for a chain and `migration_record_ids` in any other. A
  record that you write never benefits from it. The two shapes can have the same members, as the
  record of a transfer outside Assets §6.1 with only `payment_reference`: the writing schemas
  accept it because it meets the present contract.
- **Filters over existing records.** The records written before the migration lack most of the
  members that the new filters name. An answer states in `former_records` how many of them the
  filters could not evaluate and could have selected: filters that no record satisfies together,
  such as equal limits of initiation, or limits of amount without an amount of the scale of the
  currency between them, count none. When you can no longer tell whether Assets §6.1
  applied to the transfer of a record, count it: the number is conservative. A client that
  receives it looks for those records by
  `payment_reference`, `event_type`, `compliance_profile`, dates or chain.
- **Clients of the audit endpoint.** The earlier response schema admits no other members, so a
  client that validates with it refuses an answer with `migration_chain_seq`,
  `migration_record_ids` or `former_records`. Update the clients, onboarding gateways included,
  before the agents migrate. A client should check what an answer states about the origin (State
  §7.4): a migration position that is an entry of the chain, a tombstone included, and not greater
  than `total`; identifiers of `asset_transfer` records of the page, each once; and each member in
  the answer to its kind of query. An agent without records from before its migration never sends these
  members.
- **Separate MiFID II records.** The records of the former `arsia-mifid-audit-record.schema.json`
  were never returned by the endpoint. Keep them until the end of their retention of 1827 days.
  They are not converted.

## 21. Receipts of a transfer (BREAKING behaviour)

- **What changes (Assets §3.2.1).** A receipt reports a transfer that the agent submitted to the
  provider. A request that you do not submit gets an `error`, never a receipt, with the code of
  Core §11.2 for the condition, such as `service_unavailable` for a provider that you could not
  reach. Two cases stay apart in the audit trail:
  - a message that you reject while you validate it (Core §5.2) is not a transfer: its records are
    those of State §7.1, and it has no `asset_transfer` record. A request whose valid token does
    not cover every capability that it lists is rejected there, with `forbidden` (Core §6.4), and
    so is a request that your obligation resolution rejects, with `invalid_request` (Core
    §4.3.10.6; §24 below). Only the second is a compliance rejection;
  - a request that passed validation and that you refuse before submitting it — for example
    because of a policy or limit applied after validation, its state, or a provider that you
    could not reach before sending anything — has the record of the refusal of Assets §6.1.1,
    with `error_message_id`.

  Assets §3.2.1 (Error or receipt) states both. The stage and the cause of the decision tell
  them apart, not the code: `forbidden` also answers a denied or an expired approval.
- **`failed` means a confirmed failure.** Send `failed` only when the provider confirms that the
  transfer it received was rejected or could not be executed, or when an escrow holder returns
  the value. `failure_reason` states the provider's reason. A timeout is not a reason.
- **Undetermined outcomes.** After a timeout, a lost answer or an interruption, you do not know
  whether the provider executed the transfer. Do not send `failed`, and do not submit the
  transfer again: keep the idempotency reservation (Core §10.2) and reconcile the same operation
  with the provider. If you have not answered yet, answer asynchronously: a `pending` receipt for
  a transfer, and the `accepted` acknowledgment with a status URL (Actions §4.3) for an escrow
  creation or a reversal, whose receipts are never `pending`. A repetition of the request gets
  `conflict` meanwhile (Core §10.3). Once the provider confirms the outcome, deliver its receipt
  as a subsequent receipt; a `completed` or `failed` receipt is then the response that a
  repetition receives. A provider that you cannot reach while you reconcile confirms nothing, and
  an outcome that it confirms again gets no other receipt and no other record.
- **`pending`.** It states that you have not confirmed the outcome yet, not that the transfer has
  not settled: after a timeout the provider may already have executed it.
- **The key of a subsequent receipt.** Its `idempotency.key` is `receipt:{audit_id}`, with the
  `audit_id` of the receipt. Earlier revisions of this draft had
  `receipt:{payment_reference}:{status}`: two receipts of one transfer with the same status, as
  those of the creation and of the dispute of an escrow, shared a key, so the second was taken for
  a delivery of the first; and a long `payment_reference` made the key exceed the 128 characters of
  Core §4.3.2. Assign the `audit_id` once, when you issue the receipt, and keep it and the key in
  every delivery. A requester that computed the key from the reference and the status has to stop.
- **The status URL.** It answers 202 until the transfer ends, also after an `escrowed` receipt, and
  then 200 with the receipt that ended it: the same signed message that you deliver. It never
  returns a `pending` or an `escrowed` receipt.
- **Requesters.** A `pending` receipt, or the acknowledgment, does not end the transfer. Do not
  send the transfer again under a new `idempotency.key` to find out what happened: wait for the
  subsequent receipt, or retrieve it from the status URL. A `pending` or an `escrowed` receipt
  that could not be delivered cannot be retrieved: the status URL answers 202 while the transfer
  is in course, and then returns the receipt that ends it. Its absence is not a failure, and is no
  reason to submit the transfer as a new one.
- **`initiated_at`.** It is the instant at which you submitted the operation to the provider: the
  transfer, or the reversal. Do not invent it and do not copy it from another operation. A
  reversal has its own, later than the completion of the transfer that it reverses; the receipts
  of one escrow keep the instant of the escrowed transfer.
- **`amount`.** In a `completed` receipt, the amount processed. In any other receipt, the amount
  that you submitted; for a failed reversal, the amount whose reversal was requested. The record
  keeps the requested amount and has `actual_amount` only when the stage is completed.
- **`settled_at`.** It is the instant of the settlement that the provider states. When the
  provider does not state it, omit it. Do not write the instant at which you received the
  confirmation.
- **Escrow.** The first receipt of an escrow is `escrowed`, or `failed` when the provider confirms
  that the value could not be held. Reserve the return of a cancellation before you instruct the
  provider, reconcile it while its outcome is uncertain, and issue its `failed` receipt only after
  the provider confirms the return (Assets §4.2.4).
- **The reversible balance (Assets §3.3.1, §3.3.2).** What can be reversed is the amount that the
  provider processed, not the one that was requested: after a partial execution it is lower, and a
  reversal without `reversal_amount` reverses that amount. Subtract the amount actually reversed of
  each completed reversal, and the requested amount of each one whose outcome is undetermined.
  Verify and reserve in one atomic step before you submit a reversal, so that two concurrent ones
  cannot exceed the balance together; a repetition of the same reversal reserves nothing more. A
  failed reversal releases its amount. Refuse what does not fit with the code of the first case
  that applies: `conflict` for a full reversal when a partial one was processed or is
  undetermined; `invalid_request` for an amount that exceeds what the completed reversals leave,
  which includes another full reversal after a completed full reversal; `conflict` when only a
  reservation keeps it from fitting. A repetition with the same idempotency key is not another
  reversal (Core §10.3).
- **The reference of a reversal receipt.** It is a new `payment_reference`, of 1 to 128 characters
  and different from that of the transfer. A requester verifies both when it reads the receipt
  (Assets §3.2.1, §3.3.2). `{original_reference}-REV-{sequence}` can exceed the 128 characters: use
  another form then. Never give a reversal the reference that another reversal of the same
  transfer has had, a failed one included, also after a restart. Keep the reference of a reversal
  in every delivery of its receipt, at the status URL and in the response to a repetition.
- **The window of a reversal without `settled_at` (Assets §3.3.2).** The windows run from the
  settlement of the transfer. When its receipt has no `settled_at`, do not count them from
  `initiated_at`, from `processed_at`, from the `ts` of a message or from the instant of the
  confirmation: ask the provider. Refuse with `service_unavailable` when you cannot ask it for the
  moment, and with `conflict`, without `reversal_window_exceeded`, when a condition that will not
  change keeps it from establishing it. `reversal_window_exceeded` is for an expiry that was
  established; `settled_at` and `window_expired_at` are in the details only when you know the
  instant of the settlement.
- **ICT incidents.** The classification of Assets §6.2.1 follows the cause of the failure and does
  not change. An incident candidate (§6.2.2) is generated when the agent's criteria are met, whatever
  the receipt or the `error` that answers the transfer; a timeout that succeeds on retry need not
  be one. ASSETS-08 states the three cases.

## 22. Payload of the documented transfer messages (BREAKING behaviour)

- **What changes (Assets §6.1.5).** Earlier revisions said that the `description` of a transfer, the
  `reversal_reason` of a reversal and the `release_condition` of an escrow were logged in the audit
  trail. No audit record has them: an `asset_transfer` record has the hash of the payload, and a
  hash does not give the payload back. You now keep the payload of every AssetTransferRequest and
  AssetTransferReversal for which you write an `asset_transfer` record, whether or not Assets §6.1
  applies to the transfer. `metadata` is part of that payload: it gets no member in a record, no
  query and no authorisation of its own.
- **For how long.** For as long as you retain a record that documents the message: until its
  `retained_until`, with any extension, and during the archive of State §7.3. The creation and the
  timeout of an escrow document the same request: keep its payload until you retain neither record.
- **How.** Encrypted at rest (State §10.4), and within the residency zone of the message. The
  representation and the storage are yours. What you recover is the payload from which the hash of
  the record is computed. You recover it without the sender, the provider or a broker, after the
  keys of the message are rotated, replaced or revoked, and after a restart: do not rely on
  decrypting a retained JWE with a key that you may no longer hold.
- **Retention list (Assets §6.1.2).** Keeping only the `payload_hash` of a request no longer
  conforms. The reversal message and its receipt, and the approval messages, are retained as before.
- **Encrypted messages.** The record of an encrypted request or reversal has `plaintext_hash`, which
  Core §5.3.1 only recommends in general. Compute it from the payload that you decrypted and
  validated, or that you encrypted, and `payload_hash` from the JWE string of the envelope: never
  one from the other. The schema cannot require the member, because a record does not state whether
  its message was encrypted.
- **Recovery.** By a procedure of your operator: the protocol defines no endpoint, message or
  capability for it, and the audit trail endpoint returns no payload. Authorise the recovery of
  payloads specifically — `arsiaprotocol.audit.read` and `arsiaprotocol.assets.audit.read` alone do
  not grant it — and give a payload only to a party that may also read its record. Verify both
  authorisations before you show anything: a party without them gets the same refusal whether or not
  the record exists, and whatever became of the payload. Verify the payload against the record
  before you give it, and give it with the record and the name of the member that verifies it.
- **One payload for one message.** You keep the payload of a message once, whatever the number of
  records that document it. A record that you write later for the same message keeps nothing again,
  and does not restore a payload that was erased or lost before: an erasure and a loss hold for
  every record of that message. Each recovery is still decided for the record that is asked for:
  verify the two authorisations for that record, and the payload with that record.
- **Outcomes.** Recovered, Refused, Unavailable — kept, and given later — or Erased. Do not present
  one as another. Give the payload with its record, whole, so that the receiver verifies it with
  what it is given. Before you state a loss, try every form in which you hold the payload: a copy
  that does not verify is no loss while another form verifies. A payload that you can recover in no
  form that verifies, without a determination, is lost: say so, do not call it an erasure, and keep
  saying so while what you keep cannot be given. Losing a storage key is losing the payload only
  when you have no other way to recover and verify it.
- **Erasure.** Erase a payload before the end of its period only under a determination of your
  operator (State §5.3.2), and keep its evidence: the `record_id`s, the instant, the reason and a
  reference to the determination. Change no record, no hash and no stored chain value. A payload is
  erased when you hold it in no form: removing a copy while you still retain the message of Assets
  §6.1.2 erases nothing. A determination erases a payload that you hold: it does not turn a payload
  that you had lost into an erased one, it changes nothing of an earlier message of which you kept
  only the hash, and, asked again for the same payload, it leaves the evidence of the erasure as it
  is. An Erased answer gives the evidence for the record that was asked for, and names no other
  record.
- **Adoption.** The section applies from the moment at which you adopt it, which is a reference of
  its own. Fix its evidence once, as you fixed that of the migration of the financial members (§20),
  and do not change it afterwards: the position of each chain, the records without chain fields and,
  for each message that those records document, what identifies it and whether you then held its
  whole payload. Use the positions and the list of the migration when the two are the same moment.
  Keep that evidence for as long as you retain a record of an earlier message: deleting the record
  that documented it before the adoption does not make the message a later one. The evidence is
  yours: do not change `migration_chain_seq`, `migration_record_ids` or `former_records`, add
  nothing to a record or to a tombstone, and do not tell an earlier message by the absence of
  `plaintext_hash`.
- **Earlier messages.** Keep from the adoption the payload that you still hold of an earlier
  message: if you lose it afterwards it is lost, and you do not answer that only the hash was kept.
  For an earlier message of which you kept only the hash, where that was allowed, the procedure says
  so: also for a record that you write later for that message, such as the timeout of an escrow that
  was created before, which then has no `plaintext_hash`. When you hold the payload of an earlier
  encrypted message and the record that is asked for has no `plaintext_hash`, give the payload, if
  at all, with the statement that the record does not verify it, never as Recovered. A reversal that
  you accept after the adoption is kept, also when it reverses an earlier transfer. Never add
  `plaintext_hash` to the record of an earlier message.
- **Conformance.** ASSETS-11 exercises the procedure as your operator provides it. ASSETS-07 expects
  `plaintext_hash` in the record of an encrypted request.

## 23. Explanations kept and recovered (BREAKING behaviour)

- **What changes (Actions §5.3).** Earlier revisions said that the explanation is included in the
  audit record and that an auditor with `arsiaprotocol.audit.read` retrieves it through the audit
  trail query endpoint. No audit record has it: a record has the hash of the payload, and the
  endpoint returns records. If you implement the Actions primitive you now keep the payload of each
  message in which you give an explanation, so that the explanation can be recovered and verified.
  Actions §5.3 applies the rules of Assets §6.1.5 (§22) by reference: if you already implement them
  for transfers, you reuse the same store and the same procedure.
- **Which messages.** Each `pending_approval` and each `response` that you send with an
  `explanation` and that one of your audit records documents, whatever the reason for which the
  explanation was given: required by the ActionDescriptor, required by the resolution of the
  obligations, recommended, or voluntary. A message without an explanation is not concerned. You
  keep the whole payload, not the explanation alone: the hash of the record is that of the whole
  payload. A recovery therefore shows the `result` of the action too, and the authorisation that
  your operator gives has to cover it.
- **Which records.** Those that you already write: Record 2 of an oversight cycle and, when the
  approval expires, the `approval_expired` record, which documents the same `pending_approval`; and
  the record of the terminal response, which Actions §3.5, §3.7 or `audit_required` requires. Keep
  the payload of a `pending_approval` once, until you retain neither of its two records.
- **One record that is new.** When an explanation is required of a terminal response and nothing
  else requires its record — the audit obligation is not true and the ActionDescriptor has
  `audit_required` `false`, which a risk level below 5 admits — write the record of that response.
  Write that record alone: the audit obligation of the request does not become true, the resolution
  that the response reports keeps its `audit` axis as resolved, and no record of the request is
  required. A voluntary explanation creates no such record: if you write none, Actions §5.3 requires
  nothing to be kept of the message; if you write one, the message is kept like any other.
- **After a denial, an expiry or a failure.** The execution ends with an `error`, which has no
  explanation. Go on keeping the payload of the `pending_approval` that had one.
- **Encrypted messages.** You are the sender. Keep the payload that you encrypted: you cannot
  recover it from the JWE that you sent. The record of such a message has `plaintext_hash`, computed
  from that payload, and `payload_hash`, computed from the JWE string.
- **Recovery.** By the procedure of your operator (§22): asked for one record by its `record_id`,
  with the authorisation to recover payloads and the right to read that record verified before
  anything is shown, and with the four outcomes. A `record_id` that no record has, a record that
  documents no such message and a party without the authorisations get the same refusal. The audit
  trail endpoint returns no payload, and `arsiaprotocol.audit.read` alone does not grant the
  recovery.
- **Erasure.** Only under a determination of your operator, with its evidence, and without changing
  a record, a hash or a stored chain value. The determination has to cover every obligation to keep
  that applies to the content, including what Assets §6.1.2 has you retain.
- **The asynchronous pattern (Actions §5.1).** The explanation that `explainability_required`
  requires is required of the terminal result, not of the acknowledgment with `status` `"accepted"`.
  You may give an explanation in the acknowledgment. It does not take the place of one that is
  required of the terminal result, and it is kept only if you write a record of the acknowledgment.
- **`explanation` is never `null` (Actions §3.2).** Omit the member of a `pending_approval` when you
  give no preliminary explanation. The message schema already refused `null`.
- **Audit records of an execution (Actions §2.1).** With `audit_required` `true` you write the
  record of the request and the record of its terminal response or error. The timestamp of execution
  is the `ts` of the terminal result: put it in the `timestamp` of the record of that result.
  `processed_at` is the instant at which you wrote the record.
- **Adoption.** The section applies from the moment at which you adopt it, a reference of its own
  that can be the moment at which you adopt Assets §6.1.5. Fix its evidence once: for each earlier
  message, whether you then held its whole payload, its explanation alone, or the hash alone. Change
  no earlier record.
- **Earlier messages.** Keep from the adoption the payload that you hold. Where you kept the hash
  alone and nothing required more — the explanation was voluntary, or required by the resolution
  alone — the procedure says so. If you kept the explanation and not the whole payload, go on
  keeping it, protected like a payload: give it with the statement that the record does not verify
  it, never as Recovered; answer Unavailable while you cannot give it; and state its loss as a loss
  if you no longer hold it and no determination erased it. Where the ActionDescriptor required the
  explanation, earlier revisions already had it preserved: if you kept nothing, state the loss of
  the explanation. Where another section already had the whole message retained, as Assets §6.1.2
  does for messages of a transfer, a missing payload is lost, whatever you kept of the explanation.
  An `approval_expired` record that you write after the adoption for an earlier encrypted
  `pending_approval` has `plaintext_hash` when you held its whole payload at the adoption, and none
  when you held the hash alone or the explanation alone.
- **Conformance level.** These requirements are of the Actions primitive, at the Full level. The
  Compliance level keeps what it had: it gives the explanations that are required and writes the
  records of Actions §3.5 and §3.7.
- **Conformance.** ACTIONS-22 exercises the procedure as your operator provides it.

## 24. The resolution that a receipt carries, and the answers of an escrow (BREAKING behaviour)

The envelope and the schemas do not change: the wire version stays `2.0`, and
`payload.obligation_resolution` is the member that §14 and §15 introduced. What changes is which
messages have to carry it, and how some requests are answered. An implementation can fail these
requirements without any change in the shape of its messages.

- **If you process transfers (Core §4.4.8; Assets §3.2, §3.2.1, §3.3.2).** The receipt that ends a
  transfer or a reversal — `completed` or `failed` — carries the resolution of the request in
  `payload.obligation_resolution`: beside `result` in the direct response, and beside `args` in a
  subsequent receipt, which is a `request`. A `pending` or an `escrowed` receipt and the
  acknowledgment may carry it and need not. The `error` with which you end a request that you had
  resolved carries it, as before.
- **Whose resolution, and when it is computed.** It is the resolution of the request that the
  receipt answers: the one that `original_request_id` names, and for a reversal that of the
  AssetTransferReversal, not that of the transfer. Compute it once, when you resolve the request,
  and keep it: the receipt that you issue days later, after an approval, a restart, a
  reconciliation or the timeout of an escrow, carries that same resolution, whole. Do not resolve
  the request again when you issue the receipt, and do not let a later change of your
  ActionDescriptor, of a policy or of your risk assessment change what you report. Whether a
  message has to carry the resolution and which one it carries are two questions: a message that
  carries it where it is optional — a `pending` or an `escrowed` receipt, the acknowledgment —
  carries that same one, whole.
- **A request that your resolution rejects (Core §4.3.10.6; Assets §3.2.1).** Reject it with
  `invalid_request` before any effect: reserve and submit nothing, create or change no escrow, and
  issue no receipt and no response of the operation. Its record is the record of the rejection
  (State §7.1), not a record of a transfer. This applies to a transfer, to a reversal and to each
  message of an escrow, at the agent that receives it. The rejection occurs while the message is
  validated (Core §5.2, step 12): its record has `event_type` `"error"`, `rejection_cause`
  `"compliance"` and the `id` of the rejected message in `correlation_id`, and holds the rejected
  resolution. A request whose valid token does not cover every capability that it lists is
  rejected in that step too, with `forbidden` (Core §6.4): that authorization failure alone is
  not a compliance rejection. A request that passed validation and that you refuse afterwards,
  before submitting it, is another case: it has the record of its stage (Assets §6.1.1; §21
  above).
- **The envelope of a subsequent receipt (Core §4.2.1, §4.2.4; Assets §3.2.1).** It is a new
  `request`, which replies to no message. Do not copy the `id` of the request that it reports on
  into `correlation_id` or `root_request_id`: it has neither, and names that request in
  `payload.args.original_request_id`. The `response` that acknowledges it replies to the receipt.
- **Three ways of obtaining a receipt.** The status URL and a repetition of the request return the
  terminal envelope that you stored, as it was signed (Core §10.3). Another delivery of a
  subsequent receipt can be a new signed message: the same receipt, with its `audit_id`, its
  `payment_reference`, its key and the same resolution. It does not replace the stored envelope.
- **If you receive receipts (Assets §3.2.1; Core §8.4 rule 5).** Verify of a subsequent receipt,
  besides its signature and its binding, its key — `receipt:{audit_id}`, exactly — and its
  capability, that of the operation that it reports. A receipt that ends the transfer and has no
  resolution still ends it: do not take the outcome for unknown or for a failure, and do not
  submit the operation again. Treat the resolution as absent, and note that the sender failed the
  requirement: these are three conclusions, and none follows from another. A resolution that is
  present and not valid makes the envelope invalid, and a signature that does not verify makes it
  unacceptable: neither ends anything. Over WebSocket, a subsequent receipt that ends the transfer
  and answers a repetition is the outcome. A `request` that has a `correlation_id` or a
  `root_request_id` is not a subsequent receipt, whichever message the member names: do not take
  it for the receipt of your operation.
- **A receipt that contradicts its resolution (Assets §3.2.1).** A receipt that reports a transfer
  or a reversal as submitted and carries a valid resolution whose `outcome` is `"rejected"` is
  inconsistent, and its sender failed: an agent rejects such a request and submits nothing. The
  receipt does not show which of its two statements is wrong. When it passes every verification
  and binding check, process the status that it reports as that of any receipt — only `completed`
  and `failed` end the operation —, do not rely on that resolution as evidence of the obligations
  under which the operation was submitted, and do not submit the operation again because of it.
- **What the requirement follows (Core §4.4.8, Scope).** What a message does, not its payload
  type. The response of a state operation, of an escrow message, of an echo or of a wrapped tool
  call is the result of an action like any other, and a type reserved to the protocol exempts
  nothing. The acknowledgment of a delivery — of a subsequent receipt, of an onboarding decision —
  reports the outcome of no action and needs no resolution. An agent that performs no resolution
  has none to report.
- **If you hold escrows (Assets §4.1, §4.2).** Answer each message to its sender: a release, a
  cancellation, a dispute and a dispute notification each get a `response` of the payload type of
  the request, with the resolution of that request, or an `error`; a release or a cancellation
  whose outcome at the provider is not confirmed gets the asynchronous acknowledgment first. That
  answer is never the receipt. The receipt of the release or of the return goes to the agent that
  sent the AssetTransferRequest, as a subsequent receipt, with the resolution of that request,
  also when the same agent sent both. A timeout has no sender to answer.
- **The messages of an escrow.** The release is a `request`, and names its escrow in
  `payload.args.payment_reference`: `metadata` is no longer an alternative. Only a `request` is a
  release, a cancellation or a dispute: a message of another intent that has one of those types
  causes no transition and is not answered as one. A release or a
  cancellation that the state of the escrow does not admit is refused with `conflict`. That is the
  outcome of the request, not the conflict of a repetition in course, and it does not by itself
  permit sending the request again. Reject an AssetTransferRequest whose `release_trigger` is a
  payload type of the `arsiaprotocol.` namespace with `invalid_request`. The record of a
  cancellation has the reason that the message states in `payload.args.cancellation_reason`, when
  it states one; otherwise — the member absent, empty or not a string — write a description of
  the fact, attribute no reason to the sender, and never copy a value that is not a string
  (Assets §4.3.3). Of its arguments a cancellation needs `payment_reference` alone; its signature,
  its authorization and the state of the escrow are verified as before.
- **Records of an execution that ends with a subsequent receipt (Actions §3.4, §3.5, §3.7).** That
  receipt is a `request`: there is no final `response` to record, and you invent none. The record
  of the outcome is the `asset_transfer` record of the stage that the receipt reports, whose
  `record_id` is its `audit_id`. Write it once. The chain of correlation identifiers of Actions
  §3.5 is that of a cycle that ends with a final `response` or `error`: the record of a subsequent
  receipt is reached by the `audit_id` of the receipt.
- **If you read a direct receipt (Assets §3.2, §3.2.1).** Its `payload.result` is the receipt
  alone, and it is bound by `correlation_id` and `root_request_id`: `original_request_id` belongs
  to the `payload.args` of a subsequent receipt. An `error` is read as an error whatever its
  payload type.
- **Records of a later stage (State §7.1; Core §4.3.10.5).** A record that you write for a request
  after you resolved it holds the resolution with which you accepted it, for its own retention
  anchor. Do not evaluate the request again from that anchor: with a declared `P181D` under a
  `P6M` floor, a transfer accepted on 28 February and completed on 1 March stays accepted. Retain
  that later record until the floor counted from its own anchor, here 1 September; its
  `effective_retention` stays `P181D`. A new request with that declaration on 1 March is rejected.
- **Duplicates (ASSETS-03).** The response to a duplicate request is the stored envelope, with its
  `id`, its `ts` and its signature. An earlier text of the test admitted another `id` and `ts`.
- **Corpus.** The expectations of the `transfer_outcome` scenarios state the resolution that each
  answer carries, and five envelopes of receipts carry it and were signed again (ITV-762, ITV-865,
  INV-305, INV-330, INV-442).
- **Conformance.** ASSETS-01, ASSETS-03, ASSETS-04, ASSETS-05 and ASSETS-09 state these points.

## 25. Details of a `forbidden` error, by the cause of the refusal (stricter validation)

The wire version stays `2.0`. No error code, HTTP status or member is added or removed. What changes
is which members `payload.error.details` has to carry in a `forbidden` error, and some forms that the
message schema accepted and now refuses.

- **What changes (Core §4.4.6, §11.2).** Core required the `required_capabilities` and
  `provided_capabilities` arrays of every `forbidden` error. That is the rule of Core §6.4, for a
  capability that the access token does not cover. Actions §3.4 requires the same code with the
  members of a denied or of an expired approval, Identity §7.7 with those of a risk level above the
  limit of the capability, and other sections with none: State §3.1.3 for a DELETE by an agent that
  is not the owner, Assets §4.1, §4.2.3 and §4.2.4 for the role of the sender in an escrow. A
  sender that provided the details required for another cause but omitted the capability arrays
  did not meet Core as it was written.
- **The details by cause.** `details` is REQUIRED in every `forbidden` error:

  | Cause | Members that `details` must include |
  |-------|-------------------------------------|
  | The token does not cover every capability that the message lists (Core §6.4) | `required_capabilities` and `provided_capabilities` |
  | A prior approval was denied (Actions §3.4, Path 2) | `oversight_decision` `"denied"`, `approver_id`, `reason` (a string or `null`) |
  | The approval deadline expired (Actions §3.4, Path 3) | `oversight_decision` `"expired"`, `deadline` |
  | The risk level of the action exceeds the limit of the capability (Identity §7.7) | `risk_level_exceeded` `true`, `max_risk_level`, `action_risk_level` |
  | Another rule that requires the code | Those that its section requires. When it requires none, an empty object is sufficient |

- **If you send these errors.** Send the two arrays whenever the token does not cover a capability
  of the message; an empty object does not answer that case. For another cause the arrays are
  optional. Whenever you send them, send both: `required_capabilities` lists every capability of
  the message, also those that the token covers, and `provided_capabilities` lists the entries of
  the scope as they are in the token. Do not expand a wildcard entry into the capabilities that it
  satisfies. Send a diagnostic only for what occurred, with the values of the decision, of the
  deadline, of the limit that you applied and of the action. A level that equals the limit is
  within it, and the request is not refused for it.
- **If you read them.** The code alone does not identify the cause. The capability arrays may
  accompany another diagnostic. Use the diagnostic and the context of the operation to determine
  the cause. If neither establishes it, leave the cause undetermined.
- **Stricter schema.** In a `forbidden` error the message schema now refuses forms that it
  accepted: `provided_capabilities` without `required_capabilities`, so that either capability
  array now requires the other; an `oversight_decision` that is neither
  `"denied"` nor `"expired"`; and a risk-level diagnostic that lacks one of its three members,
  whose `risk_level_exceeded` is not `true`, or whose levels are not integers from 0 to 10. A
  message with one of these forms validated before and does not validate now. The definition
  `error-details-risk-level-exceeded` is new. The conditions apply to the code `forbidden` alone.
- **What the schema does not decide.** Which cause occurred, and whether each member states the
  message, the token, the decision, the deadline, the descriptor and the policy, depends on the
  operation. An envelope that the schema accepts is not, for that, the error that the operation
  requires.
- **Transport.** These are requirements of `payload.error.details` in an ARSIA error envelope. A
  refusal of a request without an envelope is a transport-level response (Core §6.7, §11.1.1) and
  is not under them. An `error` that is the terminal envelope of an asynchronous operation is
  still returned with HTTP 200.
- **Corpus.** 29 vectors are added and no earlier vector changes: 7 valid errors, one for each
  cause and for the arrays beside each diagnostic (ITV-927 to ITV-933); 10 forms that the schema
  refuses (INV-497 to INV-506); and 12 envelopes that the schema accepts and that their operation
  does not admit (INV-507 to INV-518), in the `forbidden_details` scenario. The valid errors of a
  denial, of an expiry and of a DELETE that the state service refused carry the resolution of their
  request, as Core §4.4.8 requires of the error that ends a request that the agent had resolved. Of
  the earlier errors with the two arrays, 17 are accepted by the exact 2.0 schema and illustrate
  the structure alone: in six the provided capabilities satisfy every required one, in eight the
  provided array is not empty and does not cover them, and in three it is empty (ITV-282, ITV-311,
  ITV-388), which no valid token gives. Two more carry the arrays in a message of the 2.1 minor —
  ITV-675, valid under the compatibility procedure, and INV-80, invalid —, and are examples of the
  version rule (Core §4.1.1).

## 26. State keys: one reading of a key (stricter validation)

The wire version stays `2.0`. No member, capability or error code is added. What changes is how the
text of a state key is read, and some keys and grant patterns that the schemas accepted and now
refuse.

- **What changes (State §2.1.1).** A key is `{agent-id}/{scope}/{local-key}`, and an agent
  identifier can have a resource segment (Core §3.1). When that segment was a scope word, one key
  had two owners: `agent:a.b/agent/agent/x` was the entry `agent/x` of `agent:a.b` and the entry `x`
  of `agent:a.b/agent`. A key now has one reading, from its text alone. The second segment is the
  scope when it is a scope word — `session`, `agent`, `shared` or `global`, in lower case.
  Otherwise it is the resource segment of the owner, and the third segment is the scope. The owner
  is an agent identifier of Core §3, at most 256 characters long, and the local key is not empty.
  The reading does not depend on the sender of a request or on the existence of an entry, and
  nothing is normalised.
- **Reserved resource segments.** No key has an owner whose resource segment is `session`, `agent`,
  `shared` or `global`. Such an identifier stays valid in every other use — Core §3 is unchanged —
  and can be the grantee of a grant; the agent creates no entry and issues no grant. Every other
  identifier with a resource segment owns its keys as before, `Agent` included: a scope word is in
  lower case.
- **Whole identifiers.** The owner read from a key or from a pattern is compared with the `from` of
  a request whole and character by character, never as the beginning of a string.
- **The scope of a SET (State §3.1.2).** The `scope` of a SET is the scope read from its key. A SET
  with another scope that the operation admits is rejected with `invalid_request` and the details
  `{ "scope_mismatch": true, "existing_scope": "{scope}" }`, in which `existing_scope` is the scope
  read from the key. The answer is the same whether or not the key has an entry.
- **Reserved prefix (State §2.2).** `arsiaprotocol.` is reserved at the beginning of the local key
  that the reading gives, under an owner with or without a resource segment. After a later slash of
  the local key it is not reserved.
- **Grant patterns (State §3.3.1).** A pattern is read as a key is read. Its scope is `agent` or
  `shared`. Without an asterisk it is a whole key. With one, which is its last character, it names
  the owner and the scope whole, and what follows the scope segment can be empty. A pattern covers
  no key whose local key begins with the reserved prefix. An exact pattern has at most the 512
  characters of a key, and a prefix at most 513 with its asterisk. The pattern that a GRANT returns
  is exactly the one of the request. A GRANT whose pattern is not admitted is rejected with
  `invalid_request`; a GRANT whose pattern is admitted and whose owner is not the sender is rejected
  with `forbidden`.
- **Schemas, stricter.** `arsia-state-operations.schema.json` and `arsia-state-entry.schema.json`
  verify the form of a key, the scope at its position and the reserved prefix at the beginning of
  the local key, and the operations schema verifies `key_pattern` as above. They now refuse: a key
  without an agent identifier or without a scope segment (`config/x`, `agent:a.b/user/profile`); an
  empty local key; a scope that only the local key has (`agent:a.b/agent/other/shared/test` with
  `shared`); a pattern without a scope segment, of the scope `session` or `global`, or with an
  asterisk that is not its last character. They now accept `agent:a.b/agent/shared/arsiaprotocol.x`
  with the scope `agent`. The length of the owner and the comparison of the owner with the sender
  are verified at runtime, not by the schemas. `key_prefix` of a QUERY stays a filter on the text
  of a key. The `key` and the `key_pattern` of an audit record are not constrained, so that earlier
  records stay valid.
- **Before an implementation serves keys under this reading.** For every entry that it holds, in
  every generation that it keeps, the operator compares the stored `owner_agent_id` and `scope`
  with those read from the key, and reads the pattern of every grant as State §3.3.1 does. Where
  one differs — an owner with a reserved resource segment, a pattern without a scope segment:
  1. That state is separated from the namespace of the owner read from the key before any key is
     served. It is not transferred: it stays the state of the agent that created it, with its
     generations, its history, its audit records and its retention.
  2. What stays in use is moved to a key of an owner that may hold it, by a SET of that owner. What
     was deleted is not created again, and no audit record is rewritten.
  3. Each grant that is still wanted is issued again, explicitly and no wider. A grant whose
     pattern is not admitted is not applied.
  4. While the separated state is held, it is returned to no agent under that key, a PURGE by the
     owner read from the key does not remove it, and a new entry under the key takes a generation
     that follows every generation still held for it (State §2.1.14).
- **Corpus.** ITV-172, ITV-173 and ITV-175 carried a local key alone and carry a full key. ITV-540
  and ITV-541 carried a key without a scope segment and no `scope`; they carry both and are signed
  again. ITV-244 documents a grant whose pattern has its scope segment. ITV-240, whose pattern is
  not one that State §3.3.1 admits, expected `forbidden` and expects `invalid_request`: its data
  are unchanged. The descriptions of ITV-173, ITV-174 and ITV-175 name the sections of their
  operations. ITV-934..948 and INV-519..531 are new: seven operations and entries that the schemas
  accept and seven that they refuse, one cause each, and fourteen `state_key` scenarios with the
  reading of a key or of a pattern, the sender and the error that the text alone gives
  (`test-vectors/README.md`).

## 27. Authorization of state operations (BREAKING behaviour)

The wire version stays `2.0`. No member, capability or error code is added: `not_found` is a code of
Core §11.2. What changes is who may perform each state operation and how a refusal is answered,
which State stated in several places that did not agree. State §3.5 now states it once.

- **What changes.** For a GET by an agent with the capability and no right over the entry, State
  §3.1.1, §3.3.1 and §8.4 required `forbidden` and §10.2 an empty result. For a QUERY, §3.3.1
  required `forbidden` and §3.1.4 and §10.2 an empty result. Rule 1 of a SET refused every SET
  outside the namespace of its sender, and §3.3.1 gave a grantee with `read_write` a SET.
- **The order (State §3.5; Core §5.2, steps 11 to 13).** The message is validated first: arguments
  that are not those of the operation, a `key` that is not a key, a pattern that is not admitted
  and a `scope` that is not that of the key are answered with `invalid_request`, from the message
  alone, whatever the token. Then the token and the capabilities: a capability that the token does
  not cover is answered with `forbidden` and the two arrays. Then the right over the key. Only then
  is the entry examined: no diagnostic that depends on what is stored — a conflict, a version, a
  generation, a retention — reaches an agent before it has the right. An answer of the last two
  steps reports the outcome of a request that the implementation resolved, and carries its
  resolution (Core §4.4.8); of an answer of the first two the resolution is not required.
- **The right over a key.**

  | Scope of the key | GET | SET that updates a live entry | SET that creates an entry | DELETE, PURGE |
  |------------------|-----|-------------------------------|---------------------------|---------------|
  | `agent`, `shared` | The owner; a grantee | The owner; a grantee with `read_write` | The owner | The owner |
  | `session` | The owner; the other agent of the session of the entry | The owner | The owner | The owner |
  | `global` | Every agent | No agent | No agent | No agent |

- **A refusal does not depend on what is stored.** An agent without the right is answered with
  `forbidden`, with the details of Core §11.2 for a rule that requires no member. For the same
  request, the same grants and the same session, no member of the error depends on whether an entry
  exists under the key, or on its scope, owner, version, generation, timestamps or deletion. A GET
  of a key of another agent is answered with `forbidden` also when nothing was written under it;
  `null` is returned only to an agent that may read the key. An implementation that answered `null`
  to an agent without a right (State §10.2 as it was) now answers `forbidden`; one that answered
  `forbidden` only when the entry existed now answers it in both cases. The requirement is on the
  error, not on the envelopes: each refusal has its own `id`, `ts` and signature.
- **Grants.** A grant gives a right when its grantor is the owner read from the key, its grantee is
  the requesting agent, compared whole, its pattern covers the key, its level permits the
  operation, it is not revoked, and its `valid_until` is absent, `null` or later than the instant of
  the request: at that instant it has expired. Each grant is judged on its own, so the revocation
  of one leaves the rights of another. A grant gives no right over a session or a global key.
- **Creation and update, apart.** State §2.1.1 and the description of the key of a SET in the
  operations schema required every SET to come from the owner read from the key. They now require
  it of a SET that creates an entry, also again after a deletion; the update of a live entry is
  decided by §3.5. Nothing that the schema validates changes.
- **The SET of a grantee.** A grantee with `read_write` updates a live entry of a covered key. The
  entry keeps its owner; the audit event names the grantee as `actor_agent_id`. It creates no entry:
  its SET for a key without a live entry is answered with `forbidden`, also with `expected_version`
  or `expected_generation`. It deletes and purges nothing. An implementation that refused every SET
  of another agent now accepts that update.
- **Session.** Only the owner writes a session-scoped entry. The other agent of the session reads
  the entry while it is live, when the implementation has established, from the exchange, that the
  agent is the other agent of that session: never from the text of the key, never from a grant.
  Otherwise it is answered with `forbidden`. A key that is created again in another session does
  not carry the earlier participant: in a SNAPSHOT, that agent is returned the generation of its
  own session, and only while it is the live entry. No member is added to the envelope.
- **DELETE and PURGE of nothing.** A DELETE by the owner of a key without a live entry succeeds with
  `{ "deleted": true, "key": … }`: no entry, no generation and no `state_delete` event. A PURGE by
  the owner of a key under which no generation is held, and that repeats no purge, is answered with
  `not_found`, with no `state_purge` event. A PURGE of a key whose generations are not purged
  follows State §3.2.2 as before, with or without a live entry, and a repeated PURGE keeps its
  `purged_at`.
- **The grants that a PURGE revokes (State §3.2.2, step 6).** A PURGE that removes values revokes
  every grant of the owner that is in force and whose pattern covers the key, each with its
  revocation event. A grant of a prefix is revoked whole, also for the other keys that it covers.
  A former grantee has no right over an entry that the owner creates again under the key, until a
  grant is issued again. A PURGE that is refused — within retention, without the determination of
  State §3.2.2 — removes nothing and revokes nothing, and neither does its repetition.
- **QUERY.** A QUERY is never refused for the lack of a right over an entry: the entries that the
  agent may not read are left out before the result is counted, ordered and paged, and the result
  is empty, with `total` 0, when none remains. A page can be empty while `total` is positive. A
  QUERY is still refused for another cause: arguments that are not valid, a capability.
- **SNAPSHOT.** A SNAPSHOT returns the versions of `as_of` of the entries that the agent may read
  at the instant of the request: a grant in force at `as_of` and revoked since gives nothing. Its
  result has `as_of`, `entries`, `timestamp` and `hash`, with no `total`, `limit` or `offset`, and
  its `hash` is that of the entries returned. The two constraints on `as_of` of State §3.2.1 stay,
  and are answered after the capability: an instant in the future, and one before the oldest
  version that the temporal store retains.
- **A refused GRANT and SET have a code.** A SET of an agent without the right to write the key,
  and a GRANT whose admitted pattern has another owner, are answered with `forbidden`; State named
  no code for the first.
- **Corpus.** ITV-949..991 and INV-532..534 are `state_access` scenarios: sequences of requests
  with the answer to each and what the store holds at the end (`test-vectors/README.md`). The
  descriptions of ITV-243 and ITV-273 follow the section. STATE-07 asks for the same refusal for a
  key without an entry, and STATE-22 is new.

## 28. The residency of personal data (validation relaxed)

The wire version stays `2.0`. No member, capability or error code is added. State §2.1.10
recommended a data residency for personal data and required a compliance warning when there was
none. The operations schema required the argument, a row of the traceability matrix stated the
requirement, and ITV-202 expected the refusal. They now follow the section.

- **What changes.** The absence of `payload.args.data_residency` is no longer a cause of refusal by
  the operations schema, which required the argument of a SET whose `pii_classification` is
  `"personal"` or `"sensitive"`. The SET stays subject to every other rule. Nothing else of the
  schema changes: the format of a zone and the special categories of a sensitive entry are verified
  as before. An implementation that validated the arguments with the schema and refused such a SET
  for that member alone now goes on to the other rules.
- **The zone that applies (State §2.1.9, §8.3 rule 1; unchanged).** When the argument is absent, an
  entry that has a zone of its own keeps it. An entry without a zone of its own inherits the filled
  residency value of the current message, if any — `compliance.data_residency`, or the default of
  the applied profile. If neither supplies a zone, no geographic constraint applies. A zone that an
  entry inherited is not a zone of its own: the next message can fill another zone, or none.
- **Recommended, with a warning (State §2.1.10).** An entry classified `"personal"` or `"sensitive"`
  SHOULD have a data residency. When a SET writes a version of such an entry and no geographic
  constraint applies to it, the implementation MUST log a compliance warning, and MUST NOT reject
  the SET solely for that reason: the stored entry remains valid.
- **When, and what.** The condition is evaluated at each SET that writes a version, from the
  classification and the zone of that version. A SET that is refused, a write that does not occur
  and the repetition of a stored result (Core §10.3) give no such warning. The warning is local to
  the implementation. That it MUST be identifiable by its cause, apart from the other compliance
  warnings (Core §4.3.8, Rule 7), is now explicit: an implementation whose warning did not state
  its cause has to state it. No message member, error code or audit event is defined for it.
- **Session scope.** A session-scoped entry does not inherit the zone of the message, and the
  recommendation and the warning do not apply to it (State §1.1). Its classification, its other
  obligations, the rules of the message and the treatment of a zone declared in the arguments are
  unchanged.
- **What stays.** A zone declared in the arguments lies within the restriction composed for the
  message, or the SET is rejected with `obligation_conflict` on the `residency` axis (State §8.3
  rule 1). A permitted zone that the implementation cannot serve is rejected with
  `data_residency_violation` (State §4.2.3). A SET of personal data without a legal basis is
  rejected with `missing_legal_basis`, and a sensitive entry needs an Art. 9(2) basis and its
  special categories. An update that the retention of its generation does not admit is rejected
  with `retention_fixed` (State §3.1.2, rule 7). The profiles that fill a zone — MIFID-II, DORA and
  PAC-AGRICULTURE, `"EU"` — fill it as before.
- **Test suites.** ITV-202 keeps its identifier and is now `valid`, with `expected_error` `null`:
  it was the vector of the condition that the schema no longer has, and a suite that expects its
  refusal has to change. The description of ITV-540 follows the section; its message and its
  signature are the same. ITV-992 is a stored entry of personal data without `data_residency`.
  ITV-993 to ITV-1013, INV-535 and INV-536 are `state_residency` scenarios
  (`test-vectors/README.md`). STATE-23 is new.

## 29. What did NOT change

Payload-type versioning semantics (only its default and discovery were fixed);
the six-intent model; JCS/RFC 8785 canonicalization; Ed25519 as primary
algorithm; the 7 standard profiles' names; agent-id grammar; the paths of the
discovery, JWKS and inbox endpoints; the form of a GRANT request and of its
response (the form of a grant pattern is stated in §26, and what a grant permits
in §27). The intent enum
stays the same: post-execution review uses `event` messages (§14). PURGE is
**not** unchanged: it now honours stored retention and `retention_override` (§9).
