<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->

# Changelog

All notable changes to the ARSIA Protocol specification will be
documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to the versioning scheme described in
[VERSIONING.md](VERSIONING.md).

## [Draft-02] — Unreleased

Draft-02 supersedes Draft-01. **Breaking release: wire version 2.0.** Full details:
[migration guide](docs/draft-02-migration-guide.md).

### Breaking
- Signing input now covers the envelope minus only `security.sig` (protects `alg`/`kid`/encryption metadata/`authorization`); staged verification pipeline; no v1 fallback (Core §5.1-§5.2).
- Wire version `2.0`; media type `v=2`; schemas validate exactly the 2.0 minor; explicit version-handling model (Core §4.1.1).
- New required-with-correlation envelope field `root_request_id`; `correlation_id` normatively = immediately preceding message (Core §2.2/§4.2).
- `retention_days` → `retention` (ISO 8601 calendar durations); below-floor declarations rejected for all floored profiles — no clamping; calendar arithmetic with end-of-month rule; EU-AI-ACT-HIGH-RISK floor is `P6M` (calendar), DSA-VLOP `P1096D` (Core §4.3.6.4/§4.3.8 R4, State §6).
- Asset amounts become canonical decimal strings with fixed ISO 4217 scale (JPY/EUR/KWD expressible); float `multipleOf` removed; no negative amounts.
- Brokered routing replaced by an executable dual-authorization model with signed relay attestations and envelope↔token hash binding; recipients reject residency-constrained messages without attestation; `BrokerRelayAuditRecord` retired (Routing §1.2.2/§2.3/§7.4).
- Canonical oversight contract only (`payload.args`; `approved|denied`/`denied|expired`); Assets-specific approval shape removed; onboarding decisions no longer reuse `approval_decision`.
- Signed `idempotency.key` overrides the transport header (replay-defence fix); per-message classification drops `unacceptable-risk`; content-field exclusivity is a hard reject; residency codes closed to ISO + `EU`.
- State SET (Issue #2): a `payload.args.data_residency` must lie within the residency restriction composed for the message (a subset of it), otherwise `invalid_request` with `obligation_conflict` on the `residency` axis; precedence no longer widens the envelope's zone (State §8.3; Core §4.3.10.5).
- State SET (Issue #2): the retention of an entry is fixed when its generation is created; an update that states another retention, or that falls under a higher floor, is rejected with `invalid_request` and `retention_fixed` details, and an update does not restart the period (State §2.1.8, §3.1.2 rule 7, §8.4).
- SNAPSHOT `hash` (Issue #2) is now defined: `"sha-256:"` + lowercase hex SHA-256 over the RFC 8785 form of `{as_of, entries}` as carried, in the order carried; the schema enforces the format (State §3.2.1).
- Relay attestation (Issue #2): `residency_zone` is the value of the message's `compliance.data_residency`, set unchanged by the broker; the recipient rejects with `unauthorized`, at step 3, an attestation whose zone is not equal to it as a string, with no containment in either direction (Routing §7.4.1).
- Asset and incident audit records (Issue #2): every `asset_transfer` record carries `payment_reference`, the reference of the transfer it belongs to. A reversal record (`event_type` `asset_transfer` with `payload_type` `arsiaprotocol.assets/transfer-reversal`) carries the original transfer's `payment_reference` and, in `original_audit_id`, the `record_id` of the original record; the reversal receipt keeps its new reference. An `ict_incident` record carries the incident event's `payload.data` fields with the same values (six required, `resolved_at` as in the event) (Assets §3.3.2, §6.2.3; State §7.1).
- Compliance rejection details: the `details` of the seven Core §4.3.10.6 diagnostics are closed objects carrying exactly the members their rule defines (`arsia-message.schema.json` `error-details-<diagnostic>`, applied to `invalid_request` when the diagnostic member is present, which must be `true`). State §5.2's `missing_legal_basis` details carry the indicator and an optional `pii_classification`, with no `message` member: the explanation is `payload.error.description` (Core §4.3.10.6, §11.1; State §5.2).
- Escrow audit records: each record documents the message of its transition — `payload_type` `arsiaprotocol.assets/transfer-request` on creation and on timeout (a timeout record documents the request that created the escrow), the `release_trigger` on release, `arsiaprotocol.assets/escrow-dispute` and `arsiaprotocol.assets/escrow-cancel`; `from_agent`/`to_agent` are the envelope agents, and the creation record adds REQUIRED `payer_agent`/`payee_agent`; an `escrow_returned` record carries exactly one of `actual_timeout` and `cancellation_reason` (Assets §4.3, State §7.1).
- State SET at the envelope: a SET of a `sensitive` entry that declares a legal basis declares an Art. 9(2) ground, and `pii_special_categories` is present exactly when the entry is `sensitive`; the message, `set-args` and state-entry schemas enforce both (Core §4.3.8 Rule 8, State §2.1.11).
- Audit query responses: a response that contains a tombstone is a chain response — every entry MUST carry `chain_id` and `chain_seq`, and `next_cursor`, when present, MUST be an integer `chain_seq`; matching the query parameters stays a runtime obligation (State §7.4).
- Audit records: `compliance_profile` → declared/resolved pair + retention resolution fields + `counterparty_owner_id`; every asset receipt has an audit record; MiFID records immutable (`updated_at` removed); `dora_incident` → `ict_incident` with candidate-based trigger.
- Approval expiry audit records: the `approval_expired` record documents the `pending_approval` whose deadline was reached — its `message_id`, `timestamp`, `from_agent`, `to_agent`, `intent`, `payload_type` and `payload_hash`, `correlation_id` the pending's `id`, processed no earlier than the `approval_deadline`; `timestamp` is REQUIRED and the schema fixes `intent` `pending_approval` and `payload_type` `arsiaprotocol.oversight/pending` (Actions §3.5; State §7.1).
- Idempotency (Core §10.2, §10.3): the receiver reserves the envelope's `idempotency.key` atomically before any effect and keeps the association at least until the latest of `idempotency.expires_at`, the end of the message's acceptance window (`expires_at` plus the clock skew tolerance; for a message without `expires_at`, for as long as the server would accept it) and the determined outcome of the operation; the terminal response is stored, success or error; a reservation is released for retry only when the attempt has ended, the server has established that no effect occurred, no execution remains pending and the attempt produced no response or an error response, never after an effect; for an encrypted payload the scope uses the `type` of the decrypted payload, taken after the decryption procedure of §5.3 has succeeded; a duplicate of a reservation without a stored response is rejected with `conflict` (MUST, formerly SHOULD); a rejected message returns no stored response and releases nothing.
- DPoP (Identity §3.3, §7.7, §9.2; Core §6.3): whether a proof is required follows from the token's binding (`cnf.jkt`), not from the presented scheme — a DPoP-bound token presented as Bearer or without a `DPoP` header is rejected with `unauthorized` ([RFC 9449] §7.2), as are a malformed `cnf` and a token without `cnf.jkt` under the `DPoP` scheme; Identity §7.7 no longer requires Bearer presentation nor leaves the verification as a SHOULD.
- Encrypted payloads (Core §5.3): after decryption the plaintext is parsed strictly and the decrypted view — the envelope with the decrypted `payload` and `security.encrypted` taken as `false` — satisfies every requirement of an unencrypted message; a failed decryption is `unauthorized`, an invalid plaintext `invalid_request`; the signature is verified over the received envelope only.

- Timestamps (Core §4.1.3; every `rfc3339-ms-utc` field): the pattern limits the month (01–12), day (01–31), hour (00–23), minute and second (00–59), and the value MUST be a real calendar instant — the day exists in that month of that year. ARSIA profile: no year `0000` and no second `60`. The `$def` carries `format: date-time` for the calendar rule.
- Scope (Core §6.1, §6.4; `arsia-jwt-claims.schema.json`): `scope` follows RFC 6749 §3.3 in the token claims, the token request and the token response — tokens of visible ASCII characters other than `"` and `\`, separated by exactly one space, no leading or trailing space; a token whose `scope` does not conform is rejected with `unauthorized` before the value is split, and other white space is never normalised into separators.
- Nesting depth (Core §5.2 step 2): a recipient MAY limit the nesting depth of the documents it parses and MUST reject the excess with `invalid_request` in step 2; the limit MUST NOT be lower than 32 levels (each open object or array one level, the root container level 1).
- Escrow disputes (Assets §4.2.3, §4.3.4): after it accepts a dispute, the `arbitration_agent` MUST notify the escrow holder with a signed `arsiaprotocol.assets/escrow-dispute` request; the escrow becomes `DISPUTED` when the holder has verified that notification, with effect from the instant the holder received it. The holder processes it through Core §5.2 and then checks, in order, the escrow (`not_found`), the sender (`forbidden`), and the party, state and deadline (`invalid_request`). The `escrow_disputed` record documents the notification: its `from_agent` is the arbitration agent.
- Escrow timeout and order of events (Assets §4.2, §4.2.1, §4.2.2): while an escrow is `ESCROWED`, a release, cancellation or dispute notification received strictly before `timeout_at` precedes the timeout however long its verification takes, and one received at or after it is late; the release check uses the instant of reception. The return on timeout is an operation of the holder with its provider, not an AssetTransferReversal; it is started by one decision that evaluates its conditions again, takes effect at most once, and the `failed` receipt is issued only after the provider has confirmed it. The release is bound the same way (§4.2.1): the holder MUST reserve it as the escrow's financial operation before instructing the provider and reconcile that same operation while its outcome is uncertain; a retry, cancellation or timeout MUST NOT cause a second financial effect; the `completed` receipt is issued only after the provider confirms the release. A return starts only when no financial operation is reserved for the escrow.
- QUERY order (State §3.1.4): results are ordered by `created_at` and, at equal `created_at`, by `key` in ascending order of its ASCII bytes (case-sensitive); `total` and `entries` are computed over the same authorised, filtered set, ordered before `offset` and `limit` apply. Pages of successive requests are consistent only while that set does not change; SNAPSHOT with `as_of` gives a reading at one instant.
- Outbound requests (Core §6.6, §8.4; Identity §7.1.4; Routing §7.2): an implementation contacts an agent only at the origin established for it by the agent directory, by a configured registry for the brokers it lists, or provisionally by `agent_base_url` during the onboarding of an agent that has no established origin — `inbox`, `jwks`, `Location`, `status_url`, `result_url`, `recipient_status_url` and every connection of the onboarding — and follows no redirect, also from a broker registry or an Authorization Server; a 304 answer to a conditional request is not a redirect. A connection to an address that is not globally reachable needs the operator's authorisation for that origin, checked on the connection; an IPv6 address that carries an IPv4 address is checked and authorised as that address, also under a network-specific translation prefix, which the operator configures or the implementation learns from a trusted mechanism. When two sources with authority give different origins for one agent-id, neither is used and the agent-id is not resolved. An onboarding that states another origin for an agent already registered is denied, and its entry does not change. URLs at another origin, accepted before, are not used. Authorization Servers keep their own sources of trust.
- Endpoint URLs (Core §6.6; `endpoint-url` in `arsia-common.schema.json`): absolute, `https` in lower case, with a valid host, port and percent-encoding, no user information and no fragment; the last label of a host name is not a number. The schemas enforce it on `inbox` and `jwks` of the discovery document, `inbox` of a broker entry, `status_url`, `result_url`, `recipient_status_url` and `dpop_nonce_htu`.
- Status endpoint (Core §8.1, §8.3; Actions §3.9.2, §4.3; Routing §2.1.2; Assets §3.2.1): Core and Actions gave one URL two contracts. It now returns 202 until the operation ends and then 200 in one of two forms — the terminal envelope, or the status object whose `result_url` returns it — with the same verification, the same binding and the same envelope. The envelope comes from the agent to which the request was addressed and its payload is an outcome of the operation requested; an acknowledgment, a `pending_approval`, a `pending` or `escrowed` receipt, a relay receipt, the `conflict` with which a recipient without a stored response answers a repeated request, and an action result without `obligation_resolution` are not terminal. A `response` with the status `accepted` requires `status_url`. A verified terminal `error` returned with HTTP 200 is the outcome, whatever its code. The outcome is never taken from the status object, which is not signed. `result_url` is required on every `completed` and `failed` object. A subsequent transfer receipt is retrievable in both forms, also after its `expires_at`.
- Unknown outcomes (Core §8.4 rule 5, §10.3): when the outcome of an asynchronous operation cannot be obtained, the requester does not conclude that it failed. It can send the same envelope again when it carries an `idempotency.key` and is still admissible (`expires_at` plus the clock-skew tolerance); an envelope bound to an access token is not sent again when that token is unavailable or no longer admissible. HTTP 200 with the stored terminal envelope is the outcome, `conflict` included. After HTTP 409, only a valid and verified `conflict` envelope that answers the request, with a valid `Retry-After` counted from the reception of the answer, permits another repetition (§11.3). Over WebSocket, which has neither, an `error` that does not show whether it rejects the repetition or is the stored outcome leaves the outcome unknown, whatever its code, and the backoff of §11.3 does not apply to it.
- Requests without an envelope (Core §6.7; Identity §3.3): the `GET` of a status URL, of a `result_url`, of the audit trail and of an action registry that the operator restricts requires an access token, and a DPoP proof when the token is bound. An implementation that answers them without authentication no longer conforms. `htm` is the method of the request — `POST` for the delivery of a message, `GET` for these requests (`arsia-dpop-proof.schema.json`) — where it was always `POST`, so that a bound token could not authenticate them. Each request needs a new proof. Status and result are read by the agent that made the request, with a scope that satisfies its capabilities, evaluated in each request; a renewed token is accepted. Refusals are transport-level responses — 401, 403, 404 or 410, in a stated order, with the same 404 for an operation that does not exist and for one of another agent — never an ARSIA envelope, and say nothing about the outcome. Another method that the server implements receives 405 with `Allow: GET`, before the credentials are read. A `jti` stays recorded for the largest tolerance that can apply at its target URI. Every response carries `Cache-Control: no-store`.
- Audit trail access (State §7.4; Actions §1.4; Assets §5.1.7): `arsiaprotocol.assets.audit.read` is accepted for the records with `event_type` `asset_transfer`. The authorization, with the restrictions of policy, applies before the filters, `total` and the pages. A query with `chain_id` is refused with 403 unless the request may read every entry of the chain.
- Audit queries (State §7.4; Core §6.7): a query with an unknown, repeated or empty parameter, a value out of its domain, a literal `+`, an invalid percent-encoding, an `after` later than `before`, or parameters that cannot go together is refused with 400. `limit` above 1000 is reduced to 1000. The records have a total order, `processed_at` and then `record_id`, and a cursor that identifies no readable record is refused instead of giving an empty page. The response schema requires `next_cursor`, and at least one entry, while `has_more` is `true`. Instants are compared with every digit and with the leap seconds in their place, and the `chain_id` of the entries by value. The query is verified before the chain, and a requester with restricted access receives one 403 for a chain that it may not read whole and for one that does not exist.
- MiFID II audit records (Assets §3.2.1, §6.1; State §7.1): the record is now the `asset_transfer` audit record that the receipt references, with the financial members of Assets §6.1.1, and no longer a separate structure that the audit endpoint could not return. `arsia-mifid-audit-record.schema.json` specialises `arsia-audit-record.schema.json`, which gains eleven optional members and requires the financial ones when the applied profile is MIFID-II. Each stage has its own record, linked by `original_audit_id`; a receipt that is delivered again adds no record; a denied or expired transfer has no member of an execution; `error_message_id` names the error that refused a transfer or a reversal without a receipt; `currency_or_unit` follows the patterns of Assets §3.1.1 in the records and in the receipts; `approver_id` names the agent that approved or denied; `retained_until` is at least 1827 days after `processed_at` under any profile.
- Records written before the migration to those members (State §7.1, §7.4): they are kept and served as they were written, and the audit endpoint shows their origin, by the migration position of their chain or by their `record_id`, and never by their members. Their form is an exception for reading alone: a record that is written never benefits from it, and is accepted only when it meets the present contract. The response gains `migration_chain_seq`, `migration_record_ids` and `former_records`, the number of those records that a filter could not evaluate and could have selected, a conservative count; a client that validates with the earlier response schema refuses them. A client checks what the response states about their origin.
- Reversal requests (Assets §5.1.3, §6.1.1): a request that identifies no completed transfer by its exact reference has no `asset_transfer` record.
- Audit queries by financial members (State §7.4; Assets §6.1.4): ten parameters, for the payer and the payee (exact, or by a prefix of whole segments), the status of the transfer, its initiation, its currency or unit and its amount. `from_agent` and `to_agent` remain the agents of the message.
- The key of a subsequent receipt (Assets §3.2.1): the `idempotency.key` is `receipt:{audit_id}`, one for each receipt, instead of `receipt:{payment_reference}:{status}`, which the creation and the dispute of an escrow shared and which exceeded 128 characters for a long reference. The `audit_id` is assigned once and kept in every delivery. The status URL answers 202 until the transfer ends, and returns only the receipt that ends it. A `pending` or `escrowed` receipt that could not be delivered cannot be retrieved there, and its absence is no reason to submit the transfer as a new one.
- Reversals of a transfer (Assets §3.3.1, §3.3.2): the amount that can be reversed is the one that the provider processed, not the one requested. The reversible balance is that amount less the amount actually reversed of each completed reversal and the reserved amount of each undetermined one; the agent verifies and reserves in one atomic step, and refuses with the code of the first case that applies: `conflict` for a full reversal after a partial one, `invalid_request` for an amount that exceeds what the completed reversals leave — another full reversal after a completed full reversal included — and `conflict` when only a reservation keeps the reversal from fitting. The receipt of a reversal has a valid `payment_reference`, different from that of the transfer and from those of its other reversals, the same in every delivery, which the requester verifies. When the receipt of the transfer has no `settled_at`, the agent does not count the window of a reversal from another instant: it asks the provider, and refuses with `service_unavailable`, or with `conflict` without `reversal_window_exceeded`, when the window cannot be established.
- Asset transfer receipts (Assets §3.1.1, §3.2.1, §3.3.2, §4.2.4): a receipt reports a transfer that the agent submitted to the provider. A request that the agent does not submit — rejected while it is validated, or refused afterwards, for example because of a policy or limit applied after validation, its state or a provider that could not be reached — receives an `error`, never a receipt. `failed` reports a failure that the provider confirmed, or the return of an escrow; a timeout or a lost answer leaves the outcome undetermined: the agent keeps the idempotency reservation, reconciles the same operation and answers asynchronously — a `pending` receipt for a transfer, the acknowledgment for an escrow creation or a reversal, which never have a `pending` receipt — and a repetition receives `conflict`. A `pending` receipt states that the outcome is not confirmed yet, not that the transfer has not settled. `initiated_at` is the instant at which the agent submitted the operation; `amount` is the amount processed in a `completed` receipt and the amount submitted in any other. `settled_at` is the instant that the provider states, and is omitted when the provider does not state it. The first receipt of an escrow can be `failed` when the provider confirms that the value could not be held, and a cancellation issues its receipt only after the provider confirms the return.
- Payload of asset transfer requests and reversals (Assets §3.1.1, §3.3.1, §4.1, §6.1.2, §6.1.5; State §7.1, §7.4; Core §5.3.1; Actions §1.4): `description`, `metadata`, `reversal_reason` and `release_condition` were said to be logged in the audit trail, and no audit record has them: the record has the hash of the payload. The agent that writes an `asset_transfer` record of a request or of a reversal now keeps that payload, encrypted at rest, recoverable and verifiable for as long as it retains a record that documents the message, without depending on the counterparty or on the keys of the message; keeping only the hash of a request no longer conforms. The payload is kept once for the message: a later record of the same message neither keeps it again nor restores one that was erased or lost. The record of an encrypted request or reversal MUST have `plaintext_hash`. The payload is recovered by a procedure of the operator, under an authorisation of its own, which the audit capabilities alone do not grant and which is verified, with the right to read the record, before anything about the payload is shown. A recovery ends as Recovered, Refused, Unavailable or Erased, and none is presented as another; a loss is stated as a loss; an erasure before the end of the period needs a determination of the operator, of which the agent keeps evidence, and changes no record; a determination erases a payload that the agent holds, and does not turn an earlier loss into an erasure. No endpoint, capability, record member or schema rule is added. The section applies from the agent's adoption of it, a reference apart from the migration of the financial members, whose evidence the operator fixes once and keeps while a record of an earlier message is retained: a message accepted earlier, of which only the hash was kept where that was allowed, is answered as such, and a payload that the agent held at its adoption and loses afterwards is a loss.
- Explanations (Actions §2.1, §3.2, §3.5, §5.1, §5.3; State §6.2, §6.5, §7.1, §7.4; Core §4.3.6.6, §5.3.1; Assets §6.1.2): Actions §5.3 said that the explanation is included in the audit record and that an auditor retrieves it through the audit trail query endpoint. No audit record has it, and the endpoint returns records: a record has the hash of the payload. An agent that implements the Actions primitive now keeps the whole payload of each `pending_approval` and of each `response` that it sends with an explanation and that one of its records documents, under the rules of Assets §6.1.5, which Actions §5.3 applies by reference: encrypted at rest, for as long as it retains a record that documents the message, once for the message, recovered by the operator's procedure under an authorisation of its own — `arsiaprotocol.audit.read` alone does not grant it — and verified with the record of that message. A recovery gives the whole payload, the result of the action included. The record of such a message that was sent encrypted MUST have `plaintext_hash`, computed from the payload that the agent encrypted. When an explanation is required of a terminal response and no other rule requires its record, the agent writes that record; the audit obligation of the request does not change. A denial, an expiry or a failure does not end the keeping of a preliminary explanation. The section has an adoption of its own, with the treatments of the messages sent before it. No endpoint, capability, record member, event type, error code or schema rule is added, and the Compliance conformance level gets no new requirement.
- Explanations and the asynchronous pattern (Actions §2.1, §5.1; Core §4.3.6.6): the explanation that `explainability_required` requires is required of the response that is the terminal result of the execution. The acknowledgment of a long-running action, with `status` `"accepted"`, is not that response: no explanation is required of it, and an agent may give one. Earlier text said "every response", which could be read as reaching the acknowledgment.
- The `explanation` member of a `pending_approval` (Actions §3.2) is an explanation object or is absent. The text admitted `null`, which the message schema already refused.
- Onboarding (Identity §7.3, §7.5): probe tokens also for CHECK-01, for the audit queries of CHECK-04 and for Phase 4, with only the capabilities that each request needs. A refusal fails CHECK-04; only the absence of an optional endpoint is a skip.
- The receipt that ends a transfer or a reversal carries the resolution of its request (Core §4.4.8; Assets §3.2, §3.2.1, §3.3.2): `payload.obligation_resolution` is REQUIRED on a `completed` or a `failed` receipt, in the direct response and in a subsequent receipt alike, and optional on a receipt that does not end the transfer. It is the resolution of the request that the receipt answers, computed once when the agent resolves that request and never again, whatever changes afterwards. The requirement follows what a message does and not its payload type: a type reserved to the protocol exempts nothing, and the acknowledgment of a delivery needs none. The wire version and the structure of the schemas do not change; the conformance of a sender does.
- A requester keeps three conclusions apart for a receipt that ends a transfer and lacks the resolution (Assets §3.2.1): the outcome, which is the one that the receipt reports; the resolution, which it treats as absent; and the failure of the sender. It also verifies the key and the capability of a subsequent receipt. Over WebSocket, a subsequent receipt that ends the transfer and answers a repetition is the outcome (Core §8.4 rule 5).
- A receipt that reports a transfer or a reversal as submitted and carries a valid resolution whose `outcome` is `"rejected"` is inconsistent, and its sender failed (Assets §3.2.1). When the receipt passes every verification and binding check, the requester processes the status that it reports under the ordinary receipt rules, does not rely on that resolution as evidence of the obligations under which the operation was submitted, and does not resubmit the operation because of the inconsistency.
- A subsequent receipt is a new `request`, which replies to no message: it has neither `correlation_id` nor `root_request_id`, and names its request in `payload.args.original_request_id` (Core §4.2.1, §4.2.4; Actions §3.4, §4.3; Assets §3.2.1). A requester does not take a `request` that has one of them for the receipt of its operation. The chain of correlation identifiers of Actions §3.5 is stated for a cycle that ends with a final `response` or `error`.
- A rejection under Core §4.3.10.6 occurs while the message is validated: it is answered with `invalid_request`, has the record of State §7.1 and no `asset_transfer` record, and is told apart from a valid request that the agent refuses afterwards (Assets §3.2.1). A request whose valid token does not cover every capability that it lists is rejected while it is validated too, with `forbidden` (Core §6.4): that authorization failure alone is not a compliance rejection.
- The messages of an escrow are answered to their sender with a `response` of the payload type of the request, never with a receipt; the receipt of the release or of the return goes to the agent that sent the AssetTransferRequest (Assets §4.2). The release is a `request` that names its escrow in `payload.args.payment_reference`; a release or a cancellation that the state of the escrow does not admit is refused with `conflict`; a `release_trigger` of the `arsiaprotocol.` namespace is rejected with `invalid_request` (Assets §4.1, §4.2.1, §4.2.4). The record of a cancellation has the reason that the message states, or a description of the fact when it states none (Assets §4.3.3).
- A record that is written for a request after the request was resolved holds the resolution of the acceptance for its own retention anchor, is not evaluated again, and is retained until each retention floor counted from that anchor (State §7.1; Core §4.3.10.5).
- An execution that ends with a subsequent receipt, which is a `request`, has no final `response` to record: its outcome is documented, once, by the `asset_transfer` record of the stage that the receipt reports (Actions §3.4, §3.5, §3.7).
- ASSETS-03: the response to a duplicate request is the stored envelope, exactly. The test admitted another `id` and `ts`, against Core §10.3.

### Added
- Conformance test ACTIONS-22; the `explanation_content` scenario in the test vectors.
- Assets §6.1.5 Payload of the Documented Messages; conformance test ASSETS-11; the `transfer_content` scenario in the test vectors.
- Core §6.7 Requests without an Envelope; conformance tests IDENTITY-25, ACTIONS-21, STATE-19, STATE-20 and ASSETS-10; the `protected_request`, `proof_presentation`, `transfer_records`, `former_records_reading` and `transfer_outcome` scenarios in the test vectors.
- Asset receipts: optional `status_url` on `pending` and `escrowed` receipts, required over a transport without HTTP status semantics (Assets §3.2.1).
- Core §8.4 Outbound Requests; Core §13.1 item 13 (server-side request forgery); Identity §7.1.4 Connections to the External Agent; conformance tests ACTIONS-20, ASSETS-09, IDENTITY-24 and ROUTING-13; the `outbound_request` scenario in the test vectors.
- Core §4.3.9 `authorization`, §6.5 issuer trust, §6.6 agent resolution, §12.4 CORE-COMPLIANCE-04..09; reserved-capability registry additions (`echo`, `health`, `onboarding.evaluate`, `broker.use`); ActionDescriptor `supported_versions`; extension profiles via reverse-domain names; relay-attestation schema; IdentityRecord `regulated_entity`; discovery `iso4217_edition` + `strict_compliance`; subsequent-receipt delivery mechanism; key-revocation event; threat model +6 adversaries; 1060-vector suite (170 crypto blocks checked: 158 signatures verified, 9 signature negatives, 3 without signature) with 215 runtime-only vectors, 55 published test signature keypairs and one test encryption keypair.

### Changed
- Actions §2.1 `audit_required`: the records of an execution are the record of the request and that of its terminal response or error, and the text states what they state between them. The timestamp of execution is the `ts` of the terminal result, in the `timestamp` of the record of that result; `processed_at` is the instant at which a record was written.
- Actions §3.5: the four `payload_hash` rows refer to State §7.1, which covers an encrypted message, and the section states what the hashes of the records identify, how a payload is verified against a record, and what the verification does not show.
- Test vector ITV-338: its description states what the vector shows (Actions §3.2, §5.1) and no longer repeats a sentence of the former Actions §5.3. The message and its signature are unchanged.
- Conformance test ASSETS-07: `payload_hash` is the hash of the canonical payload or, when the request was encrypted, of the JWE string, and the record of an encrypted request is expected to have `plaintext_hash`.
- State §7.1 `plaintext_hash`: matching values in the records of two parties show that both recorded the same plaintext; they do not by themselves show what was transmitted or received, as Core §5.3.1 states.
- Conformance test ASSETS-08: a provider that could not be reached before the submission gives an `error`, one that does not answer after it a `pending` receipt, never `failed`; the preconditions configure the incident-candidate criteria of Assets §6.2.2, and a timeout that succeeds on retry generates no event.
- Conformance test ASSETS-04: `settled_at` is expected of a provider that states the instant of the settlement, which is now a precondition of the test, and is read in `payload.args`, where the release receipt, a subsequent receipt, has its fields.
- Assets §3.2, §6.1.1 and conformance test ASSETS-05: the envelope configuration of §3.2 is the one of the direct response, and the fields of a subsequent receipt, delivered as a new request (§3.2.1), are under `payload.args` — so are the receipt fields that the Source column of §6.1.1 names, and the `status` and the `failure_reason` of the receipt of the return in ASSETS-05. No requirement changes.
- Core §12.3 (normative): the last row of the Full conformance table is "Conformance tests and test vectors". A Full implementation passes every conformance test applicable to it and, for each test vector exercising an applicable requirement, produces the stated result for the behavior and conditions it tests. The row no longer names scripts. Assets §7 keeps the obligation to pass its tests and no longer describes a runner.
- The specifications cite no file or tool of this repository: the conformance test tables no longer carry "Reference logic" notes, Core §4.3.10 names the obligation-rules catalog `arsia-obligation-rules.json`, and Routing §7.4.1 names the ARSIA Relay Attestation schema by its `$id`.
- Core §11.1: `details.localized_description` is accepted in every `details` object,
  including those whose members are otherwise fixed (Core §4.3.10.6; State §8.4).
- Assets §6.2.2 (Issue #2): `resolved_at` of the ICT incident event is typed "string or
  null" in the prose, as the schema and the §6.2.5 example already allowed; absent or
  `null` means the incident is ongoing.
- Routing §2.3.3 (Issue #2): `relay_id` and `attestation_id` are stated as distinct
  identifiers; no equality, inequality or mapping between them is required, and a
  consumer MUST NOT assume they are equal.
- Core §4.2.1, §2.2: `correlation_id` names the message a reply directly answers — its causal parent, not the message most recently exchanged. Rules 1–3 apply to delivered messages of the reply intents; a reply takes effect only as a transition its flow permits. A `pending_approval` and the terminal result, an `accepted` acknowledgement and the terminal result, and the decisions of distinct approvers legitimately share a parent; a redelivery, a second terminal result and a second decision of an admitted approver do not take effect. Reading the persisted terminal result again is not a delivery. An `event` with a `correlation_id` follows the section that defines it.
- State §10.2: a key is a logical identifier, not a path — `.` and `..` are ordinary segments. A backend that maps keys to a hierarchical namespace MUST treat every segment as data, MUST keep each operation confined to the storage space authorised for it and MUST map different keys to different stored objects. The key grammar is unchanged.
- Identity §7.8 (informative example): the gateway of the auditor example verifies the trust level and, separately, that the certified identity is the admitted authority's, before the policy is evaluated; `conditions` describes that configuration and restricts nothing.
- Core Appendix B: section B.3 is removed. B.1 and B.2 keep the description of ARSIA above MCP and A2A. The pointer to the license map and the prior written authorization sentence, unchanged, are now in the Copyright Notice of the Core specification.
- Requirements Traceability Matrices: 31 rows added for statements that had none, in Core §4.2.4, §6.5, §6.6 and §13.3 and Routing §2.3.2.1 and §4.1. No requirement changes. With the rows of the requirements added since, the six matrices have 2,322 rows.

### Fixed
- Test vectors: ITV-763 and INV-310 expect `provenance_verified` `false`, because neither has the evidence that Identity §7.5 requires. ITV-263 and ITV-264 are state operations, and their descriptions no longer present them as audit queries; ITV-34 is a runtime negative, with its data unchanged; the descriptions of ITV-33, ITV-60 and ITV-451 state what each one shows. The `chain_id` of the audit scenarios is a UUID v4, as State §7.1 requires. ITV-40 fails only for its missing `failure_reason`; it had two other defects. ITV-123, ITV-144 and ITV-145 no longer show an execution of a transfer that was denied, expired or still waiting for approval.
- Test vectors: ATV-02 names insufficient funds with the ISO 20022 code `AM04` (it cited `AC01`, an incorrect account number) and is signed again; the reversals of ITV-811, ITV-818 and ITV-838 are initiated after the completion of the transfer that they reverse, and no longer carry the instant of that transfer; the receipts of ITV-762, INV-305 and ITV-836 have the key of their `audit_id`, and the first two are signed again.
- Assets ASSETS-07: the test asked the audit endpoint for a record that its response could not contain, and required `settled_at`, which Assets §3.2.1 recommends.
- Identity §7.8 (informative example): the two audit queries cover the whole of April 2026. Their limits are exclusive, so the former ones left out the last second of the month and its first instant.
- `scripts/validate_vectors.py --check-errors` stopped with an internal error when a `false` schema rejected a value; it now reports the rejection.
- `test-vectors/README.md`: the counts of `ITV-` and `INV-` vectors did not include the last five added.
- The defects of Draft-01 found in its specification audit, and the further defects found while resolving them.
- Encrypted errors: `arsia-message.schema.json` required an object `payload` of every `intent: error` message and a string `payload` of every encrypted one, so an encrypted error was impossible; the error object is now required of an unencrypted error, and of the decrypted view of an encrypted one (Core §5.3).
- Core §5.3.1 dispute resolution and the audit-record schema description no longer present audit records as individually signed, matching hashes as proof of receipt, or records as exempt from GDPR Art. 17 (ARSIA-State.md §7.2); SECURITY.md is reviewed against Draft-02 (signing profile, the adversaries of Core §13.1, idempotency retention, DPoP binding, audit chain scope, residency limits, `compliance.retention`).
- Test vectors: no vector uses an `arsiaprotocol.*` payload type that the specification does not define, apart from three declared negatives of the type itself, and the declared plaintext of the encrypted negative INV-251; application payloads use non-reserved types, and error responses carry the type of the original request (Core §11.1).
- Examples and test vectors: `arsiaprotocol.compliance/check` (Actions §2.1) and `arsiaprotocol.onboarding/ping` (Identity §7.3, CHECK-01) were presented as protocol types with no contract. The Actions example is now the application action `com.example.compliance/check`, and CHECK-01 names `arsiaprotocol.echo`, which every agent at the Core level supports (Actions §1.4). The 54 vectors of the first type, the six that carry a hash of one of them and ITV-477 follow, with signatures, digests, relay attestations and attestation headers rebuilt and every declared defect kept.
- Test vectors: oversight audit records carry the `payload_type` of the oversight message they document (`arsiaprotocol.oversight/pending`, `arsiaprotocol.oversight/decision`), not the request's (ITV-592, ITV-593 and their copies; the chain ITV-592..596 recomputed). The audit records that document CTV-02 (STV-06, STV-07) carry the hash of its payload.
- Test vectors: no vector uses an `arsiaprotocol.*` capability that Actions §1.4 does not register, apart from the two declared negatives of the registry (ITV-281, ITV-568): onboarding grants name `arsiaprotocol.assets.transfer.initiate`, and the other accidental names became application capabilities (`com.example.*`).
- Pattern dialect (Core §2.3): patterns are ECMA-262 regular expressions — `$` matches only the end of the value, digits are ASCII and written `[0-9]` in every schema and specification pattern. The validation tools matched patterns with Python's defaults, under which `"2.0\n"` selected the compatibility procedure of a newer minor and an `id` or `from` followed by a line feed passed; they now apply the stated semantics, also for a schema reached through `$ref`.
- Strict parser of the tools: a document nested beyond the limit is rejected in step 2 before it is parsed (1100 nested arrays raised an interpreter error), and the interpreter-wide integer digit limit is no longer changed during a parse.
- Assets §4.2.2 no longer calls the return of an escrow timeout an AssetTransferReversal, which §3.3.1 allows only for a completed transfer; State §10.2 no longer says that the key character set prevents directory traversal (dots and slashes are allowed); State §3.1.4 no longer claims deterministic pagination from an ordering by `created_at` alone.
- Draft-01.1 errata ([Draft-01.1] below) reconciled into Draft-02: its test-vector and keypair corrections are carried into the Draft-02 corpus (including the second defects of ITV-201, ITV-266, ITV-423 and ITV-482), the Core table-of-contents link to §10.4 and the §4.4.1 errata note's example locations are taken over.

### Licensing
- **Transition revision.** These terms apply from the transition revision of this repository, revision `34e69d852008aff35d7485e9ceef514497976bf5`, committed on `2026-12-10T20:29:24Z`. Its single parent, revision `17dcf33fc4f31bd067024ca2f8f07bc3925e65aa`, is the last revision of the `main` branch before the transition.
- Arsia Labs' own specification and documentation (`spec/`, `docs/` and the root Markdown listed in section 1 of the license map): CC BY-SA 4.0 → CC BY-NC-ND 4.0, with three additional permissions on the documents — noncommercial development, education, research and testing; contributions to the official repository; internal evaluation by organizations (`licenses/LICENSE-SPEC.md`). Embedded examples receive no separate license.
- `schemas/README.md`, `profiles/README.md` and `test-vectors/README.md`: Apache License 2.0 → CC BY-NC-ND 4.0. `scripts/README.md`: Business Source License 1.1 → CC BY-NC-ND 4.0.
- JSON schemas, profiles and test vectors: Apache License 2.0 → PolyForm Noncommercial License 1.0.0 and PolyForm Free Trial License 1.0.0, offered in parallel (`licenses/LICENSE-ARTIFACTS.md`). An extraction and re-utilization clause applies to the test-vector corpus only.
- Scripts and CI workflows stay under the Business Source License 1.1; its Licensed Work is delimited to this repository's scripts and workflows.
- The license map identifies both sources in `CODE_OF_CONDUCT.md`. Incorporated Contributor Covenant 2.1 text retains CC BY 4.0. Arsia Labs offers its own copyrightable additions under CC BY-NC-ND 4.0 from the transition revision.
- If a use requires rights in Arsia Labs materials beyond those already granted to you, obtain prior written authorization from Arsia Labs.
- Earlier offers continue: for material published before the transition, the license offered for the particular file and revision continues on its own terms.
- Per-file license tags removed. Arsia Labs' own documents, scripts and workflows carry a copyright notice, and the JSON artifacts carry it in their top-level `$comment`, which points to `LICENSE.md`, the license map by path.
- Contributor License Agreement 2.0: copyright and patent licenses are granted to Arsia Labs, with the right to sublicense; acceptance is a separate affirmative statement by the contributor that identifies the exact text accepted; the sign-off no longer certifies the Developer Certificate of Origin. Version 1.0 continues to govern contributions made under it.

## [Draft-01.1] — 2026-09-29

Errata to Draft-01: corrections to published artefacts and documentation.
Specification version labels and the Core §4.4.1 errata label were updated; the
errata note's example locations and the Core table-of-contents link to §10.4
were corrected; no normative text changed, and the wire version (`1.0`) is
unchanged.

### Fixed

- Test vectors: every signature in a valid vector verifies with a published key;
  in invalid vectors, a signature fails to verify only where the signature, key,
  `kid` or `alg` is the object of the test.
- Test vectors: every vector marked valid is now valid by the schema, except
  three version-compatibility vectors (ITV-406, ITV-438, ITV-439) that test
  tolerance of unknown fields.
- Test vectors: INV-25 and ITV-401 no longer carry a second, unintended defect
  besides the one they test.
- Test vectors: ITV-498 and ITV-518, whose `expires_at` is earlier than `ts`, are
  now invalid runtime-only vectors (`invalid_request`, Core §4.2.2); CTV-03 is now
  a conforming AssetTransferRequest (Assets §3.1).
- Test vectors: invalid vectors that also lacked `security` (ITV-201, ITV-266,
  ITV-409 to ITV-414, ITV-416, ITV-418, ITV-422 to ITV-424, ITV-477, INV-20,
  INV-22), `capabilities` (ITV-402) or a UUID v4 `id` (ITV-550) now carry only
  the defect they test.
- Test vectors: ITV-448 and ITV-450, a token `iat` or `nbf` in the future, are
  now expected invalid, as their descriptions and Identity §3.2 state; ITV-449's
  skip reason no longer claims that the schema rejects `nbf`.
- Test vectors: ITV-546 is now a valid vector: a `ts` 90 seconds in the past is
  within the EU-AI-ACT-HIGH-RISK profile's 120-second clock skew tolerance
  (Core §8.3).
- Test vectors: INV-21 is now a signed runtime-only vector, like INV-20 and
  INV-22; its description no longer claims a schema conditional (State §2.1.10,
  §2.1.11).
- Test keypairs: 57 published (53 Ed25519, 2 ES256, 2 RS256), keyed by agent-id,
  or by full `kid` when an agent publishes more than one key.
- Published counts: test-vector counts (413 valid, 123 invalid, 75 runtime-only)
  in the README, security model, getting-started guide, FAQ and test-vector
  README; the Draft-01 entry below states the Draft-01 corpus as the tools
  report it (415 valid, 125 invalid, 73 runtime-only); the `--check-crypto`
  coverage statement; the RTM row count (1,903 requirement rows; the earlier
  2,086 counted every table line).
- RTM coverage-gap tables: every figure is recomputed from the requirement rows
  of the Core, Identity, Actions, State and Assets RTMs; the Assets gap list now
  includes ASSETS-§4.2.3-03 and ASSETS-§4.2.3-04.
- Links: the security-model links in the README and the getting-started guide,
  and the test-vector and RTM links in the security model.
- Documentation: the profiles README names the current release; the
  getting-started guide states what the validation script checks; the security
  model's data-protection count; the README's oversight and data-residency
  links; the test-vector README's verification snippets; the Draft-01 entry's
  oversight attribution; the getting-started guide's cookbook recipe count;
  where the test-vector README's Python snippets run.

### Changed

- VERSIONING.md: errata may also correct published artefacts (test vectors,
  keypairs, documentation) without changing the wire version; test vectors carry
  a Semantic Versioning `version` field (the test-vector file is now 1.0.1);
  schemas are no longer listed among the files with a `version` field; errata
  retrocompatibility applies to the specification text.
- README version badge shows the current release, Draft-01.1.

### Removed

- Test vector ITV-545: its invalid outcome rests on a MAY (Core §8.3: a message
  whose `ts` exceeds the clock skew tolerance "MAY be rejected"), which the
  test-vector format cannot declare. Its ID is not reused.
- Test vector ITV-482: Draft-01 gives an onboarding `approval_decision` two
  incompatible `capabilities` values (Actions §3.3 requires
  `arsiaprotocol.oversight.approve`; Identity §7.6 specifies
  `arsiaprotocol.onboarding.evaluate`), and resolving this needs a wire change
  that an erratum cannot make. Its ID is not reused.

## [Draft-01] — 2026-04-01

Initial public release of the ARSIA Protocol specification.

### Specification Documents

- **ARSIA-Core** — Core envelope structure, message security (Ed25519,
  JCS, JWE), authorization (JWT, DPoP), compliance profiles and human
  oversight modes, transport bindings, discovery, conformance levels, and
  security considerations.
- **ARSIA-Identity** — Agent identity, key management (JWKS), signature
  verification, identity records, certificates, and onboarding.
- **ARSIA-Actions** — Action execution, pre-execution human oversight,
  risk classification, and action lifecycle.
- **ARSIA-Routing** — Topology selection, broker-assisted routing, data
  residency, delivery lifecycle, rate limiting, and priority resolution.
- **ARSIA-State** — State operations (set, get, delete), GDPR data
  operations (purge, grant, revoke), audit trail, retention policies,
  and breach notification.
- **ARSIA-Assets** — Asset transfers, escrow lifecycle, reversal,
  MiFID II audit, SCA compliance, DORA incident reporting, and
  idempotency.

### Artifacts

- 31 JSON Schemas (Draft 2020-12)
- 613 test vectors (415 valid, 125 invalid, 73 runtime-only)
- 7 compliance profiles: GDPR-STANDARD, EU-AI-ACT-HIGH-RISK,
  EU-AI-ACT-LIMITED-RISK, MIFID-II, PAC-AGRICULTURE, DSA-VLOP, DORA
- 6 Requirements Traceability Matrices (RTMs)
- Reference keypairs for test vector validation

### Documentation

- Getting started guide
- Security model summary
- FAQ (39 questions)
- RTM format documentation

### Governance

- Tri-licensing: CC BY-SA 4.0 (spec), Apache 2.0 (artifacts), BSL 1.1 (code)
- Contributor License Agreement (CLA)
- Contributing guidelines
- Versioning policy

---

_ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs (Arsia Tecnologia Unipessoal Lda)](https://arsialabs.ai)_
