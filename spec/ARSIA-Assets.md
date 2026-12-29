<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
# ARSIA-Assets — Assets Primitive Specification

**Protocol:** ARSIA Protocol
**Version:** 2.0
**Status:** Draft
**Authors:**
- Kirk Patrick (Arsia Labs) — kirk@arsialabs.ai
- Greici Savoldi (Arsia Labs) — greici@arsialabs.ai

**Draft-02 | July 2026 | References: ARSIA-Core.md §4 (message envelope), §10 (idempotency),
§11 (error handling), ARSIA-Actions.md §2 (risk levels), §3 (human oversight —
pending_approval/approval_decision), ARSIA-Identity.md §3.3 (DPoP for proof of possession),
ARSIA-State.md §6 (compliance profiles), §7 (audit trail format)**
**Arsia Labs — arsiaprotocol.org**

---

## Abstract

The Assets primitive defines how ARSIA Protocol agents represent, request, and record
value transfer events. ARSIA does not execute payments — it defines the message envelope
for value transfer intent, the receipt format, the escrow signaling mechanism, and the
audit trail format required by the Markets in Financial Instruments Directive (MiFID II,
Directive 2014/65/EU), the Digital Operational Resilience Act (DORA, Regulation
2022/2554/EU), and the revised Payment Services Directive (PSD2, Directive 2015/2366/EU)
for agent-assisted financial operations. This separation of concerns is intentional:
ARSIA is infrastructure, not a payment processor. Implementations that execute payments
using this protocol MUST obtain appropriate regulatory licences independently of their
ARSIA conformance status. The Assets primitive answers the second A in the ARSIA acronym:
how do agents transact, under what constraints, and with what accountability.

---

## Status of This Memo

This document specifies Draft-02 of the ARSIA Assets Primitive. This specification is
a working draft published by Arsia Labs for review and comment. Implementors should
expect breaking changes between draft revisions.

The canonical location for this specification is:

    https://arsiaprotocol.org/spec/assets/draft-02

Comments and issues should be directed to:

    https://github.com/arsialabs/arsia-protocol/issues

---

## Copyright Notice

Copyright (c) 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda).
This specification is licensed under the Creative Commons
Attribution-NonCommercial-NoDerivatives 4.0 International License
(CC BY-NC-ND 4.0), with the additional permissions stated in
[LICENSE-SPEC.md](../licenses/LICENSE-SPEC.md).
Source: https://github.com/arsialabs/arsia-protocol

---

## Table of Contents

