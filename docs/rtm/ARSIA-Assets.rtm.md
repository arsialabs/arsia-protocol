<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
# ARSIA-Assets — Requirements Traceability Matrix

| ID | § | Modal | Layer | Kind | Requirement | Schema | Vector |
|----|---|-------|-------|------|-------------|--------|--------|
| ASSETS-§Abstract-01 | Abstract | MUST | external | procedural | Payment-executing implementations must obtain regulatory licences independently of ARSIA conformance | — | — |
| ASSETS-§1.1.6-01 | 1.1.6 | MUST | sdk | behavioural_positive | Every financial operation must generate a MiFID II-compliant audit record | arsia-audit-record, arsia-mifid-audit-record | — |
| ASSETS-§1.1.7-01 | 1.1.7 | MUST | sdk_enabled | behavioural_positive | Infrastructure failures during financial operations must generate DORA-structured incident events | arsia-dora-incident | — |
| ASSETS-§1.2.5-01 | 1.2.5 | MAY | operational_policy | informational | Future versions may introduce a crypto asset type once MiCA implementation is mature | — | — |
| ASSETS-§1.2.6-01 | 1.2.6 | MUST | external | procedural | Cross-currency transfers must be delegated to a licensed FX provider with two separate receipts | — | — |
| ASSETS-§1.3-01 | 1.3 | MUST_NOT | sdk | behavioural_negative | ARSIA messages must not embed payment execution logic | — | — |
| ASSETS-§1.3-02 | 1.3 | MUST_NOT | sdk | behavioural_negative | payload.args must not contain account numbers, IBANs, card data, banking credentials, or wire instructions | arsia-asset-transfer-request | ITV-342, ITV-343, ITV-344, ITV-353 |
| ASSETS-§1.3-03 | 1.3 | MUST | deployment | behavioural_positive | Financial account identifiers must be transmitted via a separate encrypted channel, not in ARSIA messages | — | — |
| ASSETS-§1.3-04 | 1.3 | SHOULD | sdk | behavioural_positive | payload.args should be validated against financial account identifier patterns (IBAN, card numbers) | arsia-asset-transfer-request | ITV-342, ITV-343, ITV-344 |
| ASSETS-§1.3-05 | 1.3 | SHOULD | sdk | behavioural_negative | Messages matching financial account identifier patterns should be rejected with invalid_request | arsia-asset-transfer-request | ITV-342, ITV-343, ITV-344 |
| ASSETS-§2-01 | 2 | MUST | sdk | behavioural_positive | Implementations must support all four asset types (currency, token, entitlement, service_unit) | arsia-asset-transfer-request | ITV-20, ITV-67, ITV-118 |
| ASSETS-§2-02 | 2 | MUST_NOT | sdk | behavioural_negative | Implementations must not define asset types outside the normative enumeration | arsia-asset-transfer-request | — |
| ASSETS-§2-03 | 2 | MAY | operational_policy | informational | Future specification versions may extend the asset type enumeration | — | — |
| ASSETS-§2-04 | 2 | MUST | sdk | behavioural_positive | amount field must conform to the precision requirements of the declared asset_type | arsia-asset-transfer-request | INV-09, ITV-70 |
| ASSETS-§2.1-01 | 2.1 | MUST | sdk | structural | currency_or_unit must contain a valid ISO 4217 alphabetic code (three uppercase ASCII letters) | arsia-asset-transfer-request | ITV-72, ITV-345, ITV-346, ITV-349 |
| ASSETS-§2.1-02 | 2.1 | MUST | sdk | structural | Currency transfer amount must have at most 2 decimal places | arsia-asset-transfer-request | INV-09, ITV-70, ITV-347 |
| ASSETS-§2.1-03 | 2.1 | REQUIRED | sdk | behavioural_positive | 2-decimal-place constraint for currency amounts is required and non-negotiable | arsia-asset-transfer-request | ITV-70, ITV-347 |
| ASSETS-§2.1-04 | 2.1 | MUST | sdk | behavioural_negative | Currency amount exceeding 2 decimal places must be rejected | arsia-asset-transfer-request | INV-09, ITV-70, ITV-347 |
| ASSETS-§2.1-05 | 2.1 | SHOULD | sdk | behavioural_positive | Currencies with 0 or 3 minor units (e.g., JPY, KWD) should use ISO 4217 minor unit count | — | ITV-345, ITV-346 |
| ASSETS-§2.1-06 | 2.1 | MUST_NOT | sdk | behavioural_negative | Currency amounts must not exceed 2 decimal places regardless of ISO 4217 minor unit count | arsia-asset-transfer-request | ITV-346, ITV-347 |
| ASSETS-§2.1-07 | 2.1 | MUST | sdk_enabled | behavioural_positive | ICT-related incidents during currency transfers must be reported per §6.2 | — | — |
| ASSETS-§2.2-01 | 2.2 | MAY | sdk | structural | Token transfer amount may have up to 8 decimal places | arsia-asset-transfer-request | ITV-20 |
| ASSETS-§2.2-02 | 2.2 | MUST | sdk | behavioural_negative | Token amounts with more than 8 decimal places must be rejected | arsia-asset-transfer-request | ITV-71 |
| ASSETS-§2.2-03 | 2.2 | SHOULD | external | behavioural_positive | Fiat-exchangeable tokens should be classified as asset_type: currency with corresponding regulation | — | — |
| ASSETS-§2.3-01 | 2.3 | SHOULD | sdk | structural | Entitlement transfer amount should be an integer (no decimal places) | arsia-asset-transfer-request | ITV-118 |
| ASSETS-§2.3-02 | 2.3 | NOT_RECOMMENDED | sdk | informational | Fractional entitlements (e.g., 0.5 licence for half-year subscription) are not recommended | arsia-asset-transfer-request | ITV-118 |
| ASSETS-§2.3-03 | 2.3 | MUST_NOT | sdk | behavioural_negative | Fractional entitlement amounts must not exceed 2 decimal places | arsia-asset-transfer-request | ITV-119 |
| ASSETS-§2.3-04 | 2.3 | SHOULD | external | procedural | Tradeable monetary-value entitlements should be evaluated for MiFID II financial instrument classification | — | — |
| ASSETS-§2.4-01 | 2.4 | MAY | sdk | structural | Service unit transfer amount may have up to 4 decimal places | arsia-asset-transfer-request | ITV-67, ITV-348 |
| ASSETS-§2.4-02 | 2.4 | SHOULD | sdk_enabled | behavioural_positive | Billing-related service unit transfers should reference the currency payment request via metadata | — | ITV-348 |
| ASSETS-§2.5-01 | 2.5 | MUST | external | behavioural_positive | Tokens qualifying as EMD2 e-money or PSD2 payment instruments must use currency regulatory framework | — | — |
| ASSETS-§2.5-02 | 2.5 | MUST | sdk | behavioural_positive | Currency type: ISO 4217 code, max 2 decimals, MiFID II/PSD2/DORA apply, audit must be enabled | arsia-asset-transfer-request | ITV-345, ITV-346 |
| ASSETS-§2.5-03 | 2.5 | SHOULD | sdk | behavioural_positive | Token type: application-defined unit, max 8 decimals, audit should be enabled | arsia-asset-transfer-request | ITV-20 |
| ASSETS-§2.5-04 | 2.5 | SHOULD | sdk | behavioural_positive | Entitlement type: application-defined unit, max 2 decimals, audit should be enabled | arsia-asset-transfer-request | ITV-118 |
| ASSETS-§2.5-05 | 2.5 | SHOULD | sdk | behavioural_positive | Service unit type: application-defined unit, max 4 decimals, audit should be enabled | arsia-asset-transfer-request | ITV-67, ITV-348 |
| ASSETS-§3-01 | 3 | MUST | sdk | behavioural_positive | All asset transfer messages (request, receipt, reversal) must be signed with sender's Ed25519 key | arsia-message | ITV-357, ITV-358 |
| ASSETS-§3-02 | 3 | MUST | sdk | behavioural_negative | Unsigned asset transfer messages must be rejected | arsia-message | ITV-357, ITV-358 |
| ASSETS-§3.1-01 | 3.1 | MUST | sdk | structural | AssetTransferRequest capabilities must include arsiaprotocol.assets.transfer.initiate | arsia-message | — |
| ASSETS-§3.1-02 | 3.1 | REQUIRED | sdk | structural | AssetTransferRequest envelope must include expires_at per ARSIA-Core §4.2.2 | arsia-message | — |
| ASSETS-§3.1-03 | 3.1 | REQUIRED | sdk | structural | AssetTransferRequest envelope must include idempotency (see idempotency_key in §3.1.1) | arsia-asset-transfer-request | ITV-365 |
| ASSETS-§3.1-04 | 3.1 | REQUIRED | sdk | behavioural_positive | AssetTransferRequest must include security field (message must be signed) | arsia-message | ITV-357, ITV-358 |
| ASSETS-§3.1-05 | 3.1 | MUST | sdk | behavioural_positive | AssetTransferRequest message must be cryptographically signed | arsia-message | ITV-357, ITV-358 |
| ASSETS-§3.1-06 | 3.1 | RECOMMENDED | sdk | structural | compliance field recommended for currency transfers, optional for other asset types | arsia-compliance-field | — |
| ASSETS-§3.1-07 | 3.1 | OPTIONAL | sdk | structural | compliance field is optional for non-currency asset transfer requests | arsia-compliance-field | — |
| ASSETS-§3.1.1-01 | 3.1.1 | MUST | sdk | structural | AssetTransferRequest payload.args must contain all specified fields | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-02 | 3.1.1 | OPTIONAL | sdk | structural | Only fields explicitly marked OPTIONAL may be omitted from payload.args | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-03 | 3.1.1 | REQUIRED | sdk | structural | All payload.args fields are required unless explicitly marked OPTIONAL | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-04 | 3.1.1 | REQUIRED | sdk | structural | amount field is required in AssetTransferRequest payload.args | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-05 | 3.1.1 | MUST | sdk | behavioural_positive | amount value must be strictly greater than zero | arsia-asset-transfer-request | ITV-521 |
| ASSETS-§3.1.1-06 | 3.1.1 | SHOULD | sdk | structural | entitlement amount should be integer; max 2 decimal places if fractional | arsia-asset-transfer-request | ITV-118 |
| ASSETS-§3.1.1-07 | 3.1.1 | MUST | sdk | behavioural_negative | Requests with amount ≤ 0 must be rejected with error code invalid_request | arsia-asset-transfer-request | ITV-521 |
| ASSETS-§3.1.1-08 | 3.1.1 | MUST | sdk | behavioural_negative | Requests exceeding asset_type decimal precision limit must be rejected with invalid_request | arsia-asset-transfer-request | INV-09, ITV-70, ITV-71, ITV-119 |
| ASSETS-§3.1.1-09 | 3.1.1 | REQUIRED | sdk | structural | currency_or_unit field is required in AssetTransferRequest payload.args | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-10 | 3.1.1 | MUST | sdk | structural | currency_or_unit for currency type must be a valid ISO 4217 code (three uppercase ASCII letters) | arsia-asset-transfer-request, arsia-audit-record | ITV-72, ITV-349, INV-418 |
| ASSETS-§3.1.1-11 | 3.1.1 | SHOULD | sdk | behavioural_positive | currency_or_unit should be validated against the ISO 4217 code list | arsia-asset-transfer-request | ITV-349 |
| ASSETS-§3.1.1-12 | 3.1.1 | MUST | sdk | structural | Application-defined currency_or_unit identifiers must be lowercase ASCII, digits, and hyphens only | arsia-asset-transfer-request, arsia-audit-record, arsia-asset-transfer-receipt | ITV-350, INV-417, INV-419, INV-420 |
| ASSETS-§3.1.1-13 | 3.1.1 | MUST_NOT | sdk | behavioural_negative | Application-defined identifiers must not match any ISO 4217 code under case-insensitive comparison | arsia-asset-transfer-request | ITV-351 |
| ASSETS-§3.1.1-14 | 3.1.1 | REQUIRED | sdk | structural | asset_type field is required in AssetTransferRequest payload.args | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-15 | 3.1.1 | REQUIRED | sdk | structural | from_agent field is required in AssetTransferRequest payload.args | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-16 | 3.1.1 | MAY | sdk | structural | from_agent may differ from envelope from field under delegated authority | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-17 | 3.1.1 | MUST | external | behavioural_positive | Delegated from_agent requires sender to possess a valid delegation access token | — | — |
| ASSETS-§3.1.1-18 | 3.1.1 | REQUIRED | sdk | structural | to_agent field is required in AssetTransferRequest payload.args | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-19 | 3.1.1 | MAY | sdk | structural | to_agent may differ from envelope to field (e.g., via transfer processing agent) | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-20 | 3.1.1 | MUST | sdk | structural | to_agent must be a valid ARSIA agent identifier | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-21 | 3.1.1 | MUST | deployment | behavioural_positive | Receiving agent must validate that to_agent is known and reachable | — | — |
| ASSETS-§3.1.1-22 | 3.1.1 | REQUIRED | sdk | structural | payment_reference field is required in AssetTransferRequest payload.args | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-23 | 3.1.1 | MUST | deployment | behavioural_positive | payment_reference must be unique within the deployment scope | — | ITV-364 |
| ASSETS-§3.1.1-24 | 3.1.1 | MAY | deployment | behavioural_negative | No two AssetTransferRequest messages within a deployment may share a payment_reference | — | ITV-364 |
| ASSETS-§3.1.1-25 | 3.1.1 | RECOMMENDED | sdk_enabled | structural | payment_reference recommended format: {org}-{year}-{sequence} | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-26 | 3.1.1 | REQUIRED | sdk | structural | description field is required in AssetTransferRequest payload.args | arsia-asset-transfer-request | — |
| ASSETS-§3.1.1-27 | 3.1.1 | SHOULD | sdk_enabled | behavioural_positive | description should convey the business purpose clearly to auditors and compliance officers | — | — |
| ASSETS-§3.1.1-28 | 3.1.1 | OPTIONAL | sdk | structural | provider field is optional in AssetTransferRequest payload.args | arsia-asset-transfer-request | ITV-118 |
| ASSETS-§3.1.1-29 | 3.1.1 | MUST | deployment | behavioural_positive | Transfer must be routed to the specified provider when provider field is present | — | — |
| ASSETS-§3.1.1-30 | 3.1.1 | MUST | external | behavioural_positive | provider must be a licensed payment institution (PSD2 Art. 11) for currency transfers | — | — |
| ASSETS-§3.1.1-31 | 3.1.1 | OPTIONAL | sdk | structural | escrow_conditions field is optional in AssetTransferRequest payload.args | arsia-asset-transfer-request, arsia-escrow-conditions | ITV-121 |
| ASSETS-§3.1.1-32 | 3.1.1 | MUST | sdk | behavioural_positive | The initial receipt of a transfer with escrow_conditions MUST have status escrowed, or failed when the provider confirms that the value could not be held; while the outcome of the creation is undetermined the agent answers with the acknowledgment, and the initial receipt follows the confirmation | — | ATV-03, ITV-120, ITV-352, ITV-860, ITV-861 |
| ASSETS-§3.1.1-33 | 3.1.1 | REQUIRED | sdk | structural | idempotency_key field is required in AssetTransferRequest payload.args | arsia-asset-transfer-request | ITV-365 |
| ASSETS-§3.1.1-34 | 3.1.1 | REQUIRED | sdk | structural | idempotency_key is required for all asset transfer requests regardless of asset type | arsia-asset-transfer-request | ITV-365 |
| ASSETS-§3.1.1-35 | 3.1.1 | OPTIONAL | sdk | informational | Asset transfer idempotency is stricter than ARSIA-Core general idempotency (which is optional) | — | — |
| ASSETS-§3.1.1-36 | 3.1.1 | MUST | sdk | structural | idempotency_key must be placed in the envelope idempotency.key field per ARSIA-Core §4.3.2 | arsia-message | ITV-365 |
| ASSETS-§3.1.1-37 | 3.1.1 | MUST | sdk | behavioural_positive | Receiving agent must implement duplicate detection per ARSIA-Core §10.3 | — | ITV-365 |
| ASSETS-§3.1.1-38 | 3.1.1 | MUST | sdk | behavioural_positive | Duplicate idempotency_key must return original response without re-executing the transfer | — | ITV-366 |
| ASSETS-§3.1.1-39 | 3.1.1 | OPTIONAL | sdk | structural | metadata field is optional in AssetTransferRequest payload.args | arsia-asset-transfer-request | ITV-118 |
| ASSETS-§3.1.1-40 | 3.1.1 | MUST | sdk | behavioural_positive | When audit_required is true the audit record MUST include the payload_hash of the request, as State §7.1 defines it with and without encryption; the payload that it identifies includes metadata, which has no member in a record and is recovered only with that payload (§6.1.5) | — | ITV-871, ITV-874 |
| ASSETS-§3.1.1-41 | 3.1.1 | MUST_NOT | sdk | behavioural_negative | metadata must not contain financial account identifiers, payment card data, or banking credentials | arsia-asset-transfer-request | ITV-342, ITV-343, ITV-344, ITV-353 |
| ASSETS-§3.2-01 | 3.2 | REQUIRED | sdk | behavioural_positive | AssetTransferReceipt correlation_id must equal the AssetTransferRequest id | arsia-message | ATV-01, ITV-367 |
| ASSETS-§3.2-02 | 3.2 | MUST | sdk | behavioural_positive | Receipt correlation_id must be byte-for-byte equal to the request message id | — | ITV-367 |
| ASSETS-§3.2-03 | 3.2 | REQUIRED | sdk | behavioural_positive | AssetTransferReceipt must include security field (message must be signed) | arsia-message | ITV-359, ITV-360 |
| ASSETS-§3.2-04 | 3.2 | MUST | sdk | behavioural_positive | AssetTransferReceipt message must be cryptographically signed | arsia-message | ITV-359, ITV-360 |
| ASSETS-§3.2-05 | 3.2 | SHOULD | sdk | behavioural_positive | Receipt compliance field should echo the compliance object from the original request | — | ITV-368 |
| ASSETS-§3.2.1-01 | 3.2.1 | MUST | sdk | structural | AssetTransferReceipt payload.result must contain all specified fields | arsia-asset-transfer-receipt | ATV-01, ATV-02 |
| ASSETS-§3.2.1-02 | 3.2.1 | OPTIONAL | sdk | structural | Only fields explicitly marked OPTIONAL may be omitted from receipt payload.result | arsia-asset-transfer-receipt | — |
| ASSETS-§3.2.1-03 | 3.2.1 | REQUIRED | sdk | structural | All receipt payload.result fields are required unless explicitly marked OPTIONAL | arsia-asset-transfer-receipt | — |
| ASSETS-§3.2.1-04 | 3.2.1 | REQUIRED | sdk | structural | status field is required in AssetTransferReceipt payload.result | arsia-asset-transfer-receipt | ATV-01, ATV-02, ATV-03, ITV-120, ITV-171, ITV-352 |
| ASSETS-§3.2.1-05 | 3.2.1 | MUST | sdk | behavioural_positive | A pending receipt MUST be followed by a completed or failed receipt when the provider confirms the outcome, delivered as a subsequent receipt | — | ITV-856, ITV-857 |
| ASSETS-§3.2.1-06 | 3.2.1 | MUST | sdk | structural | failure_reason field must be present when receipt status is failed | arsia-asset-transfer-receipt | ATV-02 |
| ASSETS-§3.2.1-07 | 3.2.1 | REQUIRED | sdk | structural | payment_reference field is required in AssetTransferReceipt payload.result | arsia-asset-transfer-receipt | ATV-01, ITV-354 |
| ASSETS-§3.2.1-08 | 3.2.1 | MUST | sdk | behavioural_positive | The payment_reference of the receipt of a transfer must match the one of the request byte-for-byte | arsia-asset-transfer-receipt | ITV-354, INV-438 |
| ASSETS-§3.2.1-09 | 3.2.1 | OPTIONAL | sdk | structural | provider_reference is optional; present when the payment provider has processed the request | arsia-asset-transfer-receipt | — |
| ASSETS-§3.2.1-10 | 3.2.1 | REQUIRED | sdk | structural | amount field is required in AssetTransferReceipt payload.result | arsia-asset-transfer-receipt | ATV-01 |
| ASSETS-§3.2.1-11 | 3.2.1 | MAY | sdk | structural | Receipt amount may differ from requested amount in cases of partial execution | arsia-asset-transfer-receipt | ITV-355 |
| ASSETS-§3.2.1-12 | 3.2.1 | SHOULD | sdk_enabled | behavioural_positive | Partial execution receipt metadata should include partial_execution_reason explaining the discrepancy | — | ITV-355 |
| ASSETS-§3.2.1-13 | 3.2.1 | SHOULD | sdk_enabled | behavioural_positive | Requesting agent should be alerted when receipt amount differs from request amount | — | — |
| ASSETS-§3.2.1-14 | 3.2.1 | REQUIRED | sdk | structural | currency_or_unit field is required in AssetTransferReceipt payload.result | arsia-asset-transfer-receipt | ATV-01, ITV-356 |
| ASSETS-§3.2.1-15 | 3.2.1 | MUST | sdk | behavioural_positive | Receipt currency_or_unit must match the request's currency_or_unit exactly | — | ITV-356 |
| ASSETS-§3.2.1-16 | 3.2.1 | REQUIRED | sdk | structural | initiated_at timestamp is required in AssetTransferReceipt payload.result | arsia-asset-transfer-receipt | ATV-01 |
| ASSETS-§3.2.1-17 | 3.2.1 | OPTIONAL | sdk | structural | settled_at timestamp is optional in AssetTransferReceipt payload.result | arsia-asset-transfer-receipt | — |
| ASSETS-§3.2.1-18 | 3.2.1 | SHOULD | sdk | structural | settled_at should be present when receipt status is completed | arsia-asset-transfer-receipt | ATV-01 |
| ASSETS-§3.2.1-19 | 3.2.1 | MUST | sdk | behavioural_negative | settled_at must be absent when receipt status is failed | arsia-asset-transfer-receipt | ATV-02 |
| ASSETS-§3.2.1-20 | 3.2.1 | REQUIRED | sdk | structural | failure_reason is conditionally required: must be present when status is failed | arsia-asset-transfer-receipt | ATV-02 |
| ASSETS-§3.2.1-21 | 3.2.1 | MUST | sdk | behavioural_positive | failure_reason must be present when receipt status is failed | arsia-asset-transfer-receipt | ATV-02 |
| ASSETS-§3.2.1-22 | 3.2.1 | MUST | sdk | behavioural_negative | failure_reason must be absent when status is completed, pending, or escrowed | arsia-asset-transfer-receipt | ATV-03, ITV-120, ITV-171 |
| ASSETS-§3.2.1-23 | 3.2.1 | SHOULD | sdk_enabled | behavioural_positive | failure_reason should enable operator diagnosis without consulting provider logs | — | — |
| ASSETS-§3.2.1-24 | 3.2.1 | REQUIRED | sdk | structural | audit_id is required in AssetTransferReceipt payload.result: the record_id of the audit record of the stage that the receipt reports | arsia-asset-transfer-receipt | ATV-01 |
| ASSETS-§3.2.1-25 | 3.2.1 | MUST | sdk | behavioural_positive | The requester must verify the signature of a subsequent receipt retrieved from the status URL and its binding to the request: from and to the processor and the requester, original_request_id equal to the id of the request, and a valid payment_reference, the one of the request for a transfer and another one than that of the transfer for a reversal | — | ITV-762, INV-305, ITV-865, INV-442 |
| ASSETS-§3.2.1-26 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | The requester must not reject a retrieved subsequent receipt only because its ts is outside the clock-skew tolerance or its expires_at has passed | — | ITV-762 |
| ASSETS-§3.2.1-27 | 3.2.1 | OPTIONAL | sdk | structural | status_url is optional in AssetTransferReceipt payload.result: the status URL of a transfer that has not ended | arsia-asset-transfer-receipt | ITV-753 |
| ASSETS-§3.2.1-28 | 3.2.1 | MUST | sdk | behavioural_positive | status_url must be present when status is pending or escrowed and the receipt answers the request over a transport without HTTP status semantics | arsia-asset-transfer-receipt | ITV-753 |
| ASSETS-§3.2.1-29 | 3.2.1 | MUST | sdk | structural | status_url must be absent when status is completed or failed | arsia-asset-transfer-receipt | INV-286 |
| ASSETS-§3.2.1-30 | 3.2.1 | MUST | sdk | behavioural_positive | When the receipt is sent with a Location header, status_url and Location must be identical | — | — |
| ASSETS-§3.2.1-31 | 3.2.1 | MUST | sdk | behavioural_positive | Two receipts of one transfer MUST reference two records in audit_id: each receipt references the record of the stage that it reports | — | ITV-814, ITV-818, ITV-819, ITV-836 |
| ASSETS-§3.2.1-32 | 3.2.1 | MUST | sdk | behavioural_positive | The agent MUST set original_audit_id: none in the first asset_transfer record of a transfer, the creation record in an escrow release, return or dispute, the record of the completed receipt in a reversal, the first record in any other later one, the corrected record in a correction; it references a record that already exists, never the record that has it, and every record has a record_id of its own | arsia-audit-record | ITV-814, ITV-818, ITV-819, ITV-820, ITV-833, ITV-834, ITV-835, ITV-838 |
| ASSETS-§3.2.1-33 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | The agent assigns the audit_id of a receipt once, and MUST NOT write another record for a receipt that is delivered again, in the same message or in a later one with the same idempotency.key: the receipt keeps its audit_id; keys are compared exactly and within their scope (Core §10.1) | — | ITV-836, ITV-862, ITV-867 |
| ASSETS-§3.2.1-34 | 3.2.1 | MUST | sdk | behavioural_negative | When the agent does not submit a transfer it MUST answer with an error and never with a receipt: a message rejected while it is validated has the record of State §7.1, and a valid transfer refused before its submission — for a capability, a policy, a compliance rule, a limit of the agent, the state of the transfer or a provider not reached — the record of the stage of §6.1.1 that applies | arsia-audit-record | ITV-855 |
| ASSETS-§3.2.1-35 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | A failed receipt is never sent for a transfer that was not submitted: failed reports a failure that the provider confirmed, or the return of an escrow | arsia-asset-transfer-receipt | ITV-855, ITV-857, ITV-861 |
| ASSETS-§3.2.1-36 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | With an outcome that is undetermined after the submission — a timeout, a lost answer, an interruption — the agent MUST NOT send a failed receipt or an error that ends the transfer, and MUST NOT submit the operation again as a new one | — | ITV-856, ITV-857, ITV-858, ITV-859, ITV-860 |
| ASSETS-§3.2.1-37 | 3.2.1 | MUST | sdk | behavioural_positive | With an undetermined outcome the agent keeps the idempotency reservation and reconciles the same operation with the provider until the outcome is confirmed; a repetition meanwhile receives conflict and is not executed, and the receipt of the confirmed outcome is the terminal response that a later repetition receives | — | ITV-856, ITV-858 |
| ASSETS-§3.2.1-38 | 3.2.1 | MUST | sdk | behavioural_positive | A request not yet answered when its outcome is undetermined is answered asynchronously: a transfer with a pending receipt, an escrow creation and a reversal with the acknowledgment of Actions §4.3 item 1, whose payload.type is the one of the request | arsia-message | ITV-856, ITV-858, ITV-859, ITV-860 |
| ASSETS-§3.2.1-39 | 3.2.1 | MUST | sdk | behavioural_positive | In a receipt that is not completed the amount is the one that the agent submitted — for a reversal, the one whose reversal was requested — equal to the amount of its record, which has actual_amount only when the stage is completed | arsia-asset-transfer-receipt | ITV-857, ITV-858 |
| ASSETS-§3.2.1-40 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | initiated_at is the instant at which the agent submitted the operation to the provider; the agent MUST NOT invent it or take it from another operation: each reversal has its own, later than the completion of the transfer that it reverses, and the receipts of one escrow keep the instant of the escrowed transfer | arsia-asset-transfer-receipt, arsia-audit-record | ITV-811, ITV-818, ITV-838, ITV-856, ITV-858 |
| ASSETS-§3.2.1-41 | 3.2.1 | MUST | sdk | behavioural_positive | Every receipt that is not the direct response — after the first, or the first after an acknowledgment — is delivered as a new request whose original_request_id is the id of the request that it answers, the AssetTransferRequest or the AssetTransferReversal, with the capability of that flow | — | ITV-856, ITV-858, ITV-859, ITV-860 |
| ASSETS-§3.2.1-42 | 3.2.1 | MUST | sdk | behavioural_positive | The idempotency.key of a subsequent receipt is receipt:{audit_id}, character by character: each receipt has one key, the same in all its deliveries, and two receipts of one transfer never share one, also with the same status | — | ITV-762, ITV-836, ITV-856, ITV-862, ITV-865 |
| ASSETS-§3.2.1-43 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | settled_at is the instant of the settlement that the provider states; when the provider does not state it the agent omits it, and MUST NOT give the instant at which it received the confirmation | arsia-asset-transfer-receipt | ITV-856, ITV-859, ITV-864 |
| ASSETS-§3.2.1-44 | 3.2.1 | MUST | sdk | behavioural_positive | The status endpoint answers 202 until the transfer ends, also after an escrowed receipt, in the direct response or after an acknowledgment, and then returns the receipt that ended it, the same signed message that was delivered; it never returns a pending or escrowed receipt | — | ITV-856, ITV-858, ITV-860, ITV-866 |
| ASSETS-§3.2.1-45 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | While it reconciles, the agent issues no receipt for a provider that it cannot reach, and no other receipt or record for an outcome that the provider confirms again | — | ITV-856, ITV-860 |
| ASSETS-§3.2.1-46 | 3.2.1 | MUST | sdk | behavioural_positive | After the retries of a delivery are exhausted the processor MUST record a delivery_failed audit event, and MUST keep a receipt that ends the transfer retrievable via the status URL of the original response until its retention period expires | — | — |
| ASSETS-§3.2.1-47 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | A receipt that does not end the transfer and could not be delivered cannot be retrieved: the requester MUST NOT take its absence for a failure of the transfer, and MUST NOT submit the transfer as a new one because of it | — | — |
| ASSETS-§3.3-01 | 3.3 | MUST | sdk | structural | AssetTransferReversal capabilities must include arsiaprotocol.assets.transfer.reverse | arsia-message | ATV-04 |
| ASSETS-§3.3-02 | 3.3 | REQUIRED | sdk | structural | AssetTransferReversal envelope must include expires_at per ARSIA-Core §4.2.2 | arsia-message | — |
| ASSETS-§3.3-03 | 3.3 | REQUIRED | sdk_enabled | behavioural_positive | AssetTransferReversal must include idempotency field | arsia-message | ITV-361, ITV-369 |
| ASSETS-§3.3-04 | 3.3 | MUST | sdk_enabled | behavioural_positive | Reversal messages must be idempotent | arsia-message | ITV-361, ITV-369 |
| ASSETS-§3.3-05 | 3.3 | REQUIRED | sdk | behavioural_positive | AssetTransferReversal must include security field (message must be signed) | arsia-message | ITV-362, ITV-363 |
| ASSETS-§3.3-06 | 3.3 | MUST | sdk | behavioural_positive | AssetTransferReversal message must be cryptographically signed | arsia-message | ITV-362, ITV-363 |
| ASSETS-§3.3.1-01 | 3.3.1 | REQUIRED | sdk | structural | original_payment_reference field is required in reversal payload.args | arsia-asset-transfer-reversal | ATV-04 |
| ASSETS-§3.3.1-02 | 3.3.1 | MUST | sdk | behavioural_positive | Receiving agent must locate and verify original transfer exists, is completed, and is within reversal window (§3.3.2) | — | INV-12, ITV-370, ITV-869, ITV-870 |
| ASSETS-§3.3.1-03 | 3.3.1 | MUST | sdk | behavioural_negative | Missing original transfer must return not_found error with the payment_reference | — | ITV-371 |
| ASSETS-§3.3.1-04 | 3.3.1 | REQUIRED | sdk | structural | reversal_reason field is required in reversal payload.args | arsia-asset-transfer-reversal | ATV-04, ITV-29 |
| ASSETS-§3.3.1-05 | 3.3.1 | MUST | sdk_enabled | behavioural_positive | reversal_reason must convey business justification clearly to compliance officers | — | ITV-29 |
| ASSETS-§3.3.1-06 | 3.3.1 | REQUIRED | sdk | structural | requested_by field is required in reversal payload.args | arsia-asset-transfer-reversal | ATV-04 |
| ASSETS-§3.3.1-07 | 3.3.1 | MAY | sdk | structural | requested_by may differ from envelope from field (e.g., compliance officer acting on behalf) | arsia-asset-transfer-reversal | — |
| ASSETS-§3.3.1-08 | 3.3.1 | MUST | sdk | behavioural_positive | requested_by agent must possess the arsiaprotocol.assets.transfer.reverse capability | — | ITV-372 |
| ASSETS-§3.3.1-09 | 3.3.1 | OPTIONAL | sdk | structural | reversal_amount field is optional in reversal payload.args (defaults to full reversal) | arsia-asset-transfer-reversal | ATV-04 |
| ASSETS-§3.3.1-10 | 3.3.1 | MUST_NOT | sdk | behavioural_negative | reversal_amount must not exceed the original amount of the reversal, which is the one that the provider processed in the transfer, less than the requested one after a partial execution | — | ITV-373, ITV-864 |
| ASSETS-§3.3.1-11 | 3.3.1 | MUST | sdk | behavioural_negative | A reversal_amount that exceeds the amount processed must be rejected with invalid_request error | — | ITV-373, ITV-863, ITV-864 |
| ASSETS-§3.3.2-01 | 3.3.2 | RECOMMENDED | sdk_enabled | behavioural_positive | Full reversal window recommended default: T+1 (one calendar day from settled_at) | — | — |
| ASSETS-§3.3.2-02 | 3.3.2 | MAY | external | behavioural_positive | Provider may define a shorter or longer full reversal window than T+1 | — | — |
| ASSETS-§3.3.2-03 | 3.3.2 | RECOMMENDED | sdk_enabled | behavioural_positive | Partial reversal window recommended default: T+30 (thirty calendar days from settled_at) | — | — |
| ASSETS-§3.3.2-04 | 3.3.2 | MUST | sdk | behavioural_negative | Expired reversal window must return conflict error with window details: reversal_window_exceeded and window_days, and settled_at and window_expired_at when the agent knows the instant of the settlement | — | ITV-374, ITV-869 |
| ASSETS-§3.3.2-05 | 3.3.2 | MUST | sdk | behavioural_positive | The reversals of a transfer must fit in its reversible balance, tracked per payment_reference: the amount processed, less the amount actually reversed of each completed reversal and the requested amount of each undetermined one | — | ITV-375, ITV-863, ITV-864 |
| ASSETS-§3.3.2-06 | 3.3.2 | MUST_NOT | sdk | behavioural_negative | Full reversal must not be issued after any partial reversal has been processed or is undetermined, and is refused with conflict, whatever is left of the original amount: this case comes before the others | — | ITV-376, ITV-864 |
| ASSETS-§3.3.2-07 | 3.3.2 | MUST | sdk | behavioural_positive | Reversal receipt correlation_id must equal the AssetTransferReversal message id when the receipt is the direct response; a receipt delivered later carries that id in original_request_id | — | ITV-377 |
| ASSETS-§3.3.2-08 | 3.3.2 | MUST | sdk | behavioural_positive | The reversal audit record (asset_transfer, payload_type arsiaprotocol.assets/transfer-reversal) MUST reference the original transfer: payment_reference is the original's reference and original_audit_id the record_id of the original record; the reversal receipt keeps its new reference and its audit_id references the reversal record | arsia-audit-record | ITV-725, INV-214, INV-215, ITV-818, ITV-834, ITV-835, ITV-838 |
| ASSETS-§3.3.2-09 | 3.3.2 | RECOMMENDED | sdk | structural | Reversal payment_reference recommended format: {original_reference}-REV-{sequence} | — | — |
| ASSETS-§3.3.2-10 | 3.3.2 | MUST_NOT | sdk | behavioural_negative | A reversal receipt is completed or failed, never pending or escrowed; while the outcome of a reversal is undetermined the agent answers with the acknowledgment of the asynchronous pattern, and the receipt of the confirmed outcome is the terminal envelope of the status URL and is delivered as a subsequent receipt | arsia-audit-record | ITV-858, ITV-859, INV-404 |
| ASSETS-§3.3.2-11 | 3.3.2 | MUST | sdk | behavioural_positive | Before it submits a reversal the agent MUST verify that its amount fits in the reversible balance and reserve it in one atomic step, so that concurrent reversals that fit only one by one are not both submitted; a repetition reserves nothing more, the confirmation ends the reservation, and a failed or not submitted reversal releases it; what does not fit is refused with the code of the first case that applies: conflict for a full reversal after a partial one, invalid_request for an amount that exceeds what the completed reversals leave, another full reversal after a completed full reversal included, and conflict when only a reservation keeps it from fitting | — | ITV-863, ITV-864, ITV-868 |
| ASSETS-§3.3.2-12 | 3.3.2 | MUST | sdk | behavioural_positive | The receipt of a reversal has a payment_reference of its own, REQUIRED, of 1 to 128 characters and different from the one of the transfer, compared character by character; the requester verifies it when it reads the receipt | arsia-asset-transfer-receipt | ITV-858, ITV-865, INV-438, INV-439, INV-440, INV-441, INV-442 |
| ASSETS-§3.3.2-13 | 3.3.2 | MUST_NOT | sdk | behavioural_negative | When the receipt of the transfer has no settled_at the agent MUST NOT count the reversal window from another instant: initiated_at, the processed_at of a record, the ts of a message or the instant at which it received the provider's confirmation | — | ITV-869, ITV-870 |
| ASSETS-§3.3.2-14 | 3.3.2 | MUST | sdk | behavioural_positive | Before it submits a reversal of a transfer whose receipt has no settled_at, the agent MUST establish with the provider, whose information is authoritative, that the reversal is within the window | — | ITV-869 |
| ASSETS-§3.3.2-15 | 3.3.2 | MUST | sdk | behavioural_negative | When it cannot ask the provider for the moment whether a reversal is within the window, the agent MUST refuse the reversal with service_unavailable, and submits nothing | — | ITV-869 |
| ASSETS-§3.3.2-16 | 3.3.2 | MUST | sdk | behavioural_negative | When a condition of the transfer that will not change keeps the provider from establishing whether the window expired, the agent MUST refuse the reversal with conflict, without reversal_window_exceeded, which is only for an expiry that was established | — | ITV-870 |
| ASSETS-§3.3.2-17 | 3.3.2 | MUST_NOT | sdk | behavioural_negative | The agent MUST NOT give a reversal the payment_reference that another reversal of the same transfer has had, whatever its outcome, also after the agent restarts; the reference of a reversal stays the same for the whole operation, in every delivery of its receipt, in what the status URL returns and in the response that a repetition receives | — | ITV-867 |
| ASSETS-§4.1-01 | 4.1 | MUST | sdk | structural | EscrowConditions object MUST contain all specified fields | arsia-escrow-conditions | INV-13, ITV-121 |
| ASSETS-§4.1-02 | 4.1 | REQUIRED | sdk | structural | All EscrowConditions fields are required unless explicitly marked OPTIONAL | arsia-escrow-conditions | INV-13, ITV-121 |
| ASSETS-§4.1-03 | 4.1 | OPTIONAL | sdk | structural | Only fields marked OPTIONAL may be omitted from EscrowConditions | arsia-escrow-conditions | ITV-121 |
| ASSETS-§4.1-04 | 4.1 | REQUIRED | sdk | structural | release_condition field is required in EscrowConditions | arsia-escrow-conditions | ITV-30, ITV-121 |
| ASSETS-§4.1-05 | 4.1 | SHOULD | sdk_enabled | behavioural_positive | release_condition SHOULD be specific enough for a human auditor to evaluate | — | — |
| ASSETS-§4.1-06 | 4.1 | REQUIRED | sdk | structural | release_trigger field is required in EscrowConditions | arsia-escrow-conditions | ITV-121 |
| ASSETS-§4.1-07 | 4.1 | REQUIRED | sdk | structural | release_agent field is required in EscrowConditions | arsia-escrow-conditions | INV-13, ITV-121, ITV-394 |
| ASSETS-§4.1-08 | 4.1 | MUST | sdk | behavioural_negative | Release triggers from agents other than release_agent MUST be rejected with forbidden (arbitration_agent while DISPUTED excepted, §4.1) | — | ITV-378 |
| ASSETS-§4.1-09 | 4.1 | MUST | sdk | behavioural_positive | release_agent MUST possess the arsiaprotocol.assets.escrow.release capability | — | ATV-05 |
| ASSETS-§4.1-10 | 4.1 | SHOULD | operational_policy | procedural | release_agent SHOULD differ from payer and payee for third-party verification | — | ITV-379 |
| ASSETS-§4.1-11 | 4.1 | REQUIRED | sdk | structural | timeout_at field is required in EscrowConditions | arsia-escrow-conditions | ITV-121, ITV-395 |
| ASSETS-§4.1-12 | 4.1 | MUST | sdk | behavioural_positive | Unreleased escrow value MUST be returned to sender when timeout_at is reached | — | ATV-06 |
| ASSETS-§4.1-13 | 4.1 | MUST | sdk | behavioural_positive | timeout_at value MUST be strictly greater than the message ts | — | ITV-380 |
| ASSETS-§4.1-14 | 4.1 | RECOMMENDED | operational_policy | informational | Recommended minimum escrow timeout is 1 hour | — | — |
| ASSETS-§4.1-15 | 4.1 | RECOMMENDED | operational_policy | informational | Recommended maximum escrow timeout is 90 days | — | — |
| ASSETS-§4.1-16 | 4.1 | MAY | sdk_enabled | behavioural_positive | Implementations MAY enforce minimum and maximum escrow timeout constraints | — | — |
| ASSETS-§4.1-17 | 4.1 | OPTIONAL | sdk | structural | arbitration_agent field is optional in EscrowConditions | arsia-escrow-conditions | ITV-121 |
| ASSETS-§4.1-18 | 4.1 | MUST | sdk | behavioural_positive | Escrow without arbitration_agent MUST timeout normally when dispute arises | — | ITV-389 |
| ASSETS-§4.1-19 | 4.1 | MUST | sdk | behavioural_positive | While DISPUTED, a release trigger or escrow-cancel from the arbitration_agent MUST be accepted in place of the release_agent / from_agent, subject to the remaining checks | — | ITV-591 |
| ASSETS-§4.1-20 | 4.1 | MUST | sdk | behavioural_positive | The arbitration_agent MUST possess the capability its resolution message requires (escrow.release or escrow.cancel) | arsia-message | ITV-591 |
| ASSETS-§4.2.1-01 | 4.2.1 | MUST | sdk | behavioural_positive | Escrow release message MUST be signed by the release_agent's Ed25519 key | arsia-message | ATV-05, ITV-381, ITV-397 |
| ASSETS-§4.2.1-02 | 4.2.1 | MUST | sdk | structural | Release message MUST include escrowed transfer's payment_reference in payload | arsia-message | ATV-05, ITV-382 |
| ASSETS-§4.2.1-03 | 4.2.1 | MUST | sdk | behavioural_positive | Escrow holder MUST verify from, payload.type, signature, state, and timeout before release | — | ATV-05, ITV-383, ITV-384, ITV-385, ITV-386, ITV-387 |
| ASSETS-§4.2.1-04 | 4.2.1 | MUST | sdk | behavioural_negative | Failed release validation MUST be rejected and the escrow MUST remain in its current state (ESCROWED or DISPUTED) | — | ITV-386, ITV-388 |
| ASSETS-§4.2.1-05 | 4.2.1 | MUST | sdk | behavioural_positive | Before instructing the provider to release the escrowed value, the holder MUST reserve that release as the escrow's financial operation | — | — |
| ASSETS-§4.2.1-06 | 4.2.1 | MUST | sdk | behavioural_positive | While the outcome of the reserved release is uncertain, the holder MUST reconcile the same operation | — | — |
| ASSETS-§4.2.1-07 | 4.2.1 | MUST_NOT | sdk | behavioural_negative | A retry, cancellation or timeout MUST NOT cause a second financial effect | — | — |
| ASSETS-§4.2.1-08 | 4.2.1 | MUST | sdk | behavioural_positive | The holder MUST issue the completed receipt only after the provider confirms the release | — | — |
| ASSETS-§4.2-01 | 4.2 | MUST_NOT | sdk | behavioural_negative | Order of events: the holder MUST NOT start the return of §4.2.2 while a candidate message of that escrow received strictly before timeout_at awaits verification | — | — |
| ASSETS-§4.2.2-01 | 4.2.2 | MUST | deployment | behavioural_positive | Escrow holder MUST implement timeout monitoring to detect when timeout_at is reached | — | — |
| ASSETS-§4.2.2-02 | 4.2.2 | MUST | deployment | behavioural_positive | Escrow timeout check MUST execute within 60 seconds of timeout_at | — | — |
| ASSETS-§4.2.2-03 | 4.2.2 | SHOULD_NOT | deployment | behavioural_negative | Escrow timeout SHOULD NOT be delayed by more than 60 seconds | — | — |
| ASSETS-§4.2.2-04 | 4.2.2 | MUST | sdk | behavioural_positive | Start of the return: the holder MUST evaluate the conditions (ESCROWED, timeout_at reached, every candidate message received before it decided, no financial operation reserved) again at the instant it starts the return | — | — |
| ASSETS-§4.2.2-05 | 4.2.2 | MUST | sdk | behavioural_positive | The return of a timeout MUST take effect at most once | — | — |
| ASSETS-§4.2.2-06 | 4.2.2 | MUST | sdk | behavioural_negative | A release, a cancellation or a dispute notification handled after the return started MUST be rejected | — | — |
| ASSETS-§4.2.2-07 | 4.2.2 | MUST | sdk | behavioural_positive | A repeated timer, or a retry after the provider's answer was lost, MUST resume or confirm the same return and MUST NOT instruct a second one | — | — |
| ASSETS-§4.2.2-08 | 4.2.2 | MUST_NOT | sdk | behavioural_negative | The failed receipt of a timeout MUST NOT be issued before the provider has confirmed the return | — | — |
| ASSETS-§4.2.3-01 | 4.2.3 | MUST | sdk | structural | arbitration_agent MUST be present in EscrowConditions for DISPUTED state to be reachable | — | ITV-389 |
| ASSETS-§4.2.3-02 | 4.2.3 | MUST | sdk | structural | Dispute payload.args MUST include payment_reference, dispute_reason, and disputed_by | arsia-message | ITV-390, ITV-391, ITV-392 |
| ASSETS-§4.2.3-03 | 4.2.3 | MUST | sdk | behavioural_positive | arbitration_agent MUST verify the signature of the dispute message, that its sender is a party (from_agent or to_agent) to the escrow, and that disputed_by equals the sender | — | — |
| ASSETS-§4.2.3-04 | 4.2.3 | MUST | sdk | behavioural_negative | Dispute messages from agents not party to the escrow MUST be rejected with "forbidden" | — | — |
| ASSETS-§4.2.3-05 | 4.2.3 | MUST | sdk | behavioural_positive | After it has accepted a dispute, the arbitration_agent MUST notify the escrow holder with a signed request of payload.type arsiaprotocol.assets/escrow-dispute carrying the payment_reference, dispute_reason and disputed_by of that dispute | arsia-message | ITV-746 |
| ASSETS-§4.2.3-06 | 4.2.3 | MUST | sdk | behavioural_negative | After the Core §5.2 pipeline (signature, complete message, token) and before the escrow changes state, the holder MUST verify, in order: payment_reference identifies an escrow it holds (else not_found); the authenticated sender is that escrow's arbitration_agent (else forbidden); disputed_by is its payer or payee, the escrow is ESCROWED and the notification was received before timeout_at (else invalid_request) | — | ITV-746 |
| ASSETS-§4.2.4-01 | 4.2.4 | MUST | sdk | behavioural_positive | Escrow holder MUST verify cancellation sender matches from_agent of original AssetTransferRequest (or the arbitration_agent while DISPUTED) | — | — |
| ASSETS-§4.2.4-02 | 4.2.4 | MUST | sdk | behavioural_negative | Cancellation requests from agents other than from_agent (or the arbitration_agent while DISPUTED) MUST be rejected with "forbidden" | — | — |
| ASSETS-§4.2.4-03 | 4.2.4 | MUST | sdk | structural | Cancellation is only permitted while the escrow is ESCROWED (or DISPUTED, for the arbitration_agent) and not terminal | — | — |
| ASSETS-§4.2.4-04 | 4.2.4 | MUST | sdk | behavioural_positive | Before instructing the provider, the escrow holder MUST reserve the return of a cancellation as the escrow's financial operation, and while its outcome is uncertain MUST reconcile that same return | — | — |
| ASSETS-§4.2.4-05 | 4.2.4 | MUST_NOT | sdk | behavioural_negative | A repeated cancellation, a release, a timeout or a retry after the provider's answer was lost MUST NOT cause a second financial effect of a cancelled escrow | — | — |
| ASSETS-§4.2.4-06 | 4.2.4 | MUST_NOT | sdk | behavioural_negative | The failed receipt of a cancellation MUST NOT be issued before the provider confirms the return | — | — |
| ASSETS-§4.3-01 | 4.3 | MUST | sdk | behavioural_positive | Every escrow state transition MUST generate an audit record | arsia-audit-record | ATV-03, ATV-05, ATV-06, ITV-88, ITV-89, ITV-90, ITV-91, ITV-92, ITV-810, ITV-818, ITV-819 |
| ASSETS-§4.3-02 | 4.3 | MUST | sdk | behavioural_positive | Each escrow record's base fields (message_id, from_agent, to_agent, intent, payload_type, payload_hash) MUST be those of the message named for its transition; a timeout record documents the AssetTransferRequest that created the escrow; payer and payee are recorded in payer_agent and payee_agent | arsia-audit-record | ITV-88, ITV-89, ITV-90, ITV-91, ITV-586, INV-239, INV-240, INV-241, INV-242, INV-243, INV-244 |
| ASSETS-§4.3.3-01 | 4.3.3 | MUST | sdk | structural | An escrow_returned record MUST carry exactly one of actual_timeout and cancellation_reason | arsia-audit-record | ITV-90, ITV-586, INV-47, INV-245 |
| ASSETS-§5.1.1-01 | 5.1.1 | MUST | sdk | behavioural_positive | arsiaprotocol.assets.transfer.initiate: every use MUST generate an audit record | — | ITV-96 |
| ASSETS-§5.1.1-02 | 5.1.1 | MAY | operational_policy | informational | arsiaprotocol.assets.transfer.initiate: human oversight MAY be required | — | — |
| ASSETS-§5.1.1-03 | 5.1.1 | SHOULD | operational_policy | procedural | Operators SHOULD define threshold-based oversight policies for transfer initiation | — | — |
| ASSETS-§5.1.1-04 | 5.1.1 | MUST | sdk | behavioural_positive | Agents with transfer.initiate MUST declare supported asset types in their action registry | — | ITV-288 |
| ASSETS-§5.1.2-01 | 5.1.2 | MUST | sdk | behavioural_positive | arsiaprotocol.assets.transfer.approve: every use MUST generate an audit record | — | — |
| ASSETS-§5.1.2-02 | 5.1.2 | SHOULD | operational_policy | procedural | arsiaprotocol.assets.transfer.approve: human oversight SHOULD be required | — | — |
| ASSETS-§5.1.2-03 | 5.1.2 | SHOULD | operational_policy | procedural | Agents with transfer.approve SHOULD represent human oversight roles | — | — |
| ASSETS-§5.1.2-04 | 5.1.2 | MUST_NOT | sdk | behavioural_negative | Initiating agent MUST NOT also be the approving agent (separation of duties) | — | ITV-289, ITV-393 |
| ASSETS-§5.1.2-05 | 5.1.2 | MUST | external | behavioural_positive | Authorization Server MUST enforce separation between initiate and approve capabilities | — | — |
| ASSETS-§5.1.2-06 | 5.1.2 | MUST_NOT | external | behavioural_negative | Authorization Server MUST NOT issue a token with both initiate and approve scopes | — | — |
| ASSETS-§5.1.2-07 | 5.1.2 | MAY | sdk | informational | An agent MAY hold both transfer.approve and oversight.approve capabilities | — | — |
| ASSETS-§5.1.3-01 | 5.1.3 | MUST | sdk | behavioural_positive | arsiaprotocol.assets.transfer.reverse: every use MUST generate an audit record | — | — |
| ASSETS-§5.1.3-02 | 5.1.3 | MAY | operational_policy | informational | arsiaprotocol.assets.transfer.reverse: human oversight MAY be required | — | — |
| ASSETS-§5.1.3-03 | 5.1.3 | MUST | sdk | behavioural_positive | Reversal requests MUST be logged: the one of a completed transfer as the reversal audit record of §3.3.2, carrying the original transfer's payment_reference and, in original_audit_id, the record the original receipt's audit_id references; one that identifies no completed transfer without an asset_transfer record (§6.1.1) | arsia-audit-record | ITV-725, INV-214, INV-215, ITV-849 |
| ASSETS-§5.1.4-01 | 5.1.4 | MUST | sdk | behavioural_positive | arsiaprotocol.assets.escrow.create: every use MUST generate an audit record | — | — |
| ASSETS-§5.1.4-02 | 5.1.4 | MAY | operational_policy | informational | arsiaprotocol.assets.escrow.create: human oversight MAY be required | — | — |
| ASSETS-§5.1.4-03 | 5.1.4 | MUST | sdk | behavioural_positive | Escrow creator MUST specify a valid release_agent and timeout_at in EscrowConditions | arsia-escrow-conditions | ITV-394, ITV-395 |
| ASSETS-§5.1.5-01 | 5.1.5 | MUST | sdk | behavioural_positive | arsiaprotocol.assets.escrow.release: every use MUST generate an audit record | — | — |
| ASSETS-§5.1.5-02 | 5.1.5 | SHOULD | operational_policy | procedural | Human oversight SHOULD be required for currency escrow releases | — | — |
| ASSETS-§5.1.5-03 | 5.1.5 | RECOMMENDED | operational_policy | informational | Human oversight is RECOMMENDED for non-currency escrows above implementation-defined threshold | — | — |
| ASSETS-§5.1.5-04 | 5.1.5 | MUST | sdk | behavioural_positive | Escrow release requires both escrow.release capability and matching release_agent identity (or arbitration_agent while DISPUTED) | — | ITV-290, ITV-396, ITV-591 |
| ASSETS-§5.1.5-05 | 5.1.5 | MUST | sdk | behavioural_positive | Escrow release message MUST be signed by the releasing agent's Ed25519 key | arsia-message | ITV-291, ITV-292, ITV-381, ITV-397 |
| ASSETS-§5.1.6-01 | 5.1.6 | MUST | sdk | behavioural_positive | arsiaprotocol.assets.escrow.cancel: every use MUST generate an audit record | — | — |
| ASSETS-§5.1.6-02 | 5.1.6 | MAY | operational_policy | informational | arsiaprotocol.assets.escrow.cancel: human oversight MAY be required | — | — |
| ASSETS-§5.1.6-03 | 5.1.6 | MUST | sdk | structural | Cancellation message MUST use payload.type arsiaprotocol.assets/escrow-cancel with payment_reference | arsia-message | ITV-398, ITV-399 |
| ASSETS-§5.1.7-01 | 5.1.7 | SHOULD | sdk_enabled | procedural | arsiaprotocol.assets.audit.read: audit trail access SHOULD generate an audit record | — | — |
| ASSETS-§5.1.7-02 | 5.1.7 | MAY | operational_policy | informational | arsiaprotocol.assets.audit.read: human oversight MAY be omitted (read-only access) | — | — |
| ASSETS-§5.1.7-03 | 5.1.7 | SHOULD | deployment | behavioural_positive | Access tokens with audit.read scope SHOULD have a short lifetime | — | — |
| ASSETS-§5.1.7-04 | 5.1.7 | RECOMMENDED | deployment | informational | Recommended maximum lifetime for audit.read access tokens is 300 seconds | — | — |
| ASSETS-§5.1.7-05 | 5.1.7 | MUST | deployment | behavioural_positive | Receiving agent MUST enforce record-level access controls for assets.audit.read, whose reach is the records with event_type asset_transfer | — | ITV-783 |
| ASSETS-§5.1.7-06 | 5.1.7 | MAY | sdk_enabled | informational | audit.read access MAY be restricted by date range, payment_reference, or compliance profile | — | — |
| ASSETS-§5.1.7-07 | 5.1.7 | SHOULD | operational_policy | procedural | An agent that needs no record other than those of asset transfers SHOULD receive arsiaprotocol.assets.audit.read and not arsiaprotocol.audit.read | — | — |
| ASSETS-§5.2-02 | 5.2 | SHOULD | sdk_enabled | procedural | Risk assessment SHOULD consider amount, asset_type, compliance profile, and operator policies | — | — |
| ASSETS-§5.2-03 | 5.2 | MUST | sdk | behavioural_positive | pending_approval payload.args uses the canonical Actions §3.2 field set; context MUST carry a human-readable description of the transfer | arsia-message | ITV-400, ITV-401 |
| ASSETS-§5.2-04 | 5.2 | MUST | sdk | behavioural_positive | approval_decision message MUST be signed by the approver's Ed25519 key | arsia-message | ITV-402 |
| ASSETS-§5.2-05 | 5.2 | MAY | sdk_enabled | informational | Implementations MAY add biometric verification as a third authentication factor | — | — |
| ASSETS-§5.2-06 | 5.2 | MUST_NOT | sdk | behavioural_negative | Processor MUST NOT execute a denied transfer; it answers the Actions §3.4 Path 2 error on denial and the Path 3 error on expiry, with no AssetTransferReceipt, and its record has no member of an execution | — | ITV-672, ITV-673, ITV-815, ITV-816 |
| ASSETS-§6.1-01 | 6.1 | MUST | sdk | behavioural_positive | A transfer that meets one of the three conditions of §6.1 MUST have a MiFID II audit record for each of its stages, whatever its profile: the ArsiaAuditRecord of the stage with the members of §6.1.1, and not a second record | arsia-mifid-audit-record | ITV-39, ITV-122, ITV-809, ITV-814, ITV-820, ITV-821, ITV-822 |
| ASSETS-§6.1-02 | 6.1 | REQUIRED | sdk | structural | The members that §6.1.1 marks REQUIRED are required, always or under the condition that it states | arsia-mifid-audit-record | ITV-39, ITV-122, ITV-144, ITV-145, ITV-806, ITV-807, ITV-808, INV-394, INV-398 |
| ASSETS-§6.1-03 | 6.1 | OPTIONAL | sdk | structural | Only the members that §6.1.1 marks OPTIONAL, or absent for the stage, may be missing from a MiFID II audit record | arsia-mifid-audit-record | ITV-122 |
| ASSETS-§6.1.1-01 | 6.1.1 | OPTIONAL | sdk | structural | receipt_message_id is optional; absent without transfer_status | arsia-mifid-audit-record | ITV-39, ITV-122 |
| ASSETS-§6.1.1-02 | 6.1.1 | REQUIRED | sdk | structural | actual_amount is REQUIRED when transfer_status is completed, where it can differ from amount, and absent otherwise | arsia-mifid-audit-record | ITV-39, ITV-122, ITV-808, INV-394, INV-395, ITV-838 |
| ASSETS-§6.1.1-03 | 6.1.1 | OPTIONAL | sdk | structural | provider_reference is optional: present when the receipt has it, and absent without transfer_status | arsia-mifid-audit-record | ITV-39, ITV-807 |
| ASSETS-§6.1.1-04 | 6.1.1 | OPTIONAL | sdk | structural | settled_at is optional in MiFID II audit record, as §3.2.1 recommends it for a completed transfer; absent unless transfer_status is completed | arsia-mifid-audit-record | ITV-39, ITV-122, ITV-808, INV-396 |
| ASSETS-§6.1.1-05 | 6.1.1 | REQUIRED | sdk | structural | failure_reason is REQUIRED when transfer_status is failed, and absent otherwise | arsia-mifid-audit-record | ITV-40, ITV-807 |
| ASSETS-§6.1.1-06 | 6.1.1 | OPTIONAL | sdk | structural | data_residency field is optional in MiFID II audit record | arsia-mifid-audit-record | ITV-144 |
| ASSETS-§6.1.1-07 | 6.1.1 | REQUIRED | sdk | structural | approver_id is the agent that issued the decision: REQUIRED when the transfer was approved or denied, absent when the approval is pending, expired or not required | arsia-mifid-audit-record | ITV-39, ITV-123, ITV-145, INV-389, INV-390 |
| ASSETS-§6.1.1-08 | 6.1.1 | REQUIRED | sdk | structural | approval_timestamp is the instant of an approval that was granted: REQUIRED when the transfer was approved, absent otherwise | arsia-mifid-audit-record | ITV-39, ITV-123, INV-391, INV-392 |
| ASSETS-§6.1.1-09 | 6.1.1 | OPTIONAL | sdk | structural | exemption_reason is optional; present when transfer was exempt from SCA per §6.3 | arsia-mifid-audit-record | — |
| ASSETS-§6.1.1-10 | 6.1.1 | REQUIRED | sdk | structural | A MiFID II audit record requires amount, currency_or_unit, asset_type, payer_agent, payee_agent, payment_reference and human_oversight_status, whatever its profile; the general schema requires them when the applied profile is MIFID-II | arsia-mifid-audit-record, arsia-audit-record | ITV-809, INV-398, INV-400 |
| ASSETS-§6.1.1-11 | 6.1.1 | REQUIRED | sdk | structural | approver_id is REQUIRED when human_oversight_status is approved or denied, and approval_timestamp when it is approved; each is absent otherwise | arsia-mifid-audit-record, arsia-audit-record | ITV-39, ITV-123, ITV-145, INV-389, INV-390, INV-391, INV-392 |
| ASSETS-§6.1.1-12 | 6.1.1 | REQUIRED | sdk | structural | transfer_status is REQUIRED when a receipt reports the stage, initiated_at with it, actual_amount when it is completed and failure_reason when it is failed; each is absent otherwise | arsia-mifid-audit-record, arsia-audit-record | ITV-40, ITV-807, ITV-808, INV-394, INV-395, INV-396, INV-410 |
| ASSETS-§6.1.1-13 | 6.1.1 | MUST_NOT | sdk | behavioural_negative | The record of a transfer that was denied, or whose approval expired or is pending, MUST NOT have transfer_status, initiated_at, settled_at, actual_amount, provider_reference, receipt_message_id or failure_reason | arsia-mifid-audit-record, arsia-audit-record | ITV-123, ITV-145, ITV-806, ITV-815, ITV-816, INV-386, INV-387, INV-388, INV-393 |
| ASSETS-§6.1.1-14 | 6.1.1 | MUST | sdk | behavioural_positive | The agent MUST write a record for each stage of the table: denied, expired, refused with an error, in execution, completed, failed, each escrow transition and each reversal; it MAY write one while the approval is pending and once it is granted | — | ITV-814, ITV-815, ITV-816, ITV-817, ITV-818, ITV-819, ITV-829, ITV-833, ITV-834, ITV-835, ITV-838 |
| ASSETS-§6.1.1-15 | 6.1.1 | MUST | sdk | behavioural_positive | When §6.1 applies by its second or third condition, which the record does not show, the agent that writes it MUST apply the rules of presence | arsia-mifid-audit-record | ITV-809, ITV-820, ITV-821 |
| ASSETS-§6.1.1-16 | 6.1.1 | MUST | sdk | behavioural_positive | The record of a valid request that the agent refused with an error, without a receipt, MUST have error_message_id, the id of that error; it is absent with transfer_status and while the approval is pending, and it alone tells a transfer that was approved and refused from one that was approved and waits | arsia-mifid-audit-record, arsia-audit-record | ITV-829, ITV-833, ITV-834, ITV-835, ITV-839, INV-414, INV-415, INV-416 |
| ASSETS-§6.1.1-17 | 6.1.1 | MUST_NOT | sdk | behavioural_negative | A reversal is linked only to the transfer whose payment_reference equals its original_payment_reference, character by character, and only when it was completed; an AssetTransferReversal that identifies no such transfer MUST NOT have an asset_transfer record | — | ITV-837, ITV-849 |
| ASSETS-§6.1.2-01 | 6.1.2 | MUST | deployment | behavioural_positive | MiFID II audit records MUST be immutable once written | — | — |
| ASSETS-§6.1.2-02 | 6.1.2 | MUST_NOT | deployment | behavioural_negative | MiFID II audit records MUST NOT be modified or deleted after creation | — | — |
| ASSETS-§6.1.2-03 | 6.1.2 | MUST | deployment | procedural | Audit corrections MUST be appended as new records referencing the original in original_audit_id | arsia-audit-record | — |
| ASSETS-§6.1.2-04 | 6.1.2 | MUST | deployment | behavioural_positive | Implementations MUST support extending retention beyond 1827 days when required by authority | — | — |
| ASSETS-§6.1.2-05 | 6.1.2 | MAY | sdk_enabled | informational | compliance.retention MAY specify a retention period longer than 1827 days | — | — |
| ASSETS-§6.1.2-06 | 6.1.2 | MUST_NOT | sdk | behavioural_negative | The retained_until of a MiFID II audit record MUST NOT be earlier than processed_at plus P1827D, also under another profile or none; the other retention fields keep the result of the resolution | — | ITV-809, ITV-820, ITV-821 |
| ASSETS-§6.1.3-01 | 6.1.3 | SHOULD | sdk_enabled | behavioural_positive | EU-regulated agents SHOULD set compliance.data_residency to EU | — | — |
| ASSETS-§6.1.3-02 | 6.1.3 | MUST | deployment | behavioural_positive | Messages with data_residency set MUST be routed through a Compliance Broker in that zone | — | — |
| ASSETS-§6.1.4-01 | 6.1.4 | MUST | sdk | behavioural_positive | MiFID II audit records MUST be queryable by payment reference, payer, payee, initiation, profile, transfer status and amount, with the parameters of State §7.4 | — | ITV-823, ITV-825, ITV-826, ITV-827 |
| ASSETS-§6.1.4-02 | 6.1.4 | MUST | sdk | behavioural_positive | Implementations MUST support at minimum the seven specified MiFID II query fields | — | ITV-823, ITV-825, ITV-826, ITV-827 |
| ASSETS-§6.1.5-01 | 6.1.5 | MUST | sdk | behavioural_positive | The agent that writes a record of this section MUST keep its documented payload recoverable and verifiable for as long as it retains a record of the section that documents that message — until its retained_until, with any extension, and during its archive — and until it retains none of the records of that message; the payload is kept once for the message, and a record written later for it neither keeps it again nor restores a payload that was erased or lost | — | ITV-871, ITV-872, ITV-873, ITV-879, INV-449 |
| ASSETS-§6.1.5-02 | 6.1.5 | MUST_NOT | sdk | behavioural_negative | To recover or to verify the payload the agent MUST NOT depend on another party nor on the availability of a key with which the message was signed or encrypted; the payload is recovered and verified after those keys are replaced and after the agent is restarted | — | ITV-874, ITV-875 |
| ASSETS-§6.1.5-03 | 6.1.5 | MUST | deployment | behavioural_positive | The stored payload MUST be encrypted at rest, with keys managed as State §10.4 states; to keep a payload recoverable is not to keep it unencrypted | — | ITV-871 |
| ASSETS-§6.1.5-04 | 6.1.5 | MUST | deployment | behavioural_positive | A payload whose message has compliance.data_residency MUST be stored, and processed for its recovery, within the declared zone | — | — |
| ASSETS-§6.1.5-05 | 6.1.5 | MUST | sdk | behavioural_positive | A record of this section whose message was encrypted MUST have plaintext_hash, the hash of the decrypted payload, computed apart from payload_hash, the hash of the JWE string; the schema verifies its form and cannot require it; the one exception is a record written later for an earlier message of which only the hash was kept | arsia-audit-record | ITV-874, ITV-875, INV-443, INV-445 |
| ASSETS-§6.1.5-06 | 6.1.5 | MUST | operational_policy | procedural | The recovery procedure of the operator MUST meet the five points: the record identifies the payload, authorisation first, verification by the receiver, confidentiality and residency, and the four outcomes | — | ITV-871, ITV-876, ITV-877 |
| ASSETS-§6.1.5-07 | 6.1.5 | MUST | sdk | behavioural_positive | The procedure MUST give a payload only to a party that is also authorised to read its record, and every restriction that applies to the record applies to its payload; a recovery shows neither the existence nor the identifier of another record of the same message | — | ITV-872, ITV-873, ITV-877 |
| ASSETS-§6.1.5-08 | 6.1.5 | MUST | sdk | behavioural_positive | The procedure MUST verify the two authorisations before it shows anything about the payload: that the record exists, that the payload is kept, unavailable, erased or lost, or that its message is an earlier one | — | ITV-871, ITV-876, ITV-877 |
| ASSETS-§6.1.5-09 | 6.1.5 | MUST | sdk | behavioural_positive | The agent MUST verify the payload against the record before it gives it, with payload_hash or, for an encrypted message, plaintext_hash; the payload is given with its record, whole, and with the name of that member, and its receiver verifies it with what it is given | — | ITV-871, ITV-874, INV-446 |
| ASSETS-§6.1.5-10 | 6.1.5 | MUST_NOT | sdk | behavioural_negative | The agent MUST NOT give as recovered a payload that does not verify against the record | — | INV-445, INV-446 |
| ASSETS-§6.1.5-11 | 6.1.5 | MUST | sdk | behavioural_positive | The payload MUST be given only to the authorised party: arsiaprotocol.audit.read and arsiaprotocol.assets.audit.read alone do not authorise the recovery | — | ITV-871, INV-448 |
| ASSETS-§6.1.5-12 | 6.1.5 | MUST | deployment | behavioural_positive | The payload MUST be protected while it is given, and a recovery grants no exception to the residency restriction of the message | — | — |
| ASSETS-§6.1.5-13 | 6.1.5 | MUST_NOT | sdk | behavioural_negative | The procedure MUST NOT present one of the four outcomes — Recovered, Refused, Unavailable, Erased — as another; a refusal is the same whatever its reason | — | ITV-871, ITV-876, ITV-877 |
| ASSETS-§6.1.5-14 | 6.1.5 | MUST | sdk | behavioural_positive | A payload that the agent can recover in no form that verifies against the record, without a determination, is lost, after every form in which the agent holds it is tried: to an authorised party the agent MUST state the loss as a loss | — | INV-446, INV-447 |
| ASSETS-§6.1.5-15 | 6.1.5 | MUST_NOT | sdk | behavioural_negative | The agent MUST NOT present a loss as an erasure, nor as unavailable once the loss is known: a loss that it has established stays a loss while what it keeps cannot be given, and a later determination of erasure changes nothing of a payload that the agent does not hold | — | INV-447 |
| ASSETS-§6.1.5-16 | 6.1.5 | MUST_NOT | operational_policy | procedural | The agent MUST NOT erase a documented payload while the section requires it, unless the operator has determined, with its reasons, that the erasure proceeds; a payload is erased only when the agent recovers it in no form that it holds, the message that §6.1.2 has it retain included | — | ITV-877 |
| ASSETS-§6.1.5-17 | 6.1.5 | MUST_NOT | sdk | behavioural_negative | When a payload is erased under a determination the record, its payload_hash, its plaintext_hash and its stored chain value MUST NOT be changed; a verifier still computes the chain value again to compare it | — | ITV-877, INV-450 |
| ASSETS-§6.1.5-18 | 6.1.5 | MUST | sdk | behavioural_positive | The agent MUST keep evidence of the determination — the record_ids, the instant, the reason and a reference — for at least as long as it retains any of those records; the evidence is of the payload of the message, and a record written afterwards for that message is added to it; an Erased answer gives the instant, the reason and the reference for the record asked for and names no other record; an erasure asked again for the same payload leaves the instant, the reason and the reference as they are | — | ITV-877 |
| ASSETS-§6.1.5-19 | 6.1.5 | MUST | operational_policy | procedural | At the adoption of the section the operator MUST fix its evidence, which does not change afterwards: for each chain the chain_seq of its last entry, the record_ids of the records of the section without chain fields and, for each message that those records document, what identifies it and whether the agent then held its whole payload; the adoption is a reference of its own, apart from the migration of State §7.1 | — | ITV-878 |
| ASSETS-§6.1.5-20 | 6.1.5 | MUST_NOT | sdk | behavioural_negative | Whether a message is an earlier one follows from the evidence of the adoption, and MUST NOT be concluded from the members of a record, the absence of plaintext_hash included | — | ITV-878 |
| ASSETS-§6.1.5-21 | 6.1.5 | MUST | sdk | behavioural_positive | When the agent holds the whole payload of an earlier message at its adoption it MUST keep it from then on as the section requires; a reversal accepted after the adoption is kept also when the transfer that it reverses is earlier | — | ITV-878 |
| ASSETS-§6.1.5-22 | 6.1.5 | MUST_NOT | sdk | behavioural_negative | The procedure MUST NOT present as Recovered the payload of an earlier encrypted message when the record that is asked for has no plaintext_hash: it gives it, if at all, with the statement that the record does not verify it | — | INV-451 |
| ASSETS-§6.1.5-23 | 6.1.5 | MUST_NOT | sdk | behavioural_negative | The agent MUST NOT change the record of an earlier message: it adds no plaintext_hash to it and does not replace its stored chain value | — | INV-451 |
| ASSETS-§6.1.5-24 | 6.1.5 | MUST | operational_policy | procedural | The operator MUST keep the evidence of the adoption for as long as the agent retains a record that documents an earlier message: the deletion of the record up to the adoption does not make its message a later one, and the evidence adds no member to a record, a tombstone or a response of the audit trail | — | ITV-878 |
| ASSETS-§6.1.5-25 | 6.1.5 | MUST_NOT | sdk | behavioural_negative | A payload of an earlier message that the agent held at its adoption is under the section from then on: when the agent loses it afterwards it is lost, and the agent MUST NOT answer that only the hash was kept | — | — |
| ASSETS-§6.2-01 | 6.2 | MUST | sdk_enabled | behavioural_positive | Infrastructure failures meeting the incident-candidate criteria MUST generate an ICT incident candidate event (ict_incident) | — | — |
| ASSETS-§6.2.1-01 | 6.2.1 | MUST | sdk | behavioural_positive | Receiving agent MUST classify each failure as infrastructure or business logic | — | — |
| ASSETS-§6.2.1-02 | 6.2.1 | MUST | sdk | behavioural_negative | DORA incident events MUST only be generated for infrastructure failures, not business logic | — | — |
| ASSETS-§6.2.2-01 | 6.2.2 | MUST | sdk_enabled | behavioural_positive | Agent MUST generate a DORA incident event message on infrastructure failure | arsia-dora-incident | ITV-41 |
| ASSETS-§6.2.2-02 | 6.2.2 | REQUIRED | sdk | structural | incident_type field is required in DORA incident event | arsia-dora-incident | ITV-41, ITV-139, ITV-140, ITV-164, ITV-165, ITV-166 |
| ASSETS-§6.2.2-03 | 6.2.2 | REQUIRED | sdk | structural | affected_service field is required in DORA incident event | arsia-dora-incident | ITV-41 |
| ASSETS-§6.2.2-04 | 6.2.2 | REQUIRED | sdk | structural | started_at field is required in DORA incident event | arsia-dora-incident | ITV-41 |
| ASSETS-§6.2.2-05 | 6.2.2 | OPTIONAL | sdk | structural | resolved_at field is optional in DORA incident event; absent or null when the incident is ongoing (type string or null) | arsia-dora-incident | ITV-41, ITV-139 |
| ASSETS-§6.2.2-06 | 6.2.2 | REQUIRED | sdk | structural | estimated_impact field is required in DORA incident event | arsia-dora-incident | ITV-41 |
| ASSETS-§6.2.2-07 | 6.2.2 | REQUIRED | sdk | structural | severity field is required in DORA incident event | arsia-dora-incident | ITV-41, ITV-42 |
| ASSETS-§6.2.2-08 | 6.2.2 | REQUIRED | sdk | structural | original_payment_reference field is required in DORA incident event | arsia-dora-incident | ITV-41 |
| ASSETS-§6.2.2-09 | 6.2.2 | SHOULD | sdk_enabled | behavioural_positive | Resolved incident SHOULD send a follow-up event with resolved_at populated | — | — |
| ASSETS-§6.2.2-10 | 6.2.2 | SHOULD | sdk_enabled | behavioural_positive | estimated_impact SHOULD include affected transfers, financial impact, services, and scope | — | — |
| ASSETS-§6.2.2-11 | 6.2.2 | RECOMMENDED | operational_policy | informational | Severity-to-characteristic mapping is implementation-defined with recommended guidelines | — | — |
| ASSETS-§6.2.3-01 | 6.2.3 | MUST | deployment | behavioural_positive | DORA incident events MUST be routed to the operator's DORA reporting system | — | — |
| ASSETS-§6.2.3-02 | 6.2.3 | MUST | sdk | behavioural_positive | Agent MUST also log DORA incident events in its local audit trail with event_type ict_incident | arsia-audit-record | ITV-102, ITV-726, ITV-727 |
| ASSETS-§6.2.3-03 | 6.2.3 | MUST | sdk | behavioural_positive | The ict_incident record MUST carry the incident fields of the event's payload.data with the same values | arsia-audit-record | ITV-102, ITV-726, ITV-727 |
| ASSETS-§6.2.3-04 | 6.2.3 | MUST | sdk | behavioural_positive | resolved_at MUST be present in the ict_incident record exactly when it is present in the event (absent, null or a timestamp) | arsia-audit-record | ITV-102, ITV-726, ITV-727 |
| ASSETS-§6.3-01 | 6.3 | MUST | deployment | behavioural_positive | PSD2 SCA elements MUST be independent so breach of one does not compromise others | — | — |
| ASSETS-§6.3-02 | 6.3 | MUST | deployment | behavioural_positive | PSD2 SCA elements MUST protect confidentiality of authentication data | — | — |
| ASSETS-§6.3-03 | 6.3 | MUST | deployment | behavioural_positive | Implementations MUST use SCA Option A or B for financial capabilities with risk_level ≥ 7 | — | — |
| ASSETS-§6.3.1-01 | 6.3.1 | MUST | deployment | behavioural_positive | SCA Option A: authentication MUST include at least one knowledge factor | — | — |
| ASSETS-§6.3.1-02 | 6.3.1 | MUST_NOT | deployment | behavioural_negative | Ed25519 private key used for SCA possession factor MUST NOT be extractable in plaintext | — | — |
| ASSETS-§6.3.1-03 | 6.3.1 | RECOMMENDED | operational_policy | informational | SCA Option A is RECOMMENDED for human-in-the-loop approval flows | — | — |
| ASSETS-§6.3.1-04 | 6.3.1 | MAY | sdk_enabled | informational | Implementations MAY add biometric verification as an inherence factor for Option A | — | — |
| ASSETS-§6.3.2-01 | 6.3.2 | RECOMMENDED | operational_policy | informational | SCA Option B is RECOMMENDED for automated flows without human-in-the-loop approval | — | — |
| ASSETS-§6.3.2-02 | 6.3.2 | SHOULD | sdk_enabled | procedural | Option B implementations SHOULD implement transaction risk analysis per RTS 2018/389 Art. 18 (mandated by PSD2 Art. 98) | — | — |
| ASSETS-§6.3.2-03 | 6.3.2 | MUST | deployment | behavioural_positive | Implementations without hardware-bound keys MUST use SCA Option A | — | — |
| ASSETS-§6.3.3-01 | 6.3.3 | MAY | sdk_enabled | behavioural_positive | Transfers qualifying for SCA exemption MAY proceed without two-party authorisation | — | — |
| ASSETS-§6.3.3-02 | 6.3.3 | MUST | sdk | behavioural_positive | SCA exemptions MUST be recorded in audit trail with human_oversight_status not_required | — | — |
| ASSETS-§7-01 | 7 | MUST | sdk | behavioural_positive | Conformant implementations MUST pass all eleven Assets conformance tests | — | — |
| ASSETS-§7-02 | 7 | MAY | sdk_enabled | informational | Rejected request MAY generate an audit record (successful transfer audit is not generated) | — | — |
| ASSETS-§7-03 | 7 | MAY | sdk | informational | Duplicate response MAY have a different envelope id and ts than the original | — | ITV-403 |
| ASSETS-§7-04 | 7 | MUST | sdk | behavioural_positive | Duplicate response payload.result content MUST be identical to the original response | — | ITV-403 |