1. [Scope and Non-Scope](#1-scope-and-non-scope)
   1. [In Scope](#11-in-scope)
   2. [Explicitly Out of Scope](#12-explicitly-out-of-scope)
   3. [Scope Boundary Enforcement](#13-scope-boundary-enforcement)
2. [Asset Types](#2-asset-types)
   1. [Currency](#21-currency)
   2. [Token](#22-token)
   3. [Entitlement](#23-entitlement)
   4. [Service Unit](#24-service-unit)
   5. [Asset Type Registry](#25-asset-type-registry)
3. [Message Types](#3-message-types)
   1. [AssetTransferRequest](#31-assettransferrequest)
   2. [AssetTransferReceipt](#32-assettransferreceipt)
   3. [AssetTransferReversal](#33-assettransferreversal)
4. [Escrow Mechanism](#4-escrow-mechanism)
   1. [Escrow Intent](#41-escrow-intent)
   2. [Escrow Lifecycle](#42-escrow-lifecycle)
   3. [Escrow Audit Trail](#43-escrow-audit-trail)
5. [Capability Model for Financial Operations](#5-capability-model-for-financial-operations)
   1. [Reserved Capabilities](#51-reserved-capabilities)
   2. [Two-Party Authorisation for Financial Operations](#52-two-party-authorisation-for-financial-operations)
6. [Compliance Obligations](#6-compliance-obligations)
   1. [MiFID II Audit Trail](#61-mifid-ii-audit-trail)
   2. [DORA Incident Reporting Hooks](#62-dora-incident-reporting-hooks)
   3. [PSD2 Strong Authentication](#63-psd2-strong-authentication)
7. [Assets Conformance Tests](#7-assets-conformance-tests)
8. [References](#8-references)
   1. [Normative References](#81-normative-references)
   2. [Informative References](#82-informative-references)

---

## Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when,
and only when, they appear in ALL CAPITALS, as shown here.

---

## 1. Scope and Non-Scope

The Assets primitive defines a precise boundary between protocol-level concerns and
provider-level concerns. This boundary is not a convenience — it is a regulatory
necessity. The activities on one side of this boundary (intent, receipt, audit) do not
require payment licences. The activities on the other side (execution, settlement,
account management) require licences under PSD2 Article 11 and national transpositions.
ARSIA occupies the first side of that boundary and explicitly excludes the second.

This scope boundary is permanent for the Assets primitive. It is not a limitation of
Draft-02 that will be relaxed in future versions. It is a design decision that reflects
the protocol's architectural position: ARSIA sits above transport protocols and below
the application layer. Payment execution is an application-layer concern that is
delegated to licensed providers.

### 1.1 In Scope

The following concerns are within the scope of the Assets primitive. Each is listed with
the rationale for its inclusion.

#### 1.1.1 AssetTransferRequest Message Type

Defines the intent to transfer value from one agent to another.

**Rationale.** The request is protocol infrastructure — it expresses who wants to pay
whom, how much, in what unit, under what regulatory profile, and with what idempotency
guarantees. The request does not move funds. It declares intent. Intent is a protocol
concern because counterparty agents, compliance brokers, and audit systems must be able
to inspect, route, and record transfer intent before any execution occurs. Without a
standardised request format, every agent framework would invent its own, making
cross-framework audit trail reconstruction impossible.

#### 1.1.2 AssetTransferReceipt Message Type

Reports the outcome of a transfer that the agent submitted to the provider. A request
that the agent does not submit is answered with an `error` (§3.2.1).

**Rationale.** The receipt provides the auditable proof that a transfer was attempted,
succeeded, or failed. Receipts are the cornerstone of the MiFID II audit trail (§6.1):
they link the ARSIA protocol's view of a transaction to the external payment provider's
transaction identifier, creating a verifiable chain from intent through execution to
settlement. Without a standardised receipt format, auditors would need to reconcile
across heterogeneous provider-specific formats for every agent interaction.

#### 1.1.3 AssetTransferReversal Message Type

Requests reversal of a previously completed transfer.

**Rationale.** Reversals are a MiFID II audit requirement — the chain of events must be
traceable from the original transfer through the reversal request to the reversal
outcome. Commission Delegated Regulation (EU) 2017/565, Article 75, requires firms to
record the details of transactions and order processing set out in Section 2 of
Annex IV, including each placed order's sequence of events such as modifications,
cancellations and execution (Annex IV, Section 2, point 37). A
standardised reversal message ensures that the reversal event is captured in the same
audit trail as the original transfer, regardless of which payment provider executed
the reversal.

#### 1.1.4 Escrow Signaling

Defines conditional release intent — value held until a condition is met.

**Rationale.** Escrow is a protocol-level coordination pattern, not a payment execution
detail. The escrow mechanism defines the signaling between agents: who holds, who
releases, what triggers release, and what happens on timeout. The actual holding of
funds is delegated to the payment provider. ARSIA defines the message types that
coordinate the escrow lifecycle — creation, release, timeout, and dispute — so that
all parties and auditors can observe the escrow state transitions through protocol-level
messages.

#### 1.1.5 Capability Model for Financial Operations

Defines which capabilities are needed to initiate, approve, and reverse transfers.

**Rationale.** Capability enforcement is a core ARSIA primitive (ARSIA-Core.md §6.4,
ARSIA-Actions.md §1). Financial operations require specific, elevated capabilities
because they carry direct monetary risk. The capability model for assets follows the
same grammar, hierarchy, and enforcement semantics as the general ARSIA capability
model, but introduces capabilities with elevated risk levels that trigger mandatory
audit and human oversight requirements.

#### 1.1.6 Audit Trail Format for MiFID II Compliance

Defines what MUST be logged for every financial operation.

**Rationale.** This is the primary value proposition of ARSIA in financial services.
MiFID II Article 16(6), with Commission Delegated Regulation (EU) 2017/565,
Articles 72-76, requires investment firms to keep records of all services,
activities, and transactions sufficient to enable competent authorities to fulfil
their supervisory tasks; MiFIR Article 25(1) requires the relevant data relating to
orders and transactions in financial instruments to be kept for five years. The audit trail format
defined in this specification maps ARSIA protocol fields to the specific data points
required by those Articles, ensuring that firms can satisfy their record-keeping obligations
through protocol-level audit records without additional instrumentation.

#### 1.1.7 DORA Incident Reporting Hooks

Defines how infrastructure failures during financial operations are signaled.

**Rationale.** The Digital Operational Resilience Act (DORA, Regulation 2022/2554/EU)
requires financial entities to establish ICT-related incident management processes
(Article 17) and to report major ICT-related incidents to competent authorities
(Article 19). When a payment provider is unreachable, a network failure disrupts a
transfer, or a broker relay fails during a financial operation, ARSIA agents MUST
generate structured incident events that can be routed to the entity's DORA reporting
system. Without protocol-level incident hooks, infrastructure failures during financial
operations would be invisible to DORA reporting processes.

#### 1.1.8 PSD2 Strong Authentication Requirements

Maps ARSIA's human oversight mechanism to PSD2's Strong Customer Authentication (SCA).

**Rationale.** PSD2 Article 97 requires payment service providers to apply strong
customer authentication when a payer initiates an electronic payment transaction. Strong
customer authentication requires at least two of three factors: knowledge (something the
user knows), possession (something the user has), and inherence (something the user is).
ARSIA's existing `pending_approval` and `approval_decision` mechanism (ARSIA-Actions.md
§3) provides technical controls that can serve as authentication elements in an
operator's SCA design. This section maps the existing mechanism to PSD2 requirements.
Whether a given deployment satisfies SCA is a legal determination for the payment
service provider, not a property this protocol can confer (§5.1.2, §6.3 — statement
subject to legal review).

### 1.2 Explicitly Out of Scope

The following concerns are explicitly excluded from the Assets primitive. Each exclusion
is permanent for this primitive and is listed with the rationale for its exclusion.

#### 1.2.1 Account Creation or Management

Creation, modification, or deletion of accounts at financial institutions or payment
providers.

**Excluded because:** Account management requires integration with specific financial
institutions and is governed by institution-specific onboarding processes, KYC/AML
requirements, and contractual relationships. These are provider-specific concerns that
vary across jurisdictions, institutions, and account types. They cannot be standardised
at the protocol level without imposing specific provider dependencies. ARSIA agents
reference accounts through opaque identifiers provided by the payment provider; the
protocol does not interpret, validate, or manage these identifiers.

#### 1.2.2 Payment Execution

The actual movement of funds between accounts.

**Excluded because:** Payment execution requires payment institution authorisation under
PSD2 Article 11 (or equivalent national legislation for non-EU jurisdictions). An
entity that executes payments without authorisation commits a regulatory offence. ARSIA
is a protocol, not a payment institution. ARSIA agents delegate execution to licensed
payment providers and record the result via AssetTransferReceipt. The protocol defines
the envelope for communicating with providers, not the provider's internal execution
logic.

#### 1.2.3 Settlement Mechanisms

Clearing and settlement of financial transactions — the process by which the transfer
of ownership of financial instruments or funds is finalised.

**Excluded because:** Clearing and settlement are domain-specific processes governed by
Central Securities Depositories (CSDs) under the CSD Regulation (Regulation 909/2014/EU)
and by payment system operators under the Settlement Finality Directive (Directive
98/26/EC). These processes involve multilateral netting, delivery-versus-payment
mechanisms, and settlement cycles (T+1, T+2) that are specific to the asset class,
market, and CSD. They are transport-level financial infrastructure that operates below
ARSIA's protocol layer.

#### 1.2.4 Clearing Networks

Integration with clearing and payment networks such as SWIFT, SEPA, TARGET2, TIPS,
CHAPS, Fedwire, or equivalent systems.

**Excluded because:** Clearing networks are transport-level financial infrastructure.
ARSIA operates at the compliance and messaging layer above transport. Integration with
clearing networks is the responsibility of the licensed payment provider that executes
the transfer. The provider reports the result back to the ARSIA agent via the
AssetTransferReceipt message, which includes the provider's transaction reference for
reconciliation. ARSIA does not prescribe which clearing network the provider uses.

#### 1.2.5 Cryptocurrency or DeFi Protocols

Transfer of cryptocurrency, digital assets on distributed ledgers, or interaction with
decentralised finance (DeFi) protocols.

**Excluded because:** ARSIA v2.0 focuses on regulated fiat currency transfers and
application-defined value units (tokens, entitlements, service units). Cryptocurrency
and DeFi protocols introduce regulatory ambiguity (the MiCA Regulation, Regulation
2023/1114/EU, is still in phased implementation), technical complexity (blockchain
consensus, gas fees, smart contract interaction), and jurisdictional fragmentation that
would complicate the core protocol without serving the primary use case. Future versions
of the Assets primitive MAY introduce a `crypto` asset type with appropriate regulatory
mappings once MiCA implementation is mature.

#### 1.2.6 Cross-Currency Conversion

Foreign exchange (FX) operations — converting one currency to another as part of a
transfer.

**Excluded because:** FX operations require access to real-time market data feeds and
execution against FX counterparties. These are provider-level concerns. An
ARSIA agent that needs to transfer value across currencies MUST delegate the conversion
to a licensed FX provider and record two separate AssetTransferReceipt messages: one for
the debit in the source currency and one for the credit in the target currency. This
approach preserves the audit trail while keeping FX complexity out of the protocol.

### 1.3 Scope Boundary Enforcement

Implementations MUST NOT embed payment execution logic within ARSIA messages. The
`payload.args` of an AssetTransferRequest MUST NOT contain:

- Account numbers, IBANs, sort codes, or other financial account identifiers.
- Card numbers, CVVs, or other payment card data.
- Banking API credentials, API keys, or authentication tokens for financial
  institutions.
- Wire transfer instructions, SWIFT MT messages, or clearing network payloads.

These data elements belong to the provider integration layer, not the protocol layer. If
an implementation needs to transmit financial account identifiers between agents, it MUST
do so through a separate, encrypted channel that is not part of the ARSIA message
envelope. The `provider` field in AssetTransferRequest (§3.1) identifies the licensed
payment provider to route through; the actual provider interaction occurs outside the
ARSIA protocol.

Implementations SHOULD validate that `payload.args` does not contain patterns matching
financial account identifiers (e.g., IBAN format `^[A-Z]{2}[0-9]{2}[A-Z0-9]{4,}$`, card
number patterns) and SHOULD reject such messages with error code `invalid_request`.

---

## 2. Asset Types

The ARSIA Protocol defines four asset types that represent the categories of value that
agents can transfer. These types form a normative enumeration: conformant implementations
MUST support all four types and MUST NOT define additional types outside this
enumeration. Future versions of this specification MAY extend the enumeration.

The asset type determines the precision requirements, the applicable regulatory
framework, and the audit obligations for a transfer. Implementations MUST validate that
the `amount` field in an AssetTransferRequest conforms to the precision requirements of
the declared `asset_type`.

### 2.1 Currency

**Identifier:** `"currency"`

**Definition.** A unit of fiat currency as defined by ISO 4217 [ISO 4217]. The
`currency_or_unit` field MUST contain a valid ISO 4217 alphabetic code (three uppercase
ASCII letters). Examples: `"EUR"` (Euro), `"USD"` (United States Dollar), `"GBP"`
(Pound Sterling), `"CHF"` (Swiss Franc), `"SEK"` (Swedish Krona).

**Precision.** The `amount` string carries exactly the currency's ISO 4217
minor-unit digits — a fixed scale with one canonical representation per value
(§3.1.1). This constraint is REQUIRED and non-negotiable: implementations MUST
reject `asset_type: "currency"` amounts whose fraction length differs from the
currency's minor-unit exponent — EUR requires exactly 2 fraction digits
(`"1500.00"`), JPY exactly 0 (`"1500"`), KWD exactly 3 (`"1500.000"`). No rounding
is ever performed by any party: an amount at the wrong scale is rejected, never
adjusted.

**Regulatory applicability.** Currency transfers are subject to:

- **MiFID II** (Directive 2014/65/EU): When the transfer relates to investment services
  or activities, MiFID II record-keeping obligations apply (§6.1).
- **PSD2** (Directive 2015/2366/EU): Payment execution requires authorisation under
  PSD2 Article 11. ARSIA agents delegate execution to licensed providers.
- **DORA** (Regulation 2022/2554/EU): ICT-related incidents during currency transfers
  MUST be reported per §6.2.

**Validation.**

```
asset_type = "currency"
currency_or_unit MUST match ^[A-Z]{3}$
amount MUST be > 0
amount string MUST carry exactly the ISO 4217 minor-unit digits of the currency
```

### 2.2 Token

**Identifier:** `"token"`

**Definition.** An application-defined unit of value that is not a fiat currency and
does not represent an access right or a quantifiable service delivery unit. Tokens are
general-purpose value units whose semantics are defined by the issuing application.
Examples: API credits, compute units, SaaS subscription tokens, loyalty points,
in-application virtual currency.

**Precision.** The `amount` string MAY have up to 8 fraction digits. Implementations MUST
reject amounts with more than 8 fraction digits.

**Regulatory applicability.** Token transfers are subject to general ARSIA audit
requirements (audit_required, retention) as determined by the applicable compliance
profile. Tokens are NOT subject to financial regulation under MiFID II, PSD2, or DORA
unless the token qualifies as an electronic money instrument under the Electronic Money
Directive (EMD2, Directive 2009/110/EC) or as a payment instrument under PSD2. The
determination of whether a specific token qualifies as a regulated instrument is the
responsibility of the token issuer and is outside the scope of ARSIA.

**Warning.** If a token is exchangeable for fiat currency at a fixed or market rate, it
may qualify as electronic money under EMD2 Article 2(2). In such cases, the token issuer
SHOULD classify the transfer as `asset_type: "currency"` and apply the corresponding
regulatory framework. ARSIA does not make this determination — it is the responsibility
of the operator.

**Validation.**

```
asset_type = "token"
currency_or_unit MUST be a non-empty string, maxLength 32
amount MUST be > 0
amount string MUST have ≤ 8 fraction digits
```

### 2.3 Entitlement

**Identifier:** `"entitlement"`

**Definition.** An access right, subscription, or licence that grants the holder
permission to use a service, access a resource, or exercise a privilege. Entitlements
are discrete grants — they are typically counted in integer units (seats, months,
licences) rather than fractional amounts. Examples: SaaS seat licences, data feed
subscriptions, premium tier access grants, conference passes, support plan activations.

**Precision.** The `amount` string SHOULD be an integer (no fraction part). Fractional
entitlements are permitted (e.g., 0.5 of a licence representing a half-year
subscription) but are NOT RECOMMENDED. When fractional amounts are used, precision
MUST NOT exceed 2 decimal places.

**Regulatory applicability.** Entitlement transfers are subject to general ARSIA audit
requirements. Entitlements are not financial instruments and are not subject to MiFID II,
PSD2, or DORA. If an entitlement has monetary value and is tradeable on a secondary
market, the operator SHOULD evaluate whether it qualifies as a financial instrument
under MiFID II Annex I Section C and reclassify accordingly.

**Validation.**

```
asset_type = "entitlement"
currency_or_unit MUST be a non-empty string, maxLength 32
amount MUST be > 0
amount SHOULD be an integer
amount string MUST have ≤ 2 fraction digits if fractional
```

### 2.4 Service Unit

**Identifier:** `"service_unit"`

**Definition.** A quantifiable unit of service delivery that has been consumed or is
being allocated. Service units represent measurable work or resource usage. Examples:
API calls completed, compute hours consumed, storage GB-months provisioned, bandwidth
TB transferred, inference tokens processed, GPU-hours allocated.

**Precision.** The `amount` string MAY have up to 4 fraction digits. This accommodates
fine-grained metering (e.g., 0.0001 GPU-hours) while preventing excessive precision
that would complicate reconciliation.

**Regulatory applicability.** Service unit transfers are subject to general ARSIA audit
requirements. Service units are not financial instruments and are not subject to MiFID
II, PSD2, or DORA. However, service unit transfers that form part of a billing
workflow that results in a currency payment SHOULD reference the corresponding
AssetTransferRequest for the currency payment via the `metadata` field, enabling
end-to-end audit trail reconstruction.

**Validation.**

```
asset_type = "service_unit"
currency_or_unit MUST be a non-empty string, maxLength 32
amount MUST be > 0
amount string MUST have ≤ 4 fraction digits
```

### 2.5 Asset Type Registry

The following table summarises the normative properties of each asset type:

| Asset Type     | Identifier       | Unit Format         | Decimals (scale) | MiFID II | PSD2 | DORA | Audit |
|----------------|------------------|---------------------|------------------|----------|------|------|-------|
| Currency       | `"currency"`     | ISO 4217 code       | exactly the ISO 4217 minor-unit exponent (0–3; §2.1, §3.1.1) | YES      | YES  | YES  | MUST  |
| Token          | `"token"`        | Application-defined | 8            | NO*      | NO*  | NO*  | SHOULD |
| Entitlement    | `"entitlement"`  | Application-defined | 2            | NO       | NO   | NO   | SHOULD |
| Service Unit   | `"service_unit"` | Application-defined | 4            | NO       | NO   | NO   | SHOULD |

*Unless the token qualifies as an electronic money instrument under EMD2 or a payment
instrument under PSD2, in which case the operator MUST apply the corresponding regulatory
framework.

---

## 3. Message Types

The Assets primitive defines three message types for the transfer lifecycle: request,
receipt, and reversal. These message types use the ARSIA message envelope
(ARSIA-Core.md §4) and follow the payload structure conventions (ARSIA-Core.md §4.4).

All three message types MUST be signed using the sender's Ed25519 key
(ARSIA-Core.md §5.1). Unsigned asset transfer messages MUST be rejected.

### 3.1 AssetTransferRequest

The AssetTransferRequest message expresses an agent's intent to transfer value to
another agent. It does not execute the transfer — it declares the transfer parameters
and routes the request to the appropriate payment provider or receiving agent.

**Envelope configuration:**

| Field          | Value                                                              |
|----------------|--------------------------------------------------------------------|
| `intent`       | `"request"`                                                        |
| `capabilities` | MUST include `"arsiaprotocol.assets.transfer.initiate"`                    |
| `expires_at`   | REQUIRED (ARSIA-Core.md §4.2.2)                                   |
| `idempotency`  | REQUIRED — see `idempotency_key` below                             |
| `security`     | REQUIRED — message MUST be signed                                  |
| `compliance`   | RECOMMENDED for currency transfers; OPTIONAL for other asset types |

**Payload type:** `"arsiaprotocol.assets/transfer-request"`

**Payload version:** `"1.0"`

#### 3.1.1 Request Fields — `payload.args`

The `payload.args` object MUST contain the following fields. Unless marked OPTIONAL,
every field is REQUIRED.

##### `amount`

- **Type:** string (canonical decimal)
- **REQUIRED.**
- **Grammar (ABNF):**

  ```
  amount          = integer [fraction]
  integer         = "0" / non-zero-digit *DIGIT
  fraction        = "." 1*DIGIT
  non-zero-digit  = %x31-39
  ```

  Exponent notation, a leading `+`, a sign, whitespace, thousands separators,
  decimal commas, leading zeros (other than the single `"0"` of a zero integer
  part), `NaN`, and `Infinity` MUST NOT be used. The integer part MUST NOT exceed
  16 digits; the fraction part is bounded by the scale rules below. These digit
  limits bound the total length of a valid amount; the 36-character `maxLength`
  carried by the schemas is a structural ceiling for schema-only validators, not an
  independent requirement.

- **Constraints:** A positive decimal string representing the value to transfer —
  the value MUST be strictly greater than zero. Amounts are strings, not JSON
  numbers, because JSON numbers are IEEE-754 doubles and their canonical form (RFC
  8785) does not preserve decimal scale (`1500.00` → `1500`) — unacceptable for
  financial amounts inside signed messages and audit records ([RFC 8785] §3.1
  recommends strings for values requiring such precision). Implementations MUST
  process amounts with arbitrary-precision decimal or integer minor-unit
  arithmetic and MUST NOT convert them through binary floating point.

  Scale (number of fraction digits) depends on the `asset_type`:
  - `"currency"`: the fraction MUST contain **exactly** the ISO 4217 minor-unit
    digits of the declared currency — fixed scale, one canonical representation
    per value: EUR `"1500.00"`, JPY `"1500"` (scale 0: no fraction part), KWD
    `"1500.000"`. If the applicable ISO 4217 entry defines no numeric minor-unit
    exponent, the amount MUST be rejected. The ISO 4217 catalog edition in force is declared
    in the agent's discovery metadata (`iso4217_edition`, ARSIA-Core.md §7.1);
    when sender and receiver declare different editions, the receiver's edition
    governs validation and the mismatch SHOULD be logged.
  - `"token"`: maximum 8 fraction digits.
  - `"entitlement"`: SHOULD be an integer; maximum 2 fraction digits if
    fractional.
  - `"service_unit"`: maximum 4 fraction digits.

- **Validation:** Implementations MUST reject requests whose `amount` violates the
  grammar or the applicable scale with error code `invalid_request` and description
  `"amount precision exceeds maximum for asset type {asset_type}"` (or
  `"amount must be greater than zero"` for zero/absent value). Negative amounts do
  not exist in this protocol: reversals are expressed by the reversal operation
  type with a positive `reversal_amount` (§3.3), never by a negative transfer.

  *Draft-01 compatibility:* Draft-01 encoded `amount` as a JSON number; Draft-02
  (wire 2.0) rejects numeric amounts with a schema type error so legacy senders
  fail loudly at validation. `1500.00` (number) migrates to `"1500.00"` (string).

##### `currency_or_unit`

- **Type:** string
- **REQUIRED.**
- **Maximum length:** 32 characters.
- **Constraints:** For `asset_type: "currency"`, this field MUST contain a valid ISO
  4217 alphabetic code — three uppercase ASCII letters (e.g., `"EUR"`, `"USD"`, `"GBP"`).
  Implementations SHOULD validate against the ISO 4217 code list. For other asset types,
  this field contains an application-defined identifier (e.g., `"api-credits"`,
  `"compute-hours"`, `"premium-seats"`). Application-defined identifiers MUST be
  lowercase ASCII letters, digits, and hyphens only, and MUST NOT match any ISO 4217
  alphabetic code under case-insensitive comparison (e.g. `"eur"` is not permitted,
  because it matches `EUR`) to avoid ambiguity.
- **Pattern (currency):** `^[A-Z]{3}$`
- **Pattern (other):** `^[a-z0-9][a-z0-9-]{0,30}[a-z0-9]$`

##### `asset_type`

- **Type:** string
- **REQUIRED.**
- **Allowed values:** `"currency"`, `"token"`, `"entitlement"`, `"service_unit"`
- **Constraints:** Determines the precision requirements, regulatory applicability, and
  audit obligations for this transfer, as defined in §2.

##### `from_agent`

- **Type:** string
- **Format:** Agent identifier (ARSIA-Core.md §3).
- **REQUIRED.**
- **Constraints:** The agent-id of the payer — the entity from which value is debited.
  In the common case, `from_agent` matches the message envelope's `from` field (the
  sender is the payer). However, `from_agent` MAY differ from `from` when the sender
  is acting on behalf of the payer under delegated authority. When `from_agent` differs
  from the envelope's `from`, the sender MUST possess a valid access token that
  authorises the delegation — the mechanism for delegation authorisation is defined by
  the Authorization Server and is outside the scope of this specification.

##### `to_agent`

- **Type:** string
- **Format:** Agent identifier (ARSIA-Core.md §3).
- **REQUIRED.**
- **Constraints:** The agent-id of the payee — the entity to which value is credited.
  The `to_agent` MAY differ from the message envelope's `to` (e.g., when the message
  is addressed to a transfer processing agent that credits a different agent). The
  `to_agent` MUST be a valid ARSIA agent identifier. The receiving agent MUST validate
  that `to_agent` refers to an agent that is known and reachable.

##### `payment_reference`

- **Type:** string
- **REQUIRED.**
- **Maximum length:** 128 characters.
- **Constraints:** A unique reference for this transfer, used for MiFID II traceability,
  audit trail correlation, and reconciliation with the external payment provider. The
  `payment_reference` MUST be unique within the deployment scope — that is, no two
  AssetTransferRequest messages within the same deployment MAY share a
  `payment_reference`. The format is implementation-defined. The RECOMMENDED format is:

  ```
  {org}-{year}-{sequence}
  ```

  Example: `"acme-2026-00042"`

  The `payment_reference` is echoed in the AssetTransferReceipt (§3.2) and the
  AssetTransferReversal (§3.3), providing a stable identifier that links all messages
  in a transfer lifecycle. It is distinct from the message `id` (which is unique per
  message) and from the idempotency key (which prevents duplicate execution).

##### `description`

- **Type:** string
- **REQUIRED.**
- **Maximum length:** 256 characters.
- **Constraints:** A human-readable description of the purpose of this transfer. No
  audit record has the description: the record has the hash of the payload that
  contains it, and the agent keeps that payload so that the description can be
  recovered and verified (§6.1.5). It is visible to human oversight approvers (§5.2).
  It SHOULD be specific enough for an auditor or compliance officer
  to understand the business purpose of the transfer without consulting additional
  systems. Examples:
  - `"MiFID II suitability assessment fee for client portfolio rebalance"`
  - `"API usage billing for March 2026 — 42,500 inference tokens"`
  - `"Escrow deposit for delivery of dataset DS-2026-0053"`

##### `provider`

- **Type:** string
- **Format:** Agent identifier (ARSIA-Core.md §3).
- **OPTIONAL.**
- **Constraints:** The agent-id of the licensed payment provider to route the transfer
  through. When present, the transfer MUST be routed to this provider for execution.
  When absent, the receiving agent selects the provider based on its own provider
  selection logic (which is outside the scope of this specification). The provider
  MUST be a licensed payment institution for currency transfers (PSD2 Art. 11). For
  non-currency transfers, the provider is the application-defined entity that manages
  the token, entitlement, or service unit ledger.

##### `escrow_conditions`

- **Type:** object (EscrowConditions — §4.1)
- **OPTIONAL.**
- **Constraints:** When present, the transfer is held in escrow until the conditions
  defined in the EscrowConditions object are met. The escrow mechanism is defined in
  §4. When `escrow_conditions` is present, the initial AssetTransferReceipt MUST have
  `status: "escrowed"` (not `"completed"` or `"pending"`), or `"failed"` when the
  provider confirms that the value could not be held. While the outcome of the creation
  is undetermined, the agent answers with the acknowledgment of §3.2.1 (Undetermined
  outcome), and the initial receipt follows the provider's confirmation.

##### `idempotency_key`

- **Type:** string
- **REQUIRED.**
- **Maximum length:** 128 characters.
- **Constraints:** REQUIRED for ALL asset transfer requests, regardless of asset type.
  This is stricter than the general ARSIA idempotency mechanism (ARSIA-Core.md §10),
  which makes idempotency OPTIONAL for most message types. For asset transfers,
  idempotency is MANDATORY because duplicate execution has direct financial
  consequences. The `idempotency_key` MUST be placed in the envelope's
  `idempotency.key` field as defined in ARSIA-Core.md §4.3.2. The receiving agent
  MUST implement the duplicate detection behaviour defined in ARSIA-Core.md §10.3:
  if a request is received with an `idempotency_key` that matches a previously
  processed request (same sender, same recipient, same payload type), the agent MUST
  return the original response without re-executing the transfer.

##### `metadata`

- **Type:** object
- **OPTIONAL.**
- **Constraints:** Additional application-specific data that travels with the transfer
  request. The `metadata` object is opaque to the ARSIA protocol — its structure is
  not validated by the protocol. However, the `metadata` object IS subject to audit
  logging: when `audit_required` is true, the audit record MUST include the
  `payload_hash` of the request, as ARSIA-State.md §7.1 defines it with and without
  encryption. The payload that it identifies includes `metadata`. `metadata` has no
  member in a record and cannot be queried. It is part of the payload that §6.1.5
  requires the agent to keep, and it is recovered and verified only with that payload,
  under the authorisation that §6.1.5 requires. The `metadata` object MUST NOT contain
  financial account identifiers, payment card data, or banking credentials (§1.3).

#### 3.1.2 Complete AssetTransferRequest Example

The following example shows a complete AssetTransferRequest for a MiFID II regulated
currency transfer:

<!-- example: arsia-message.schema.json -->
```json
{
  "v": "2.0",
  "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "ts": "2026-03-24T14:30:00.000Z",
  "from": "agent:acme.billing",
  "to": "agent:acme.transfer-processor",
  "intent": "request",
  "authorization": { "token_hash": "sha-256:abababababababababababababababababababababababababababababababab", "proof_type": "bearer" },
  "expires_at": "2026-03-24T14:35:00.000Z",
  "capabilities": ["arsiaprotocol.assets.transfer.initiate"],
  "idempotency": {
    "key": "acme-2026-00042",
    "expires_at": "2026-03-25T14:30:00.000Z"
  },
  "context": {
    "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
    "span_id": "00f067aa0ba902b7"
  },
  "security": {
    "alg": "EdDSA",
    "kid": "agent:acme.billing#key1",
    "sig": "..."
  },
  "compliance": {
    "profile": "MIFID-II",
    "data_residency": "EU",
    "audit_required": true,
    "retention": "P1827D",
    "human_oversight": "required_before_execution"
  },
  "payload": {
    "type": "arsiaprotocol.assets/transfer-request",
    "version": "1.0",
    "args": {
      "amount": "1500.00",
      "currency_or_unit": "EUR",
      "asset_type": "currency",
      "from_agent": "agent:acme.billing",
      "to_agent": "agent:contoso.treasury",
      "payment_reference": "acme-2026-00042",
      "description": "MiFID II suitability assessment fee for client portfolio rebalance — Q1 2026",
      "provider": "agent:europa.payments.sepa",
      "idempotency_key": "acme-2026-00042",
      "metadata": {
        "client_portfolio_id": "PF-2026-1234",
        "assessment_id": "RA-2026-5678"
      }
    }
  }
}
```

#### 3.1.3 AssetTransferRequest for Non-Currency Asset

The following example shows an AssetTransferRequest for a token transfer (API credits):

<!-- example: arsia-message.schema.json -->
```json
{
  "v": "2.0",
  "id": "a1b2c3d4-5678-4abc-9012-def345678901",
  "ts": "2026-03-24T15:00:00.000Z",
  "from": "agent:acme.billing",
  "to": "agent:acme.credit-ledger",
  "intent": "request",
  "expires_at": "2026-03-24T15:05:00.000Z",
  "capabilities": ["arsiaprotocol.assets.transfer.initiate"],
  "idempotency": {
    "key": "credits-march-2026-tenant-42",
    "expires_at": "2026-03-25T15:00:00.000Z"
  },
  "security": {
    "alg": "EdDSA",
    "kid": "agent:acme.billing#key1",
    "sig": "..."
  },
  "payload": {
    "type": "arsiaprotocol.assets/transfer-request",
    "version": "1.0",
    "args": {
      "amount": "50000",
      "currency_or_unit": "api-credits",
      "asset_type": "token",
      "from_agent": "agent:acme.billing",
      "to_agent": "agent:acme.tenant-42",
      "payment_reference": "credits-march-2026-tenant-42",
      "description": "Monthly API credit allocation — March 2026 — Pro plan",
      "idempotency_key": "credits-march-2026-tenant-42"
    }
  }
}
```

### 3.2 AssetTransferReceipt

The AssetTransferReceipt message reports the stage of a transfer that the agent has
submitted to the provider; a request that the agent does not submit is answered with an
`error` (§3.2.1, Error or receipt). It is the
auditable proof of the transfer outcome and the linkage between the ARSIA protocol's
view of the transaction and the external payment provider's transaction identifier.

**Envelope configuration:**

The table gives the envelope of a receipt that is the direct response to the request. A
receipt that is not that response — a later receipt of the transfer, or the first one
after an acknowledgment — is a subsequent receipt: it is delivered as a new `request`,
with the envelope that §3.2.1 defines (Subsequent-receipt delivery), and its fields are
in `payload.args`.

| Field            | Value                                                            |
|------------------|------------------------------------------------------------------|
| `intent`         | `"response"`                                                     |
| `correlation_id` | REQUIRED — MUST equal the `id` of the AssetTransferRequest       |
| `security`       | REQUIRED — message MUST be signed                                |
| `compliance`     | SHOULD echo the compliance object from the request               |
| `payload.obligation_resolution` | REQUIRED when `status` is `"completed"` or `"failed"`; OPTIONAL otherwise (§3.2.1, Resolution of the request) |

**Payload type:** `"arsiaprotocol.assets/transfer-receipt"`

**Payload version:** `"1.0"`

#### 3.2.1 Receipt Fields — `payload.result`

The `payload.result` object MUST contain the following fields. Unless marked OPTIONAL,
every field is REQUIRED.

##### `status`

- **Type:** string
- **REQUIRED.**
- **Allowed values:** `"pending"`, `"completed"`, `"failed"`, `"escrowed"`
- **Constraints:** The stage of the transfer that the receipt reports, from the ARSIA
  protocol's perspective. `"completed"` and `"failed"` end the transfer; `"pending"` and
  `"escrowed"` do not. The semantics of each status are:

  - **`"pending"`**: The agent has submitted the transfer to the payment provider and
    has not yet confirmed its outcome. The provider may already have executed it, as
    after a timeout (Undetermined outcome, below). A subsequent
    AssetTransferReceipt with status `"completed"` or `"failed"` MUST follow when
    the provider reports the outcome, delivered per the subsequent-receipt
    mechanism below. The `"pending"` status is transient: it indicates
    that the protocol has accepted the request but cannot yet confirm the outcome.

    **Subsequent-receipt delivery (normative).** Because an interaction has exactly
    one direct response per request (ARSIA-Core.md §4.1.6/§8.1), every receipt that
    is not that direct response — every receipt after the first, and the first when the
    request was answered with the acknowledgment of the asynchronous pattern
    (Undetermined outcome, below) — is delivered as a **new `request` message** from
    the transfer processor to the original requester:

    | Field             | Value                                                        |
    |-------------------|--------------------------------------------------------------|
    | `intent`          | `"request"`                                                  |
    | `from` / `to`     | processor → original requester                               |
    | `correlation_id`, `root_request_id` | both absent on this new request, which replies to no message (ARSIA-Core.md §4.2.1, §4.2.4); instead `payload.args.original_request_id` MUST equal the `id` of the request that the receipt answers — the AssetTransferRequest, or the AssetTransferReversal (§3.3) — tying the receipt to the interaction for audit queries |
    | `payload.type`    | `"arsiaprotocol.assets/transfer-receipt"`                    |
    | `payload.args`    | the AssetTransferReceipt object (same shape as a receipt's `payload.result`), plus `original_request_id` |
    | `idempotency.key` | `"receipt:{audit_id}"`, with the `audit_id` of the receipt, character by character: each receipt has one key, the same in all its deliveries, so a re-delivery deduplicates (ARSIA-Core.md §10) |
    | `capabilities`    | `["arsiaprotocol.assets.transfer.initiate"]`, or `["arsiaprotocol.assets.transfer.reverse"]` for a reversal (the processor reports on the flow this capability opened) |
    | `payload.obligation_resolution` | REQUIRED when the receipt ends the transfer or the reversal, OPTIONAL otherwise: the resolution of the request that `original_request_id` names, beside `payload.args` and never inside it (Resolution of the request, below) |

    The requester MUST acknowledge with a `response` (empty `result` object is
    sufficient). **Delivery failure:** the processor retries per ARSIA-Core.md §11.3;
    after retries are exhausted it MUST record a `delivery_failed` audit event and MUST
    keep a receipt that ends the transfer retrievable via the status URL of the original
    response (ARSIA-Core.md §8.1, ARSIA-Actions.md §4.3) until the receipt's retention
    period expires — polling is the fallback channel, not the primary one. A receipt
    that does not end the transfer has no such channel: when it could not be delivered,
    the status endpoint still answers 202 while the transfer is in course, and then
    returns the receipt that ends it. The requester MUST NOT take the absence of such a
    receipt for a failure of the transfer, and MUST NOT submit the transfer as a new one
    because of it. **Status
    URL:** a `"pending"` or `"escrowed"` receipt that answers the request is an
    asynchronous response (ARSIA-Core.md §8.1): over HTTP it is sent with 202 and
    `Location`; over a transport without HTTP status semantics it carries `status_url`
    (below). A receipt whose status is `"pending"` or `"escrowed"` does not end the
    transfer. The status endpoint answers 202 until the transfer ends, also after an
    `"escrowed"` receipt that followed an acknowledgment, and never returns a receipt
    that does not end it. **Retrieval:** once the transfer has ended, the status
    endpoint returns the subsequent receipt as the terminal envelope, in either form of
    ARSIA-Core.md §8.1: the same signed message that the processor delivers. Each
    retrieval is authenticated and authorised as ARSIA-Core.md §6.7 requires. The
    requester MUST verify its signature and its binding to the request — `from` and `to`
    the processor and the requester, `payload.args.original_request_id` equal to the
    `id` of the request, and a valid `payment_reference` (below): the one of the request
    for a transfer, and for a reversal a reference other than the one of the transfer
    that it reverses. It MUST also verify that the receipt has the `idempotency.key` and
    the `capabilities` of the table above: the key `receipt:{audit_id}` of its own
    `audit_id`, compared exactly, and the one capability of the operation that it
    reports. A message that lacks one of them is not the subsequent receipt of that
    operation, and does not end it. Nor is a `request` that has a `correlation_id` or a
    `root_request_id` (ARSIA-Core.md §2.2, §4.2.4), whichever message that member
    names: the requester MUST NOT take such a message as the receipt of the operation,
    in a retrieval or in the answer to a repetition. The requester MUST NOT reject a
    subsequent receipt only because its `ts` is outside
    the clock-skew tolerance or its `expires_at` has passed: both limit the delivery of
    the message, not its retrieval. A receipt both retrieved and delivered is one
    receipt, identified by its `idempotency.key`: its transition is applied once.
    **Terminal statuses:** exactly one of `"completed"` or `"failed"` terminates a
    `"pending"` transfer; for escrow, `"escrowed"` is followed by exactly one
    release/return/cancellation receipt (§4.2), delivered by this same mechanism. A
    subsequent receipt whose `original_request_id` matches no known transfer or reversal
    MUST be rejected with `invalid_request`; duplicates are absorbed by idempotency.

  - **`"completed"`**: The transfer has been executed and settled at the payment
    provider. The funds (or tokens, entitlements, service units) have been credited to
    the `to_agent`. This is a terminal state — no further status updates are expected
    for this transfer unless a reversal is initiated (§3.3).

  - **`"failed"`**: The provider confirmed that the transfer the agent submitted to it
    was rejected or could not be executed, or the escrow holder returned the escrowed
    value (§4.2.2, §4.2.4). No value was transferred. The `failure_reason` field (below)
    MUST be present. This is a terminal state.

  - **`"escrowed"`**: The transfer has been accepted but the value is held in escrow
    pending the release conditions defined in the request's `escrow_conditions` (§4).
    The value has been debited from `from_agent` but not yet credited to `to_agent`.
    The escrow lifecycle (§4.2) determines the subsequent state transitions.

  **Error or receipt.** A receipt reports a transfer that the agent submitted to the
  provider. When the agent does not submit the transfer, it MUST answer with an `error`
  (ARSIA-Core.md §11), never with a receipt. Two situations are told apart:

  - *A message rejected while it is validated.* A message that the agent rejects while
    it validates it (ARSIA-Core.md §5.2) is not a transfer, and its record is the one of
    ARSIA-State.md §7.1. If a valid access token does not cover every capability listed
    in the request, the agent rejects the message during validation with `forbidden`
    and the details required by ARSIA-Core.md §6.4. This authorization failure alone
    does not set `rejection_cause` to `"compliance"`. A rejection under ARSIA-Core.md
    §4.3.10.6 occurs during step 12 of message validation in ARSIA-Core.md §5.2. The
    agent returns `invalid_request` and records the rejection as ARSIA-State.md §7.1
    requires, with `event_type` `"error"`, `rejection_cause` `"compliance"` and
    `correlation_id` equal to the rejected message's `id`. It creates no
    `asset_transfer` record for that rejection and issues no receipt. The rejected
    resolution belongs to that record.
  - *A valid request refused afterwards.* A request that passed validation can still be
    refused before submission, for example because of a policy or limit applied after
    validation, the state of the transfer, or a provider the agent could not reach
    before sending anything. It is a transfer, and it has the record of the stage of
    §6.1.1 that applies: "Refused with an `error`", or "Denied" or "Expired without a
    decision" after an approval that was required. A rejection under ARSIA-Core.md
    §4.3.10.6 is never one of these refusals.

  The stage and the cause of the decision tell the two situations apart, not the code
  of the `error`: `forbidden` also answers an approval that was denied or that expired
  (ARSIA-Actions.md §3.4), which is a refusal after validation. The code is the one
  that ARSIA-Core.md §11.2 gives to the condition, or a code of the application:
  `service_unavailable`, for example, for a provider that could not be reached. A
  `"failed"` receipt is never sent for a transfer that was not submitted.

  **Undetermined outcome.** Once the agent has submitted a transfer, only the provider's
  confirmation determines its outcome. When the agent cannot determine whether the
  provider executed the transfer — after a timeout, a lost answer or an interruption —
  the outcome is undetermined. The agent MUST NOT then send a `"failed"` receipt, or an
  `error` that ends the transfer, and MUST NOT submit the operation again as a new one.
  It keeps the idempotency reservation (ARSIA-Core.md §10.2) and reconciles the same
  operation with the provider until the outcome is confirmed. Meanwhile:

  - a request that the agent has not yet answered is answered asynchronously
    (ARSIA-Core.md §8.1): a transfer with a `"pending"` receipt; an escrow creation and
    a reversal, which never have a `"pending"` receipt (§3.1.1 `escrow_conditions`,
    §3.3.2), with the acknowledgment of ARSIA-Actions.md §4.3 item 1, whose
    `payload.type` is the one of the request;
  - a repetition of the request is not executed again: while no terminal response is
    stored, it receives `conflict` (ARSIA-Core.md §10.3);
  - when the provider confirms the outcome, the agent sends the receipt that reports it
    — `"completed"`, `"failed"` with the provider's reason, or `"escrowed"` — by the
    subsequent-receipt delivery below. A `"completed"` or `"failed"` receipt is the
    terminal response of the operation, which a later repetition receives.

  A provider that the agent cannot reach while it reconciles confirms nothing: the outcome
  stays undetermined, and the agent sends no receipt. An outcome that the provider confirms
  again is the one that the agent already reported: it issues no other receipt and writes no
  other record. A failure confirmed by the provider is not undetermined. When the provider
  answers that the transfer will not be executed, the agent sends the `"failed"` receipt
  with that reason.

  **Resolution of the request.** A transfer and a reversal are actions that the agent
  executes: it resolves the obligations of the request before any effect (ARSIA-Core.md
  §4.3.10; §5.2), and reports that resolution in `payload.obligation_resolution` as
  ARSIA-Core.md §4.4.8 requires:

  | Message                                                                 | `payload.obligation_resolution` |
  |-------------------------------------------------------------------------|---------------------------------|
  | A `"completed"` or `"failed"` receipt, direct response or subsequent    | REQUIRED                        |
  | A `"pending"` or `"escrowed"` receipt, direct response or subsequent    | OPTIONAL                        |
  | The acknowledgment of the asynchronous pattern                          | OPTIONAL                        |
  | The `pending_approval` (§5.2)                                           | REQUIRED                        |
  | The `error` that ends a request that the agent had resolved: a refusal before the submission, a denial, an expiry | REQUIRED (ARSIA-Actions.md §3.4, §4.3) |
  | An `error` that rejects a message that the agent has not resolved (ARSIA-Core.md §5.2, §6.4) | No resolution exists |

  The member is `payload.obligation_resolution` in all of them: beside `result` in a
  direct response and beside `args` in a subsequent receipt, never inside either.

  It is the resolution of the request that the message answers: the
  AssetTransferRequest or, for a reversal, the AssetTransferReversal, and not the
  request of the transfer that it reverses. In a subsequent receipt that request is the
  one that `original_request_id` names. A subsequent receipt is itself a `request`, which
  its recipient resolves as it resolves any message (ARSIA-Core.md §4.3.10.4). That is
  another resolution, made by another agent: it neither replaces nor changes the one
  that the receipt carries.

  The agent computes the resolution once, when it resolves the request. Whenever a
  message carries that resolution, it MUST carry it whole and unchanged. That holds
  whenever the message is issued — after an approval, a restart or a reconciliation, at
  the release, the return or the timeout of an escrow, and when a receipt is delivered
  again or retrieved — and where the member is optional as where it is required: the
  table above states which messages have to carry it. It is one object: the
  `pending_approval` of a transfer, when there was one, and the receipt that ends it
  carry the same resolution. A change of the
  ActionDescriptor, of a policy or of the risk assessment of the agent after it resolved
  the request MUST NOT change the resolution that it reports, and the agent does not
  resolve the request again from its present facts, sources or requirements. The audit
  records of the later stages of the transfer hold that resolution for their own
  retention anchor (ARSIA-State.md §7.1), which the receipt does not report.

  Three ways of obtaining a receipt are told apart. The status URL returns the terminal
  envelope that the agent stored, as it was signed. So does a repetition of the request
  (ARSIA-Core.md §10.3). Another delivery of a subsequent receipt can be a new signed
  message: it is the same receipt, with the same `audit_id`, `payment_reference`,
  `idempotency.key`, fields and resolution, and it does not take the place of the
  envelope that was stored.

  **A receipt that lacks the resolution.** A receipt that ends a transfer or a reversal
  and has no `payload.obligation_resolution` does not meet this section: its sender
  failed the requirement above. The requester keeps its conclusions apart.

  - *The outcome.* When the receipt is otherwise as this section requires — a valid
    envelope whose signature verifies, from the processor to the requester, bound to the
    request by `correlation_id` and `root_request_id` when it is the direct response or
    by `original_request_id` alone when it is a subsequent receipt, with a valid
    `payment_reference` and, when it is a subsequent receipt, with the key and the
    capability of the table above — it ends the operation with the status that it
    reports. The requester MUST NOT take the absence of the resolution for an unknown
    outcome or for a failure of the transfer, and MUST NOT submit the operation again
    because of it, as a new one or otherwise. It applies the transition once, as for any
    receipt.
  - *The resolution.* The receipt does not show which obligations the processor
    resolved. The requester MUST treat the resolution as absent (ARSIA-Core.md §4.4.8).
  - *The sender.* Recognising the outcome does not make the receipt one that meets this
    section: the failure of its sender stands, whatever the outcome.

  This concerns only the absence of the member in a receipt. A receipt whose
  `payload.obligation_resolution` is present and not valid is not a valid envelope, and
  one whose signature does not verify is not accepted: neither ends the operation, and
  its outcome stays unknown (ARSIA-Core.md §8.4 rule 5). A receipt that is not bound to
  the request, or that lacks its key or its capability, is not the receipt of that
  operation. No verification of this section is relaxed. The terminal result of any
  other action stays under ARSIA-Actions.md §4.3, item 5.

  **A receipt that contradicts its resolution.** A receipt that reports a transfer or a
  reversal submitted to the provider and carries a structurally valid
  `payload.obligation_resolution` whose `outcome` is `"rejected"` is internally
  inconsistent: an agent rejects a request that its resolution rejects, and submits
  nothing (Error or receipt, above). Its sender has failed the requirements of this
  section. The receipt alone does not show which of its two statements is wrong. If the
  receipt otherwise passes all verification and binding checks, the requester MUST
  process the reported status under the ordinary receipt rules. It MUST NOT rely on that
  resolution as evidence of the obligations under which the operation was submitted, and
  MUST NOT resubmit the operation because of this inconsistency. Only `"completed"` and
  `"failed"` end the operation: a `"pending"` or an `"escrowed"` receipt ends nothing
  with such a resolution either. A resolution that is not valid, a signature that does
  not verify and a receipt that is not bound to the request stay as stated above:
  nothing is read of such a receipt.

##### `payment_reference`

- **Type:** string
- **REQUIRED.**
- **Length:** 1 to 128 characters, as in the request (§3.1.1).
- **Constraints:** In the receipt of an AssetTransferRequest, echoed from the request. MUST
  match exactly — byte-for-byte string comparison. This field provides the stable
  identifier that links the receipt to the request across the audit trail. In the receipt
  of an AssetTransferReversal, the new reference of the reversal, which MUST differ from
  the one of the transfer that it reverses (§3.3.2): `correlation_id`, or
  `original_request_id`, links that receipt to the reversal.

##### `provider_reference`

- **Type:** string
- **OPTIONAL** (present when the provider has processed the request).
- **Maximum length:** 256 characters.
- **Constraints:** The external payment provider's transaction identifier. This field
  links the ARSIA audit record to the provider's records, enabling reconciliation
  between the ARSIA audit trail and the provider's transaction log. For SEPA Credit
  Transfers, this is the end-to-end identification. For SWIFT transfers, this is the
  UETR (Unique End-to-End Transaction Reference). For application-defined providers,
  this is the provider's internal transaction ID. The format is provider-specific and
  opaque to the ARSIA protocol.

##### `amount`

- **Type:** string (canonical decimal, same grammar and scale rules as the request `amount`, §3.1.1)
- **REQUIRED.**
- **Constraints:** In a `"completed"` receipt, the amount that the provider actually
  processed. In the common case, this equals the requested amount. It MAY differ from
  the requested amount in cases of partial execution — for example, when the provider
  can only fulfil part of the request due to insufficient balance or regulatory limits.
  When `amount` differs from the requested amount, the receipt's `metadata` field SHOULD
  include a `partial_execution_reason` string explaining the discrepancy.
  Implementations SHOULD alert the requesting agent when the receipt amount differs from
  the request amount. In a receipt of any other status, `amount` is the amount that the
  agent submitted to the provider — the requested amount, or for a reversal the amount
  whose reversal was requested (§3.3.2).
  The audit record of the stage keeps the requested amount in `amount`, and has
  `actual_amount` only when the stage is completed (§6.1.1).

##### `currency_or_unit`

- **Type:** string
- **REQUIRED.**
- **Constraints:** Echoed from the AssetTransferRequest. MUST match exactly.

##### `initiated_at`

- **Type:** string
- **Format:** RFC 3339 date-time with mandatory millisecond precision and UTC timezone
  designator.
- **REQUIRED.**
- **Constraints:** The instant at which the agent submitted the operation to the
  payment provider: the transfer, or the reversal that the receipt reports. It is not
  the ARSIA message timestamp. Every receipt has one, because a receipt reports an
  operation that was submitted (Error or receipt, above). The agent MUST NOT invent it,
  and MUST NOT take it from another operation: each reversal has its own, later than the
  completion of the transfer that it reverses, and the receipts of one escrow keep the
  instant at which the escrowed transfer was submitted. For MiFID II audit purposes
  (§6.1), this is the transaction timestamp — the moment at which the firm's order was
  transmitted to the execution venue.

##### `settled_at`

- **Type:** string
- **Format:** RFC 3339 date-time with mandatory millisecond precision and UTC timezone
  designator.
- **OPTIONAL.**
- **Constraints:** The timestamp when the transfer was settled — when the value was
  definitively credited to the `to_agent`'s account at the provider — as the provider
  states it. This field is NULL (absent) when `status` is `"pending"` or `"escrowed"`
  because no settlement has been confirmed. For `status: "completed"`, this field SHOULD be
  present. When the provider does not state the instant, the agent omits the field: it MUST
  NOT give in its place the instant at which it received the confirmation, which can be
  much later. For `status: "failed"`, this field MUST be absent (a failed transfer was not
  settled).

##### `failure_reason`

- **Type:** string
- **Maximum length:** 512 characters.
- **Conditionally REQUIRED:** MUST be present when `status` is `"failed"`. MUST be
  absent when `status` is `"completed"`, `"pending"`, or `"escrowed"`.
- **Constraints:** A human-readable explanation of why the transfer failed. The
  `failure_reason` is logged in the audit trail and is visible to compliance officers.
  It SHOULD be specific enough for an operator to diagnose the failure without
  consulting the provider's logs. Examples:
  - `"Insufficient funds in payer account"`
  - `"Payee account closed — reported by the provider"`
  - `"Invalid payee agent — agent:contoso.treasury not found in provider registry"`

  It states the reason that the provider confirmed, or that of an escrow return. A
  timeout or a lost answer is not a reason: the outcome is then undetermined (Undetermined
  outcome, above).

##### `status_url`

- **Type:** string
- **Format:** endpoint URL (ARSIA-Core.md §6.6) at the origin of the agent that sends
  the receipt.
- **OPTIONAL.** MUST be present when `status` is `"pending"` or `"escrowed"` and the
  receipt answers the request over a transport without HTTP status semantics
  (ARSIA-Core.md §8.1). MUST be absent when `status` is `"completed"` or `"failed"`.
- **Constraints:** The status URL of the transfer. When the receipt is sent with
  `Location`, the two URLs MUST be identical. The requester uses it under the rules of
  ARSIA-Core.md §8.4.

##### `audit_id`

- **Type:** string
- **Format:** UUID version 4 per [RFC 9562].
- **REQUIRED.**
- **Constraints:** The `record_id` of the audit record that documents, in the agent's
  audit trail, the stage of the transfer that this receipt reports. **Every
  AssetTransferReceipt MUST have a corresponding audit record** — an `ArsiaAuditRecord`
  with `event_type` `"asset_transfer"` (ARSIA-State.md §7.1) — regardless of asset type,
  compliance profile, or the `audit_required` flag: because `audit_id` is REQUIRED on
  every receipt, the record it references must exist for every transfer, not only for
  those to which §6.1 applies. That section adds members to this record; it does not
  create a second one. The record carries `payment_reference` as defined in ARSIA-State.md
  §7.1. For a reversal, it carries the original transfer's reference, while the reversal
  receipt carries the new reference (§3.3.2). For transfers outside any compliance
  profile, the record's retention follows the platform default (`retention_source:
  "platform-default"`), or the longer period of §6.1.2 when §6.1 applies. The `audit_id`
  provides a direct link from the receipt message to the audit storage, enabling auditors
  to retrieve the full audit record without searching by payment_reference or date range.

  **One record for each receipt.** Two receipts of one transfer report two stages and
  MUST reference two records. The agent assigns the `audit_id` of a receipt once, when
  it issues it. A receipt that is delivered again keeps its `audit_id`, and the agent
  MUST NOT write another record for it. The receipt is the same when the message is the
  same, or when a later message repeats its `idempotency.key` (Subsequent-receipt
  delivery, above). That key has the `audit_id`, so two receipts of one transfer never
  share a key, also when both have the same status, as those of the creation and of the
  dispute of an escrow. Keys are compared exactly and within their scope (ARSIA-Core.md
  §10.1).

  **Links between the records of a transfer.** Every record has a `record_id` of its own,
  also when two records document the same message. `original_audit_id` references a record
  that already exists, never the record that has it. The agent MUST set it in an
  `asset_transfer` record as follows:

  - the first `asset_transfer` record of a transfer has none;
  - the record of an escrow release, return or dispute has the `record_id` of the escrow
    creation record (§4.3);
  - a reversal record has the `record_id` of the record that the `"completed"` receipt of
    the original transfer references (§3.3.2), also when the reversal has no receipt;
  - any other later record of the transfer has the `record_id` of its first
    `asset_transfer` record;
  - a correction (§6.1.2) has the `record_id` of the record that it corrects.

#### 3.2.2 Complete AssetTransferReceipt Example

The following example shows a complete AssetTransferReceipt for a completed currency
transfer. One member is shown by a placeholder: `payload.obligation_resolution`, which
is the resolution of the request of §3.1.2, an object as ARSIA-State.md §7.1 defines it.

<!-- example: arsia-message.schema.json; template=/payload/obligation_resolution -->
```json
{
  "v": "2.0",
  "id": "b2c3d4e5-6789-4bcd-a012-ef4567890123",
  "ts": "2026-03-24T14:30:12.345Z",
  "from": "agent:acme.transfer-processor",
  "to": "agent:acme.billing",
  "intent": "response",
  "authorization": { "token_hash": "sha-256:abababababababababababababababababababababababababababababababab", "proof_type": "bearer" },
  "correlation_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "root_request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "security": {
    "alg": "EdDSA",
    "kid": "agent:acme.transfer-processor#key1",
    "sig": "..."
  },
  "compliance": {
    "profile": "MIFID-II",
    "data_residency": "EU",
    "audit_required": true,
    "retention": "P1827D"
  },
  "payload": {
    "type": "arsiaprotocol.assets/transfer-receipt",
    "version": "1.0",
    "result": {
      "status": "completed",
      "payment_reference": "acme-2026-00042",
      "provider_reference": "SEPA-UETR-2026-03-24-abcdef12",
      "amount": "1500.00",
      "currency_or_unit": "EUR",
      "initiated_at": "2026-03-24T14:30:05.123Z",
      "settled_at": "2026-03-24T14:30:11.456Z",
      "audit_id": "c3d4e5f6-7890-4cde-b123-f56789012345"
    },
    "obligation_resolution": "<the resolution of the AssetTransferRequest — ARSIA-Core.md §4.4.8>"
  }
}
```

#### 3.2.3 Failed Transfer Receipt Example

The provider rejected the submitted transfer and stated its reason, so the outcome is
determined. The receipt ends the transfer, and carries the resolution of the request as
the completed one does; it is shown by the same placeholder:

<!-- example: arsia-message.schema.json; template=/payload/obligation_resolution -->
```json
{
  "v": "2.0",
  "id": "d4e5f6a7-8901-4def-8234-567890123456",
  "ts": "2026-03-24T14:30:35.678Z",
  "from": "agent:acme.transfer-processor",
  "to": "agent:acme.billing",
  "intent": "response",
  "correlation_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "root_request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "security": {
    "alg": "EdDSA",
    "kid": "agent:acme.transfer-processor#key1",
    "sig": "..."
  },
  "payload": {
    "type": "arsiaprotocol.assets/transfer-receipt",
    "version": "1.0",
    "result": {
      "status": "failed",
      "payment_reference": "acme-2026-00042",
      "amount": "1500.00",
      "currency_or_unit": "EUR",
      "initiated_at": "2026-03-24T14:30:05.123Z",
      "provider_reference": "SEPA-UETR-2026-03-24-fedcba21",
      "failure_reason": "Insufficient funds in payer account — rejected by the provider (ISO 20022 AM04). Provider: agent:europa.payments.sepa.",
      "audit_id": "e5f6a7b8-9012-4ef0-a345-678901234567"
    },
    "obligation_resolution": "<the resolution of the AssetTransferRequest — ARSIA-Core.md §4.4.8>"
  }
}
```

### 3.3 AssetTransferReversal

The AssetTransferReversal message requests the reversal of a previously completed
transfer. Reversals are a critical component of the MiFID II audit trail — they ensure
that the chain of events from original transfer through reversal is fully traceable.

**Envelope configuration:**

| Field          | Value                                                              |
|----------------|--------------------------------------------------------------------|
| `intent`       | `"request"`                                                        |
| `capabilities` | MUST include `"arsiaprotocol.assets.transfer.reverse"`                     |
| `expires_at`   | REQUIRED (ARSIA-Core.md §4.2.2)                                   |
| `idempotency`  | REQUIRED — reversals MUST be idempotent                            |
| `security`     | REQUIRED — message MUST be signed                                  |

**Payload type:** `"arsiaprotocol.assets/transfer-reversal"`

**Payload version:** `"1.0"`

#### 3.3.1 Reversal Fields — `payload.args`

##### `original_payment_reference`

- **Type:** string
- **REQUIRED.**
- **Maximum length:** 128 characters.
- **Constraints:** The `payment_reference` of the original AssetTransferRequest that
  this reversal targets. The receiving agent MUST locate the original transfer using
  this reference and verify that the transfer exists, is in status `"completed"`, and
  is within the reversal window (§3.3.2). If the original transfer cannot be found, the agent
  MUST respond with error code `not_found` (ARSIA-Core.md §11.2) with description
  `"Original transfer not found for payment_reference: {reference}"`.

##### `reversal_reason`

- **Type:** string
- **REQUIRED.**
- **Maximum length:** 512 characters.
- **Constraints:** A human-readable explanation of why the reversal is being requested.
  No audit record has it: the reversal record (§3.3.2), which references the record of
  the original transfer, has the hash of the payload that contains it, and the agent
  keeps that payload so that the reason can be recovered and verified (§6.1.5). It
  MUST be specific enough for a compliance officer to understand the business
  justification for the reversal. Examples:
  - `"Client dispute — service not delivered as agreed"`
  - `"Duplicate payment detected — original reference: acme-2026-00041"`
  - `"Regulatory correction — original assessment invalidated"`

##### `requested_by`

- **Type:** string
- **Format:** Agent identifier (ARSIA-Core.md §3).
- **REQUIRED.**
- **Constraints:** The agent-id of the entity requesting the reversal. This MAY differ
  from the envelope's `from` field when the reversal is requested by a compliance
  officer or dispute resolution agent acting on behalf of the original parties. The
  `requested_by` agent MUST possess the `arsiaprotocol.assets.transfer.reverse` capability.

##### `reversal_amount`

- **Type:** string (canonical decimal, same grammar and scale rules as `amount`, §3.1.1; always positive — the reversal direction is expressed by the operation, never by a sign)
- **OPTIONAL.**
- **Constraints:** The amount to reverse. The original amount of a reversal is the one that
  the provider processed: the `amount` of the `"completed"` receipt of the transfer, which
  after a partial execution is less than the requested one (§3.2.1). When `reversal_amount`
  is present and less than the original amount, this is a partial reversal. When present and
  equal to the original amount, this is a full reversal. The `reversal_amount` MUST NOT
  exceed the original amount. If it does, the agent MUST respond with error code
  `invalid_request` with description `"reversal_amount exceeds original transfer amount"`.
  When absent, the reversal defaults to a full reversal of the original amount. The other
  reversals of the same transfer limit it further (§3.3.2, Reversible balance).

#### 3.3.2 Reversal Constraints

Reversals are subject to time-based constraints that reflect the practical limits of
payment reversal in regulated financial systems.

**Full reversal window.** A full reversal (reversal of the entire original amount,
§3.3.1) is only allowed within a provider-defined window. The RECOMMENDED default is T+1
— one calendar day from the `settled_at` timestamp of the original transfer receipt. The
provider MAY define a shorter or longer window.

**Partial reversal window.** A partial reversal (reversal of less than the original
amount) is allowed within a longer window. The RECOMMENDED default is T+30 — thirty
calendar days from the `settled_at` timestamp. This longer window accommodates billing
disputes and service delivery adjustments that are common in B2B transactions.

**Expired window handling.** When a reversal request is received after the applicable
window has expired, the receiving agent MUST respond with error code `conflict`
(ARSIA-Core.md §11.2) with the following error details:

<!-- example: arsia-message.schema.json; partial=/v,/id,/ts,/from,/to,/intent,/idempotency,/security -->
```json
{
  "payload": {
    "type": "arsiaprotocol.assets/transfer-reversal",
    "error": {
      "code": "conflict",
      "description": "Reversal window has expired for payment reference: acme-2026-00042",
      "details": {
        "reversal_window_exceeded": true,
        "window_days": 1,
        "settled_at": "2026-03-24T14:30:11.456Z",
        "window_expired_at": "2026-03-25T14:30:11.456Z"
      }
    }
  }
}
```

**Window of a transfer without `settled_at`.** The windows run from the settlement of the
original transfer. When its receipt has no `settled_at` (§3.2.1), the agent MUST NOT count
them from another instant: not from `initiated_at`, the `processed_at` of a record, the
`ts` of a message or the instant at which it received the provider's confirmation. Before
it submits the reversal, it MUST establish with the provider, whose information is
authoritative, that the reversal is within the window:

- when it cannot ask the provider for the moment, the agent MUST refuse the reversal with
  `service_unavailable` (ARSIA-Core.md §11.2), and submits nothing;
- when a condition of the transfer that will not change keeps the provider from
  establishing it, the agent MUST refuse the reversal with `conflict`, without
  `reversal_window_exceeded`: it does not state that the window expired;
- when the provider establishes that the window expired, the agent answers as for an
  expired window, above.

`reversal_window_exceeded` is only for an expiry that was established, from `settled_at` or
by the provider. The details have `settled_at` and `window_expired_at` only when the agent
knows the instant of the settlement.

**Reversible balance.** Multiple partial reversals of the same original transfer are
permitted within its reversible balance. The receiving agent MUST track it per
`payment_reference` of the original transfer. It is the original amount — the one that the
provider processed, not the one that was requested (§3.3.1 `reversal_amount`) — less:

- for each completed reversal, the amount actually reversed, which its receipt states;
- for each reversal whose outcome is not determined, the amount whose reversal was
  requested, which stays reserved.

Before it submits a reversal to the provider, the agent MUST verify that its amount fits in
the reversible balance and reserve it, in one atomic step: two concurrent reversals that fit
one by one and not together MUST NOT both be submitted. A repetition of the same reversal
(ARSIA-Core.md §10.3) reserves nothing more. The provider's confirmation ends the
reservation: a completed reversal counts with the amount actually reversed, and a failed one
releases the amount. A reversal that the agent did not submit releases it too.

The agent MUST refuse a reversal that does not fit, before submitting it. The code is the
one of the first of these cases that applies:

1. a full reversal when a partial reversal of the transfer has been processed or is
   undetermined: a full reversal MUST NOT be issued then, and is refused with `conflict`,
   whatever is left of the original amount;
2. an amount that exceeds what the completed reversals leave of the original amount:
   `invalid_request`. Another full reversal after a completed full reversal falls under
   this case because the original amount exceeds the remaining reversible balance;
3. an amount that fits in what the completed reversals leave: it is refused with `conflict`
   when only a reservation keeps it from fitting, because that amount can still be released.

A partial reversal is one whose `reversal_amount` is less than the original amount
(§3.3.1), whatever the provider then reversed of it. A repetition of a reversal with its
idempotency key is not another reversal: ARSIA-Core.md §10.3 applies to it, and none of
these cases. The reversible balance is the maximum that can be reversed.

**Reversal receipt.** The receipt of an AssetTransferReversal is a standard
AssetTransferReceipt (§3.2) with the following characteristics:

- `correlation_id`: when the receipt is the direct response, MUST equal the `id` of the
  AssetTransferReversal message. A receipt delivered later carries that `id` in
  `payload.args.original_request_id` (§3.2.1).
- `status`: `"completed"` if the provider confirmed the reversal, `"failed"` if it
  confirmed that the reversal was not executed. A reversal receipt is never
  `"pending"` or `"escrowed"`.
- `payment_reference`: A NEW payment reference for the reversal, which the agent assigns
  once. It is REQUIRED, and a valid one: 1 to 128 characters and unique, as that of a
  transfer (§3.1.1). It MUST differ from the original, compared character by character. The
  RECOMMENDED format is `"{original_reference}-REV-{sequence}"` (e.g.,
  `"acme-2026-00042-REV-1"`). When that would have more than 128 characters, the agent
  uses another format, whose reference is valid, unique and different from the original
  in the same way. The agent MUST NOT give a reversal the reference that another reversal
  of the same transfer has had, whatever the outcome of that one, also after the agent
  restarts. The reference of a reversal stays the same for the whole operation: while the
  agent reconciles it, in every delivery of its receipt, in what the status URL returns
  and in the response that a repetition receives.
- `amount`: When completed, the amount actually reversed. When failed, the amount whose
  reversal was requested: the `reversal_amount`, or the original amount (§3.3.1) for a
  full reversal.
- `initiated_at`: the instant at which the agent submitted the reversal to the
  provider, later than the completion of the original transfer.
- `audit_id`: A NEW audit_id referencing the reversal audit record.
- `payload.obligation_resolution`: REQUIRED, because a reversal receipt always ends the
  reversal. It is the resolution of the AssetTransferReversal, and not that of the
  transfer that it reverses (§3.2.1, Resolution of the request).

**Undetermined reversal.** While the outcome of a reversal is undetermined (§3.2.1,
Undetermined outcome), the agent answers the AssetTransferReversal with the
acknowledgment of the asynchronous pattern: over HTTP, 202 with `Location`; over a
transport without HTTP status semantics, a `response` whose `payload.result` has
`status` `"accepted"` and `status_url` (ARSIA-Core.md §8.1; ARSIA-Actions.md §4.3
item 1). Once the provider confirms the outcome, the reversal receipt is the terminal
envelope that the status URL returns, and the agent also delivers it by the
subsequent-receipt delivery of §3.2.1. Both are the same signed message, and its
transition is applied once. A repetition of the reversal meanwhile receives `conflict`
(ARSIA-Core.md §10.3), and its amount stays reserved (Reversible balance, above).

The reversal audit record is the `asset_transfer` record of the AssetTransferReversal
request; its `payload_type` is `"arsiaprotocol.assets/transfer-reversal"`
(ARSIA-State.md §7.1). It MUST reference the original transfer: its
`payment_reference` is the original transfer's `payment_reference`, and its
`original_audit_id` is the `record_id` of the original transfer's audit record, the
record that the original receipt's `audit_id` references. When the transfer had more than
one receipt, that is the receipt with `status` `"completed"`, the status that a reversal
requires (§3.3.1). The reversal record has its
own `record_id`, which the reversal receipt's `audit_id` references. The reversal
receipt's `payment_reference` is the reversal's new reference, so it differs from the
`payment_reference` of the record its `audit_id` references.

#### 3.3.3 Complete AssetTransferReversal Example

<!-- example: arsia-message.schema.json -->
```json
{
  "v": "2.0",
  "id": "f6a7b8c9-0123-4f01-a456-789012345678",
  "ts": "2026-03-25T09:15:00.000Z",
  "from": "agent:acme.compliance-officer",
  "to": "agent:acme.transfer-processor",
  "intent": "request",
  "expires_at": "2026-03-25T09:20:00.000Z",
  "capabilities": ["arsiaprotocol.assets.transfer.reverse"],
  "idempotency": {
    "key": "rev-acme-2026-00042-full",
    "expires_at": "2026-03-26T09:15:00.000Z"
  },
  "security": {
    "alg": "EdDSA",
    "kid": "agent:acme.compliance-officer#key1",
    "sig": "..."
  },
  "compliance": {
    "profile": "MIFID-II",
    "audit_required": true,
    "retention": "P1827D"
  },
  "payload": {
    "type": "arsiaprotocol.assets/transfer-reversal",
    "version": "1.0",
    "args": {
      "original_payment_reference": "acme-2026-00042",
      "reversal_reason": "Client dispute — suitability assessment invalidated by senior compliance review. Original assessment RA-2026-5678 retracted.",
      "requested_by": "agent:acme.compliance-officer"
    }
  }
}
```

---

## 4. Escrow Mechanism

The escrow mechanism enables conditional value transfers — transfers where the value is
held by an intermediary until a specified condition is met. Escrow is a protocol-level
coordination pattern: ARSIA defines the signaling between agents (who holds, who
releases, what triggers release, what happens on timeout) while the actual holding of
funds is delegated to the payment provider.

This distinction is critical. ARSIA does not hold funds. ARSIA does not manage escrow
accounts. ARSIA defines the messages that coordinate the escrow lifecycle so that all
parties and auditors can observe escrow state transitions through protocol-level messages.
The payment provider that holds the escrowed value is identified in the
AssetTransferRequest's `provider` field. The provider's escrow implementation is outside
the scope of this specification.

### 4.1 Escrow Intent

The EscrowConditions object is included in the `escrow_conditions` field of an
AssetTransferRequest (§3.1.1). When present, it signals that the transfer should be
held in escrow rather than completed immediately.

#### EscrowConditions Object

The EscrowConditions object MUST contain the following fields. Unless marked OPTIONAL,
every field is REQUIRED.

##### `release_condition`

- **Type:** string
- **REQUIRED.**
- **Maximum length:** 512 characters.
- **Constraints:** A human-readable description of the condition that must be satisfied
  for the escrowed value to be released to the payee. This description is visible to
  all parties and oversight agents. No audit record has it: the record of the creation
  of the escrow (§4.3.1) has the hash of the payload that contains it, and the agent
  keeps that payload so that the condition can be recovered and verified (§6.1.5).
  That the condition is visible to the parties and to oversight agents does not
  authorise them to recover the payload of the request. It SHOULD be
  specific enough for a human auditor to evaluate whether the condition was actually
  met when the release trigger was received.
- **Examples:**
  - `"Delivery of dataset DS-2026-0053 confirmed by receiving agent"`
  - `"Code review completed and merged to production branch"`
  - `"Regulatory approval received from competent authority"`

##### `release_trigger`

- **Type:** string
- **REQUIRED.**
- **Maximum length:** 128 characters.
- **Constraints:** The `payload.type` of the release: the `request` with which the
  authorised `release_agent` asks the escrow holder (the agent managing the escrow
  state) to release the escrowed value. A message of this type does not by itself
  release anything: the holder releases the value, and the escrow transitions from
  `ESCROWED` to `RELEASED` (§4.2), only for a request that passes every verification of
  §4.2.1 — its signature, its sender and its authorisation, the state of the escrow and
  its timeout.

  The value MUST NOT be a payload type of the `arsiaprotocol.` namespace. A type of that
  namespace has a contract of its own — a cancellation (§4.2.4), a dispute notification
  (§4.2.3), a receipt (§3.2), a state operation — and one message cannot be at once that
  message and a release: the `release_agent` and the payer can be one agent, and the
  two readings would have opposite effects. The agent MUST reject an AssetTransferRequest
  whose `release_trigger` is such a type with `invalid_request`, while it validates the
  message (§3.2.1, Error or receipt): no escrow is created and nothing is submitted.
  The schema of the EscrowConditions states the pattern of the value, and does not
  express this rule.
- **Pattern:** Must conform to the payload.type pattern defined in ARSIA-Core.md §4.4.1.
- **Examples:**
  - `"com.example.delivery/confirmed"`
  - `"com.example.review/approved"`
  - `"eu.authority.approval/granted"`

##### `release_agent`

- **Type:** string
- **Format:** Agent identifier (ARSIA-Core.md §3).
- **REQUIRED.**
- **Constraints:** The agent-id of the agent authorised to send the release trigger
  message. ONLY this agent can release the escrow — release trigger messages from any
  other agent MUST be rejected with error code `forbidden` (ARSIA-Core.md §11.2). The
  `release_agent` MUST possess the `arsiaprotocol.assets.escrow.release` capability. The
  `release_agent` SHOULD be a different agent from the `from_agent` (the payer) and the
  `to_agent` (the payee) to ensure third-party verification. However, this is a
  RECOMMENDATION, not a REQUIREMENT — in some workflows the payee or a delegate of
  the payee may be the release agent.

  **Exception — dispute resolution.** While the escrow is in the `DISPUTED` state
  (§4.2.3), the `arbitration_agent` named in the EscrowConditions is additionally
  authorised to resolve it: a release trigger message (§4.2.1) or an escrow-cancel
  message (§4.2.4) from the `arbitration_agent` MUST be accepted in place of one from
  the `release_agent` or the `from_agent` respectively, subject to the remaining
  checks of those sections. The `arbitration_agent` MUST possess the capability the
  message requires (`arsiaprotocol.assets.escrow.release` or
  `arsiaprotocol.assets.escrow.cancel`). The `timeout_at` check of §4.2.1 is not
  applied while the timeout is suspended. Outside the `DISPUTED` state this
  exception does not apply.

##### `timeout_at`

- **Type:** string
- **Format:** RFC 3339 date-time with mandatory millisecond precision and UTC timezone
  designator.
- **REQUIRED.**
- **Constraints:** The absolute deadline for the escrow. If the escrow has not been
  released by `timeout_at`, the value MUST be returned to the sender automatically
  (§4.2, ESCROWED → RETURNED transition). The `timeout_at` value MUST be strictly
  greater than the message's `ts` value. The RECOMMENDED minimum timeout is 1 hour;
  the RECOMMENDED maximum timeout is 90 days. Implementations MAY enforce minimum and
  maximum timeout constraints.

##### `arbitration_agent`

- **Type:** string
- **Format:** Agent identifier (ARSIA-Core.md §3).
- **OPTIONAL.**
- **Constraints:** The agent-id of an agent that can be invoked if the escrow is
  disputed by either party. The arbitration process itself is OUT OF SCOPE for ARSIA —
  it is an implementation concern that varies by jurisdiction, industry, and contractual
  arrangement. ARSIA defines only the signaling: either party can send a message to the
  `arbitration_agent` to initiate a dispute; the `arbitration_agent` notifies the
  escrow holder, and the escrow transitions to the `DISPUTED` state when the holder has
  verified that notification (§4.2.3). If `arbitration_agent` is absent and a dispute arises, the
  escrow MUST timeout normally at `timeout_at` — there is no dispute mechanism.

#### 4.1.1 Complete EscrowConditions Example

<!-- example: arsia-escrow-conditions.schema.json -->
```json
{
  "release_condition": "Delivery of dataset DS-2026-0053 confirmed by independent quality assurance agent",
  "release_trigger": "com.example.delivery/confirmed",
  "release_agent": "agent:acme.qa-inspector",
  "timeout_at": "2026-04-07T14:30:00.000Z",
  "arbitration_agent": "agent:europa.dispute-resolution"
}
```

### 4.2 Escrow Lifecycle

An escrow has exactly one initial state (`ESCROWED`), one intermediate state
(`DISPUTED` — the timeout clock is suspended while a dispute is open, §4.2.3), and
exactly two terminal states: `RELEASED` and `RETURNED`. Cancellation (§4.2.4) is a
transition path that terminates in `RETURNED`, not a distinct terminal state; a
dispute resolves to `RELEASED` or `RETURNED`. The
lifecycle is deterministic: given the escrow conditions and the sequence of messages
received, the terminal state is uniquely determined.

```
                             +-----------+
                             |  ESCROWED |
                             +-----+-----+
                    +-------------+-+-------------+
                    |              |              |
              release_agent    timeout_at   arbitration
              sends trigger    reached      agent notifies
              message                       the holder
                    |              |              |
                    v              v              v
              +----------+   +----------+   +----------+
              | RELEASED |   | RETURNED |   | DISPUTED |
              +----------+   +----------+   +----------+
```

**Order of events.** While an escrow is `ESCROWED`, the escrow holder orders the events
of that escrow by its own clock: each message that is a candidate for a transition of
that escrow — a release, a cancellation or a dispute notification naming it — by the
instant at which the holder received it, and the timeout by `timeout_at`. Two such
messages received at the same instant keep the order in which the holder received
them. A candidate message received strictly before `timeout_at` precedes the timeout,
however long its verification takes: the holder MUST NOT start the return of §4.2.2
while such a message awaits verification. If the message is verified and takes effect,
the timeout does not apply. A rejected message has no effect of its own: the timeout
proceeds only under the conditions of §4.2.2, once every candidate message received
before `timeout_at` has been decided. A candidate message received at or after
`timeout_at` is late and does not prevent the timeout. A message that concerns another
escrow never delays the timeout of this one. While the escrow is `DISPUTED` the timeout
is suspended (§4.2.3) and this rule does not apply: the `arbitration_agent` resolves
the dispute by a release or a cancellation also after the original `timeout_at` (§4.1).

**Answers to the messages of an escrow.** A release, a cancellation, a dispute and a
dispute notification are each a `request` (§4.2.1, §4.2.3, §4.2.4), and each asks its
recipient for an operation. The recipient MUST answer the sender of that request, as it
answers any request (ARSIA-Core.md §8.1):

- when it performed the operation, with a `response` whose `payload.type` is that of
  the request: for a release, exactly the type of the trigger. This specification
  defines no member of its `result`: an empty object is sufficient;
- when it rejects the message or refuses the operation, with an `error` whose code is
  the one that the section, or ARSIA-Core.md §11.2, gives to the condition;
- for a release or a cancellation whose outcome at the provider is not yet confirmed
  (§4.2.1, §4.2.4), with the acknowledgment of the asynchronous pattern
  (ARSIA-Actions.md §4.3, item 1), and then with that `response` as its terminal
  result.

That answer MUST NOT be an AssetTransferReceipt, and the receipt is never that answer.
The receipt of a release or of a return reports the transfer. There is one, addressed
to the agent that sent the AssetTransferRequest and delivered as a subsequent receipt
(§3.2.1). The two are distinct messages also when one agent sent both requests.

Each carries its own resolution (ARSIA-Core.md §4.4.8). The `response` or `error` that
is the terminal result of a release, of a cancellation, of a dispute or of a dispute
notification carries the resolution of that request. The receipt carries the
resolution of the AssetTransferRequest (§3.2.1, Resolution of the request), never that
of the message that released, cancelled or disputed the escrow; the two can differ.
Each record of §4.3 holds the resolution of the message that it documents.

A return by timeout (§4.2.2) answers no message: there is no request and no response,
and the holder invents neither. Its only message is the receipt.

**Conflict with the state of the escrow.** A release or a cancellation that the state
of the escrow does not admit — the escrow has reached a terminal state, a financial
operation is already reserved for it, or its timeout was reached before the message was
received — MUST be refused with `conflict` (ARSIA-Core.md §11.2). That `conflict` is the
outcome of the request: it reports a conflict with the state of the escrow, and is not
the `conflict` with which a recipient answers a repetition while its operation is in
course (ARSIA-Core.md §10.3). It does not by itself permit the sender to send the
request again. The codes that these sections give to other causes are unchanged.

The reservation, the reconciliation and the single financial effect of §4.2.1, §4.2.2
and §4.2.4 are unchanged: an answer reports an operation and never causes one.

#### 4.2.1 ESCROWED → RELEASED

**Trigger.** The `release_agent` (as specified in the EscrowConditions) sends a `request`
whose `payload.type` is the `release_trigger` value. The message MUST be signed by
the `release_agent`'s Ed25519 key. The message MUST include the `payment_reference` of
the escrowed transfer in `payload.args.payment_reference`, which links the release to
that escrow.

**Validation.** The escrow holder MUST verify:

1. The message's `from` field matches the `release_agent` in the EscrowConditions
   (or, while the escrow is `DISPUTED`, the `arbitration_agent` — §4.1 dispute
   resolution exception).
2. The message's `payload.type` matches the `release_trigger` in the EscrowConditions.
3. The message's EdDSA signature is valid.
4. The escrow has not already transitioned to a terminal state.
5. The release message was received before `timeout_at` (order of events, §4.2; not
   applied while the escrow is `DISPUTED`: the timeout is suspended, §4.2.3).

If any validation fails, the release MUST be rejected and the escrow remains in its
current state (`ESCROWED` or `DISPUTED`). A release that fails check 4 or check 5, and
one received while a financial operation is reserved for the escrow (below), is refused
with `conflict` (§4.2, Conflict with the state of the escrow).

**Reservation of the release.** Before instructing the provider to release the escrowed
value, the holder MUST reserve that release as the escrow's financial operation. While
its outcome is uncertain, the holder MUST reconcile the same operation. A retry,
cancellation or timeout MUST NOT cause a second financial effect. The holder MUST issue
the completed receipt only after the provider confirms the release.

**Result.** Upon successful validation:

1. The escrowed value is released to `to_agent`. The escrow holder instructs the
   payment provider to credit `to_agent`'s account.
2. A new AssetTransferReceipt is generated with `status: "completed"`, replacing the
   original `"escrowed"` receipt.
3. The `settled_at` field in the new receipt records the timestamp of the release, as the
   provider states it; it is absent when the provider does not state it (§3.2.1).
4. An escrow release audit event is generated (§4.3).
5. The holder answers the sender of the release as §4.2 states (Answers to the messages
   of an escrow). The receipt of item 2 is not that answer.

#### 4.2.2 ESCROWED → RETURNED

**Trigger.** The current time reaches or exceeds the `timeout_at` value specified in
the EscrowConditions, and the escrow has not been released or disputed.

**Mechanism.** The escrow holder MUST implement a timeout monitoring mechanism that
detects when `timeout_at` has been reached. The specific implementation (polling, timer,
scheduled task) is outside the scope of this specification. The timeout check MUST
execute within 60 seconds of `timeout_at` — implementations SHOULD NOT allow timeouts
to be delayed by more than 60 seconds. The check does not by itself start the return:
the return starts when the conditions below hold, and the receipt follows the
provider's confirmation.

**Start of the return.** The holder starts the return by one decision in which all of
the following hold together: the escrow is `ESCROWED` at that instant; `timeout_at`
has been reached; every candidate message received before `timeout_at` has been
decided (§4.2); and no financial operation has been reserved for this escrow. In that
same decision the holder reserves the return, once. The state found when the timer ran is not
sufficient: the holder MUST evaluate these conditions again at the instant it starts
the return.

**Result.** Once the return is reserved:

1. The escrow holder returns the escrowed value to `from_agent` through the payment
   provider. The return is an operation of the holder with its provider, not an
   AssetTransferReversal (§3.3): no reversal message is sent, no reversal capability
   is required and the conditions of §3.3 do not apply.
2. The return MUST take effect at most once. From the instant the holder starts it,
   the escrow admits no other transition: a release, a cancellation or a dispute
   notification handled afterwards MUST be rejected, and a repeated timer, or a retry
   after the provider's answer was lost, MUST resume or confirm that same return and
   MUST NOT instruct a second one.
3. When the provider has confirmed the return, the escrow transitions to `RETURNED`
   and a new AssetTransferReceipt is generated with `status: "failed"` and
   `failure_reason: "Escrow timeout — funds returned to sender"`. The receipt MUST NOT
   be issued before the return is confirmed. A timeout has no sender to answer: that
   receipt is its only message (§4.2).
4. An escrow timeout audit event is generated (§4.3.3). It documents the
   AssetTransferRequest that created the escrow.

#### 4.2.3 ESCROWED → DISPUTED

**Trigger.** Either the `from_agent` (payer) or the `to_agent` (payee) sends a dispute
message to the `arbitration_agent` specified in the EscrowConditions, and the
`arbitration_agent` notifies the escrow holder. Two messages are involved; each has its
own verifications.

**Precondition.** The `arbitration_agent` field MUST be present in the EscrowConditions.
If `arbitration_agent` is absent, the `DISPUTED` state is unreachable — the escrow can
only transition to `RELEASED` or `RETURNED`.

**Dispute message (party to arbitration agent):**

| Field          | Value                                        |
|----------------|----------------------------------------------|
| `intent`       | `"request"`                                  |
| `to`           | The `arbitration_agent`                       |
| `payload.type` | `"arsiaprotocol.assets/escrow-dispute"`              |

The dispute message does not require a specific capability. Either party to the escrow
(`from_agent` or `to_agent` from the original AssetTransferRequest) MAY send a dispute.
The `arbitration_agent` MUST verify the signature of the message, that the sender is a
party to the escrow, and that `disputed_by` equals the message's `from`, before
processing the dispute. Dispute messages from agents that are not a party to the escrow
MUST be rejected with error code `"forbidden"`. The `arbitration_agent` answers the
party as §4.2 states (Answers to the messages of an escrow).

The dispute message's `payload.args` MUST include:

- `payment_reference`: The `payment_reference` of the escrowed transfer.
- `dispute_reason`: A human-readable description of the dispute (maxLength 512).
- `disputed_by`: The agent-id of the disputing party.

**Dispute notification (arbitration agent to escrow holder).** After it has accepted a
dispute, the `arbitration_agent` MUST notify the escrow holder with a signed `request`
of `payload.type` `"arsiaprotocol.assets/escrow-dispute"` addressed to the holder. Like
the dispute message, the notification does not require a specific capability. Its
`payload.args` carry, unchanged, the `payment_reference`, the `dispute_reason` and the
`disputed_by` of the dispute it accepted; the holder cannot check that copy, which is
the arbitration agent's responsibility. The holder processes the notification through
the pipeline of ARSIA-Core.md §5.2, in its order: the signature (step 10), the
validation of the complete message (step 11) and the access token presented with it
(step 12; ARSIA-Core.md §9.1). A failure of the signature or of the token is
`unauthorized`; a notification that is not valid — for example one whose
`payment_reference` is absent or malformed — is `invalid_request`. The holder looks up
no escrow before those steps have completed. Then, before the escrow changes state, it
MUST verify, in this order:

1. that `payment_reference` identifies an escrow this holder holds — otherwise
   `not_found`;
2. that the authenticated sender is the `arbitration_agent` of the EscrowConditions of
   that escrow — otherwise `forbidden`;
3. that `disputed_by` is the payer or the payee of that escrow, that the escrow is
   `ESCROWED`, and that the holder received the notification before `timeout_at`
   (§4.2) — otherwise `invalid_request`.

A notification is rejected with the code of the first step or check it fails, and the
escrow keeps its state. The holder answers the `arbitration_agent` as §4.2 states.

**Result.** The escrow becomes `DISPUTED` when the holder has verified the
notification, with effect from the instant the holder received it; a dispute the
arbitration agent accepted has no effect on the escrow until then. Upon a verified
notification:

1. The escrow is frozen — the `timeout_at` deadline is suspended. The value remains
   held at the provider.
2. The escrow holder generates an AssetTransferReceipt update with status remaining
   `"escrowed"` but with a metadata field `{ "disputed": true }`.
3. An escrow dispute audit event is generated (§4.3).
4. The resolution of the dispute is OUT OF SCOPE for ARSIA. The `arbitration_agent`
   resolves the dispute through an implementation-defined process and communicates the
   resolution by either:
   - Sending the `release_trigger` message (acting as a delegate of the
     `release_agent`) → escrow transitions to `RELEASED`.
   - Sending a `"arsiaprotocol.assets/escrow-cancel"` message → escrow transitions to
     `RETURNED`.

   Either message is answered as a release or a cancellation is (§4.2), with the
   `arbitration_agent` as its sender.

**Note.** ARSIA logs the dispute event but does not define the arbitration process. The
protocol provides the signaling infrastructure; the dispute resolution logic is an
application-layer concern.

#### 4.2.4 ESCROWED → RETURNED (cancellation)

**Trigger.** The agent that created the escrow (`from_agent`) sends a cancellation
message to the escrow holder.

**Precondition.** The escrow is in the `ESCROWED` state — or, for a cancellation by the
`arbitration_agent`, the `DISPUTED` state (§4.1 dispute resolution exception).
Cancellation is only permitted before the escrow transitions to a terminal state
(`RELEASED`, `RETURNED`, or a resolved `DISPUTED` state).

**Cancellation message format:**

| Field          | Value                                    |
|----------------|------------------------------------------|
| `intent`       | `"request"`                              |
| `to`           | The escrow holder agent                  |
| `payload.type` | `"arsiaprotocol.assets/escrow-cancel"`   |
| `capabilities` | `["arsiaprotocol.assets.escrow.cancel"]` |

The cancellation message's `payload.args` MUST include:

- `payment_reference`: The `payment_reference` of the escrowed transfer.

**Reservation of the return.** Before instructing the provider, the holder MUST
reserve the return as the escrow's financial operation, in one decision that finds the
escrow in the state that the cancellation requires and no financial operation reserved
for it (§4.2.2). While its outcome is uncertain, the holder MUST reconcile that same
return. A repeated cancellation, a release, a timeout or a retry after the provider's
answer was lost MUST NOT cause a second financial effect.

**Result.** Upon receiving a valid cancellation, once the return is reserved:

1. The escrowed value is returned to `from_agent`. The escrow holder instructs the
   payment provider to reverse the debit from `from_agent`'s account.
2. When the provider has confirmed the return, a new AssetTransferReceipt is generated
   with `status: "failed"` and `failure_reason: "Escrow cancelled by sender"`. The
   receipt MUST NOT be issued before the return is confirmed.
3. An `escrow_returned` audit event is generated (§4.3.3) with an additional
   `cancellation_reason` field.
4. The escrow transitions to the `RETURNED` terminal state.
5. The holder answers the sender of the cancellation as §4.2 states (Answers to the
   messages of an escrow). The receipt of item 2 is not that answer.

A cancellation that the precondition above does not admit, and one received while a
financial operation is reserved for the escrow, is refused with `conflict` (§4.2,
Conflict with the state of the escrow).

**Access control.** An agent other than the `from_agent` (the original payer who
created the escrow) MUST NOT cancel an escrow, except the `arbitration_agent` while
the escrow is `DISPUTED` (§4.1 dispute resolution exception). The escrow holder MUST
verify that the sender of the cancellation message matches the `from_agent` of the
original AssetTransferRequest (or, in the `DISPUTED` state, the `arbitration_agent`).
Cancellation requests from other agents MUST be rejected with error code
`"forbidden"`.

### 4.3 Escrow Audit Trail

Every escrow state transition MUST generate an audit record. These audit records form a
append-only history of the escrow lifecycle (tamper evidence bounded per
ARSIA-State.md §7.2) that can be reconstructed by
auditors and compliance officers.

Each record documents one message: its base fields `message_id`, `from_agent`,
`to_agent`, `intent`, `payload_type` and `payload_hash` (ARSIA-State.md §7.1) MUST be
those of the message named for the transition in the tables below. An escrow timeout
has no incoming message; its record documents the AssetTransferRequest that created the
escrow, so the creation record and the timeout record of one escrow share `message_id`
and remain distinct records (`record_id`, `sub_type`), the timeout record's
`processed_at` being the processing of the timeout. `from_agent` and `to_agent` are the
envelope agents of that message; the payer and payee of the transfer, which MAY differ
from them (§3.1.1), are recorded in `payer_agent` and `payee_agent` (§4.3.1).

The members of §6.1.1 also apply to these records. When an escrow record carries
`transfer_status`, it is the `status` of the receipt of its transition: `"escrowed"` for
the creation and for a dispute, `"completed"` for a release and `"failed"` for a return.

#### 4.3.1 Escrow Creation

Generated when the initial AssetTransferReceipt with `status: "escrowed"` is produced.

| Audit Field        | Value                                                       |
|--------------------|-------------------------------------------------------------|
| `event_type`       | `"asset_transfer"`                                          |
| `sub_type`         | `"escrow_created"`                                          |
| `payment_reference`| The transfer's `payment_reference`                          |
| `amount`           | The escrowed amount                                         |
| `currency_or_unit` | The transfer's `currency_or_unit`                           |
| `message_id`       | The `id` of the AssetTransferRequest that created the escrow |
| `payload_type`     | `"arsiaprotocol.assets/transfer-request"`                   |
| `from_agent`       | The request's `from`                                        |
| `to_agent`         | The request's `to`                                          |
| `payer_agent`      | The payer: the request's `payload.args.from_agent` (§3.1.1) |
| `payee_agent`      | The payee: the request's `payload.args.to_agent` (§3.1.1)   |
| `release_agent`    | The authorised release agent's agent-id                     |
| `timeout_at`       | The escrow deadline                                         |
| `record_id`        | UUID v4 — the audit record identifier (ArsiaAuditRecord base field; Draft-01's `audit_id` label) |
| `processed_at`     | RFC 3339 — when the escrow was created (ArsiaAuditRecord base field) |

#### 4.3.2 Escrow Release

Generated when the escrow transitions from `ESCROWED` (or `DISPUTED`, §4.2.3) to
`RELEASED`.

| Audit Field        | Value                                                       |
|--------------------|-------------------------------------------------------------|
| `event_type`       | `"asset_transfer"`                                          |
| `sub_type`         | `"escrow_released"`                                         |
| `message_id`       | The `id` of the release message (§4.2.1)                    |
| `payload_type`     | The release message's `payload.type`, equal to `release_trigger` |
| `payment_reference`| The transfer's `payment_reference`                          |
| `released_by`      | The agent-id that sent the release trigger                  |
| `release_trigger`  | The payload.type of the release message                     |
| `original_audit_id`| The `record_id` of the escrow creation record (§4.3.1)      |
| `record_id`        | UUID v4 — new audit record identifier for the release event (ArsiaAuditRecord base field) |
| `processed_at`     | RFC 3339 — when the release occurred (ArsiaAuditRecord base field) |

#### 4.3.3 Escrow Timeout/Return

Generated when the escrow transitions from `ESCROWED` (or `DISPUTED`, §4.2.3) to
`RETURNED`.

| Audit Field        | Value                                                       |
|--------------------|-------------------------------------------------------------|
| `event_type`       | `"asset_transfer"`                                          |
| `sub_type`         | `"escrow_returned"`                                         |
| `message_id`       | Timeout: the `id` of the AssetTransferRequest that created the escrow (§4.3). Cancellation: the `id` of the escrow-cancel message (§4.2.4) |
| `payload_type`     | Timeout: `"arsiaprotocol.assets/transfer-request"`. Cancellation: `"arsiaprotocol.assets/escrow-cancel"` |
| `payment_reference`| The transfer's `payment_reference`                          |
| `timeout_at`       | The original deadline that was reached                      |
| `actual_timeout`   | RFC 3339 — the actual time the timeout was processed        |
| `original_audit_id`| The `record_id` of the escrow creation record (§4.3.1)      |
| `record_id`        | UUID v4 — new audit record identifier for the timeout event (ArsiaAuditRecord base field) |
| `processed_at`     | RFC 3339 — when the return was processed (ArsiaAuditRecord base field) |

When the return results from a sender cancellation (§4.2.4) rather than a timeout, the
record carries `cancellation_reason` in place of `actual_timeout`; `timeout_at` still
records the original escrow deadline. A record MUST carry exactly one of
`actual_timeout` and `cancellation_reason`.

`cancellation_reason` is the reason that the cancellation message states: the value of
`payload.args.cancellation_reason`, when the message has that member and its value is a
string that is not empty. The message is as valid without it: of the arguments of a
cancellation, `payload.args` needs `payment_reference` alone (§4.2.4). The signature, the
authorization, the state of the escrow and the other conditions of that section apply as
to any cancellation. When the member is absent, is an empty string or is not a string,
the holder writes a description of the fact in its place — for example `"Cancellation
requested without a stated reason"` — and MUST NOT attribute to the sender a reason that
its message does not state. A value that is not a string is not a reason, and is never
copied into the record.

#### 4.3.4 Escrow Dispute

Generated when the escrow transitions from `ESCROWED` to `DISPUTED`.

| Audit Field        | Value                                                       |
|--------------------|-------------------------------------------------------------|
| `event_type`       | `"asset_transfer"`                                          |
| `sub_type`         | `"escrow_disputed"`                                         |
| `message_id`       | The `id` of the dispute notification (§4.2.3)               |
| `payload_type`     | `"arsiaprotocol.assets/escrow-dispute"`                     |
| `from_agent`       | The `arbitration_agent`, sender of the notification         |
| `to_agent`         | The escrow holder                                           |
| `payment_reference`| The transfer's `payment_reference`                          |
| `disputed_by`      | The party that raised the dispute, as the notification carries it |
| `dispute_reason`   | The human-readable dispute reason                           |
| `arbitration_agent`| The agent-id of the arbitration agent                       |
| `original_audit_id`| The `record_id` of the escrow creation record (§4.3.1)      |
| `record_id`        | UUID v4 — new audit record identifier for the dispute event (ArsiaAuditRecord base field) |
| `processed_at`     | RFC 3339 — when the dispute was raised (ArsiaAuditRecord base field) |

---

## 5. Capability Model for Financial Operations

The Assets primitive defines seven reserved capabilities in the `arsiaprotocol.` namespace. These
capabilities follow the grammar, hierarchy, and enforcement semantics defined in
ARSIA-Actions.md §1. Each capability has an assigned risk level that determines the
audit and human oversight requirements per ARSIA-Actions.md §2.2.

### 5.1 Reserved Capabilities

#### 5.1.1 `arsiaprotocol.assets.transfer.initiate`

**Purpose.** Authorises an agent to create an AssetTransferRequest — to express the
intent to transfer value from one agent to another.

**Risk level:** 5 (elevated).

**Audit requirement:** MUST be true. Every transfer initiation generates an audit record
regardless of the compliance profile.

**Human oversight requirement:** MAY be true. Oversight is recommended for currency
transfers above an implementation-defined threshold but is not mandated at this risk
level by the protocol. Operators SHOULD define threshold-based oversight policies.

**Typical holders:** Business logic agents (billing agents, procurement agents, risk
assessors), automated billing systems, subscription management agents.

**Constraints:**

- This capability authorises the creation of a transfer request. It does NOT authorise
  execution — execution occurs at the payment provider, which performs its own
  authorisation checks independently of ARSIA.
- Agents with this capability MUST declare the asset types they support in their action
  registry (ARSIA-Actions.md §2.3) by including an ActionDescriptor with
  `action_id: "arsiaprotocol.assets/transfer-request"` and `category: "financial"`.

#### 5.1.2 `arsiaprotocol.assets.transfer.approve`

**Purpose.** Authorises an agent to approve a pending asset transfer in a two-party
authorisation flow (§5.2).

**Risk level:** 7 (high).

**Audit requirement:** MUST be true.

**Human oversight requirement:** SHOULD be true. Agents with this capability SHOULD
represent human oversight roles — that is, agents through which a natural person
exercises approval authority. This mirrors the constraint on `arsiaprotocol.oversight.approve`
(ARSIA-Actions.md §1.4).

**Typical holders:** Compliance officers, human oversight agents, treasury approval
agents, senior compliance review agents.

**Constraints:**

- Two-party authorisation requires separation of duties: the agent that initiates a
  transfer (holds `arsiaprotocol.assets.transfer.initiate`) MUST NOT be the same agent that
  approves it (holds `arsiaprotocol.assets.transfer.approve`). The Authorization Server MUST
  enforce this separation — it MUST NOT issue a token that contains both
  `arsiaprotocol.assets.transfer.initiate` and `arsiaprotocol.assets.transfer.approve` in its scope.
- An agent MAY hold both `arsiaprotocol.assets.transfer.approve` and `arsiaprotocol.oversight.approve`
  if it serves as a general oversight agent for both financial and non-financial
  operations.

#### 5.1.3 `arsiaprotocol.assets.transfer.reverse`

**Purpose.** Authorises an agent to request reversal of a previously completed asset
transfer.

**Risk level:** 6 (elevated).

**Audit requirement:** MUST be true. Every reversal request generates an audit record. The
record of the reversal of a completed transfer references that transfer.

**Human oversight requirement:** MAY be true. Oversight is recommended for reversals of
large amounts or reversals initiated more than 24 hours after the original transfer.

**Typical holders:** Compliance officers, dispute resolution agents, senior billing
agents, regulatory correction agents.

**Constraints:**

- Reversals are subject to the time-based constraints defined in §3.3.2.
- Reversal requests MUST be logged in the audit trail. The request to reverse a completed
  transfer is logged as the reversal audit record of §3.3.2, which carries the original
  transfer's `payment_reference` and, in `original_audit_id`, the record that the original
  receipt's `audit_id` references. A request whose `original_payment_reference` identifies
  no completed transfer has nothing to reference, and is logged as §6.1.1 states, without
  an `asset_transfer` record.
- The `arsiaprotocol.assets.transfer.reverse` capability does NOT grant the ability to initiate
  new transfers — it is scoped exclusively to reversals.

#### 5.1.4 `arsiaprotocol.assets.escrow.create`

**Purpose.** Authorises an agent to create an escrow arrangement by including
`escrow_conditions` in an AssetTransferRequest.

**Risk level:** 5 (elevated).

**Audit requirement:** MUST be true.

**Human oversight requirement:** MAY be true.

**Typical holders:** Business logic agents (procurement agents, marketplace agents),
contract management agents, delivery coordination agents.

**Constraints:**

- Creating an escrow requires BOTH `arsiaprotocol.assets.transfer.initiate` AND
  `arsiaprotocol.assets.escrow.create`. The transfer initiation capability alone does not
  authorise escrow creation.
- The agent creating the escrow MUST specify a valid `release_agent` and `timeout_at`
  in the EscrowConditions.

#### 5.1.5 `arsiaprotocol.assets.escrow.release`

**Purpose.** Authorises an agent to trigger the release of escrowed value.

**Risk level:** 7 (high).

**Audit requirement:** MUST be true.

**Human oversight requirement:** SHOULD be true for currency escrows. For non-currency
escrows (tokens, entitlements, service units), human oversight is RECOMMENDED for
amounts above an implementation-defined threshold.

**Typical holders:** Delivery confirmation agents, quality assurance agents, compliance
agents, arbitration resolution agents.

**Constraints:**

- Only the `release_agent` specified in the EscrowConditions may release the escrow
  (or, while the escrow is `DISPUTED`, the `arbitration_agent` — §4.1 dispute
  resolution exception). Possessing this capability alone is necessary but not
  sufficient — the agent's identity MUST also match the `release_agent` field (or
  that `arbitration_agent`).
- The release message MUST be signed by the releasing agent's Ed25519 key.

#### 5.1.6 `arsiaprotocol.assets.escrow.cancel`

**Purpose.** Authorises an agent to cancel an escrowed transfer before the release
trigger is received, returning the value to the sender.

**Risk level:** 6 (elevated).

**Audit requirement:** MUST be true.

**Human oversight requirement:** MAY be true.

**Typical holders:** Business logic agents, compliance agents, escrow management agents.

**Constraints:**

- Cancellation is only permitted before the escrow transitions to a terminal state
  (RELEASED, RETURNED, or a resolved DISPUTED state).
- The cancellation message has `payload.type: "arsiaprotocol.assets/escrow-cancel"` and MUST
  include the `payment_reference` of the escrowed transfer.
- Cancellation generates an `escrow_returned` audit event (§4.3.3) with an additional
  `cancellation_reason` field.

#### 5.1.7 `arsiaprotocol.assets.audit.read`

**Purpose.** Authorises an agent to read the asset-specific audit trail — the audit
records generated by asset transfer operations.

**Risk level:** 3 (limited).

**Audit requirement:** SHOULD be true. Audit trail access is itself an auditable event.

**Human oversight requirement:** MAY be false. Read access does not modify state.

**Typical holders:** Auditors, compliance officers, regulatory agents, supervisory
authority agents.

**Constraints:**

- This capability grants read access to audit records generated by the Assets primitive
  only: those whose `event_type` is `"asset_transfer"`, at the audit trail query endpoint
  (ARSIA-State.md §7.4). It does NOT grant access to the general ARSIA audit trail (which
  requires `arsiaprotocol.audit.read` per ARSIA-Actions.md §1.4). These records carry the
  amounts, the parties and the provider references of §6.1.1. An agent that needs no other
  record SHOULD receive this capability and not the general one.
- Access tokens with this scope SHOULD have a short lifetime (RECOMMENDED maximum:
  300 seconds) to limit the window of exposure for sensitive financial audit data.
- The receiving agent MUST enforce record-level access controls: an agent with
  `arsiaprotocol.assets.audit.read` MAY be restricted to audit records within a specific
  date range, payment_reference range, or compliance profile.
- This capability alone does not authorise recovery of the documented payloads governed
  by §6.1.5.

### 5.2 Two-Party Authorisation for Financial Operations

When the risk level the transfer processor assesses for a financial operation is ≥ 7
(per ARSIA-Actions.md §2.2, which classifies risk levels 7-8 as "High Risk" and 9-10 as
"Critical Risk"), its risk assessment demands prior approval. It is an
`executor-policy` requirement source of the effective obligation resolution
(ARSIA-Core.md §4.3.10.2), whatever the ActionDescriptor's `human_oversight_required`
says, and the transfer follows the flow of ARSIA-Actions.md §3.2–§3.6 before
execution. This requirement implements the principle of dual control for financial
operations: no single agent can both initiate and execute a high-risk financial
transaction.

The two-party authorisation flow builds on the human oversight mechanism defined in
ARSIA-Actions.md §3. The following steps describe the complete flow:

#### Step 1: Initiation

The initiating agent sends an AssetTransferRequest with `capabilities:
["arsiaprotocol.assets.transfer.initiate"]`. The request includes all transfer details (amount,
currency, parties, payment_reference, etc.).

#### Step 2: Risk Assessment

The receiving agent (the transfer processor) evaluates the risk level of the requested
operation. The risk assessment SHOULD consider:

- The `amount` and `asset_type` of the transfer.
- The compliance profile (if present).
- The risk level declared in the ActionDescriptor for `arsiaprotocol.assets/transfer-request`.
- Any operator-defined risk policies (amount thresholds, counterparty risk, etc.).

If the assessed risk level is ≥ 7, the assessment contributes a requirement for
`"required_before_execution"`. The processor records the assessment as the object
`{ "action_id", "assessed_risk_level", "threshold": 7 }`, identified as
`risk-assessment:<action_id>` with the SHA-256 of its RFC 8785 form, and retains it
per ARSIA-Core.md §4.3.10.2. The requirement is communicated to the initiator by the
`pending_approval` (`payload.obligation_resolution`), before any effect of the
transfer.

#### Step 3: Pending Approval

The receiving agent responds with a `pending_approval` message (ARSIA-Actions.md §3.2):

<!-- example: arsia-message.schema.json; template=/correlation_id,/root_request_id,/expires_at,/payload/args/original_request_id,/payload/args/approval_deadline,/payload/args/request_payload_hash,/payload/obligation_resolution; partial=/v,/id,/ts,/from,/to,/security -->
```json
{
  "intent": "pending_approval",
  "correlation_id": "<AssetTransferRequest.id>",
  "root_request_id": "<AssetTransferRequest.id>",
  "expires_at": "<approval deadline>",
  "payload": {
    "type": "arsiaprotocol.oversight/pending",
    "args": {
      "action_id": "arsiaprotocol.assets/transfer-request",
      "original_request_id": "<AssetTransferRequest.id>",
      "approval_deadline": "<RFC 3339 timestamp — decisions received from this instant are late>",
      "approver_capability": "arsiaprotocol.oversight.approve",
      "context": "Transfer EUR 1500.00 from agent:acme.billing to agent:contoso.treasury via agent:europa.payments.sepa. Purpose: MiFID II suitability assessment fee. Amount exceeds threshold for automatic execution.",
      "risk_level": 8,
      "request_payload_hash": "<SHA-256 of the AssetTransferRequest payload>"
    },
    "obligation_resolution": "<effective obligation resolution, with the risk-assessment source>"
  }
}
```

The payload uses `payload.args` with exactly the canonical field set of
ARSIA-Actions.md §3.2 — there is no Assets-specific `pending_approval` shape. The
`context` field MUST carry a human-readable description of the transfer sufficient
for the approver to make an informed decision without consulting the original
request.

#### Step 4: Approval Decision

An agent with BOTH `arsiaprotocol.assets.transfer.approve` AND `arsiaprotocol.oversight.approve`
capabilities sends an `approval_decision` message (ARSIA-Actions.md §3.3):

<!-- example: arsia-message.schema.json; template=/correlation_id,/root_request_id,/payload/result/request_payload_hash; partial=/v,/id,/ts,/from,/to,/security -->
```json
{
  "intent": "approval_decision",
  "correlation_id": "<pending_approval.id>",
  "root_request_id": "<AssetTransferRequest.id>",
  "capabilities": ["arsiaprotocol.oversight.approve"],
  "payload": {
    "type": "arsiaprotocol.oversight/decision",
    "result": {
      "decision": "approved",
      "approver_id": "agent:acme.senior-compliance",
      "reason": "Transfer approved — within MiFID II client suitability parameters",
      "request_payload_hash": "<request_payload_hash of the pending_approval>"
    }
  }
}
```

The payload uses the canonical `approval_decision` result of ARSIA-Actions.md §3.3
(`decision` ∈ `"approved" | "denied"`, `approver_id`, `reason`, `conditions`); the
envelope carries `arsiaprotocol.oversight.approve` in `capabilities` and correlates
to the `pending_approval` message, per Actions §3.3.

The `approval_decision` message MUST be signed by the approver's Ed25519 key. The
signature is a technical control that CAN serve as a possession element in an
operator's PSD2 Strong Customer Authentication design (§6.3); whether a given
deployment satisfies SCA is a legal determination for the payment service provider,
not a property this protocol can confer (statement subject to legal review).

#### Step 5: Execution

Only after receiving an `approval_decision` with `decision: "approved"` does the
transfer processor forward the transfer to the payment provider for execution. The
transfer proceeds through the normal receipt flow (§3.2).

If the `approval_decision` has `decision: "denied"`, the transfer processor MUST NOT
execute the transfer and responds to the initiator with the `error` of
ARSIA-Actions.md §3.4 Path 2 (`forbidden`, `oversight_decision: "denied"`). An `approval_decision` whose `decision`
value is not `"approved"` or `"denied"`, whose `correlation_id` does not match the
outstanding `pending_approval`, or whose token lacks the required capabilities MUST
be rejected per the verification of ARSIA-Actions.md §3.4 and MUST NOT execute the
transfer.

If no `approval_decision` is received before the `pending_approval`'s `expires_at`
deadline, the processor responds with the `error` of ARSIA-Actions.md §3.4 Path 3
(`forbidden`, `oversight_decision: "expired"`). No AssetTransferReceipt is issued for a
transfer that never executed. Its `asset_transfer` record has `human_oversight_status`
`"denied"` or `"expired"` and no member of an execution (§6.1.1).

#### Two-Party Authorisation and PSD2 (qualified)

This flow provides technical controls that an operator MAY use as building blocks
in a PSD2 Article 97 Strong Customer Authentication design. The protocol does NOT,
by itself, satisfy SCA, and this specification makes no legal claim that it does
(statement subject to legal review). In particular, the RTS on SCA (Commission
Delegated Regulation (EU) 2018/389) requires elements that the protocol layer
cannot demonstrate on its own:

- **Payer authentication:** SCA authenticates the payment service USER. The
  Authorization Server authenticating an approver AGENT (ARSIA-Core.md §6.2) is
  evidence only insofar as the operator's identity proofing binds that agent to
  the natural person and meets the RTS knowledge/possession/inherence element
  definitions — an operator-side property.
- **Element independence:** the RTS requires that breach of one element does not
  compromise the others. An agent holding both its token and its signing key does
  not automatically provide two independent elements.
- **Dynamic linking (Art. 97(2)/RTS Art. 5):** the authentication code must be
  specific to the amount and the payee and visibly presented to the payer. The
  signed `approval_decision`'s chain to the transfer (`root_request_id`,
  `payload.args.context` carrying amount and payee) provides material an operator
  can use for dynamic linking, but presentation to the payer happens in the
  operator's UI, outside the protocol.
- **Exemptions (RTS Arts. 10-18):** low-value, trusted-beneficiary, and recurring
  exemptions have conditions (cumulative limits, counters) that the protocol does
  not track; `exemption_reason` (§6.1.1) records the operator's determination, it
  does not make it.

What the protocol DOES provide: an authenticated, signed, capability-gated,
audit-recorded human approval step with cryptographic binding to the specific
transfer — evidence an operator's compliance programme can build on. Inherence
(biometrics) is an implementation concern in the approval interface, outside the
protocol.

---

## 6. Compliance Obligations

The Assets primitive carries specific compliance obligations that go beyond the general
ARSIA compliance framework. These obligations arise from three EU regulations that
directly govern financial operations: MiFID II (record-keeping), DORA (incident
reporting), and PSD2 (strong authentication). This section defines the normative
requirements for each.

### 6.1 MiFID II Audit Trail

For ALL AssetTransferRequest messages where one or more of the following conditions hold:

- The message's `compliance.profile` field is `"MIFID-II"`, OR
- The `asset_type` is `"currency"` AND either the `from_agent` or `to_agent` is an
  EU-regulated financial entity, as declared by the `regulated_entity` field of its
  IdentityRecord (ARSIA-Identity.md §1.2). When `regulated_entity` is absent on both
  parties, this condition is met only if the message's resolved compliance profile is
  `MIFID-II` (a party transacting under MiFID II treats itself as regulated for this
  purpose),
  OR
- The `compliance.audit_required` field is `true` AND the transfer relates to
  investment services or activities as defined in MiFID II Annex I Section A

the receiving agent MUST generate a MiFID II audit record for each stage of the transfer
that §6.1.1 requires.

A MiFID II audit record is the `ArsiaAuditRecord` with `event_type` `"asset_transfer"`
(ARSIA-State.md §7.1) of that stage, with the members of §6.1.1. It is the record that the
receipt of the stage references (§3.2.1), and not a second record.

The obligation follows from the conditions above, not from the profile that the record
shows. A transfer that meets only the second or the third condition has MiFID II audit
records although their `compliance_profile_resolved` is another profile or `"none"`. The
agent determines whether a condition holds when it accepts the request. The result applies
to every `asset_transfer` record of that transfer, those of its escrow transitions (§4.3)
and of its reversals (§3.3.2) included.

#### 6.1.1 MiFID II Audit Record Fields

A MiFID II audit record has the base fields of ARSIA-State.md §7.1 and the members below. Any other
`asset_transfer` record MAY carry them, under the same rules of absence.

In the Source column, references to receipt fields under `payload.result` apply to direct responses. For
subsequent receipts delivered as new requests under §3.2.1, the corresponding fields are under `payload.args`.

| Member                        | Type     | Presence                                    | Description                                               | Source |
|-------------------------------|----------|---------------------------------------------|-----------------------------------------------------------|--------|
| `record_id`                   | UUID v4  | REQUIRED                                    | Identifier of this record: the `audit_id` of the receipt that reports the stage (§3.2.1). | Generated |
| `message_id`                  | UUID v4  | REQUIRED                                    | The `id` of the message that the record documents: the AssetTransferRequest, the message that §4.3 names for an escrow transition, or the AssetTransferReversal. | Envelope `id` |
| `from_agent`, `to_agent`      | agent-id | REQUIRED                                    | The sender and the recipient of that message. They are not the parties of the transfer, which can differ from them (§3.1.1). | Envelope `from`, `to` |
| `payer_agent`, `payee_agent`  | agent-id | REQUIRED                                    | The payer and the payee. On a reversal record, those of the original transfer. | Request `payload.args.from_agent`, `payload.args.to_agent` |
| `payment_reference`           | string   | REQUIRED                                    | The reference of the transfer, as ARSIA-State.md §7.1 defines it for each record. | Request `payload.args.payment_reference` |
| `amount`                      | string   | REQUIRED                                    | The requested amount (canonical decimal string, §3.1.1), greater than zero. On a reversal record, the amount whose reversal was requested. | Request `payload.args.amount` |
| `actual_amount`               | string   | REQUIRED when `transfer_status` is `"completed"`; absent otherwise | The amount that the provider processed (canonical decimal string). It differs from `amount` in a partial execution, which does not change `amount`. | Receipt `payload.result.amount` |
| `currency_or_unit`            | string   | REQUIRED                                    | The currency code or unit identifier, with the pattern that §3.1.1 gives for the `asset_type`. | Request `payload.args.currency_or_unit` |
| `asset_type`                  | string   | REQUIRED                                    | The asset type (§2).                                      | Request `payload.args.asset_type` |
| `human_oversight_status`      | string   | REQUIRED                                    | `"not_required"`, `"pending"`, `"approved"`, `"denied"` or `"expired"` (ARSIA-State.md §7.1; ARSIA-Actions.md §3.3). | Oversight flow |
| `approver_id`                 | agent-id | REQUIRED when `human_oversight_status` is `"approved"` or `"denied"`; absent otherwise | The agent that issued the decision. An expiry has no decision and no approver. | `approval_decision` envelope `from` |
| `approval_timestamp`          | RFC 3339 | REQUIRED when `human_oversight_status` is `"approved"`; absent otherwise | When the approval was granted. A denial grants none. | `approval_decision` envelope `ts` |
| `transfer_status`             | string   | REQUIRED when a receipt reports the stage; absent otherwise | `"pending"`, `"completed"`, `"failed"` or `"escrowed"` (§3.2.1). | Receipt `payload.result.status` |
| `receipt_message_id`          | UUID v4  | OPTIONAL; absent without `transfer_status`  | The `id` of the receipt, when it is known as the record is written. | Receipt envelope `id` |
| `error_message_id`            | UUID v4  | REQUIRED when the agent refused the request with an `error` (Refusal with an `error`, below); OPTIONAL when `human_oversight_status` is `"denied"` or `"expired"`; absent otherwise | The `id` of the `error` that answered the request in place of a receipt. | Error envelope `id` |
| `initiated_at`                | RFC 3339 | REQUIRED with `transfer_status`; absent without it | When the agent submitted the operation to the provider (§3.2.1). | Receipt `payload.result.initiated_at` |
| `provider_reference`          | string   | OPTIONAL; absent without `transfer_status`  | The external provider's transaction ID. Present when the receipt has it. | Receipt `payload.result.provider_reference` |
| `settled_at`                  | RFC 3339 | OPTIONAL; absent unless `transfer_status` is `"completed"` | When the transfer was settled. Present when the receipt has it, as §3.2.1 recommends for a completed transfer. | Receipt `payload.result.settled_at` |
| `failure_reason`              | string   | REQUIRED when `transfer_status` is `"failed"`; absent otherwise | The reason for the failure.          | Receipt `payload.result.failure_reason` |
| `original_audit_id`           | UUID v4  | As §3.2.1 states                            | The record to which this one is linked.                   | Generated |
| `exemption_reason`            | string   | OPTIONAL                                    | The SCA exemption justification, when the transfer was exempt from Strong Customer Authentication per §6.3 (e.g., `"low_value_transaction"`, `"trusted_beneficiary"`, `"recurring_transaction"`). | Compliance officer |
| `compliance_profile_declared`, `compliance_profile_resolved` | string | REQUIRED       | The profile that the message declared, and the one that was applied (ARSIA-State.md §7.1). Neither has to be `"MIFID-II"` (§6.1). | Envelope `compliance.profile`; ARSIA-Core.md §4.3.7 |
| `data_residency`              | string   | OPTIONAL                                    | The data residency zone.                                  | Envelope `compliance.data_residency` |
| `payload_hash`                | string   | REQUIRED                                    | The hash of the payload of the message that the record documents (ARSIA-State.md §7.1), NOT the raw payload. §6.1.5 states how the payload itself is kept. | Computed |
| `plaintext_hash`              | string   | REQUIRED when the record documents an AssetTransferRequest or an AssetTransferReversal that was encrypted (§6.1.5, from the adoption of that section and with the exception that it states for a message accepted earlier); for another encrypted message, as ARSIA-Core.md §5.3.1 states; absent when the message was not encrypted | The hash of the decrypted payload of that message (ARSIA-Core.md §5.3.1). | Computed |
| `processed_at`                | RFC 3339 | REQUIRED                                    | When the stage was processed and this record was created. | Generated |

**Stages.** Each stage has a record of its own, which never changes (§6.1.2). The table
states, for each one, the message that the record documents and the values that
distinguish it:

| Stage                          | Record | Documents                      | `human_oversight_status`         | `transfer_status`                                     | Other members of the stage                                                                       |
|--------------------------------|--------|--------------------------------|----------------------------------|-------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Held for approval              | MAY    | AssetTransferRequest           | `"pending"`                      | absent                                                | none                                                                                             |
| Approved, before the execution | MAY    | AssetTransferRequest           | `"approved"`                     | absent                                                | none, and no `error_message_id`                                                                  |
| Denied                         | MUST   | AssetTransferRequest           | `"denied"`                       | absent                                                | none; admits `error_message_id`                                                                  |
| Expired without a decision     | MUST   | AssetTransferRequest           | `"expired"`                      | absent                                                | none; admits `error_message_id`                                                                  |
| Refused with an `error`        | MUST   | AssetTransferRequest           | `"not_required"` or `"approved"` | absent                                                | `error_message_id`                                                                               |
| In execution, not settled      | MUST   | AssetTransferRequest           | `"not_required"` or `"approved"` | `"pending"`                                           | `initiated_at`; admits `provider_reference`, `receipt_message_id`                                |
| Completed, in whole or in part | MUST   | AssetTransferRequest           | `"not_required"` or `"approved"` | `"completed"`                                         | `initiated_at`, `actual_amount`; admits `settled_at`, `provider_reference`, `receipt_message_id` |
| Failed                         | MUST   | AssetTransferRequest           | `"not_required"` or `"approved"` | `"failed"`                                            | `initiated_at`, `failure_reason`; admits `provider_reference`, `receipt_message_id`              |
| Escrow created                 | MUST   | AssetTransferRequest (§4.3.1)  | `"not_required"` or `"approved"` | `"escrowed"`                                          | `initiated_at`; admits `provider_reference`, `receipt_message_id`                                |
| Escrow disputed                | MUST   | Dispute notification (§4.3.4)  | `"not_required"` or `"approved"` | `"escrowed"`                                          | `initiated_at`; admits `provider_reference`, `receipt_message_id`                                |
| Escrow released                | MUST   | Release message (§4.3.2)       | `"not_required"` or `"approved"` | `"completed"`                                         | `initiated_at`, `actual_amount`; admits `settled_at`, `provider_reference`, `receipt_message_id` |
| Escrow returned                | MUST   | As §4.3.3 states               | `"not_required"` or `"approved"` | `"failed"`                                            | `initiated_at`, `failure_reason`; admits `provider_reference`, `receipt_message_id`              |
| Reversal                       | MUST   | AssetTransferReversal (§3.3.2) | As for a transfer                | `"completed"` or `"failed"`; absent without a receipt | As for a transfer with that status, or as for one without a receipt                              |

Each record also has the members that the first table requires always. `approver_id` and
`approval_timestamp` follow `human_oversight_status`, as that table states. A member of an
execution that the row does not name is absent: `initiated_at`, `settled_at`,
`actual_amount`, `provider_reference`, `receipt_message_id` and `failure_reason`.

The records that the agent MAY write are the first records of the transfer when they
exist. ARSIA-Actions.md §3.5 documents the oversight flow in any case. A request that the
agent rejects while it validates the message (ARSIA-Core.md §5.2) is not a transfer, and
ARSIA-State.md §7.1 states its record.

**Refusal with an `error`.** A valid request that the agent then refuses with an `error`
before submitting it to the provider (§3.2.1, Error or receipt), and not with a
`"failed"` receipt, is a transfer, and its MiFID II audit record MUST have
`error_message_id`. After an approval, this member tells a transfer that was refused from
one that waits for its execution. A record with `human_oversight_status` `"approved"`,
without `transfer_status` and without `error_message_id`, states that the transfer had
been approved and not yet executed or refused when the record was written.

The audit record of the `error` (ARSIA-State.md §7.1), when the agent writes one, has the
same identifier as its `message_id`. After an approval that record always exists, and its
`correlation_id` is the `message_id` of the record of the transfer (ARSIA-Actions.md §3.5,
Record 4). An agent whose token grants only `arsiaprotocol.assets.audit.read` cannot read
it, and recognises the refusal by `error_message_id` alone.

**Reversals without a receipt.** A reversal can also be held for approval, be denied,
expire, or be refused with an `error`. Its record then follows the row of the same stage
of a transfer. It documents the AssetTransferReversal, has the `amount` whose reversal was
requested, and references the completed record of the original transfer (§3.3.2). The
agent links it only to the transfer whose `payment_reference` is equal to its
`original_payment_reference`, character by character, and only when that transfer was
completed. An AssetTransferReversal that identifies no such transfer (§3.3.1) has no
record to reference, and MUST NOT have an `asset_transfer` record: the records of the
request and of the `error` are those of ARSIA-State.md §7.1.

A transfer that was denied, or whose approval expired, was never executed. Its record MUST
NOT have `transfer_status`, `initiated_at`, `settled_at`, `actual_amount`,
`provider_reference`, `receipt_message_id` or `failure_reason`. `"failed"` is the status
of a receipt, not the refusal of an approver. While the approval is pending the same
members are absent.

When several approvals are required (ARSIA-Actions.md §3.6), `approver_id` and
`approval_timestamp` are those of the decision that completed them, and `approver_id` is
that of the first denial when there is one. Each decision has a record of its own.

`arsia-mifid-audit-record.schema.json` specialises the schema of the `ArsiaAuditRecord`
with these rules. The general schema applies the rules of absence to every
`asset_transfer` record, and the rules of presence to those whose
`compliance_profile_resolved` is `"MIFID-II"`. Whether the second or the third condition
of §6.1 holds cannot be seen in a record: the agent that writes it MUST apply the rules of
presence.

#### 6.1.2 Retention

MiFID II Article 16(6) requires investment firms to keep records of all services,
activities and transactions; Commission Delegated Regulation (EU) 2017/565,
Article 72, governs the medium and form in which they are retained and sets no
period. Five-year periods apply to the relevant data relating to orders and
transactions in financial instruments (MiFIR Article 25(1)) and to the records of
telephone conversations and electronic communications covered by MiFID II
Article 16(7).

**Retention period:** 1827 days MINIMUM — the MIFID-II profile floor (ARSIA-State.md
§6.3), applied to every record listed below whether or not one of those provisions
covers it.

This retention period applies to:

- The MiFID II audit record itself.
- The AssetTransferRequest message. When the full message is not retained, its
  `payload_hash` stays in the record and its payload is kept as §6.1.5 requires: the
  hash alone does not replace the payload.
- The AssetTransferReceipt message (or its payload_hash).
- The AssetTransferReversal message and its receipt, if applicable. The payload of the
  reversal is also kept as §6.1.5 requires.
- All `pending_approval` and `approval_decision` messages related to the transfer.

When a receipt or a `pending_approval` is a message governed by ARSIA-Actions.md §5.3,
the executing agent also keeps its documented payload as that section requires. For such
a receipt, retaining its `payload_hash` alone does not satisfy that requirement.

§6.1.5 states what is kept of a request and of a reversal so that their payload can be
recovered and verified, also when the message was encrypted.

The `retained_until` of a MiFID II audit record MUST NOT be earlier than its
`processed_at` plus `P1827D`. When the applied profile is `MIFID-II`, the resolution of
ARSIA-Core.md §4.3.10 contains this floor. When §6.1 applies by its second or third
condition, under another profile or none, the resolution does not contain it, and this
section does not change the resolution: `declared_retention`, `effective_retention`,
`retention_anchor`, `retention_source` and `obligation_resolution` record its result, and
`retained_until` is the later of `retention_anchor` plus `effective_retention` and
`processed_at` plus `P1827D` (ARSIA-State.md §7.1), or the second when
`effective_retention` is `null`.

Implementations MUST ensure that retained audit records are immutable — once written,
they MUST NOT be modified or deleted. Corrections MUST be implemented by appending a
new audit record that references the original in `original_audit_id` (similar to accounting
journal entries). The rules of §6.1.1 apply to the records that an agent writes from its
migration to them. ARSIA-State.md §7.1 states how the earlier ones are kept and read.

Implementations MUST support extending the retention period beyond 1827 days when
required by national transposition of MiFID II or by the competent authority's specific
requirements. The `retention` field in the compliance object (ARSIA-Core.md
§4.3.6) MAY specify a longer period.

#### 6.1.3 Data Residency

When agents declare `regulated_entity` status, the `compliance.data_residency` field SHOULD be
set to `"EU"`. This ensures that the audit records are stored within the European Union,
satisfying both MiFID II record-keeping requirements (which require records to be
accessible to competent authorities) and GDPR data transfer restrictions (which limit
transfers of personal data to third countries without adequate safeguards).

When `data_residency` is set, the message MUST be routed through a Compliance Broker
whose infrastructure resides within the declared zone (ARSIA-Core.md §9.2).

#### 6.1.4 Query Requirements

MiFID II audit records MUST be queryable by the following fields, with the parameters of the
audit query endpoint (ARSIA-State.md §7.4):

| Query field            | Parameters                                   | Member                        | Match                             |
|------------------------|----------------------------------------------|-------------------------------|-----------------------------------|
| Payment reference      | `payment_reference`                          | `payment_reference`           | Exact                             |
| Payer                  | `payer_agent`, `payer_agent_prefix`          | `payer_agent`                 | Exact, or prefix by segments      |
| Payee                  | `payee_agent`, `payee_agent_prefix`          | `payee_agent`                 | Exact, or prefix by segments      |
| Initiation             | `initiated_after`, `initiated_before`        | `initiated_at`                | Range of instants, exclusive      |
| Compliance profile     | `compliance_profile`                         | `compliance_profile_resolved` | Exact                             |
| Status of the transfer | `transfer_status`                            | `transfer_status`             | Exact                             |
| Amount                 | `amount_min`, `amount_max`, with `currency_or_unit` | `amount`               | Decimal range, inclusive          |

A query selects records, and each record shows one stage: a transfer that has been
completed can still be found by `transfer_status=pending`, through the record of that
stage. `payment_reference` returns the records of all the stages of a transfer, and of its
reversals. `compliance_profile=MIFID-II` selects the records to which that profile was
applied. It does not select the MiFID II audit records of a transfer that meets only the
second or the third condition of §6.1: `event_type=asset_transfer` and the other filters
do.

These query capabilities ensure that competent authorities can retrieve records for
supervisory purposes as required by MiFID II Article 16(6) and Commission Delegated
Regulation (EU) 2017/565, Article 72(1)(a) (records retained so that the competent
authority is able to access them readily and to reconstitute each key stage of the
processing of each transaction).

The query interface is defined in ARSIA-State.md §7.4. Implementations MUST support at
minimum the query fields listed above for MiFID II audit records.

#### 6.1.5 Payload of the Documented Messages

An `asset_transfer` record has the hash of the payload of the message that it documents,
not the payload (ARSIA-State.md §7.1). A digest identifies content; it does not
reconstruct it (ARSIA-Core.md §4.3.10.2). The `description` of a transfer (§3.1.1), the
`release_condition` of an escrow (§4.1) and the `reversal_reason` of a reversal (§3.3.1)
are members of no record. They are kept with the payload that contains them, as this
section requires.

**Records of this section.** This section applies to every `asset_transfer` record that
documents an AssetTransferRequest or an AssetTransferReversal (§6.1.1, Stages), whether or
not it is a MiFID II audit record. The *documented payload* of such a record is the
payload of that message: the `payload` object as the agent validated it or, when the
message was encrypted, the object that results from its decryption (ARSIA-Core.md §5.3).
The documented payload is whole: the `metadata` of a request, when present, is part of it.

A message for which the agent writes no `asset_transfer` record has no documented payload
under this section: a request that the agent rejects while it validates the message, and
an AssetTransferReversal that identifies no completed transfer (§6.1.1). Their records are
those of ARSIA-State.md §7.1. The records of the other messages of an escrow — the
release, the dispute and the cancellation (§4.3) — are not records of this section: what
they state of those messages is in their members, such as `dispute_reason` and
`cancellation_reason`.

**Keeping the payload.** The agent that writes a record of this section MUST keep its
documented payload recoverable and verifiable for as long as it retains a record of this
section that documents that message, and in any case while ARSIA-State.md §7.3 requires
such a record to remain available: until its `retained_until`, with any extension of the
retention (§6.1.2), and during the additional period of its archive. Several records can
document one message: the stages of a transfer, and the creation and the timeout of an
escrow, which have the same `message_id` and different `record_id`s (§4.3). The payload is
kept until the agent retains none of them. That one of them was deleted, whether or not a
tombstone replaced it (ARSIA-State.md §7.3), does not end the obligation for the others.

What is kept is the payload of the message, once, whatever the number of records that
document it. A record that the agent writes later for the same message — a later stage of
the transfer, or the timeout of an escrow — documents the same payload: the agent does not
keep it again, and that record does not restore a payload that was erased or lost before it
was written. An erasure and a loss are of the payload of the message: whichever of its
records a recovery is asked for, the payload is that one payload, and what became of it is
the same. A recovery is still decided for the record that is asked for. The two
authorisations are verified for that record (Recovery, item 2), and the payload is verified
with that record: a record of an earlier message that has no `plaintext_hash` does not
verify a payload that a later record of the same message verifies (Messages accepted before
the adoption, below).

To recover the payload or to verify it, the agent MUST NOT depend on another party — the
sender, the provider or a broker — nor on the availability of a key with which the message
was signed or encrypted. After those keys are rotated, replaced or revoked, and after the
agent is restarted, the payload is still recovered and verified. How the payload is
represented and stored, and how the keys that protect the stored payload are managed, is
for the implementation: it can keep earlier keys under its control, or encrypt the stored
payload again. Whatever it chooses, what it recovers is the payload from which the hash
stated under Verification is computed.

**Protection.** The stored payload MUST be encrypted at rest, with keys managed as
ARSIA-State.md §10.4 states. To keep a payload recoverable is not to keep it unencrypted.
A payload whose message has `compliance.data_residency` MUST be stored, and processed for
its recovery, within the declared zone, like the records of that message (§6.1.3,
ARSIA-Routing.md §5). This section does not change what a payload may carry: the
prohibitions of §1.3 apply to it, `metadata` included.

**Verification.** The documented payload is verified with its record:

- when the message was not encrypted, the SHA-256 of the RFC 8785 form of the payload is
  the `payload_hash` of the record, and the record has no `plaintext_hash`;
- when the message was encrypted, the SHA-256 of the RFC 8785 form of the decrypted
  payload is the `plaintext_hash` of the record. Its `payload_hash` is the hash of the JWE
  string: it identifies the ciphertext and does not verify the payload (ARSIA-Core.md
  §5.3.1).

A record of this section whose message was encrypted MUST have `plaintext_hash`, with the
one exception stated below for a message accepted before the adoption. The agent that
writes the record computes each hash from what it processed, and never one from the
other: `payload_hash` from the JWE string of the envelope as it was received or sent,
which decryption does not change, and `plaintext_hash` from the payload that it decrypted
and validated, or that it encrypted (ARSIA-Core.md §5.3). A broker writes no record of
this section, and relays the message without reading or storing its payload
(ARSIA-Routing.md §7.3, Rule 4).

A record does not state whether its message was encrypted. A schema verifies the form of
`plaintext_hash` when the member is present, and cannot require it. Whether a record must
have it, and whether each hash is the one of its message, is verified with the message
that the record documents.

The verification shows that the payload is the one that the agent recorded when it wrote
the record, within what the chain of the record shows (ARSIA-State.md §7.2). It does not
show, by itself, what was transmitted or received, nor that the payload is the plaintext
of the JWE that `payload_hash` identifies. ARSIA-Core.md §5.3.1 states what the two hashes
establish.

**Recovery.** A documented payload is recovered by a procedure of the operator. This
specification defines no endpoint, message or capability for it, and the audit trail query
endpoint does not return these payloads (ARSIA-State.md §7.4). The procedure MUST meet all
of the following:

1. **The record identifies the payload.** A recovery is asked for one record of this
   section, by its `record_id`. It gives the documented payload of that record, whole, in
   a form from which its RFC 8785 form can be computed. It concerns that record alone:
   beyond the members of that record, it shows neither the existence nor the identifier of
   another record that documents the same message.
2. **Authorisation first.** The operator authorises the recovery of payloads specifically:
   `arsiaprotocol.audit.read` and `arsiaprotocol.assets.audit.read` alone do not grant it.
   The procedure MUST give a payload only to a party that is also authorised to read its
   record, and every restriction that applies to the record applies to its payload
   (ARSIA-State.md §7.4). It MUST verify the two authorisations before it shows anything
   about the payload: that the record exists, that the payload is kept, unavailable,
   erased or lost, or that its message is an earlier one (Messages accepted before the
   adoption, below).
3. **Verification by the receiver.** The payload is given with its record, whole, as the
   audit trail serves it, and with the name of the member that verifies it, `payload_hash`
   or `plaintext_hash`. The receiver verifies the payload with what it is given, without
   relying on the agent. The agent MUST verify the payload against the record before it
   gives it, and MUST NOT give as recovered a payload that does not verify.
4. **Confidentiality and residency.** The payload MUST be given only to the authorised
   party and MUST be protected while it is given. A recovery grants no exception to the
   residency restriction of the message.
5. **Outcomes.** A recovery ends in one of four outcomes, and the procedure MUST NOT
   present one as another:

   | Outcome     | When |
   |-------------|------|
   | Recovered   | The payload is given, and it verifies against the record. |
   | Refused     | The party is not authorised to recover payloads, or may not read the record. The answer is the same when no record has that `record_id`, and whatever became of the payload: it shows nothing of the record or of its payload. |
   | Unavailable | The payload is kept and cannot be given for the moment. The condition is temporary, and a later recovery gives the payload. |
   | Erased      | The payload was erased under a determination of the operator (Erasure, below). |

   Only a party that has the two authorisations receives an outcome other than Refused.

A payload is lost when the agent can recover it in no form that verifies against the
record, and there is no such determination: the agent has not met this section. Before it
states a loss, the agent tries every form in which it holds the payload: a copy that does
not verify does not make the payload lost while another form verifies. To an authorised
party the agent MUST state the loss as a loss. It MUST NOT present it as an erasure, nor as
unavailable once the loss is known: a loss that the agent has established stays a loss
while what it keeps cannot be given. The loss of a key that protects a stored payload is
the loss of the payload only when the agent has no other way to recover the payload and to
verify it against the record.

**Erasure.** The agent MUST NOT erase a documented payload while this section requires it,
unless the operator has determined, with its reasons, that the erasure proceeds under the
obligations that apply to it (ARSIA-State.md §5.3.2). The protocol does not decide that
conflict and does not verify the determination. A payload is erased when the agent can no
longer recover it in any form that it holds, the message that §6.1.2 requires it to retain
included. While the agent retains that message and can recover the payload from it, the
payload is not erased, whatever copy was removed, and its recovery ends as Recovered. This
section removes no obligation of §6.1.2: where that section requires a message to be
retained, the determination has to cover that retention too.

A determination erases a payload that the agent holds. It changes nothing of a payload that
the agent does not hold when the erasure would be made: a payload that was lost stays lost,
whether or not the agent had stated the loss before, and an earlier message of which only
the hash was kept stays one (Messages accepted before the adoption, below). The evidence of
an erasure is fixed when the payload is erased: an erasure that is asked again for the same
payload erases nothing, and leaves the instant, the reason and the reference of that
evidence as they are.

When a payload is erased under such a determination:

- the record, its `payload_hash`, its `plaintext_hash` and its stored chain value MUST NOT
  be changed (ARSIA-State.md §7.2), and this specification defines no record of the
  erasure. A verifier still computes the chain value again in order to compare it, as for
  any record;
- the agent MUST keep evidence of the determination — the `record_id`s whose payload was
  erased, the instant of the erasure, its reason, and a reference by which the documented
  determination can be retrieved — for at least as long as it retains any of those
  records. The evidence is of the payload of the message: a record that the agent writes
  afterwards for the same message is added to it;
- a recovery of that payload by an authorised party ends as Erased, and gives the instant,
  the reason and the reference for the record that was asked for. It names no other record
  of that evidence.

**Messages accepted before the adoption.** The *adoption* of this section by an agent is
the moment from which the agent keeps, as this section requires, the payload of every
AssetTransferRequest and AssetTransferReversal that it accepts. It is a reference of its
own, which the operator keeps. It is not the migration of ARSIA-State.md §7.1, which
concerns the members of the records: the two can be different moments, a record written
after the migration can document a message accepted before the adoption, and
`migration_chain_seq`, `migration_record_ids` and `former_records` (ARSIA-State.md §7.4)
say nothing of the adoption. This specification defines no member, endpoint or date for
it.

At the adoption the operator MUST fix its evidence, which does not change afterwards: for
each chain (ARSIA-State.md §7.2), the `chain_seq` that its last entry had at that moment;
for the records of this section without chain fields, the list of their `record_id`s; and,
for each message that a record of this section up to that moment documents, what
identifies the message and whether the agent then held its whole payload. When the
adoption and the migration are the same moment, the evidence of the migration gives the
positions and the list. An *earlier message* is a message that this evidence names. The
operator MUST keep the evidence for as long as the agent retains a record that documents
an earlier message: the deletion of the record up to the adoption (ARSIA-State.md §7.3)
does not make its message a later one. Whether a message is an earlier one follows from
that evidence, and MUST NOT be concluded from the members of a record, the absence of
`plaintext_hash` included. The evidence is the operator's: it adds no member to a record,
to a tombstone or to a response of the audit trail.

This section applies whole to every other message, whatever the transfer that it concerns.
An AssetTransferReversal that the agent accepts after its adoption is kept as this section
requires, also when the transfer that it reverses is earlier. So is a message that the
agent had accepted at its adoption and that no record of this section documented yet.

An operation can begin before the adoption and have records after it: a later stage of a
transfer, or the timeout of an escrow, whose record documents the request that created the
escrow (§4.3). Those records document an earlier message. What the evidence states of an
earlier message holds for every record of it, wherever that record is written:

- **Payload held.** When the agent holds the whole payload of an earlier message at its
  adoption, it MUST keep it from then on as this section requires. From then on that
  payload is under this section like any other. When the agent loses it afterwards it is
  lost, and the agent MUST NOT answer that only the hash was kept.
- **Hash only.** When the agent kept only the hash of an earlier message, and that was then
  allowed for the message, a recovery of its payload by an authorised party ends in none
  of the four outcomes. The procedure states that the message is an earlier one of which
  only the hash was kept. The evidence that shows it is that of the adoption and the
  record up to it that documented the message: the operator holds it, and the procedure
  gives of it only what the party may read. Keeping only the hash was allowed for a
  request, and for a reversal only when §6.1 did not apply to its transfer, because §6.1.2
  already required the message of a reversal to be retained. A payload that is missing
  where that was not allowed is lost. A record that the agent writes later for such a
  message is the one record of an encrypted message to which the requirement of
  `plaintext_hash` does not apply: the agent has no payload to hash.
- **Payload that its record does not verify.** When the agent keeps the payload of an
  earlier message that was encrypted, and the record that is asked for has no
  `plaintext_hash`, which ARSIA-Core.md §5.3.1 did not require, that record cannot verify
  the payload. The procedure MUST NOT present that payload as Recovered: it gives it, if
  at all, with the statement that the record does not verify it.

*Hash only* and *Payload that its record does not verify* are the two historical
treatments, and the only exceptions to the four outcomes. The agent MUST NOT change the
record of an earlier message: it does not add `plaintext_hash` to it, and does not replace
its stored chain value (ARSIA-State.md §7.2).

### 6.2 DORA Incident Reporting Hooks

The Digital Operational Resilience Act (DORA, Regulation 2022/2554/EU) requires
financial entities to establish and implement an ICT-related incident management process
(Article 17) and to report major ICT-related incidents to competent authorities
(Article 19). When a financial operation fails due to an infrastructure issue (as
opposed to a business logic issue), ARSIA agents MUST generate a structured incident
event that can be routed to the entity's DORA reporting system.

#### 6.2.1 Infrastructure vs. Business Logic Failures

Not all transfer failures trigger DORA incident reporting. The distinction is between
infrastructure failures (which indicate ICT-related incidents) and business logic
failures (which indicate normal operational outcomes).

**Infrastructure failures** — trigger DORA incident event:

| Failure Type           | Description                                                     | `incident_type` Value     |
|------------------------|-----------------------------------------------------------------|---------------------------|
| Provider timeout       | The payment provider did not respond within the timeout period. | `"provider_unavailable"`  |
| Network error          | TCP/TLS connection to the provider or broker failed.            | `"network_failure"`       |
| Database failure       | The agent's local database (audit trail, state) is unavailable. | `"database_failure"`      |
| Broker relay failure   | A Compliance Broker failed to relay the message.                | `"broker_failure"`        |
| TLS handshake failure  | TLS negotiation failed — certificate expired, revoked, or untrusted. | `"tls_failure"`      |
| Unknown infrastructure | An infrastructure failure that does not match the above types.  | `"unknown"`               |

**Business logic failures** — do NOT trigger DORA incident event:

| Failure Type            | Description                                                   |
|-------------------------|---------------------------------------------------------------|
| Insufficient funds      | The payer's account does not have sufficient balance.          |
| Invalid account         | The payee's account is invalid, closed, or unreachable.       |
| Compliance rejection    | The transfer was rejected by a compliance check.              |
| Amount limit exceeded   | The transfer amount exceeds a configured limit.               |
| Duplicate rejection     | The transfer was rejected as a duplicate (idempotency).       |
| Validation failure      | The request payload failed validation.                        |
| Authorization failure   | The requesting agent lacks the required capabilities.         |

The receiving agent MUST classify each failure as infrastructure or business logic and
MUST only generate DORA incident events for infrastructure failures.

#### 6.2.2 ICT Incident Candidate Event Format

When an infrastructure (ICT) failure occurs during a financial operation and meets
the agent's incident-candidate criteria — the failure persists after the configured
retries (ARSIA-Core.md §11.3), or affects multiple operations, or the operator's
incident policy so directs — the agent MUST generate an **ICT incident candidate**
event with the structure below. The event name is deliberately NOT "DORA incident":
the event records a candidate for the operator's DORA incident-management process;
whether it constitutes a reportable DORA incident (major/significant classification,
notification duties) is the operator's compliance function's determination (§6.2.4),
never the protocol's. A single transient provider timeout that succeeds on retry is
NOT, by itself, an incident candidate unless the operator's policy says so.

**Envelope configuration:**

| Field    | Value                                                                    |
|----------|--------------------------------------------------------------------------|
| `intent` | `"event"`                                                                |
| `to`     | The operator's DORA reporting agent (implementation-defined)             |

**Payload type:** `"arsiaprotocol.ict/incident"`

**Payload version:** `"1.0"`

**Payload data fields:**

##### `incident_type`

- **Type:** string
- **REQUIRED.**
- **Allowed values:** `"provider_unavailable"`, `"network_failure"`,
  `"database_failure"`, `"broker_failure"`, `"tls_failure"`, `"unknown"`
- **Constraints:** Classifies the nature of the ICT-related incident in support of
  DORA Article 18(1), which provides: "Financial entities shall classify ICT-related
  incidents and shall determine their impact based on the following criteria". The
  criteria are the number and/or relevance of clients or financial counterparts
  affected, the duration, the geographical spread, the data losses, the criticality of
  the services affected, and the economic impact.

##### `affected_service`

- **Type:** string
- **Format:** Agent identifier (ARSIA-Core.md §3).
- **REQUIRED.**
- **Constraints:** The agent-id of the component that failed. For provider timeouts,
  this is the payment provider's agent-id. For database failures, this is the agent's
  own agent-id. For broker failures, this is the Compliance Broker's agent-id.

##### `started_at`

- **Type:** string
- **Format:** RFC 3339 date-time with mandatory millisecond precision and UTC timezone
  designator.
- **REQUIRED.**
- **Constraints:** When the incident was first detected — typically the timestamp of
  the first failed operation.

##### `resolved_at`

- **Type:** string or null
- **Format:** RFC 3339 date-time with mandatory millisecond precision and UTC timezone
  designator.
- **OPTIONAL.**
- **Constraints:** When the incident was resolved. Absent or `null` if the incident is
  ongoing at the time the event is generated. A subsequent DORA incident event with the same
  `original_payment_reference` and a non-null `resolved_at` SHOULD be sent when the
  incident is resolved.

##### `estimated_impact`

- **Type:** string
- **REQUIRED.**
- **Maximum length:** 512 characters.
- **Constraints:** A human-readable description of the estimated impact of the incident.
  This description SHOULD include:
  - The number of affected transfers (if known).
  - The estimated financial impact (if known).
  - The services affected.
  - The geographic scope (if relevant).

  Examples:
  - `"SEPA Credit Transfer endpoint unreachable — 3 pending transfers affected, estimated EUR 15,000 delayed. Impact limited to EU payment processing."`
  - `"Local audit database unavailable — new transfers cannot be processed until database is restored. 0 transfers lost, all pending transfers preserved in message queue."`

##### `severity`

- **Type:** string
- **REQUIRED.**
- **Allowed values:** `"low"`, `"medium"`, `"high"`, `"critical"`
- **Constraints:** The severity classification of the incident. The mapping from
  incident characteristics to severity levels is implementation-defined, but the
  following RECOMMENDED guidelines apply:

  - **`"low"`**: Transient failure affecting a single transfer. The retry mechanism
    (ARSIA-Core.md §11.3) is expected to resolve the issue. No manual intervention
    required.
  - **`"medium"`**: Persistent failure affecting multiple transfers or a single
    high-value transfer. Manual investigation is required but no immediate escalation.
  - **`"high"`**: Sustained outage of a critical service (payment provider, database)
    affecting all transfers. Immediate manual intervention required.
  - **`"critical"`**: Total loss of payment processing capability. All financial
    operations are blocked. Immediate escalation to senior management and potential
    reporting to competent authority under DORA Article 19.

##### `original_payment_reference`

- **Type:** string
- **REQUIRED.**
- **Constraints:** The `payment_reference` of the transfer that triggered the incident
  detection. This field links the DORA incident event to the specific financial
  operation that was affected, enabling correlation between the DORA incident log and
  the MiFID II audit trail.

#### 6.2.3 DORA Incident Event Routing

DORA incident events MUST be routed to the operator's DORA reporting system. The
mechanism for this routing is implementation-defined. Common approaches include:

1. **Dedicated DORA reporting agent.** The operator deploys an agent
   (e.g., `agent:operator.dora-reporter`) that receives DORA incident events and
   translates them into the format required by the relevant competent authority.

2. **Compliance broker enrichment.** A Compliance Broker intercepts DORA incident
   events during message relay and forwards them to the operator's incident management
   system.

3. **Audit trail query.** DORA incident events are stored in the audit trail with
   `event_type: "ict_incident"` and can be queried by compliance officers and
   regulators through the audit trail query interface.

Regardless of the routing mechanism, the agent generating the DORA incident event MUST
also log the event in its local audit trail with `event_type: "ict_incident"`. That
record MUST carry the incident fields of the event's `payload.data` with the same
values, and `resolved_at` MUST be present in the record exactly when it is present in
the event (ARSIA-State.md §7.1).

#### 6.2.4 DORA Reporting Obligations

DORA Article 19 requires financial entities to report major ICT-related incidents to the
relevant competent authority. The criteria for classifying an incident as "major" are
defined in DORA Article 18 and the associated Regulatory Technical Standards (RTS)
adopted by the European Supervisory Authorities (ESAs).

ARSIA does not classify incidents as "major" or "minor" — this classification is the
responsibility of the operator's DORA compliance function. ARSIA provides the structured
incident event data that feeds into the operator's incident classification process. The
`severity` field (§6.2.2) provides a protocol-level severity hint, but the final
classification is an operational decision that depends on factors outside the protocol's
scope (number of affected clients, duration, economic impact, etc.).

#### 6.2.5 Complete DORA Incident Event Example

<!-- example: arsia-message.schema.json -->
```json
{
  "v": "2.0",
  "id": "a7b8c9d0-1234-4a12-9567-890123456789",
  "ts": "2026-03-24T14:30:35.789Z",
  "from": "agent:acme.transfer-processor",
  "to": "agent:acme.dora-reporter",
  "intent": "event",
  "security": {
    "alg": "EdDSA",
    "kid": "agent:acme.transfer-processor#key1",
    "sig": "..."
  },
  "payload": {
    "type": "arsiaprotocol.ict/incident",
    "version": "1.0",
    "data": {
      "incident_type": "provider_unavailable",
      "affected_service": "agent:europa.payments.sepa",
      "started_at": "2026-03-24T14:30:05.123Z",
      "resolved_at": null,
      "estimated_impact": "SEPA Credit Transfer endpoint unreachable — 1 pending transfer affected (EUR 1,500.00). Retry scheduled. No data loss.",
      "severity": "medium",
      "original_payment_reference": "acme-2026-00042"
    }
  }
}
```

### 6.3 PSD2 Strong Authentication

The revised Payment Services Directive (PSD2, Directive 2015/2366/EU), Article 97,
requires payment service providers to apply strong customer authentication (SCA) when
a payer initiates an electronic payment transaction. SCA requires that the authentication
is based on the use of two or more elements categorised as:

- **Knowledge:** Something only the user knows (e.g., password, PIN).
- **Possession:** Something only the user has (e.g., token, mobile device, private key).
- **Inherence:** Something the user is (e.g., fingerprint, facial recognition).

These elements MUST be independent — the breach of one does not compromise the others
— and MUST be designed to protect the confidentiality of the authentication data.

ARSIA provides two approaches whose technical controls can serve as SCA elements in an
operator's PSD2 design. The protocol does not, by itself, satisfy SCA (§5.1.2 —
statement subject to legal review): whether either approach satisfies SCA in a given
deployment is the payment service provider's legal determination. Implementations MUST
use one of these approaches for any financial capability with risk_level ≥ 7 (§5.1).

#### 6.3.1 Option A: Human Oversight Flow

The `pending_approval` → `approval_decision` flow (ARSIA-Actions.md §3, §5.2 of this
specification) provides two authentication factors:

**Factor 1 — Knowledge.** The approver's agent identity is known to the Authorization
Server. The AS authenticates the approver before issuing the access token (ARSIA-Core.md
§6.2). The specific authentication mechanism is implementation-defined, but it MUST
include at least one knowledge factor (password, PIN, passphrase, or equivalent). The
`from` field of the `approval_decision` message carries the authenticated identity. The
`sub` claim of the access token confirms it.

**Factor 2 — Possession.** The approver's Ed25519 private key is used to sign the
`approval_decision` message (ARSIA-Core.md §5.1). The signature proves that the
approver possesses the private key corresponding to the public key published in their
JWKS endpoint (ARSIA-Core.md §7.3). The private key is stored in a secure enclave,
HSM, or file system with appropriate access controls — the specific storage mechanism is
implementation-defined, but the key MUST NOT be extractable in plaintext.

**Applicability.** Option A is RECOMMENDED for human-in-the-loop flows where a natural
person reviews and approves each financial operation. This is the typical pattern for
MiFID II-regulated operations where the effective oversight set includes
`required_before_execution` (for example the `MIFID-II` default). Per-operation
approval is the profile's default, not a literal requirement of EU AI Act Article 14,
which requires oversight measures commensurate with the risks, level of autonomy and
context of use of a high-risk AI system (Article 14(3)) and enabling the assigned natural persons to decide not to use,
or to disregard, override or reverse, its output (Article 14(4)(d)).

**Limitations.** Option A does not provide an inherence factor. PSD2 Article 97(1)
requires "two or more" elements from the three categories — it does not require all
three. Two elements (knowledge + possession) can meet that structural requirement,
subject to the RTS conditions of §5.1.2 (payer authentication, element independence,
dynamic linking) — whether they do in a given deployment is a legal determination
(statement subject to legal review). Implementations MAY add biometric verification
(fingerprint, face recognition) in the approval user interface to provide a third
element, but this is not mandated by the ARSIA protocol.

#### 6.3.2 Option B: Multi-Factor Token with `cnf` Claim

For automated flows where human-in-the-loop approval is not practical (e.g., high-
frequency trading, automated billing at scale), ARSIA supports an alternative SCA
mechanism based on hardware-bound tokens.

**Mechanism.** The access token issued by the Authorization Server contains a `cnf`
(confirmation) claim per [RFC 7800] that references a hardware-bound key. The
hardware-bound key is stored in a FIDO2/WebAuthn authenticator, a hardware security
module (HSM), or a Trusted Platform Module (TPM).

**Factor 1 — Knowledge.** The Authorization Server authenticates the agent operator
using a knowledge factor (password, PIN) before issuing the token.

**Factor 2 — Possession.** The DPoP (Demonstrating Proof-of-Possession) mechanism
defined in ARSIA-Identity.md §3.3 proves that the presenter of the token possesses the
hardware-bound key referenced in the `cnf` claim. The DPoP proof is a signed JWT that
includes the HTTP method, the URL, a single-use `jti` and, when the receiver requires
one, a server-provided nonce (ARSIA-Identity.md §3.3), preventing proof replay.

**Token structure (informative):**

<!-- example: arsia-jwt-claims.schema.json -->
```json
{
  "iss": "https://as.acme.example.com",
  "sub": "agent:acme.auto-billing",
  "aud": "agent:acme.transfer-processor",
  "scope": "arsiaprotocol.assets.transfer.initiate",
  "cnf": {
    "jkt": "NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs"
  },
  "iat": 1711288200,
  "exp": 1711288500,
  "jti": "8d6f2a4c-3b1e-4c7a-9f05-2e7b1d9c4a63"
}
```

The `cnf.jkt` value is the JWK Thumbprint [RFC 7638] of the hardware-bound key. The
DPoP proof accompanying the token proves possession of the corresponding private key.

**Applicability.** Option B is RECOMMENDED for automated flows that require SCA but
cannot include human-in-the-loop approval for each transaction. Implementations using
Option B SHOULD implement transaction risk analysis (TRA) per Article 18 of Commission
Delegated Regulation (EU) 2018/389 (the regulatory technical standards mandated by
PSD2 Article 98) to determine when full SCA is required versus when TRA exemptions
apply.

**Limitations.** Option B requires hardware security infrastructure (FIDO2 authenticators,
HSMs, or TPMs). Implementations without hardware-bound keys MUST use Option A.

#### 6.3.3 SCA Exemptions

PSD2 and the associated Regulatory Technical Standards (Commission Delegated Regulation
(EU) 2018/389) define several exemptions from the SCA requirement. The following
exemptions are relevant to agent-assisted financial operations:

| Exemption                  | Condition                                          | Protocol Mapping                                    |
|----------------------------|----------------------------------------------------|-----------------------------------------------------|
| Low-value transactions     | Amount ≤ EUR 30 (cumulative ≤ EUR 100)             | risk_level < 7 → SCA not required                   |
| Trusted beneficiaries      | Payee is on the payer's trusted beneficiary list   | Implementation-defined trust list at the AS          |
| Recurring transactions     | Same amount, same payee, same frequency            | Idempotency key pattern + AS policy                  |
| Transaction risk analysis  | Low-risk based on TRA per RTS Art. 18              | Risk assessment at Step 2 of §5.2 returns < 7       |

When an SCA exemption applies, the transfer MAY proceed without the two-party
authorisation flow (§5.2). The exemption MUST be recorded in the audit trail with the
`human_oversight_status` set to `"not_required"` and the `exemption_reason` included in
the audit record's metadata.

---

## 7. Assets Conformance Tests

This section defines eleven conformance tests for the Assets primitive. Implementations
claiming conformance with this specification MUST pass all eleven tests.

Each test specifies a unique identifier, a human-readable description, preconditions,
the action to perform, and the expected result.

### Test ASSETS-01: Transfer Request → Receipt (Happy Path)

**Test ID:** `ASSETS-01`

**Description.** Verifies that a valid AssetTransferRequest for a currency transfer
produces a successful AssetTransferReceipt with all required fields.

**Preconditions:**

1. Agent A has the `arsiaprotocol.assets.transfer.initiate` capability in its access token.
2. Agent B is a transfer processing agent that accepts `arsiaprotocol.assets/transfer-request`
   payload type.
3. Agent B has a configured payment provider (or test stub) that succeeds.
4. The transfer does not require human oversight (risk_level < 7 for this test).

**Action:**

Agent A sends an AssetTransferRequest to Agent B with:

- `amount`: `"100.00"`
- `currency_or_unit`: `"EUR"`
- `asset_type`: `"currency"`
- `from_agent`: Agent A's agent-id
- `to_agent`: Agent C's agent-id (a valid payee)
- `payment_reference`: `"test-assets-01-001"` (unique)
- `description`: `"Conformance test ASSETS-01 — basic transfer"`
- `idempotency_key`: `"idem-assets-01-001"` (unique)

**Expected Result:**

1. Agent B responds with an AssetTransferReceipt (intent: `"response"`).
2. `correlation_id` equals Agent A's request `id`.
3. `payload.type` is `"arsiaprotocol.assets/transfer-receipt"`.
4. `payload.result.status` is `"completed"`.
5. `payload.result.payment_reference` is `"test-assets-01-001"`.
6. `payload.result.amount` is `"100.00"`.
7. `payload.result.currency_or_unit` is `"EUR"`.
8. `payload.result.initiated_at` is a valid RFC 3339 timestamp.
9. `payload.result.audit_id` is a valid UUID v4.
10. The message is signed (security.sig present and valid).
11. `payload.obligation_resolution` is present, beside `payload.result`, and is the
    resolution of the request (§3.2.1).

### Test ASSETS-02: Missing Idempotency Key Rejected

**Test ID:** `ASSETS-02`

**Description.** Verifies that an AssetTransferRequest without an idempotency key is
rejected with the appropriate error.

**Preconditions:**

1. Agent A has the `arsiaprotocol.assets.transfer.initiate` capability.
2. Agent B is a transfer processing agent.

**Action:**

Agent A sends an AssetTransferRequest to Agent B with all required fields EXCEPT the
`idempotency` object is absent from the envelope (no `idempotency.key`). The
`idempotency_key` field in `payload.args` is also absent.

**Expected Result:**

1. Agent B responds with an error message (intent: `"error"`).
2. `payload.error.code` is `"invalid_request"`.
3. `payload.error.description` contains a reference to the missing idempotency key
   (e.g., `"idempotency_key is required for asset transfer requests"`).
4. No transfer is initiated.
5. No audit record is generated for a successful transfer (an audit record for the
   rejected request MAY be generated).

### Test ASSETS-03: Duplicate Request Returns Original Receipt

**Test ID:** `ASSETS-03`

**Description.** Verifies that a duplicate AssetTransferRequest (same idempotency key)
returns the original receipt without re-executing the transfer.

**Preconditions:**

1. Agent A has the `arsiaprotocol.assets.transfer.initiate` capability.
2. Agent B is a transfer processing agent.
3. Agent A has previously sent an AssetTransferRequest with
   `idempotency_key: "idem-assets-03-001"` and received a successful
   AssetTransferReceipt.

**Action:**

Agent A resends the exact same AssetTransferRequest with
`idempotency_key: "idem-assets-03-001"` (same sender, same recipient, same
payload type, same key).

**Expected Result:**

1. Agent B responds with the SAME AssetTransferReceipt as the first request.
2. `payload.result.audit_id` matches the audit_id from the first response.
3. `payload.result.status` matches the status from the first response.
4. `payload.result.payment_reference` matches the first response.
5. The transfer is NOT executed again — the provider is NOT called a second time.
6. The response MUST be the envelope that Agent B stored when it answered the first
   request, exactly (ARSIA-Core.md §10.3): its `id`, its `ts` and its signature are
   those of the first response.
7. Its `payload.result` and its `payload.obligation_resolution` MUST be identical to
   those of the first response.

### Test ASSETS-04: Escrow Create → Trigger Release → Completed

**Test ID:** `ASSETS-04`

**Description.** Verifies the complete escrow lifecycle: creation, release trigger, and
completion.

**Preconditions:**

1. Agent A has `arsiaprotocol.assets.transfer.initiate` and `arsiaprotocol.assets.escrow.create`
   capabilities.
2. Agent B is a transfer processing agent that supports escrow.
3. Agent D (the release agent) has the `arsiaprotocol.assets.escrow.release` capability.
4. The `release_trigger` is `"com.example.delivery/confirmed"`.
5. The `release_agent` is Agent D's agent-id.
6. `timeout_at` is set to 60 seconds from now (sufficient time for the test).
7. The payment provider of Agent B (or its test stub) states the instant of the settlement
   when it confirms the release.

**Action:**

Phase 1: Agent A sends an AssetTransferRequest with `escrow_conditions`:

<!-- example: arsia-escrow-conditions.schema.json -->
```json
{
  "release_condition": "Test delivery confirmed",
  "release_trigger": "com.example.delivery/confirmed",
  "release_agent": "agent:test.release-agent",
  "timeout_at": "2026-03-24T15:01:00.000Z"
}
```

Phase 2: Agent B responds with AssetTransferReceipt with `status: "escrowed"`.

Phase 3: Agent D sends a message to Agent B with
`payload.type: "com.example.delivery/confirmed"` and the `payment_reference` in its
payload.

**Expected Result:**

Phase 1-2:
1. Agent B responds with `payload.result.status` = `"escrowed"`.
2. `payload.result.audit_id` is a valid UUID v4.
3. An escrow creation audit event is generated with `sub_type: "escrow_created"`.

Phase 3:
4. Agent B generates a new AssetTransferReceipt with `status: "completed"`. It is a
   subsequent receipt, delivered as a new `request` (§3.2.1): its fields are in
   `payload.args`.
5. `payload.args.settled_at` is the instant that the provider stated (precondition 7),
   a valid RFC 3339 timestamp. With a provider that does not state it, the field is absent
   (§3.2.1 `settled_at`).
6. An escrow release audit event is generated with `sub_type: "escrow_released"`.
7. The `original_audit_id` in the release audit event matches the creation `audit_id`.
8. Agent B answers Agent D with a `response` whose `payload.type` is
   `"com.example.delivery/confirmed"`, with the resolution of the release in
   `payload.obligation_resolution`. That response is not the receipt.
9. The receipt of item 4 is addressed to Agent A, and its `payload.obligation_resolution`
   is the resolution of the AssetTransferRequest, not that of the release (§4.2).

### Test ASSETS-05: Escrow Timeout → Funds Returned

**Test ID:** `ASSETS-05`

**Description.** Verifies that an escrow that is not released before the timeout
deadline results in automatic return of funds to the sender.

**Preconditions:**

1. Agent A has `arsiaprotocol.assets.transfer.initiate` and `arsiaprotocol.assets.escrow.create`
   capabilities.
2. Agent B is a transfer processing agent that supports escrow.
3. `timeout_at` is set to 5 seconds from now.

**Action:**

Phase 1: Agent A sends an AssetTransferRequest with `escrow_conditions` where
`timeout_at` is 5 seconds from now. No `arbitration_agent` is specified.

Phase 2: No release trigger message is sent. The test waits for the timeout to elapse.

**Expected Result:**

1. Agent B initially responds with `payload.result.status` = `"escrowed"`.
2. The timeout check executes within 60 seconds of `timeout_at` (§4.2.2). No message
   for the escrow is pending in this test, so Agent B starts the return; once the
   provider has confirmed it:
   - Agent B generates a new AssetTransferReceipt. It is a subsequent receipt, delivered
     as a new `request` (§3.2.1): its fields are in `payload.args`.
   - `payload.args.status` is `"failed"`.
   - `payload.args.failure_reason` is `"Escrow timeout — funds returned to sender"`.
   - `payload.obligation_resolution` is the resolution of the AssetTransferRequest.
   - Agent B sends no other message for the timeout: it answers no request (§4.2).
3. An escrow timeout audit event is generated with `sub_type: "escrow_returned"`.
4. The funds are returned to `from_agent` (verified through the provider or audit
   trail).

### Test ASSETS-06: Human Oversight Required for High-Risk Financial Action

**Test ID:** `ASSETS-06`

**Description.** Verifies that a financial action with risk_level ≥ 7 triggers the
human oversight flow (pending_approval) rather than immediate execution.

**Preconditions:**

1. Agent A has the `arsiaprotocol.assets.transfer.initiate` capability.
2. Agent B is a transfer processing agent with an ActionDescriptor for
   `arsiaprotocol.assets/transfer-request` that has `risk_level: 9` and
   `human_oversight_required: true`.
3. No approval_decision is sent during the test.

**Action:**

Agent A sends an AssetTransferRequest to Agent B with:

- `amount`: `"50000.00"`
- `currency_or_unit`: `"EUR"`
- `asset_type`: `"currency"`
- Valid `payment_reference` and `idempotency_key`.

**Expected Result:**

1. Agent B responds with intent `"pending_approval"` (NOT `"response"`).
2. `correlation_id` equals Agent A's request `id`, and `root_request_id` equals the
   same request `id` (ARSIA-Core.md §4.2.4).
3. `payload.type` is `"arsiaprotocol.oversight/pending"`.
4. The payload uses `payload.args` with the canonical field set of
   ARSIA-Actions.md §3.2: `payload.args.action_id` is
   `"arsiaprotocol.assets/transfer-request"`, `payload.args.original_request_id`
   equals the request `id`, `payload.args.approval_deadline` is present,
   `payload.args.approver_capability` is `"arsiaprotocol.oversight.approve"`.
5. `payload.args.risk_level` is `9`.
6. `payload.args.context` contains a human-readable description of the transfer.
7. No transfer is executed — the payment provider is NOT called.
8. `expires_at` is present and is a valid RFC 3339 timestamp in the future.
9. After `expires_at` passes with no `approval_decision`: the processor responds with
   an `error` (`forbidden`, `details.oversight_decision: "expired"`,
   ARSIA-Actions.md §3.4 Path 3), records `human_oversight_status: "expired"` in the
   MiFID audit record and issues no AssetTransferReceipt (no execution).
10. `payload.obligation_resolution` of the `pending_approval` records the
    `action-descriptor` and `risk-assessment` sources.

### Test ASSETS-07: MiFID II Audit Record Retention

**Test ID:** `ASSETS-07`

**Description.** Verifies that a completed transfer under the MIFID-II compliance
profile generates an audit record with all required MiFID II fields and that the record
is retained and queryable.

**Preconditions:**

1. Agent A sends an AssetTransferRequest with `compliance.profile: "MIFID-II"`.
2. The transfer completes successfully (status: `"completed"`).
3. At least 1 day has elapsed since the transfer (simulated or actual).

**Action:**

1. Query the audit trail for the `payment_reference` of the completed transfer
   (ARSIA-State.md §7.4), with a token that grants `arsiaprotocol.assets.audit.read`.
2. Repeat the query with each of the other query fields of §6.1.4, with values of the
   transfer.

**Expected Result:**

1. The audit record of the completed stage is present and retrievable, and its `record_id` is the
   `audit_id` of the receipt.
2. The audit record contains every member that §6.1.1 requires for the stage:
   - `record_id` (UUID v4)
   - `message_id` (matches the request's `id`)
   - `from_agent`, `to_agent` (those of the request's envelope)
   - `payer_agent`, `payee_agent`
   - `amount`, `actual_amount`, `currency_or_unit`, `asset_type`
   - `payment_reference`
   - `initiated_at`; `settled_at` when the receipt has it
   - `transfer_status` = `"completed"`
   - `compliance_profile_resolved` = `"MIFID-II"`
   - `payload_hash` (the hash of the payload of the request as ARSIA-State.md §7.1
     defines it: of its canonical form, or of the JWE string when the request was
     encrypted)
   - `plaintext_hash` (the hash of the canonical form of the decrypted payload) when the
     request was encrypted (§6.1.5); absent otherwise
   - `human_oversight_status`
   - `processed_at`
3. The effective retention satisfies the `"P1827D"` profile floor (ARSIA-State.md §6.3) per ARSIA-Core.md §4.3.6.4.1.
4. Each query of step 2 returns the record.

### Test ASSETS-08: DORA Incident Event on Infrastructure Failure

**Test ID:** `ASSETS-08`

**Description.** Verifies that an infrastructure failure of the payment provider is
answered by what the agent knows of the transfer — an `error` when nothing was
submitted, a `"pending"` receipt when the outcome is undetermined, never a `"failed"`
receipt (§3.2.1) — and that an ICT incident candidate event is generated exactly when
the failure meets the agent's incident-candidate criteria (§6.2.2).

**Preconditions:**

1. Agent A has the `arsiaprotocol.assets.transfer.initiate` capability.
2. Agent B is a transfer processing agent, configured with a DORA reporting agent
   (`agent:test.dora-reporter`).
3. Agent B's incident-candidate criteria (§6.2.2) are configured so that a failure of
   the provider that persists after the configured retries (ARSIA-Core.md §11.3) is a
   candidate, and a failure that succeeds on retry is not.
4. The payment provider is configured to simulate, in each case below, the failure
   that the case names.

**Action.** In each case, Agent A sends an AssetTransferRequest to Agent B with a valid
currency transfer, with a new `payment_reference` and `idempotency.key`.

**Expected Result:**

1. *Unreachable before submission.* The provider refuses every connection, through the
   configured retries, and no request reaches it. Agent B responds with an `error`
   with code `service_unavailable` and sends no receipt. Its audit record of the
   transfer has the stage "Refused with an `error`" (§6.1.1). The failure is a network
   failure (§6.2.1) that meets the criteria: Agent B generates an ICT incident candidate
   event with `payload.data.incident_type` `"network_failure"`.
2. *Undetermined after submission.* The request reaches the provider, which does not
   answer within the timeout on any retry of the same operation. Agent B responds with
   an AssetTransferReceipt with `status` `"pending"` (§3.2.1, Undetermined outcome),
   whose `initiated_at` is the instant at which it submitted the transfer, and sends no
   `"failed"` receipt. A repetition of the request with the same `idempotency.key`
   receives `conflict` and is not submitted again. The failure is a provider timeout
   (§6.2.1) that meets the criteria: Agent B generates an ICT incident candidate event
   with `payload.data.incident_type` `"provider_unavailable"`. When the provider then
   confirms the outcome, Agent B delivers the receipt that reports it.
3. *Transient.* The provider does not answer the first attempt and confirms the
   execution when Agent B reconciles the same operation, within the configured
   retries. Agent B sends the `"completed"` receipt and generates no ICT incident
   candidate event.

In cases 1 and 2 the event (intent `"event"`) has:

- `payload.type`: `"arsiaprotocol.ict/incident"`
- `payload.data.affected_service`: The payment provider's agent-id.
- `payload.data.started_at`: A valid RFC 3339 timestamp.
- `payload.data.severity`: A valid severity value (`"low"`, `"medium"`, `"high"`, or
  `"critical"`).
- `payload.data.original_payment_reference`: Matches the transfer's `payment_reference`.

It is routed to the configured DORA reporting agent and logged in the audit trail with
`event_type: "ict_incident"`.

### Test ASSETS-09: Subsequent Receipt Retrieved from the Status URL

**Test ID:** `ASSETS-09`

**Description.** Verifies that a subsequent receipt that could not be delivered is obtained
from the status URL with the same guarantees in both forms of ARSIA-Core.md §8.1.

**Preconditions:**

1. Agent A has the `arsiaprotocol.assets.transfer.initiate` capability.
2. Agent B is a transfer processing agent whose provider settles the transfer later.
3. Agent A's inbox is unavailable while Agent B tries to deliver the subsequent receipt.

**Action:**

Agent A sends an AssetTransferRequest to Agent B. After Agent B has exhausted its delivery
retries and the `expires_at` of the subsequent receipt has passed, Agent A polls the status
URL of the original response.

**Expected Result:**

1. Agent B answers the request with HTTP 202, `Location` and a `"pending"` receipt.
2. The status endpoint answers HTTP 202 until the transfer settles, and then returns the
   subsequent receipt, in the envelope form or through `result_url`.
3. Agent A verifies the signature, `payload.args.original_request_id`,
   `payment_reference`, the key and the capability of the receipt, and accepts it
   although its `expires_at` has passed. It finds in `payload.obligation_resolution` the
   resolution of its request.
4. If Agent B later delivers the same receipt, Agent A does not apply its transition again.

### Test ASSETS-10: Stages and Queries of a Financial Transfer

**Test ID:** `ASSETS-10`

**Description.** Verifies that each stage of a transfer to which §6.1 applies has its own
immutable audit record, with the members of that stage alone, and that the filters of
§6.1.4 select those records.

**Preconditions:**

1. The payer's IdentityRecord declares `regulated_entity` with `regulated: true`.
2. Agent A sends five AssetTransferRequests in EUR, with a `compliance` field that
   declares no profile: T1, whose receipt is `"pending"` and later `"completed"` with a
   lower `amount`; T2, which an approver denies; T3, whose approval expires; T4, which has
   `escrow_conditions` and is released; and T5, which an approver approves and the
   processor then refuses with an `error`.
3. T1 is then reversed in part. A second reversal of T1, for more than the rest, is
   refused with an `error`.
4. The `"completed"` receipt of T1 is delivered again.

**Action:**

1. Retrieve the records of each transfer by `payment_reference`.
2. Query by `transfer_status=pending`; by `payer_agent_prefix` with the organisation of
   the payer; by `currency_or_unit=EUR` with `amount_min` and `amount_max` equal to the
   amount of T1; and by `amount_min` without `currency_or_unit`.

**Expected Result:**

1. T1 has a `"pending"` record, a `"completed"` record and two reversal records, and no
   other. The second keeps the requested `amount`, has the lower `actual_amount`, and
   references the first in `original_audit_id`; both reversal records reference the
   second. The record of the refused reversal has `error_message_id` and no member of an
   execution. The `audit_id` of each receipt is the `record_id` of its own record, and the
   receipt delivered again has the same one.
2. The record of T2 has `human_oversight_status` `"denied"` and `approver_id`, and that of
   T3 has `"expired"` and no `approver_id`. The record of T5 has `"approved"` and, in
   `error_message_id`, the `id` of the `error`. None of them has `transfer_status`,
   `initiated_at` or another member of an execution.
3. T4 has a creation record with `"escrowed"` and a release record with `"completed"`,
   which references the first.
4. No record has the `MIFID-II` profile, and the `retained_until` of each one is not
   earlier than its `processed_at` plus `P1827D`.
5. `transfer_status=pending` returns the first record of T1, although the transfer was
   completed. The prefix returns the records of the payer and of no organisation whose
   name only begins in the same way. The range of amounts returns the records of T1 with
   that `amount`. The query without a currency receives HTTP 400.

### Test ASSETS-11: Payload of the Documented Messages

**Test ID:** `ASSETS-11`

**Description.** Verifies that the payload of a request and of a reversal is recovered and
verified for as long as a record documents it (§6.1.5): with and without encryption, after
the keys of the messages were replaced and the agent was restarted, only by a party that
is authorised to recover payloads and to read the record, and with each outcome told apart
from the others.

**Preconditions:**

1. Agent B is a transfer processing agent at the Compliance conformance level: its records
   carry the chain fields (ARSIA-State.md §7.2). Its operator makes its recovery procedure
   available to the test (§6.1.5). The procedure is not an interface of this protocol: the
   test uses it as the operator provides it.
2. T1 is a completed transfer whose request has `description` and `metadata`. T3 is an
   escrow, created with a `release_condition`, that was returned at its timeout. R1 is a
   completed reversal of T1. T4 is a completed transfer of service units to which §6.1
   does not apply. The messages of T1, T3, R1 and T4 were not encrypted.
3. T2 is a completed transfer whose request was encrypted (ARSIA-Core.md §5.3). R2 is a
   completed reversal of T2, sent encrypted.
4. After all of them were processed, Agent B replaced its encryption key and no longer
   holds the earlier one, the senders replaced their signing keys, and Agent B was
   restarted.
5. Party P is authorised to recover payloads and to read every record of the test. Party Q
   has a token that grants `arsiaprotocol.assets.audit.read`, and is not authorised to
   recover payloads. Party S is authorised to recover payloads, and policy restricts it to
   the records whose `processed_at` is earlier than the timeout of T3 (ARSIA-State.md
   §7.4): it may read the creation record of T3 and not its timeout record.
6. The records of T4 are in a chain C. Party V has unrestricted general access
   (ARSIA-State.md §7.4) and holds the head of C, obtained after T4 was completed.
7. The operator can make the stored payloads unavailable for a time. It can erase the
   payload of T4 under a determination (§6.1.5), so that Agent B holds it in no form.

**Action:**

1. P recovers the payload of the completed record of T1 and of T2, of the creation record
   and of the timeout record of T3, of the records of R1 and R2, and of the completed
   record of T4.
2. Q asks for the payload of the completed record of T1. S asks for the payload of the
   creation record of T3, of its timeout record, and of a `record_id` that no record has.
3. The stored payloads are made unavailable, and P asks for the payload of T1. They are
   made available again, and P asks again.
4. V retrieves C whole and verifies it (ARSIA-State.md §7.2, §7.4). The operator erases
   the payload of T4 under a determination. P asks for the payload of T4, and V retrieves
   and verifies C again.

**Expected Result:**

1. Each recovery of step 1 gives the whole payload, with its record: `description` and
   `metadata` in T1, `release_condition` in T3, `reversal_reason` in R1 and R2. For T1,
   T3, R1 and T4, the SHA-256 of the RFC 8785 form of the payload is the `payload_hash` of
   the record, which has no `plaintext_hash`. For T2 and R2 it is the `plaintext_hash` of
   the record, and the `payload_hash` of the record is the SHA-256 of the JWE string of
   the message. The two records of T3 give the same payload.
2. Q is refused, without a payload. S receives the payload by the creation record of T3,
   and nothing in that answer shows that another record documents the same message. The
   two other requests of S are refused in the same way as that of Q: no answer shows
   whether the record exists or what became of its payload. No query of the audit trail
   endpoint returns a payload, whatever the token.
3. The first request of step 3 ends as Unavailable, not as Erased, and the second gives
   the payload.
4. The request of P in step 4 ends as Erased, with the instant, the reason and the
   reference of the determination. The records of T4 are the same in the two retrievals of
   C, member by member, and C verifies both times against the head that V held: the
   erasure changed no record and no stored chain value.

---

## 8. References

### 8.1 Normative References

**[ARSIA-Core]**
ARSIA Protocol — Core Specification, Draft-02. Arsia Labs, July 2026.
- §4: Message Envelope
- §10: Idempotency
- §11: Error Handling
- §3: Agent Identifier Format
- §5: Message Security
- §6: Authorization
- §6.6: Agent Identifier Resolution
- §7: Discovery
- §8.1: HTTP/2 (status URL and terminal envelope)
- §8.4: Outbound Requests
- §9: Routing and Brokers
- §4.3.6: Compliance Field Definition

**[ARSIA-Actions]**
ARSIA-Actions — Actions Primitive Specification, Draft-02. Arsia Labs, July 2026.
- §1: Capability Model
- §2: Action Registry (§2.2: Risk Level to EU AI Act Mapping)
- §3: Human Oversight Signaling (pending_approval / approval_decision)
- §4: Action Execution Semantics

**[ARSIA-Identity]**
ARSIA-Identity — Identity Primitive Specification, Draft-02. Arsia Labs, July 2026.
- §1.2: IdentityRecord
- §3.3: DPoP for Proof of Possession

**[ARSIA-State]**
ARSIA-State — State Extension Specification, Draft-02. Arsia Labs, July 2026.
- §6: Compliance Profiles
- §7: Audit Trail Format

**[RFC 2119]**
Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14,
RFC 2119, DOI 10.17487/RFC2119, March 1997.

**[RFC 8174]**
Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14,
RFC 8174, DOI 10.17487/RFC8174, May 2017.

**[RFC 3339]**
Klyne, G. and C. Newman, "Date and Time on the Internet: Timestamps", RFC 3339,
DOI 10.17487/RFC3339, July 2002.

**[RFC 9562]**
Davis, K., Peabody, B., and P. Leach, "Universally Unique IDentifiers (UUIDs)",
RFC 9562, DOI 10.17487/RFC9562, May 2024.

**[RFC 8785]**
Rundgren, A., Jordan, B., and S. Erdtman, "JSON Canonicalization Scheme (JCS)",
RFC 8785, DOI 10.17487/RFC8785, June 2020.

**[RFC 7800]**
Jones, M., Bradley, J., and H. Tschofenig, "Proof-of-Possession Key Semantics for
JSON Web Tokens (JWTs)", RFC 7800, DOI 10.17487/RFC7800, April 2016.

**[RFC 7638]**
Jones, M. and N. Sakimura, "JSON Web Key (JWK) Thumbprint", RFC 7638,
DOI 10.17487/RFC7638, September 2015.

**[ISO 4217]**
International Organization for Standardization, "Codes for the representation of
currencies", ISO 4217:2015.

### 8.2 Informative References

**[MiFID II]**
Directive 2014/65/EU of the European Parliament and of the Council of 15 May 2014 on
markets in financial instruments and amending Directive 2002/92/EC and Directive
2011/61/EU (recast). OJ L 173, 12.6.2014, p. 349–496.
- Article 16(6): Records of all services, activities and transactions.
- Article 16(7): Recording of telephone conversations and electronic communications
  (five years; up to seven on request).

**[MiFIR]**
Regulation (EU) No 600/2014 of the European Parliament and of the Council of 15 May
2014 on markets in financial instruments and amending Regulation (EU) No 648/2012.
OJ L 173, 12.6.2014, p. 84–148.
- Article 25(1): Obligation to maintain records — orders and transactions, five years.

**[MiFID II Delegated Regulation]**
Commission Delegated Regulation (EU) 2017/565 of 25 April 2016 supplementing Directive
2014/65/EU of the European Parliament and of the Council as regards organisational
requirements and operating conditions for investment firms and defined terms for the
purposes of that Directive. OJ L 87, 31.3.2017, p. 1–83.
- Article 72: Retention of records (medium and form; no period).
- Article 73: Record keeping of rights and obligations of the investment firm and the
  client.
- Article 74: Record of client orders and decisions to deal.
- Article 75: Record of transactions and order processing.
- Article 76: Recording of telephone conversations or electronic communications.

**[DORA]**
Regulation (EU) 2022/2554 of the European Parliament and of the Council of 14 December
2022 on digital operational resilience for the financial sector and amending Regulations
(EC) No 1060/2009, (EU) No 648/2012, (EU) No 600/2014, (EU) No 909/2014 and (EU)
2016/1011. OJ L 333, 27.12.2022, p. 1–79.
- Article 17: ICT-related incident management process.
- Article 18: Classification of ICT-related incidents.
- Article 19: Reporting of major ICT-related incidents.

**[PSD2]**
Directive (EU) 2015/2366 of the European Parliament and of the Council of 25 November
2015 on payment services in the internal market, amending Directives 2002/65/EC,
2009/110/EC and 2013/36/EU and Regulation (EU) No 1093/2010, and repealing Directive
2007/64/EC. OJ L 337, 23.12.2015, p. 35–127.
- Article 11: Authorisation of payment institutions.
- Article 97: Strong customer authentication.
- Article 98: Regulatory technical standards on authentication and communication.

**[PSD2 SCA RTS]**
Commission Delegated Regulation (EU) 2018/389 of 27 November 2017 supplementing
Directive (EU) 2015/2366 of the European Parliament and of the Council with regard to
regulatory technical standards for strong customer authentication and common and secure
open standards of communication. OJ L 69, 13.3.2018, p. 23–43.
- Article 18: Transaction risk analysis.

**[EMD2]**
Directive 2009/110/EC of the European Parliament and of the Council of 16 September 2009
on the taking up, pursuit and prudential supervision of the business of electronic money
institutions amending Directives 2005/60/EC and 2006/48/EC and repealing Directive
2000/46/EC. OJ L 267, 10.10.2009, p. 7–17.
- Article 2(2): Definition of electronic money.

**[MiCA]**
Regulation (EU) 2023/1114 of the European Parliament and of the Council of 31 May 2023
on markets in crypto-assets, and amending Regulations (EU) No 1093/2010 and (EU) No
1095/2010 and Directives 2013/36/EU and (EU) 2019/1937. OJ L 150, 9.6.2023, p. 40–205.

**[CSD Regulation]**
Regulation (EU) No 909/2014 of the European Parliament and of the Council of 23 July
2014 on improving securities settlement in the European Union and on central securities
depositories and amending Directives 98/26/EC and 2014/65/EU and Regulation (EU) No
236/2012. OJ L 257, 28.8.2014, p. 1–72.

**[Settlement Finality Directive]**
Directive 98/26/EC of the European Parliament and of the Council of 19 May 1998 on
settlement finality in payment and securities settlement systems. OJ L 166, 11.6.1998,
p. 45–50.

**[EU AI Act]**
Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024
laying down harmonised rules on artificial intelligence (Artificial Intelligence Act)
and amending Regulations (EC) No 300/2008, (EU) No 167/2013, (EU) No 168/2013, (EU)
2018/858, (EU) 2018/1139 and (EU) 2019/2144 and Directives 2000/14/EC, 2## 006/42/EC,
2009/48/EC, 2014/53/EU, 2014/68/EU and 2014/90/EU (Artificial Intelligence Act).
OJ L, 12.7.2024.
- Article 13: Transparency and provision of information to deployers.
- Article 14: Human oversight.

**[GDPR]**
Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016
on the protection of natural persons with regard to the processing of personal data and
on the free movement of such data, and repealing Directive 95/46/EC (General Data
Protection Regulation). OJ L 119, 4.5.2016, p. 1–88.

---

*This specification is part of the ARSIA Protocol suite. For the complete set of
specifications, see https://arsiaprotocol.org/spec.*

---
ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs](https://arsialabs.ai)