## Coverage Gaps

Generated: 2026-07-29

### Summary

| Metric | Count |
|--------|------:|
| Total requirements | 349 |
| Schema ≠ — | 160 |
| Vector ≠ — | 215 |
| Both ≠ — | 131 |
| Both = — (gaps) | 105 |

### Per-section breakdown

| § | Total | Schema ≠ — | Vector ≠ — | Both ≠ — | Both = — |
|---|-------|-----------|-----------|---------|---------|
| 1 | 9 | 5 | 3 | 3 | 4 |
| 2 | 25 | 18 | 19 | 17 | 5 |
| 3 | 136 | 84 | 97 | 60 | 15 |
| 4 | 52 | 16 | 27 | 16 | 25 |
| 5 | 37 | 6 | 12 | 6 | 25 |
| 6 | 85 | 31 | 55 | 29 | 28 |
| 7 | 4 | 0 | 2 | 0 | 2 |
| Abstract | 1 | 0 | 0 | 0 | 1 |

## Draft-02 Delta (normative changes traced)

| Change | Anchor | Schema | Vectors |
|---|---|---|---|
| amounts = canonical decimal strings; fixed ISO 4217 scale; no negatives | §2, §3.1.1 | 4 asset schemas + audit-record | ITV-573..576, INV-33..36, 68 converted |
| 1827 standardized | §6.1.2 etc. | — | consistency check |
| §5.2 rewritten on canonical oversight contract | §5.2 | arsia-message | ASSETS-06 rewrite |
| human_oversight_status enum → denied/expired | §6.1.1 | mifid-audit-record | ITV-123/145 |
| MiFID record immutable: updated_at removed; append corrections | §6.1.1 | mifid-audit-record | 6 vectors |
| Subsequent-receipt delivery mechanism (new request + original_request_id + idempotency) | §3.2.1 | — | integration |
| regulated_entity trigger for MiFID audit | §6.1 | identity-record | — |
| audit_id universal: every receipt has a record | §3.2.1 | — | — |
| escrow taxonomy: 2 terminal states; record base field names | §4.2, §4.3 | audit-record | — |
| ICT incident candidate (renamed, trigger reworded) | §6.2.2 | arsia-dora-incident (payload arsiaprotocol.ict/incident) | renamed vectors |
| PSD2/SCA claims qualified | §5.2, §6.3 | — | — |
| subsequent receipt retrievable from the status URL as the terminal envelope; status_url on pending and escrowed receipts | §3.2.1 | asset-transfer-receipt | ITV-753, ITV-762, INV-286, INV-305, INV-320 |
| retrieval of a receipt authenticated under Core §6.7; assets.audit.read accepted at the audit endpoint for asset_transfer records | §3.2.1, §5.1.7 | — | ITV-783, INV-355 |
| one audit record for each stage of a transfer: the MiFID II audit record is the asset_transfer record with the members of §6.1.1; stages, links between records, retention of 1827 days under any profile, queries | §3.2.1, §3.3.2, §4.3, §5.2, §6.1 | audit-record, mifid-audit-record | ITV-39, ITV-40, ITV-122, ITV-123, ITV-144, ITV-145, ITV-806..829, ITV-833..839, ITV-849, INV-386..410, INV-414..420 |
| a receipt reports a transfer that was submitted: an error for what is not, a failed receipt only for a failure that the provider confirmed, the undetermined outcome reconciled and answered asynchronously, initiated_at the instant of the submission, settled_at that of the provider, the amount submitted, the key receipt:{audit_id}, the reversible balance and the codes of a refused reversal, the reference of a reversal, the window of a transfer without settled_at, ASSETS-04, ASSETS-08 | §3.1.1, §3.2.1, §3.2.3, §3.3.1, §3.3.2, §4.2.1, §4.2.4, §6.1.1, ASSETS-04, ASSETS-08 | asset-transfer-receipt, asset-transfer-reversal, audit-record (descriptions) | ITV-855..870, INV-438..442; ATV-02, ITV-762, ITV-811, ITV-818, ITV-836, ITV-838 and INV-305 corrected |
| the payload of a documented request or reversal: kept once for the message for as long as a record documents it, encrypted at rest, verified with payload_hash or, when the message was encrypted, plaintext_hash, and recovered by the operator's procedure under an authorisation of its own, with its record; the four outcomes, a loss stated as a loss, the erasure under a determination, the adoption apart from the migration, its evidence and the two historical treatments of an earlier message; description, metadata, reversal_reason and release_condition in no record; ASSETS-07, ASSETS-11 | §3.1.1, §3.3.1, §4.1, §5.1.7, §6.1.1, §6.1.2, §6.1.5, ASSETS-07, ASSETS-11 | asset-transfer-request, asset-transfer-reversal, escrow-conditions, audit-record (descriptions) | ITV-871..879, INV-443..451 |
