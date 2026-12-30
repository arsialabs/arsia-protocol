<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
# ARSIA Protocol — Core Specification

**Protocol:** ARSIA Protocol
**Version:** 2.0
**Status:** Draft
**Authors:**
- Kirk Patrick (Arsia Labs) — kirk@arsialabs.ai
- Greici Savoldi (Arsia Labs) — greici@arsialabs.ai

**Draft-02**
**July 2026**
**Arsia Labs — arsiaprotocol.org**

---

## Abstract

ARSIA (Actions, Routing, State, Identity, Assets) is a protocol for secure,
compliant communication between autonomous AI agents. The protocol defines a
structured message envelope, cryptographic identity, capability-based authorization,
and extensible compliance semantics. ARSIA operates above transport protocols such as
the Model Context Protocol (MCP), Agent-to-Agent Protocol (A2A), HTTP, and gRPC, and
below the application layer where agent frameworks execute business logic. Its primary
differentiator is native European Union regulatory compliance — including the EU AI Act
(Regulation 2024/1689), the General Data Protection Regulation (GDPR, Regulation
2016/679), and the Markets in Financial Instruments Directive (MiFID II, Directive
2014/65/EU) — encoded as first-class protocol primitives rather than application-level
features.

---

## Status of This Memo

This document specifies Draft-02 of the ARSIA Protocol Core Specification. This
specification is a working draft published by Arsia Labs for review and comment by
the developer and standards community. This draft is not intended for production
deployment. Implementors should expect breaking changes between draft revisions.

The canonical location for this specification is:

    https://arsiaprotocol.org/spec/core/draft-02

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

The licensing terms of the specification, schemas, profiles and test vectors are stated in [LICENSE.md](../LICENSE.md). If a use requires rights in Arsia Labs materials beyond those already granted to you, obtain prior written authorization from Arsia Labs.

---

## Table of Contents

1. [Introduction](#1-introduction)
   1. [Motivation](#11-motivation)
   2. [Design Goals](#12-design-goals)
   3. [Protocol Stack Position](#13-protocol-stack-position)
2. [Conventions and Terminology](#2-conventions-and-terminology)
   1. [RFC 2119 Keywords](#21-rfc-2119-keywords)
   2. [Definitions](#22-definitions)
   3. [Regular Expression Patterns](#23-regular-expression-patterns)
3. [Agent Identifier Format](#3-agent-identifier-format)
   1. [ABNF Grammar](#31-abnf-grammar)
   2. [Examples](#32-examples)
   3. [Rules](#33-rules)
4. [Message Envelope](#4-message-envelope)
   1. [Required Fields](#41-required-fields)
   2. [Conditional Required Fields](#42-conditional-required-fields)
   3. [Optional Fields](#43-optional-fields)
      1. [`min_v`](#431-min_v--minimum-protocol-version)
      2. [`idempotency`](#432-idempotency--idempotency-configuration)
      3. [`context`](#433-context--distributed-context)
      4. [`payload`](#434-payload--message-payload)
      5. [`security`](#435-security--security-metadata)
      6. [`compliance`](#436-compliance--compliance-metadata)
         1. [`profile`](#4361-profile)
         2. [`data_residency`](#4362-data_residency)
         3. [`audit_required`](#4363-audit_required)
         4. [`retention`](#4364-retention)
         5. [`human_oversight`](#4365-human_oversight)
         6. [`explainability_required`](#4366-explainability_required)
         7. [`pii_involved`](#4367-pii_involved)
         8. [`legal_basis`](#4368-legal_basis)
         9. [`ai_system_classification`](#4369-ai_system_classification)
      7. [Field Inheritance and Defaults](#437-field-inheritance-and-defaults)
      8. [Compliance Field Validation Rules](#438-compliance-field-validation-rules)
   4. [Payload Structure](#44-payload-structure)
   5. [Message Size Limits](#45-message-size-limits)
5. [Message Security](#5-message-security)
   1. [Digital Signatures (EdDSA)](#51-digital-signatures-eddsa)
   2. [Signature Verification](#52-signature-verification)
   3. [Payload Encryption (Optional)](#53-payload-encryption-optional)
6. [Authorization](#6-authorization)
   1. [Access Token Structure](#61-access-token-structure)
   2. [Token Request (OAuth 2.0 Client Credentials)](#62-token-request-oauth-20-client-credentials)
   3. [Token Presentation](#63-token-presentation)
   4. [Capability Enforcement](#64-capability-enforcement)
   5. [Authorization Server Trust](#65-authorization-server-trust)
   6. [Agent Identifier Resolution](#66-agent-identifier-resolution)
   7. [Requests without an Envelope](#67-requests-without-an-envelope)
7. [Discovery](#7-discovery)
   1. [Discovery Endpoint](#71-discovery-endpoint)
   2. [Capability Discovery](#72-capability-discovery)
   3. [JWKS Endpoint](#73-jwks-endpoint)
   4. [Version Negotiation](#74-version-negotiation)
8. [Transport Bindings](#8-transport-bindings)
   1. [HTTP/2 (REQUIRED)](#81-http2-required)
   2. [WebSocket (OPTIONAL)](#82-websocket-optional)
   3. [Request/Response Timing](#83-requestresponse-timing)
   4. [Outbound Requests](#84-outbound-requests)
9. [Routing and Brokers](#9-routing-and-brokers)
   1. [Direct Routing](#91-direct-routing)
   2. [Brokered Routing](#92-brokered-routing)
   3. [Routing Topology](#93-routing-topology)
   4. [Topology Determination Procedure](#94-topology-determination-procedure)
10. [Idempotency](#10-idempotency)
    1. [Idempotency Key Semantics](#101-idempotency-key-semantics)
    2. [Server-Side Storage Requirements](#102-server-side-storage-requirements)
    3. [Duplicate Detection Behaviour](#103-duplicate-detection-behaviour)
    4. [Header vs. Envelope Precedence](#104-header-vs-envelope-precedence-http-transport)
11. [Error Handling](#11-error-handling)
    1. [Error Response Format](#111-error-response-format)
    2. [Standard Error Codes](#112-standard-error-codes)
    3. [Retry Policy](#113-retry-policy)
12. [Conformance Levels](#12-conformance-levels)
    1. [Core Conformance](#121-core-conformance)
    2. [Compliance Conformance](#122-compliance-conformance)
    3. [Full Conformance](#123-full-conformance)
    4. [Compliance Field Conformance Tests](#124-compliance-field-conformance-tests)
13. [Security Considerations](#13-security-considerations)
    1. [Threat Model](#131-threat-model)
    2. [Mitigations](#132-mitigations)
    3. [Privacy Considerations](#133-privacy-considerations)
14. [IANA Considerations](#14-iana-considerations)
    1. [Media Type Registration](#141-media-type-registration)
    2. [Well-Known URI Registration](#142-well-known-uri-registration)
15. [References](#15-references)
    1. [Normative References](#151-normative-references)
    2. [Informative References](#152-informative-references)
A. [Complete Message Examples](#appendix-a--complete-message-examples)
   1. [Minimal Request](#a1-minimal-request)
   2. [Full Request with Compliance Profile](#a2-full-request-with-eu-ai-act-high-risk-compliance-profile)
   3. [Error Response](#a3-error-response)
B. [ARSIA as a Compliance Layer for MCP and A2A](#appendix-b--arsia-as-a-compliance-layer-for-mcp-and-a2a)
   1. [ARSIA as a Compliance Layer for MCP](#b1-arsia-as-a-compliance-layer-for-mcp)
   2. [ARSIA as a Compliance Layer for A2A](#b2-arsia-as-a-compliance-layer-for-a2a)
---

## 1. Introduction

### 1.1 Motivation

The rapid deployment of autonomous AI agents in enterprise environments has exposed a
critical gap in existing agent communication protocols. Protocols such as the Model
Context Protocol (MCP) and the Agent-to-Agent Protocol (A2A) provide robust mechanisms
for agent discovery, capability invocation, and message transport. However, none of
these protocols address the regulatory requirements that govern the deployment of AI
systems within the European Union.

The EU AI Act (Regulation 2024/1689), which entered into force in August 2024 and
applies in phases under Article 113: the high-risk obligations of Chapter III, Sections
1 to 3, apply from 2 December 2027 for Annex III systems and from 2 August 2028 for
Annex I systems, imposes specific obligations on
providers and deployers of AI systems. Article 13 requires transparency obligations,
mandating that high-risk AI systems be designed and developed in such a way that their
operation is sufficiently transparent to enable deployers to interpret the system's
output and use it appropriately. Article 14 requires human oversight measures,
stipulating that high-risk AI systems shall be designed and developed in such a way
that they can be effectively overseen by natural persons during the period in which
they are in use. Article 17 mandates a quality management system that includes, in
Article 17(1)(k), systems and procedures for record-keeping of all relevant
documentation and information. The automatic recording of events (logs) is required by
Article 12(1), and providers keep those logs under Article 19(1). Article 26 places
obligations on deployers of high-risk AI systems, requiring them to implement
appropriate technical and organisational measures to
ensure that high-risk AI systems are used in accordance with their instructions for
use, including monitoring and logging.

Beyond the AI Act, the General Data Protection Regulation (GDPR, Regulation 2016/679)
imposes data residency and processing constraints that directly affect how agent
messages may be routed and stored across jurisdictions. The Markets in Financial
Instruments Directive (MiFID II, Directive 2014/65/EU) and Regulation (EU) No 600/2014
(MiFIR) require investment firms to keep specified records for five years — among
them the relevant data relating to orders and transactions in financial instruments
(MiFIR Art. 25(1)) and the records of telephone conversations and electronic
communications covered by MiFID II Art. 16(7).

Today, an AI agent operating under MiFID II obligations has no protocol-level mechanism
to declare its audit retention requirements to a counterparty agent. A high-risk AI
system subject to EU AI Act Article 14 has no standardised way to signal that a
human-in-the-loop approval is required before executing a requested action. An agent
processing personal data subject to GDPR has no transport-level constraint to ensure
that messages remain within a declared data residency zone.

These are not application-level concerns that can be addressed by individual agent
implementations. They are systemic requirements that must be expressed at the protocol
level to ensure consistent, verifiable, and auditable compliance across heterogeneous
agent ecosystems. ARSIA was designed to fill this gap.

Security was once an application-layer concern. Each application implemented its own
encryption, key exchange, and certificate verification. The result was a landscape of
vulnerabilities and incompatibilities that persisted for decades. TLS moved security to
the transport layer, making it universal, verifiable, and interoperable. Applications
that adopt TLS do not need to implement their own cryptographic protocols — they declare
a security level and the transport layer enforces it. ARSIA does the same for regulatory
compliance: it moves compliance from the application layer to the protocol layer, making
it universal, verifiable, and interoperable across agent frameworks. An agent declares a
compliance profile and the protocol layer fills defaults, validates constraints, and
generates audit records. The developer's burden is reduced to a single field declaration;
the regulatory burden is satisfied by the protocol.

The following table compares protocol-level compliance (as defined by this specification)
with application-level compliance (as implemented by existing agent frameworks) across
five dimensions. The comparison is informative and intended to clarify the design
rationale.

**Verifiability.** Protocol-level compliance enables receiving agents to inspect the
`compliance` field and enforce requirements mechanically — the field is present or
absent, the profile name is known or unknown, the retention period meets the minimum or
it does not. Application-level compliance requires receiving agents to trust the sender's
claims with no verification mechanism; a sender may assert "GDPR compliant" without any
inspectable evidence in the message.

**Interoperability.** Protocol-level compliance ensures that all compliant agents use
the same field names, profile names, and validation rules as defined in §4.3.6 of this
specification. Application-level compliance leaves each framework to invent its own
compliance vocabulary — one framework calls it `gdpr_mode`, another calls it
`eu_compliance`, a third has no concept of it at all. Cross-framework interactions
produce compliance gaps.

**Audit consistency.** Protocol-level compliance produces audit records in a single
canonical format — the `ArsiaAuditRecord` defined in ARSIA-State.md §7.1 — across
all agents, frameworks, and deployment models. Application-level compliance produces
heterogeneous log formats that auditors must reconcile manually. Reconciliation across
formats is error-prone and does not scale.

**Developer burden.** Protocol-level compliance reduces the developer's obligation to
declaring a profile name. The protocol fills defaults from the profile definition,
validates constraints (§4.3.8), and generates audit records automatically.
Application-level compliance requires developers to research each regulation
independently, implement requirements from scratch, and maintain that implementation as
regulations evolve.

**Regulatory risk.** Protocol-level compliance provides guarantees by construction: if
an implementation conforms to the profile requirements, it satisfies the corresponding
regulatory obligations at the protocol level. Application-level compliance is only as
good as the weakest agent in a multi-agent interaction — a single non-compliant agent
breaks the audit chain and creates systemic risk for every participant.

The EU AI Act entered into force in August 2024 and applies from 2 August 2026
(Article 113). Chapter III Section 4 (notifying authorities and notified bodies)
applied from 2 August 2025; Chapter III, Sections 1 to 3 (classification,
requirements and obligations for high-risk AI systems) apply from 2 December 2027 for
systems classified under Article 6(2) and Annex III, and from 2 August 2028 for
systems classified under Article 6(1) and Annex I (Article 113(c), as amended by
Regulation (EU) 2026/1744). GDPR has been enforced since May 2018. MiFID II has been
enforced since January 2018. European enterprises cannot deploy autonomous AI agents without
satisfying these regulations. A protocol that ignores them is a protocol that cannot be
adopted in the European Union's €16 trillion economy — the world's second-largest
single market. ARSIA's compliance extension is not a feature that can be deferred to a
later version. It is the minimum viable protocol for European enterprise adoption.

### 1.2 Design Goals

The ARSIA Protocol is designed around five complementary goals that together define its
scope and character.

The first goal is interoperability above existing transports. ARSIA does not define a
new transport protocol. Instead, it defines a structured message envelope and a set of
compliance, identity, and audit semantics that can be carried over any underlying
transport mechanism. An ARSIA message may be transmitted over MCP, A2A, plain HTTP/2,
gRPC, WebSocket, or any future transport that can carry a JSON payload. This design
ensures that ARSIA can be adopted incrementally within existing agent ecosystems without
requiring migration away from established transport protocols.

The second goal is EU regulatory compliance as a first-class protocol primitive. In
ARSIA, compliance is not an afterthought or a plugin. The message envelope includes a
dedicated compliance object that carries regulatory metadata — the applicable compliance
profile, data residency constraints, audit requirements, retention periods, human
oversight requirements, explainability obligations, and legal basis declarations. These
fields are defined in the core envelope schema and are available to every conformant
implementation. This design ensures that compliance metadata travels with the message
itself, is visible to intermediaries such as compliance brokers, and can be verified
independently of the application payload.

The third goal is a minimal core that is extensible via compliance profiles. The ARSIA
core specification defines only the envelope structure, security mechanisms, discovery
protocol, transport bindings, and error handling. Regulatory requirements are encoded in
named compliance profiles — such as EU-AI-ACT-HIGH-RISK, MIFID-II, or PAC-AGRICULTURE —
that specify default values for the compliance object fields. This separation allows the
protocol to accommodate new regulations, new jurisdictions, and new industry verticals
without modifying the core specification.

The fourth goal is auditability by default. Every ARSIA message carries a unique
identifier, a cryptographic signature, and a timestamp with millisecond precision. The
protocol defines correlation identifiers for request-response pairs, trace identifiers
for distributed tracing, and idempotency keys for duplicate detection. These mechanisms
provide the raw material for a complete audit trail without requiring additional
instrumentation at the application layer.

The fifth goal is developer adoption through simplicity. Despite its regulatory
capabilities, the ARSIA core protocol is designed to be straightforward to implement. A
minimal conformant agent requires only the ability to parse and produce JSON messages,
verify Ed25519 signatures, expose a discovery endpoint, and handle the fourteen
standard error codes (§11.2). The compliance layer is opt-in: agents that do not operate under regulatory
constraints can use ARSIA as a simple, secure messaging protocol without engaging with
the compliance extensions.

### 1.3 Protocol Stack Position

ARSIA occupies a specific position in the agent communication stack. It sits above
transport protocols and below the application layer:

```
+------------------------------------------------------+
|  Application Layer                                   |
|  (LangChain, CrewAI, AutoGen, OpenClaw, custom)      |
+------------------------------------------------------+
|  ARSIA Protocol -- Compliance Layer    <- this spec  |
|  (envelope, identity, security, compliance, routing) |
+------------------------------------------------------+
|  Transport Layer                                     |
|  (MCP / A2A / HTTP/2 / gRPC / WebSocket)             |
+------------------------------------------------------+
```

ARSIA does not replace transport protocols. It wraps them with compliance, identity,
and audit semantics that are independent of the underlying transport mechanism. An
application framework such as LangChain or CrewAI consumes and produces ARSIA message
envelopes. The ARSIA layer handles envelope validation, signature verification,
capability enforcement, compliance checking, and routing decisions. The validated
message is then delivered to the receiving agent over the transport protocol of the
deployment's choice.

This layered architecture means that two agents can communicate using ARSIA semantics
regardless of whether the underlying transport is MCP, A2A, raw HTTP, or any other
protocol that can carry a JSON payload. The transport layer is responsible for
delivery; ARSIA is responsible for meaning.

ARSIA compliance sits above transport protocols — including Anthropic MCP, Google A2A,
HTTP, and gRPC — and does not replace them. It wraps them. Any agent using MCP or A2A
MAY add ARSIA compliance by including the `compliance` field in its ARSIA message
envelope. The transport protocol continues to handle tool calling, task delegation, or
message delivery as before. The ARSIA envelope adds compliance semantics, identity
verification, and audit trail generation on top of the transport layer.

The wrapping mechanism is intentionally simple. For MCP: the MCP tool call payload
becomes the payload of an ARSIA message with `payload.type = "arsiaprotocol.mcp/tool-call"`.
The ARSIA envelope adds the `compliance` field (profile, audit obligations, human
oversight mode, data residency), the `security` field (EdDSA signature, key identifier),
and identity semantics (agent-id, owner accountability). The MCP server processes the
tool call normally — it does not need to understand ARSIA. For A2A: the A2A task object
becomes the payload of an ARSIA message with `payload.type = "arsiaprotocol.a2a/task"`. The
same approach applies. Neither MCP nor A2A need to be modified. ARSIA is additive.

---

## 2. Conventions and Terminology

### 2.1 RFC 2119 Keywords

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when,
and only when, they appear in all capitals, as shown here.

### 2.2 Definitions

The following terms are used throughout this specification with the precise meanings
defined below.

**Agent.** An agent is an autonomous software entity that sends and receives ARSIA
messages. An agent is identified by a unique agent identifier (§3) and exposes a
discovery endpoint (§7.1) and an inbox endpoint (§8.1) through which it participates
in the ARSIA protocol. An agent may be a fully autonomous AI system, a
semi-autonomous system with human oversight, or a deterministic software service. The
ARSIA protocol does not prescribe the internal architecture of an agent; it defines
only the external communication interface. An agent MUST be capable of producing and
consuming ARSIA message envelopes, verifying digital signatures, and responding to
discovery requests.

**Message.** A message is the atomic unit of communication in the ARSIA protocol. Each
message is a self-contained JSON object that conforms to the ARSIA message envelope
schema defined in §4. A message carries an intent (request, response, event, error,
pending_approval, or approval_decision), a payload containing the application-specific
data, and metadata fields for identity, security, tracing, and compliance. Messages
are immutable once signed: no intermediary, including compliance brokers, is permitted
to modify a signed message envelope.

**Envelope.** The envelope is the outer structure of an ARSIA message. It contains all
metadata fields defined in §4 — including the protocol version, message identifier,
timestamp, sender and recipient identifiers, intent, security information, compliance
metadata, and the payload. The envelope is the unit of validation: a receiving agent
validates the envelope as a whole before processing the enclosed payload. The term
"envelope" and "message" are used interchangeably in this specification when the
context is unambiguous; where a distinction is necessary, "envelope" refers
specifically to the metadata structure exclusive of the payload contents.

**Capability.** A capability is a named permission that authorises an agent to perform
a specific action on a target agent. Capabilities are expressed as dot-separated
strings following the grammar defined in ARSIA-Actions.md §1.1 (e.g.,
`com.example.notes.read`, `arsiaprotocol.echo`). Capabilities are declared in the
message envelope's `capabilities` field and enforced by verifying that the sender's
access token (§6) includes a matching scope. The capability model is additive: an
agent must explicitly request each capability it needs, and the receiving agent must
verify that the presented token authorises all requested capabilities.

**Compliance Profile.** A compliance profile is a named set of regulatory defaults
that pre-populate the compliance object fields in a message envelope. Each profile
corresponds to a specific regulatory framework or industry vertical — for example,
`EU-AI-ACT-HIGH-RISK`, `MIFID-II`, or `PAC-AGRICULTURE`. Profiles are defined in
ARSIA-State.md §6 and specify default values for fields such as `audit_required`,
`retention`, `human_oversight`, `explainability_required`, and
`data_residency`. When a compliance profile is referenced in a message, the receiving
agent MUST apply the profile's defaults for any compliance fields not explicitly
overridden in the message.

**Compliance Broker.** A compliance broker is an ARSIA-conformant agent that relays
messages between other agents within the constraints of a declared data residency
zone. A compliance broker operates as a transparent intermediary: it MUST NOT modify
the contents of the message envelope, and it MUST append an audit record for every
message it relays. Compliance brokers are required only when a message's compliance
object specifies a `data_residency` constraint (§9.2). A compliance broker declares
its capability to relay messages via the `arsiaprotocol.broker.relay` capability and
advertises its residency zone through the broker discovery endpoint (§9.2).

**Authorization Server.** An authorization server is an OAuth 2.0 compliant
server that issues access tokens for ARSIA agents. The authorization server
authenticates agents, evaluates capability requests, and issues JWT-formatted access
tokens (§6.1) that encode the granted capabilities as scopes. The authorization server
is a separate service from the agents themselves; a single authorization server MAY
serve multiple agents within an organisation, or each agent MAY use a dedicated
authorization server.

**Inbox.** The inbox is the single canonical HTTP endpoint where an agent receives
ARSIA messages. The inbox URL is advertised in the agent's discovery metadata (§7.1)
and serves as the target for all HTTP-based message delivery (§8.1). Each agent MUST
expose exactly one inbox endpoint. The inbox endpoint accepts POST requests containing
ARSIA message envelopes and returns ARSIA response envelopes.

**Correlation ID.** A correlation identifier is a UUID v4 string that links a message
to its immediate causal parent. When an agent sends a response, error,
pending_approval, or approval_decision message, it MUST include a `correlation_id`
field whose value equals the `id` field of the message to which it directly replies —
its immediate causal parent, NOT necessarily the request that initiated the
interaction nor the message most recently exchanged (§4.2.1). For example, an
`approval_decision` correlates to the `pending_approval` it answers, not to the
original request.
Correlation identifiers enable hop-by-hop request-response matching; reconstruction
of the full interaction uses the root request identifier defined below.

**Root Request ID.** A root request identifier is a UUID v4 string that links every
message of a multi-step interaction to the request that initiated it. All messages
that carry a `correlation_id` MUST also carry a `root_request_id` equal to the `id`
of the interaction's initiating request (§4.2.4). Together, `correlation_id` (the
immediate causal parent) and `root_request_id` (the interaction root) allow any
participant — including the original requester, who may never see intermediate
messages — to reconstruct the complete causal chain without payload-type-specific
knowledge.

**Idempotency Key.** An idempotency key is a unique string, between 1 and 128
characters in length, that ensures duplicate requests produce the same result without
re-execution. Idempotency keys are scoped to the tuple of (sender agent-id, recipient
agent-id, payload type): the same key value sent by different senders or for different
payload types is treated as a distinct request. Servers MUST keep the association of
an idempotency key as §10.2 specifies — for a retention window that is never shorter
than the duration given by the `idempotency.expires_at` field, except for the safe
release permitted by §10.2 item 2 — and MUST answer a duplicate key received while the
association is kept as §10.3 specifies, without executing the request again.

**Data Residency Zone.** A data residency zone is a geographic region — typically an
ISO 3166-1 alpha-2 country code or a supranational identifier such as "EU" — where
message processing and storage MUST occur. When a message envelope specifies a data
residency zone in the `compliance.data_residency` field, the message MUST be routed
through a compliance broker whose physical infrastructure resides entirely within the
declared zone (§9.2). The data residency constraint applies to all processing of the
message, including temporary storage, logging, and audit trail generation.

### 2.3 Regular Expression Patterns

Patterns given in the ARSIA specifications and in the `pattern` keyword of the JSON
Schemas are regular expressions of the ECMA-262 dialect [ECMA-262], as JSON Schema uses
them. `^` and `$` match only the start and the end of the value: a pattern anchored at
both ends describes the whole value, and a value followed by a line break or by any
other character does not match it. Digits are written `[0-9]` and match ASCII digits
only. A pattern without an anchor is a search: it matches a value that contains it, and
the specifications use that form only where a prefix or an infix selects a rule. An
implementation whose regular expression library behaves otherwise — for example one in
which `$` also matches before a final line break — MUST apply the semantics stated here,
not the defaults of the library.

---

## 3. Agent Identifier Format

### 3.1 ABNF Grammar

Agent identifiers in the ARSIA protocol conform to the following grammar, specified
using the Augmented Backus-Naur Form (ABNF) notation per [RFC 5234]:

```abnf
agent-id         = "agent:" org-segment 1*("." sub-segment) ["/" resource-segment]

org-segment      = 1*(ALPHA / DIGIT / "-")

sub-segment      = 1*(ALPHA / DIGIT / "-")

resource-segment = 1*(ALPHA / DIGIT / "-" / "_")
```

The `agent-id` production defines a hierarchical identifier consisting of a mandatory
`agent:` scheme prefix, an organisational segment, one or more sub-segments separated
by periods, and an optional resource segment separated by a forward slash.

The `org-segment` identifies the organisation that operates the agent. It MUST consist
of one or more ASCII letters, digits, or hyphens. The `org-segment` MUST NOT begin or
end with a hyphen.

Each `sub-segment` further qualifies the agent within the organisation's namespace. At
least one sub-segment is required, separated from the org-segment by a period. Each
sub-segment follows the same character rules as the org-segment: one or more ASCII
letters, digits, or hyphens, with no leading or trailing hyphens.

The optional `resource-segment` identifies a specific resource or channel within an
agent. When present, it is separated from the preceding segments by a forward slash.
The resource-segment permits underscores in addition to letters, digits, and hyphens.

### 3.2 Examples

The following are valid ARSIA agent identifiers:

```
agent:acme.billing
```

This identifies the billing agent operated by the organisation "acme". The org-segment
is "acme" and the single sub-segment is "billing".

```
agent:contoso.crm/notifications
```

This identifies the notifications resource within the CRM agent operated by "contoso".
The org-segment is "contoso", the sub-segment is "crm", and the resource-segment is
"notifications".

```
agent:arsialabs.demo.risk-assessor
```

This identifies the risk assessor demo agent operated by "arsialabs". The org-segment is
"arsialabs" and the sub-segments are "demo" and "risk-assessor", forming a three-level
hierarchy.

```
agent:europa.mifid.compliance-checker
```

This identifies a MiFID compliance checker agent operated by "europa". The org-segment
is "europa" and the sub-segments are "mifid" and "compliance-checker".

### 3.3 Rules

The following rules govern ARSIA agent identifiers:

1. **Maximum length.** An agent identifier MUST NOT exceed 256 characters in total
   length, including the `agent:` prefix.

2. **Uniqueness.** An agent identifier MUST be globally unique within a deployment.
   The mechanism for ensuring uniqueness is outside the scope of this specification,
   but implementations SHOULD use a registry or namespace authority to prevent
   collisions.

3. **No personally identifiable information.** An agent identifier MUST NOT contain
   personally identifiable information (PII). Agent identifiers are transmitted in
   cleartext in message envelopes, discovery responses, audit logs, and error
   messages. Including PII in agent identifiers would violate the privacy requirements
   specified in §13.3.

4. **Case sensitivity.** Agent identifiers are case-sensitive. The identifiers
   `agent:acme.billing` and `agent:Acme.Billing` are distinct. Implementations SHOULD
   use lowercase identifiers to avoid confusion, but MUST NOT normalise case during
   comparison.

   ARSIA agents are software — they do not produce accidental capitalisation variations
   the way human users might. Case-sensitive comparison prevents identity collisions:
   two agents registered as `agent:acme.billing` and `agent:Acme.Billing` are
   cryptographically distinct (different JWKS entries, different Ed25519 keys). Silent
   case normalisation by a broker or intermediary could route messages to the wrong
   agent — a security violation. The lowercase recommendation ensures visual consistency
   in logs and interoperability with systems that normalise case (DNS, HTTP headers).

5. **Mandatory prefix.** The `agent:` prefix is mandatory and MUST be present in all
   contexts where an agent identifier is used — including the `from` and `to` fields
   of message envelopes, the `sub` and `aud` claims of access tokens, discovery
   metadata, and error responses.

6. **Character restrictions.** Only ASCII letters (`A-Z`, `a-z`), digits (`0-9`),
   hyphens (`-`), underscores (`_`, in resource-segment only), periods (`.`, as
   segment separators), and forward slashes (`/`, as resource separator) are permitted
   after the `agent:` prefix. No whitespace, no Unicode characters outside the ASCII
   range.

7. **Segment restrictions.** The org-segment and each sub-segment MUST NOT begin or
   end with a hyphen. The resource-segment, if present, MUST NOT be empty (i.e., a
   trailing slash with no following characters is invalid).

8. **Validation pattern.** Implementations MAY use the following regular expression
   for agent identifier validation:

   ```
   ^agent:[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?\.[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?(\.[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?)*(\/[a-zA-Z0-9][a-zA-Z0-9_-]*)?$
   ```

   This pattern enforces the `agent:` prefix, the segment structure, the hyphen
   restrictions, and the optional resource-segment.

---

## 4. Message Envelope

An ARSIA message envelope is a JSON object that conforms to the structure defined in
this section. The envelope is the unit of transmission, validation, and audit in the
ARSIA protocol. Every ARSIA message — regardless of intent, transport, or compliance
context — is represented as an envelope.

The envelope fields are divided into three categories: required fields that MUST be
present in every message (§4.1), conditional required fields that MUST be present when
certain conditions hold (§4.2), and optional fields that MAY be present (§4.3).

### 4.1 Required Fields

The following fields MUST be present in every ARSIA message envelope. A message that
is missing any of these fields is invalid and MUST be rejected with error code
`invalid_request` (§11.2).

#### 4.1.1 `v` — Protocol Version

- **Type:** string
- **Format:** Major and minor version, dot-separated.
- **Pattern:** `^(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)$`
- **Current value:** `"2.0"`
- **Constraints:** The `v` field declares the protocol version used to construct this
  message. The version string consists of a major version number and a minor version
  number separated by a period. Both numbers are non-negative integers with no leading
  zeros (except for the value "0" itself) — the pattern above enforces this. The
  current protocol version is `"2.0"`.

  **Version handling model.** The division of labour between JSON Schema validation
  and wire tolerance is explicit:

  1. **Schemas validate exactly one minor version.** The published
     `arsia-message.schema.json` validates the `2.0` wire strictly
     (`additionalProperties: false` is intentional). A schema is not the mechanism
     for forward compatibility — each minor version has its exact schema.
  2. **Minimal parsing accepts any `2.x`.** An implementation's structural parser
     MUST recognise every message whose major version is 2 and select the schema
     matching the declared minor version when it has one.
  3. **Unknown minor version.** When a message declares a minor version newer than
     the implementation knows (e.g. `"2.1"` at a `2.0` implementation), the
     implementation MUST apply the major-2 compatibility rules instead of exact
     schema validation: validate the fields it knows, and accept unknown
     **top-level and payload fields** introduced by minor evolution.
  4. **Unknown fields and signatures.** Unknown fields are part of the signed
     envelope: they MUST be preserved byte-for-value in the signing input (§5.1)
     and when forwarding (§9.2). After signature verification they MUST be ignored
     semantically.
  5. **Security invariance.** Minor versions MUST NOT change the semantics of the
     security-relevant fields (`v`, `id`, `from`, `to`, `intent`,
     `correlation_id`, `root_request_id`, `security`, `authorization`,
     `capabilities`, `idempotency`, `expires_at`) — an implementation processing a
     newer minor version applies its known security rules unchanged; unknown
     fields MUST NOT alter authorization, signing, or compliance behaviour.
  6. **Different major version.** Implementations MUST reject messages whose major
     version they do not support with `not_implemented` and
     `details.supported_versions` (§11.2), or negotiate per §7.4. A verification
     failure under the v2 rules MUST NOT be retried under v1 rules (no downgrade;
     see §5.2). Draft-01 (`1.x`) support, when offered at all, is an explicitly
     configured compatibility profile with an isolated verifier; implementations
     MUST NOT claim v2 security properties for v1 messages, and conformance claims
     are stated separately ("ARSIA v2 conformant"; "ARSIA v1 compatibility
     enabled").

#### 4.1.2 `id` — Message Identifier

- **Type:** string
- **Format:** UUID version 4 per [RFC 9562].
- **Pattern:** `^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-4[0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}$`
- **Constraints:** The `id` field is a universally unique identifier for this message.
  It MUST be a valid UUID version 4 string in the canonical 8-4-4-4-12 hexadecimal
  format with lowercase or uppercase hex digits (implementations SHOULD produce
  lowercase). The UUID MUST be generated using a cryptographically secure random
  number generator. The `id` is used for correlation (§4.2.1), audit trail linkage,
  idempotency conflict detection, and log correlation. Message identifiers MUST NOT
  be sequential or predictable.

#### 4.1.3 `ts` — Timestamp

- **Type:** string
- **Format:** RFC 3339 [RFC 3339] date-time with mandatory millisecond precision and
  UTC timezone designator.
- **Pattern:** `^(?!0000)[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]\.[0-9]{3}Z$`
- **Example:** `"2026-03-24T14:30:00.000Z"`
- **Constraints:** The `ts` field records the moment the sender constructed this
  message. The timestamp MUST be expressed in UTC (indicated by the `Z` suffix) with
  exactly three fractional digits (millisecond precision). Implementations MUST NOT
  use local timezone offsets. The value MUST denote a real instant of the proleptic
  Gregorian calendar: the day MUST exist in that month of that year.
  `2026-02-30T00:00:00.000Z` is invalid; `2000-02-29T00:00:00.000Z` is valid and
  `2100-02-29T00:00:00.000Z` is not. *ARSIA profile:* [RFC 3339] §1 covers the years
  `0000` to `9999` and §5.7 admits the second `60` at the insertion of a leap second;
  ARSIA timestamps admit neither the year `0000` nor the second `60` — years range
  from `0001` to `9999` and seconds from `00` to `59`. These rules apply to every
  ARSIA field defined with this format. Recipients MAY reject messages whose `ts` value differs
  from the recipient's current time by more than the clock skew tolerance defined in
  §8.3 (±300 seconds by default, or the applicable compliance profile's
  `clock_skew_seconds`).

#### 4.1.4 `from` — Sender Agent Identifier

- **Type:** string
- **Format:** Agent identifier as defined in §3.
- **Constraints:** The `from` field identifies the agent that constructed and signed
  this message. The value MUST be a valid ARSIA agent identifier conforming to the
  grammar in §3.1. The `from` field MUST match the `sub` claim of the access token
  presented with the message (§6.1). If the `from` field does not match the token's
  `sub` claim, the receiving agent MUST reject the message with error code
  `unauthorized` (§11.2).

#### 4.1.5 `to` — Recipient Agent Identifier

- **Type:** string
- **Format:** Agent identifier as defined in §3.
- **Constraints:** The `to` field identifies the intended recipient of this message.
  The value MUST be a valid ARSIA agent identifier conforming to the grammar in §3.1.
  The `to` field MUST match the `aud` claim of the access token presented with the
  message (§6.1). If the `to` field does not match the token's `aud` claim, the
  receiving agent MUST reject the message with error code `unauthorized` (§11.2). In
  brokered routing scenarios (§9.2), the `to` field always contains the identifier of
  the final recipient, not the broker.

#### 4.1.6 `intent` — Message Intent

- **Type:** string
- **Format:** Enumerated value.
- **Allowed values:** `"request"`, `"response"`, `"event"`, `"error"`,
  `"pending_approval"`, `"approval_decision"`
- **Constraints:** The `intent` field declares the semantic purpose of this message.
  Each intent value has specific semantics and field requirements:

  - **`"request"`**: A message requesting an action from the recipient. REQUIRES
    `capabilities` (§4.2.3) and `expires_at` (§4.2.2). The sender expects a
    `"response"` or `"error"` message in reply.

  - **`"response"`**: A message carrying the result of a previously received request.
    REQUIRES `correlation_id` (§4.2.1) referencing the original request's `id`.

  - **`"event"`**: A one-way notification that does not expect a reply. Events are
    fire-and-forget: the sender SHOULD NOT expect a response.

  - **`"error"`**: A message indicating that processing of a prior message failed.
    REQUIRES `correlation_id` (§4.2.1) referencing the original message's `id`.
    The `payload.error` object MUST be present (§4.4).

  - **`"pending_approval"`**: A message indicating that the recipient's action
    requires human oversight approval before execution. REQUIRES `correlation_id`
    (§4.2.1) and `expires_at` (§4.2.2). The full semantics of `pending_approval`
    are defined in ARSIA-Actions.md §3.

  - **`"approval_decision"`**: A message carrying the human oversight decision
    (approve or reject) for a prior `pending_approval` message. REQUIRES
    `correlation_id` (§4.2.1) and `capabilities` (§4.2.3). The full semantics
    of `approval_decision` are defined in ARSIA-Actions.md §3.

### 4.2 Conditional Required Fields

The following fields are REQUIRED under specific conditions. If the condition holds
and the field is absent, the message is invalid and MUST be rejected with error code
`invalid_request` (§11.2).

#### 4.2.1 `correlation_id` — Correlation Identifier

- **Type:** string
- **Format:** UUID version 4 per [RFC 9562].
- **Pattern:** `^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-4[0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}$`
- **Condition:** REQUIRED when `intent` is `"response"`, `"error"`,
  `"pending_approval"`, or `"approval_decision"`.
- **Constraints:** The `correlation_id` MUST equal the `id` field of the message to
  which this message directly replies — its immediate causal parent. That is NOT
  necessarily the request that initiated the interaction, nor the message most
  recently exchanged: an `approval_decision` correlates to the `pending_approval` it
  answers (ARSIA-Actions.md §3.3); a `response` produced after an approval flow
  correlates to the original `request`; and after an `accepted` acknowledgement the
  terminal result still correlates to that `request` (ARSIA-Actions.md §4.3). A
  terminal result that is a subsequent receipt (ARSIA-Assets.md §3.2.1) is not a
  reply: it is a new `request`, it has no `correlation_id`, and this rule does not
  require the `id` of the request that it reports on to be copied into its envelope
  (§4.2.4). This linkage enables hop-by-hop request-response matching and
  distributed tracing; interaction-level reconstruction uses `root_request_id`
  (§4.2.4).

  Handling rules for the receiving agent. Rules 1–3 apply to a message of intent
  `response`, `error`, `pending_approval` or `approval_decision` delivered to the
  agent. For such a message the agent looks up, among the messages it sent and still
  tracks, the one its `correlation_id` names; rule 1 decides the case in which there
  is none. An `event` that carries a `correlation_id` is outside these rules: its
  correlation and its handling are those of the section that defines it (for the
  post-execution review messages, ARSIA-Actions.md §3.9.3), and its receiver need not
  have sent the message it names.

  The `correlation_id` identifies the causal parent of a reply, not the reply. Several
  replies can name one parent, and after the verifications that apply to it a reply
  takes effect only as a transition that the state of its flow permits:

  - *Prior approval.* A `pending_approval` and, later, the terminal `response` or
    `error` both reply to the request. While the `pending_approval` admits decisions,
    the decision of each distinct approver replies to it (ARSIA-Actions.md §3.4, §3.6).
  - *Asynchronous execution.* The `accepted` acknowledgement and the terminal result
    both name the request (ARSIA-Actions.md §4.3).

  1. **Unknown correlation:** a message whose `correlation_id` does not match any
     message the receiving agent has sent and still tracks MUST NOT be processed as
     a reply. The receiver MUST log the discrepancy; for `approval_decision` it MUST
     reject with error code `invalid_request` (ARSIA-Actions.md §3.4, verification step 4); for
     `response` and `error` it MAY discard the message silently.
  2. **Repeated reply:** a delivered reply whose `id` the receiver has already
     accepted is a redelivery and MUST NOT apply its transition again. A reply with a
     new `id` MUST NOT take effect when the state of the flow no longer permits its
     transition: it MUST NOT record a second terminal result for a request whose
     terminal result was accepted, and it MUST NOT count a second decision of an
     approver whose decision was admitted. In either case the recorded outcome MUST
     NOT change; the receiver MUST log the reply and SHOULD respond (where a response
     channel exists) with error code `invalid_request`. A rejected decision was not
     admitted and does not consume its approver (ARSIA-Actions.md §3.4): a later
     decision of that approver is not a repetition.
  3. **Late correlation:** a reply delivered after its flow reached a terminal state
     (expired, completed, or failed) MUST NOT alter that state. The receiver MUST log
     the late arrival and treat the reply per rule 2.

  Rules 2 and 3 concern messages delivered to the agent. A retrieval of the persisted
  terminal result that the requester itself makes (ARSIA-Actions.md §4.3) is not a
  delivery. Each retrieval remains subject to the retriever's current authorization
  (§6.7) and to the verification of the signature and of the binding to the execution.
  Repeating an authorised retrieval whose result was authenticated and bound to the
  execution returns the same envelope, makes no transition, is not a duplicate and is
  not answered with an error for being repeated.

  For an `approval_decision`, the log that rules 1–3 require is the
  `decision_rejected` audit record (ARSIA-State.md §7.1; ARSIA-Actions.md §3.4). A
  post-execution review decision is an `event` handled by ARSIA-Actions.md §3.9.3: the
  first verified decision resolves the review, also when the review is `overdue` —
  which is not a terminal state (ARSIA-Actions.md §3.9.4) — and a later decision, of
  the same or of another reviewer, does not reopen it and is logged as
  `decision_rejected`, with the reply of rule 2. No review decision alters the
  execution, whose terminal state is not reopened.

#### 4.2.2 `expires_at` — Expiration Timestamp

- **Type:** string
- **Format:** RFC 3339 [RFC 3339] date-time with mandatory millisecond precision and
  UTC timezone designator.
- **Pattern:** `^(?!0000)[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]\.[0-9]{3}Z$`
- **Condition:** REQUIRED when `intent` is `"request"` or `"pending_approval"`.
- **Constraints:** The `expires_at` field declares the absolute timestamp after which
  this message MUST NOT be processed. The timestamp format is identical to the `ts`
  field (§4.1.3). The `expires_at` value MUST be strictly greater than the `ts`
  value. Recipients MUST reject messages whose `expires_at` is in the past (after
  accounting for the clock skew tolerance defined in §8.3 — ±300 seconds by default,
  or the applicable compliance profile's `clock_skew_seconds`) with
  error code `invalid_request`. The `expires_at` field serves two purposes: it
  prevents stale requests from being executed, and it bounds the window during which
  replay attacks using captured messages could succeed.

#### 4.2.3 `capabilities` — Required Capabilities

- **Type:** array of strings
- **Format:** Each string is a capability identifier conforming to the grammar defined
  in ARSIA-Actions.md §1.1. Each capability string in this field MUST be a concrete
  capability (`concrete-cap` per Actions §1.1). Wildcard capabilities (`wildcard-cap`)
  are not permitted in the message envelope's `capabilities` field — wildcards are
  reserved for access token scopes (Actions §1.2).
- **Condition:** REQUIRED when `intent` is `"request"` or `"approval_decision"`.
- **Constraints:** The `capabilities` array MUST contain at least one element. Each
  element MUST be unique within the array (no duplicate capability strings). The
  capabilities listed in this field declare what permissions the sender is requesting
  from the recipient in order to fulfil this request. For `approval_decision`, the
  field asserts the authority under which the approver is acting (see
  ARSIA-Actions.md §3.3). The receiving agent MUST verify
  that the sender's access token (§6.1) includes a scope that covers all listed
  capabilities (§6.4). If any listed capability is not covered by the token's scope,
  the receiving agent MUST reject the message with error code `forbidden` (§11.2).

#### 4.2.4 `root_request_id` — Root Request Identifier

- **Type:** string
- **Format:** UUID version 4 per [RFC 9562].
- **Pattern:** `^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-4[0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}$`
- **Condition:** REQUIRED whenever `correlation_id` is REQUIRED — that is, when
  `intent` is `"response"`, `"error"`, `"pending_approval"`, or
  `"approval_decision"`. MUST be absent on the request that initiates an
  interaction.
- **Constraints:** The `root_request_id` MUST equal the `id` field of the request
  that initiated the interaction. In a two-message interaction (request →
  response), `root_request_id` and `correlation_id` are therefore equal. In
  multi-step interactions (request → pending_approval → approval_decision →
  response; timeouts; errors raised at any step), every message after the
  initiating request carries the same `root_request_id`, while each message's
  `correlation_id` points at its immediate causal parent. This allows the original
  requester — who may never have seen the intermediate messages — to match any
  message of the interaction to its request, and allows audit queries to retrieve a
  complete interaction by a single identifier without payload-type-specific
  knowledge. Receivers MUST verify that
  the `root_request_id` of a reply equals the `root_request_id` (or, for direct
  replies to the initiating request, the `id`) of the correlated message; on
  mismatch they MUST reject the message with error code `invalid_request`. Payload
  fields that reference the originating request (such as
  `payload.args.original_request_id` in ARSIA-Actions.md §3.2) MUST equal the
  envelope's `root_request_id`.

  A subsequent receipt of a transfer or of a reversal (ARSIA-Assets.md §3.2.1) is
  not a message of the interaction in this sense. It is a new `request`, which
  replies to no message and initiates an interaction of its own: `root_request_id`
  MUST be absent from it, as from any request that initiates an interaction, and so
  is `correlation_id`, which no message carries without the root (§2.2). The rules
  of this section and of §4.2.1 for replies do not require the `id` of the request
  that the receipt reports on to be copied into its envelope. The receipt names
  that request in `payload.args.original_request_id`; the rule above on payload
  fields compares such a field with the `root_request_id` of the same envelope, and
  concerns only an envelope that has one. The `response` that acknowledges the
  receipt replies to the receipt, and carries the `id` of the receipt in both
  fields.

### 4.3 Optional Fields

The following fields are OPTIONAL. Their absence does not affect envelope validity.
When present, they MUST conform to the formats and constraints defined below.

#### 4.3.1 `min_v` — Minimum Protocol Version

- **Type:** string
- **Format:** Major and minor version, dot-separated.
- **Pattern:** `^[0-9]+\.[0-9]+$`
- **Constraints:** The `min_v` field declares the minimum protocol version that the
  sender is willing to accept in a response. If the recipient's maximum supported
  version is less than `min_v`, the recipient MUST reject the message with error code
  `not_implemented` (§11.2), including the recipient's supported version range in the
  error details (§7.4). If `min_v` is absent, the sender accepts any protocol version
  up to and including the version declared in `v`.

#### 4.3.2 `idempotency` — Idempotency Configuration

- **Type:** object
- **Constraints:** The `idempotency` object contains two fields:

  - **`key`** (string, REQUIRED within this object): The idempotency key. MUST be
    between 1 and 128 characters in length (inclusive). MUST be unique per the tuple
    (`from`, `to`, `payload.type`). The key MAY contain any printable ASCII characters
    (code points 0x20 through 0x7E). The full semantics of idempotency are defined in
    §10.

  - **`expires_at`** (string, REQUIRED within this object): The earliest instant at
    which the stored idempotency record may be discarded. Except for the safe release
    permitted by §10.2 item 2, the server MUST NOT discard the record before it, and
    §10.2 may require keeping it longer. Format is identical to the `ts` field
    (§4.1.3): RFC 3339 with millisecond precision and UTC timezone designator. The
    `expires_at` value MUST be strictly greater than the message's `ts` value.

#### 4.3.3 `context` — Distributed Context

- **Type:** object
- **Constraints:** The `context` object carries distributed tracing and localisation
  metadata. All fields within the context object are OPTIONAL:

  - **`trace_id`** (string): A trace identifier conforming to the W3C Trace Context
    specification [W3C-TraceContext]. The value MUST be a 32-character lowercase
    hexadecimal string representing a 128-bit trace identifier. The all-zero value
    (`00000000000000000000000000000000`) is invalid in W3C Trace Context and MUST NOT
    be used.
    Pattern: `^[0-9a-f]{32}$`, excluding the all-zero value.

  - **`span_id`** (string): A span identifier conforming to the W3C Trace Context
    specification. The value MUST be a 16-character lowercase hexadecimal string
    representing a 64-bit span identifier. The all-zero value (`0000000000000000`) is
    invalid in W3C Trace Context and MUST NOT be used.
    Pattern: `^[0-9a-f]{16}$`, excluding the all-zero value.

  - **`flags`** (integer): Trace flags as defined in W3C Trace Context. The value
    MUST be an integer between 0 and 255 (inclusive), representing an 8-bit field.
    The least significant bit (0x01) indicates that the trace is sampled.

  - **`locale`** (string): A BCP 47 language tag [BCP 47] indicating the preferred
    locale for the message content and any human-readable responses. Examples:
    `"en-GB"`, `"pt-PT"`, `"de-DE"`. Implementations MAY use this field to select
    the language of error descriptions or human-readable output.

  - **`priority`** (integer): A priority hint for message processing, expressed as
    an integer from 0 (lowest priority) to 10 (highest priority). The default priority
    when this field is absent is 5. Implementations MAY use this field to influence
    queue ordering but are not required to guarantee priority-based processing.

#### 4.3.4 `payload` — Message Payload

- **Type:** object
- **Constraints:** The `payload` object carries the application-specific content of
  the message. Its structure is defined in §4.4. When the `payload` field is absent,
  the message carries only metadata (which is valid for certain event types or
  acknowledgements).

#### 4.3.5 `security` — Security Metadata

- **Type:** object
- **Constraints:** The `security` object carries digital signature and encryption
  metadata for the message. When the `security` object is present, all three core
  signature fields (`alg`, `kid`, `sig`) are REQUIRED within it. The full signing
  and verification procedures are defined in §5.

  - **`alg`** (string, REQUIRED within this object): The cryptographic algorithm used
    to produce the digital signature. MUST be one of the following values:
    - `"EdDSA"` — Ed25519 digital signature algorithm. Conformant implementations
      MUST support this algorithm.
    - `"ES256"` — ECDSA using the P-256 curve and SHA-256 hash. Conformant
      implementations SHOULD support this algorithm.
    - `"RS256"` — RSASSA-PKCS1-v1_5 using SHA-256. Conformant implementations MAY
      support this algorithm for legacy interoperability only.

  - **`kid`** (string, REQUIRED within this object): The key identifier of the signing
    key. The `kid` value MUST correspond to a key published in the sender's JWKS
    endpoint (§7.3). The format MUST be `{agent-id}#{key-index}`, where `{key-index}`
    is a short identifier matching `[a-zA-Z0-9][a-zA-Z0-9_-]*` (ARSIA-Identity.md §2.2)
    — e.g., `"agent:acme.billing#key1"`, `"agent:acme.billing#2026q1"`.

  - **`sig`** (string, REQUIRED within this object): The digital signature, encoded as
    a base64url string without padding per [RFC 4648] §5. For Ed25519 signatures, this
    is a 64-byte value that encodes to 86 base64url characters. The signing input is
    the RFC 8785 canonical form of the message with only the `security.sig` property removed (the rest of the `security` object stays in the signing input), as
    defined in §5.1.

  - **`encrypted`** (boolean, OPTIONAL): Indicates whether the `payload` field is
    encrypted. Defaults to `false` when absent. When `true`, the `payload` field
    contains a JWE compact serialization string rather than a JSON object (§5.3).

  - **`enc_alg`** (string, conditionally REQUIRED): The key encryption algorithm used
    for payload encryption. REQUIRED when `encrypted` is `true`. Values are drawn from
    the JOSE registry [RFC 7518]: `"ECDH-ES"`, `"ECDH-ES+A256KW"`, `"RSA-OAEP-256"`,
    etc.

  - **`enc_method`** (string, conditionally REQUIRED): The content encryption method
    used for payload encryption. REQUIRED when `encrypted` is `true`. Values are
    drawn from the JOSE registry: `"A256GCM"`, `"A128CBC-HS256"`, etc.

> **Note (informative).** Although structurally optional in
> the envelope schema, the `security` field is effectively
> required for messages with `intent` values of `request`,
> `response`, `pending_approval`, and `approval_decision`
> (§5.2). It is optional only for `event` and `error`
> intents.

#### 4.3.6 `compliance` — Compliance Metadata

- **Type:** object
- **OPTIONAL.**
- **Constraints:** The `compliance` object is an OPTIONAL field in every ARSIA message
  envelope. When present, it declares the regulatory requirements that apply to the
  processing of this specific message. The formal JSON Schema for the `compliance`
  field is defined in `arsia-compliance-field.schema.json`.

> **Note (informative):** The `compliance` object carries only the sub-fields that this
> specification registers — those listed below and the profile tolerance
> `clock_skew_seconds` (§8.3) — and its schema rejects any other member. Extension profiles
> (§4.3.8, Rule 1) define defaults, a retention minimum and an oversight mode, not new
> `compliance` members.

The `compliance` object contains the following sub-fields:

#### 4.3.6.1 `profile`

- **Type:** string
- **OPTIONAL.** Default: `"GDPR-STANDARD"` when the `compliance` field is present but
  `profile` is not set.
- **Description:** The name of the compliance profile to apply. Known profile names
  are: `"GDPR-STANDARD"`, `"EU-AI-ACT-HIGH-RISK"`, `"MIFID-II"`, `"PAC-AGRICULTURE"`,
  `"EU-AI-ACT-LIMITED-RISK"`, `"DSA-VLOP"`, `"DORA"`. Unknown profile names SHOULD
  trigger a compliance warning; in strict mode, unknown profile names MUST be rejected
  with error code `"invalid_request"` and `details: { "unknown_profile": true }`.

#### 4.3.6.2 `data_residency`

- **Type:** string
- **Format:** ISO 3166-1 alpha-2 country code or a registered supranational identifier (closed registry, ARSIA-Routing.md §5.1 — currently `"EU"`) (e.g.,
  `"EU"`, `"DE"`, `"PT"`).
- **OPTIONAL.**
- **Description:** The geographic zone where this message MUST be processed and stored.
  When set, the routing layer MUST use brokered routing through a Compliance Broker
  whose infrastructure resides within the declared zone (§9.2). The
  value `"EU"` indicates that any EU/EEA member state's infrastructure satisfies the
  requirement.

#### 4.3.6.3 `audit_required`

- **Type:** boolean
- **OPTIONAL.** Default: per profile (ARSIA-State.md §6).
- **Description:** Whether this message MUST generate an `ArsiaAuditRecord` (ARSIA-State.md §7.1).
  When `true`, the receiving agent MUST create and persist an audit record before
  acknowledging the message. When `false`, audit record generation is OPTIONAL.

#### 4.3.6.4 `retention`

- **Type:** string
- **Format:** ISO 8601 duration, restricted to the subset
  `P[nY][nM][nD]` — one or more of years, months, and days components, in that
  order, with non-negative integer values and no time (`T`) components. Pattern:
  `^P(?=[0-9])([0-9]+Y)?([0-9]+M)?([0-9]+D)?$`. Examples: `"P180D"`, `"P6M"`, `"P1827D"`,
  `"P5Y"`.
- **OPTIONAL.** Default: the profile's retention minimum (ARSIA-State.md §6).
- **Description:** The minimum period for which the audit record for this message
  MUST be retained, expressed as a typed calendar duration. Retention periods are
  compared and applied using **calendar arithmetic** anchored at the retention
  anchor of the retained object (§4.3.6.4.1), never by converting months or years
  to a fixed day count. Per-message values override the profile default. If the
  declared value is explicitly below the profile's retention minimum, the message
  is rejected per §4.3.8 Rule 4 — the receiving agent MUST NOT silently raise
  ("clamp") a declared value to the minimum. If the field is absent, the effective
  retention is the profile's retention minimum. Values above the minimum are
  accepted; senders SHOULD declare no more than their compliance obligations
  require, in line with data-minimisation and storage-limitation principles.

  *Draft-01 compatibility:* Draft-01 used an integer field `retention_days`. In
  Draft-02 (wire version 2.0) the field is `retention` with a duration value; a
  Draft-01 `retention_days: N` maps to `retention: "PND"` (e.g. `1827` →
  `"P1827D"`). Verifiers operating a v1 compatibility profile translate
  accordingly; v2 messages MUST use `retention`.

##### 4.3.6.4.1 Calendar arithmetic and the retention anchor

The **retention anchor** is the instant at which the retention-bearing object was
created or registered by the party responsible for retaining it:

- for audit records, the record's own `created_at`/`processed_at` timestamp;
- for state entries, the entry's `created_at` timestamp;
- a message's `ts` value never starts the retention clock of a record that was
  only received or produced later.

`retained_until = retention_anchor + retention`, computed with calendar
arithmetic: day components add whole days; month and year components advance the
calendar month/year keeping the day-of-month, clamping to the last day of the
target month when the source day does not exist there. Examples:
`2026-08-31T10:00:00.000Z + P6M = 2027-02-28T10:00:00.000Z`;
`2028-08-31T10:00:00.000Z + P6M = 2029-02-28T10:00:00.000Z` (2029 is not a leap
year). Two durations are compared by comparing the `retained_until` instants they
produce from the same anchor: `declared_until = anchor + declared_retention`;
`minimum_until = anchor + profile.retention_minimum`; the declaration satisfies
the minimum if and only if `declared_until >= minimum_until`. This preserves the
calendar semantics of regulatory periods (e.g. the EU AI Act's "at least six
months", which is a calendar period of six months, not 180 days).

#### 4.3.6.5 `human_oversight`

- **Type:** string
- **Enum:** `"not_required"`, `"required_before_execution"`, `"required_within_24h"`,
  `"required_post_execution"`
- **OPTIONAL.** Default: per profile (ARSIA-State.md §6).
- **Description:** The human oversight mode required for actions triggered by this
  message.

  `"not_required"` — The message requests no human oversight. It is a value, not a
  dispensation: it removes no requirement contributed by another source
  (§4.3.10.5).

  `"required_before_execution"` — The action MUST NOT execute until a human approves
  it, through the `pending_approval` / `approval_decision` flow of
  ARSIA-Actions.md §3.2–§3.6.

  `"required_within_24h"` — The action may execute without prior approval. A
  post-execution review (ARSIA-Actions.md §3.9) is opened when execution ends, with a
  review deadline of the execution instant plus 24 hours. No source extends this
  deadline.

  `"required_post_execution"` — The action may execute without prior approval. A
  post-execution review (ARSIA-Actions.md §3.9) is opened when execution ends, with a
  review deadline of the execution instant plus the review period that the executing
  agent announces for that action (`post_execution_review_period`,
  ARSIA-Actions.md §2.1). An executing agent with no such period rejects the request
  before any effect (ARSIA-Actions.md §3.9.1).

  These modes apply to actions that an executing agent performs for a `request`
  (§4.3.10.3). The applicable modes are the composed oversight set of §4.3.10.5; when
  it contains several modes, each applies with its own semantics.

#### 4.3.6.6 `explainability_required`

- **Type:** boolean
- **OPTIONAL.** Default: per profile (ARSIA-State.md §6).
- **Description:** Whether responses to this message MUST include a
  `payload.explanation` object conforming to ARSIA-Actions.md §5.2. When `true`, the
  response MUST include an explanation with `reasoning`, `confidence`, and `inputs_used`
  fields. When the message is the request of an action, that response is the terminal
  result of its execution (ARSIA-Actions.md §3.9.2): the acknowledgment of the
  asynchronous pattern is not, and no explanation is required of it (ARSIA-Actions.md
  §5.1). This field provides, at message level, a technical means to support the
  transparency that EU AI Act Article 13 requires of high-risk systems (from 2 December
  2027 for Annex III systems, Article 113(c)); it is not by itself evidence that a
  system meets Article 13.

#### 4.3.6.7 `pii_involved`

- **Type:** boolean
- **OPTIONAL.** Default: `false`.
- **Description:** Whether this message contains or triggers processing of personal
  data as defined by GDPR Article 4(1). When `true`, the `legal_basis` field MUST be
  set (§4.3.8, Rule 2). Agents processing messages with `pii_involved: true` MUST apply
  appropriate data protection measures as defined by GDPR Article 5(1)(f) and SHOULD
  ensure the data is encrypted in transit and at rest.

#### 4.3.6.8 `legal_basis`

- **Type:** string
- **Enum (Art. 6(1) bases):** `"consent"`, `"contract"`, `"legal_obligation"`,
  `"vital_interests"`, `"public_task"`, `"legitimate_interests"`.
- **Enum (Art. 9(2) conditions, for special-category data):**
  `"explicit_consent"`, `"employment_social_security"`, `"vital_interests_incapacity"`,
  `"legitimate_activities"`, `"manifestly_public"`, `"legal_claims"`,
  `"substantial_public_interest"`, `"health_medicine"`, `"public_health"`,
  `"archiving_research"`. These are REQUIRED instead of an Art. 6(1)
  value when the processed data is special-category (State
  `pii_classification: "sensitive"`, §4.3.8 Rule 8) — Article 9 processing needs an
  Article 9(2) condition, not merely an Article 6(1) basis. The schemas enumerate
  all sixteen values.
- **OPTIONAL.** REQUIRED when `pii_involved` is `true`.
- **Description:** The GDPR Article 6(1) legal basis for processing personal data.
  Each value maps to a specific sub-paragraph:

  `"consent"` — Art. 6(1)(a): the data subject has given consent.
  `"contract"` — Art. 6(1)(b): processing necessary for performance of a contract.
  `"legal_obligation"` — Art. 6(1)(c): processing necessary for compliance with a
  legal obligation.
  `"vital_interests"` — Art. 6(1)(d): processing necessary to protect vital interests.
  `"public_task"` — Art. 6(1)(e): processing necessary for a task carried out in the
  public interest.
  `"legitimate_interests"` — Art. 6(1)(f): processing necessary for legitimate
  interests pursued by the controller.

  When the state entry being created or updated has `pii_classification` of `"sensitive"`
  (ARSIA-State.md §2.1.10), the `legal_basis` MUST be one of the following Art. 9(2)
  grounds:

  `"explicit_consent"` — Art. 9(2)(a): data subject has given explicit consent for one
  or more specified purposes.
  `"employment_social_security"` — Art. 9(2)(b): processing necessary for employment,
  social security, and social protection law obligations.
  `"vital_interests_incapacity"` — Art. 9(2)(c): processing necessary to protect vital
  interests where data subject is physically or legally incapable of giving consent.
  `"legitimate_activities"` — Art. 9(2)(d): processing by a foundation, association, or
  not-for-profit body with a political, philosophical, religious, or trade-union aim,
  relating solely to members or former members.
  `"manifestly_public"` — Art. 9(2)(e): processing relates to personal data manifestly
  made public by the data subject.
  `"legal_claims"` — Art. 9(2)(f): processing necessary for the establishment, exercise,
  or defence of legal claims.
  `"substantial_public_interest"` — Art. 9(2)(g): processing necessary for reasons of
  substantial public interest, on the basis of Union or Member State law.
  `"health_medicine"` — Art. 9(2)(h): processing necessary for preventive or
  occupational medicine, medical diagnosis, or the provision of health or social care.
  `"public_health"` — Art. 9(2)(i): processing necessary for reasons of public interest
  in the area of public health, such as cross-border health threats.
  `"archiving_research"` — Art. 9(2)(j): processing necessary for archiving purposes in
  the public interest, scientific or historical research, or statistical purposes.

#### 4.3.6.9 `ai_system_classification`

- **Type:** string
- **Enum:** `"minimal-risk"`, `"limited-risk"`, `"high-risk"` — the per-message
  field. `"unacceptable-risk"` is NOT a valid per-message value: an agent whose
  IdentityRecord declares `unacceptable-risk` has ALL its messages rejected
  (ARSIA-Identity.md §4.2), so a per-message declaration of that level is
  logically unusable and MUST be rejected with `invalid_request`. The agent-level
  classification (ARSIA-Identity.md §1.2) retains all four values.
- **OPTIONAL.**
- **Description:** Per-message EU AI Act risk classification. This field allows a
  message to declare a risk classification that differs from the agent-level
  classification in `IdentityRecord.ai_system_classification`
  (ARSIA-Identity.md §1.2), subject to the constraint defined in §4.3.7. A high-risk
  agent MAY declare a lower classification for a message; the declaration is recorded,
  but it does not by itself reduce any obligation derived from the agent-level
  classification (§4.3.10.3). A minimal-risk agent MUST NOT send a high-risk message
  (classification escalation is prohibited).

#### 4.3.7 Field Inheritance and Defaults

The precedence chain below determines the **filled value** of each compliance
sub-field: it is the *fill* step of the effective obligation resolution (§4.3.10).
Higher-priority sources override lower-priority sources. Filled values are then
checked against the requirements of the applicable requirement sources (§4.3.10.4);
the precedence chain fills values and never cancels a requirement.

**Priority 1 — Per-message field value (highest).** An explicit value set in the
message's `compliance` object takes precedence over all other sources. This is the
mechanism by which individual messages can override profile defaults for specific
interactions.

**Priority 2 — Profile defaults.** When the message declares a `compliance.profile`,
the profile's default values (from `arsia-compliance-profiles.json`, ARSIA-State.md §6) fill any
sub-field that is not explicitly set in the message. Profile defaults provide the
baseline compliance posture for the declared regulatory context.

**Priority 3 — GDPR-STANDARD defaults.** When the `compliance` field is present but
no `profile` is declared, the `GDPR-STANDARD` profile defaults apply. This ensures
that any message with a `compliance` field receives at least baseline GDPR coverage.

**Priority 4 — No compliance (lowest).** When the `compliance` field is entirely
absent from the message envelope, no sub-field is filled: neither profile defaults
nor `GDPR-STANDARD` defaults apply. Requirements of requirement sources still apply
(§4.3.10) — in particular the high-risk requirement set derived from the sender's
authenticated IdentityRecord (§4.3.10.3) — and a request that cannot satisfy them is
rejected (§4.3.10.6). When no requirement source applies, the message is processed
under Core conformance only (§12.1); this is the default for agents that do not
operate in regulated environments.

Profile defaults fill any field not explicitly set in the message. Per-message values
override profile defaults for that specific message only — they do not modify the
profile definition. Profile defaults are defaults, not requirements: a per-message
value may replace a profile default, and a replaced default never becomes an
obligation (§4.3.10.5). The only profile member that acts as a requirement is
`retention_minimum` (Rule 4).

**`ai_system_classification` constraint.** The per-message `ai_system_classification`
field interacts with the agent-level classification in
`IdentityRecord.ai_system_classification` (ARSIA-Identity.md §1.2) as follows:

- If `IdentityRecord.ai_system_classification` is `"high-risk"` and the message's
  `compliance.ai_system_classification` is `"minimal-risk"`: the declaration is
  ALLOWED and is recorded separately (§4.3.10.7), but it does not by itself reduce
  any obligation derived from the authenticated agent-level classification. Reducing
  an obligation requires an `authorized-reduction` source (§4.3.10.2); this
  specification defines no instance of that class, so a declared downgrade never
  dispenses a requirement.

- If `IdentityRecord.ai_system_classification` is `"minimal-risk"` and the message's
  `compliance.ai_system_classification` is `"high-risk"`: this is PROHIBITED.
  Receiving agents MUST reject the message with error code `"invalid_request"` and
  `details: { "classification_escalation": true }`. An agent cannot escalate its own
  classification per-message — this would allow agents to claim regulatory capabilities
  they have not been assessed for.

**`retention` floor enforcement.** When the message declares no `retention` value,
the effective retention is the profile's retention minimum (ARSIA-State.md §6).
When the message explicitly declares a `retention` value below the profile's
retention minimum (compared per §4.3.6.4.1), the message is rejected per §4.3.8
Rule 4. Receiving agents MUST NOT silently raise a declared value to the minimum:
clamping would make the declared and the applied obligation diverge, producing an
audit trail that cannot prove which obligation was actually enforced. The audit
record captures both the declared and the effective retention together with the
resolution source (ARSIA-State.md §7.1).

#### 4.3.8 Compliance Field Validation Rules

Receiving agents MUST validate the compliance field according to the following rules.
Validation MUST occur after message signature verification (§5.2) and
before payload processing. A message that fails compliance validation MUST be rejected
with the specified error code.

**Rule 1 — Profile name validation.** If `compliance.profile` is set, it MUST be
either (a) a **standard profile** name defined in ARSIA-State.md §6 — bare
uppercase names, a registry extended only by revisions of this specification — or
(b) an **extension profile** name in reverse-domain notation
(`com.example.healthcare-profile`), following the same namespacing discipline as
payload types (§4.4.1): the defining organisation controls its own namespace, so
names cannot collide across organisations. Extension profiles MUST be published by
their defining organisation as a catalog document conforming to
`arsia-compliance-profiles.schema.json` at a stable HTTPS URL, and agents that
support them MUST list them in `compliance_profiles_supported` (§7.1) — that list
is the discovery mechanism; a sender MUST NOT assume a receiver knows an extension
profile it does not advertise. An extension profile's semantics are defined
entirely by its published catalog entry (defaults, retention minimum, oversight
mode); the validation rules of this section apply to its resolved values exactly
as to standard profiles. Extension profiles version by renaming (a changed
obligation set is a new name), the same doctrine as standard profiles. If
the profile name is not known to the receiver (neither standard nor an advertised
extension):

- In non-strict mode (default): the agent MUST log a compliance warning and apply
  `GDPR-STANDARD` defaults.
- In strict mode: the agent MUST reject the message with
  error code `"invalid_request"` and `details: { "unknown_profile": true }`.

  **Strict mode (normative definition).** Strict compliance mode is a per-agent
  receiving-side configuration. An agent operating in strict mode MUST declare
  `"strict_compliance": true` in its discovery document (§7.1); absence of the
  field means non-strict. The declaration is informative for senders (it lets them
  predict rejection behaviour before sending); the receiving agent's actual
  configuration governs. Strict mode changes exactly the behaviours that
  explicitly reference it (this rule and §4.3.6.1); it has no other effects. It
  applies agent-wide, not per-message or per-profile.

**Rule 2 — PII requires legal basis.** If `compliance.pii_involved` is `true` and
`compliance.legal_basis` is not set, the message MUST be rejected with error code
`"invalid_request"` and `details: { "missing_legal_basis": true }`. For a SET operation
whose entry is classified `"personal"` or `"sensitive"`, the details MAY also carry
`pii_classification` (ARSIA-State.md §5.2). This enforces GDPR Article 6(1): processing
of personal data requires a lawful basis.

**Rule 3 — High-risk requires human oversight.** For a message with `intent`
`"request"` to which the high-risk requirement set applies (§4.3.10.3), the composed
oversight set (§4.3.10.5) MUST contain at least one mode other than `"not_required"`;
a valid mode filled from a profile default counts. A request whose composed set
contains no such mode — oversight absent or null, or filled only by a
`"not_required"` default, with no source demanding a mode — or whose oversight is
explicitly declared `"not_required"`, MUST be rejected with error code
`"invalid_request"` and
`details: { "high_risk_missing_oversight": true, "declared": <declared value or
null>, "sources": [<requirement sources>] }`. A declared post-execution mode never
cancels a requirement for prior approval; both apply (§4.3.10.5). This is a
protocol rule (§4.3.10.3). It provides a technical basis for the human oversight
that EU AI Act Article 14 requires of high-risk systems — applicable to Annex III
systems from 2 December 2027 (Article 113(c)) — and is not by itself evidence that
a system meets Article 14.

**Rule 4 — Profile retention floor.** If the effective profile defines a retention
minimum (`retention_minimum`, ARSIA-State.md §6) and the message **explicitly
declares** a `retention` value, the receiving agent MUST compare the two per
§4.3.6.4.1: `declared_until = retention_anchor + declared_retention`;
`minimum_until = retention_anchor + retention_minimum`. If
`declared_until < minimum_until`, the message MUST be rejected with error code
`"invalid_request"` and details:

<!-- example: arsia-message.schema.json#/$defs/error-details-insufficient-retention; template=/profile,/declared_retention,/minimum_retention,/retention_anchor,/declared_retained_until,/minimum_retained_until -->
```json
{
  "insufficient_retention": true,
  "profile": "<profile name>",
  "declared_retention": "<declared ISO 8601 duration>",
  "minimum_retention": "<profile retention_minimum>",
  "retention_anchor": "<RFC 3339 anchor instant used for the comparison>",
  "declared_retained_until": "<anchor + declared_retention>",
  "minimum_retained_until": "<anchor + retention_minimum>",
  "resolution_source": "per-message"
}
```

If `retention` is absent, the effective retention is the profile's retention
minimum and this rule does not reject (`resolution_source: "profile-minimum"` in
the audit record). This rule applies uniformly to every profile that declares a
retention minimum — for example MIFID-II (`P1827D`, a profile floor grounded on
MiFIR Art. 25(1) and MiFID II Art. 16(7) for the records they cover, ARSIA-State.md
§6.3), DORA (`P1827D`, a conservative policy, ARSIA-State.md §6.7), PAC-AGRICULTURE (`P1096D`), DSA-VLOP,
EU-AI-ACT-HIGH-RISK (`P6M`, a calendar period), and EU-AI-ACT-LIMITED-RISK. A
profile's retention minimum is a **profile floor**; whether it is also a legal
minimum is recorded per profile in the catalog (`retention_basis`,
ARSIA-State.md §6). The retention minimum is a requirement source of the effective
obligation resolution (§4.3.10.2); its composition follows §4.3.10.5.

**Rule 5 — Data residency triggers brokered routing.** If `compliance.data_residency`
is set, the message MUST be routed through a Compliance Broker whose infrastructure
resides within the declared zone (§9.2). The compliance layer
validates that `data_residency` is a well-formed ISO 3166-1 alpha-2 code or
supranational identifier. The routing layer enforces the broker requirement.

**Rule 6 — Classification escalation prohibition.** The effective
`compliance.ai_system_classification` MUST NOT exceed
`IdentityRecord.ai_system_classification` (ARSIA-Identity.md §1.2). The classification
hierarchy from lowest to highest is: `"minimal-risk"` < `"limited-risk"` <
`"high-risk"` < `"unacceptable-risk"`. If the per-message classification exceeds the
agent-level classification, the message MUST be rejected with error code
`"invalid_request"` and `details: { "classification_escalation": true }`.

**Rule 7 — PII requires audit trail.** When the effective `compliance.pii_involved` is
`true`, the effective `audit_required` MUST be `true`, regardless of the per-message
value or profile default. If a sender explicitly sets `audit_required` to `false` on a
message with `pii_involved` set to `true`, the receiving agent MUST override
`audit_required` to `true` and SHOULD log a compliance warning with `event_type`
`"compliance_warning"`. This enforces GDPR Article 5(2) accountability: processing of
personal data must produce evidence of compliance. The audit requirement and this
override are entries of the obligation rules (§4.3.10.3); the override is the only
case in which an explicit value conflicting with a requirement is replaced instead of
rejected (§4.3.10.6).

**Rule 8 — Sensitive data requires Art. 9(2) legal basis.** When a SET operation
creates or updates a state entry with `pii_classification` of `"sensitive"`, the
`compliance.legal_basis` in the message envelope MUST be one of the Art. 9(2) grounds:
`"explicit_consent"`, `"employment_social_security"`,
`"vital_interests_incapacity"`, `"legitimate_activities"`, `"manifestly_public"`,
`"legal_claims"`, `"substantial_public_interest"`, `"health_medicine"`,
`"public_health"`, `"archiving_research"`. If an Art. 6(1) ground is provided for a
sensitive entry, the SET MUST be rejected with error code `"invalid_request"` and
`details: { "sensitive_requires_art9_basis": true }`. This enforces GDPR Article 9(2):
processing of special categories of personal data requires a stricter legal basis than
ordinary personal data.

#### 4.3.9 `authorization` — Authorization Binding

- **Type:** object
- **OPTIONAL** for directly routed messages. **REQUIRED** when
  `compliance.data_residency` is set (brokered routing, §9.2 and
  ARSIA-Routing.md §1.2.2).
- **Structure:**

  | Field        | Type   | Required | Description                                             |
  |--------------|--------|----------|---------------------------------------------------------|
  | `token_hash` | string | REQUIRED | `"sha-256:<lowercase hex>"` — SHA-256 over the exact octets of the access token the sender obtained for the recipient (`T_e2e`). |
  | `proof_type` | string | REQUIRED | `"bearer"` or `"dpop"` — how the token is presented.    |

- **Description:** Binds the signed envelope to the specific access token the
  sender intends to authorise it — the envelope is signed over this field (§5.1),
  so no intermediary (including a Compliance Broker) can pair the envelope with a
  different token without invalidating the signature. Receiving agents MUST, when
  the field is present, compute SHA-256 over the exact octets of the presented
  access token and reject the message with `unauthorized` on mismatch. Together
  with the relay attestation's `authorization_token_hash`
  (ARSIA-Routing.md §7.4.1), this closes mix-and-match splicing of envelopes,
  tokens, proofs, and attestations.

#### 4.3.10 Effective Obligation Resolution

This section defines the single procedure by which a receiving agent determines the
compliance obligations that apply to a message. The precedence chain (§4.3.7), the
validation rules (§4.3.8), profile application (ARSIA-State.md §6), the onboarding
context applied by infrastructure routers (ARSIA-Identity.md §7.7) and the audit
provenance (ARSIA-State.md §7.1) reference this procedure; none of them defines
another. The declarative content of the protocol's requirement rules is published in
`arsia-obligation-rules.json`, validated by
`arsia-obligation-rules.schema.json`; this section is the only algorithm that
interprets it.

##### 4.3.10.1 Terms and axes

- **Filled value** — the value of a compliance sub-field after the precedence chain
  of §4.3.7, together with its *fill source*: `message` (declared in the message),
  `profile-default` (default of the applied profile), `no-profile-default` (the
  `GDPR-STANDARD` defaults applied when `compliance` is present without `profile`) or,
  for retention only, `platform-default` (ARSIA-State.md §7.3). A sub-field that is
  not filled has no value (Priority 4).
- **Requirement** — a constraint on an axis contributed by a requirement source
  (§4.3.10.2). A requirement is **unambiguous** when exactly one value satisfies it
  (for example `audit_required` MUST be `true`), and a **restriction** when it
  excludes values without designating one (for example oversight MUST NOT be
  `"not_required"`).
- **Composed result** — the per-axis outcome of §4.3.10.5.
- **Resolved, not fulfilled** — the resolution establishes which obligations apply.
  It is not evidence that they were carried out: fulfilment is evidenced by the flows
  that carry the obligations out (for example the oversight records of
  ARSIA-Actions.md §3.5).

The procedure resolves five axes:

| Axis | Compliance sub-field | Composed result |
|------|----------------------|-----------------|
| `oversight` | `human_oversight` (§4.3.6.5) | a set of oversight modes |
| `audit` | `audit_required` (§4.3.6.3) | a boolean |
| `explainability` | `explainability_required` (§4.3.6.6) | a boolean |
| `retention` | `retention` (§4.3.6.4) | a duration with its anchor and `retained_until` |
| `residency` | `data_residency` (§4.3.6.2) | a set of ISO 3166-1 alpha-2 codes, or no restriction |

##### 4.3.10.2 Sources

**Value sources** (fill only): the message, the applied profile's defaults, and the
no-profile defaults (§4.3.7). Value sources never contribute requirements.

**Requirement sources** belong to the following classes. Each requirement is recorded
with the identification of its source.

| Class | Contributes | Identification |
|-------|-------------|----------------|
| `protocol-rule` | The requirements of an entry of the obligation rules (§4.3.10.3) whose scope and trigger hold | Entry `id` and the SHA-256 of the entry's RFC 8785 canonical form |
| `profile-floor` | The applied profile's `retention_minimum` (Rule 4) | Profile name and the SHA-256 of the RFC 8785 canonical form of its catalog entry |
| `identity-record` | Authenticated **facts** about the sender — its `ai_system_classification` (ARSIA-Identity.md §1.2). Facts are not requirements: a `protocol-rule` entry turns a fact into requirements, and the provenance links the two | `agent_id` and the identity evidence below |
| `executor-policy` | Requirements of the executing agent, collected only by the agent that executes the requested action: its ActionDescriptor (ARSIA-Actions.md §2.1), the gateway CapabilityPolicy carried by the access token (§6.1, `arsia_oversight`; ARSIA-Identity.md §8) and its risk assessment (ARSIA-Assets.md §5.2). Each of them demands the oversight mode `"required_before_execution"` or nothing; a source that demands nothing contributes nothing, and no source removes a requirement contributed by another (ARSIA-Actions.md §3.7) | ActionDescriptor: `id` `action-descriptor:<action_id>`, `sha256` of the RFC 8785 form of the descriptor as published (ARSIA-Actions.md §2.3). CapabilityPolicy: `id` `capability-policy:<policy.issuer>/<policy.version>`, `sha256` = the claim's `policy.sha256`. Risk assessment: `id` `risk-assessment:<action_id>`, `sha256` of the RFC 8785 form of the assessment record (ARSIA-Assets.md §5.2) |
| `authorized-reduction` | An authenticated, authorized reduction of an obligation, with defined scope and verifiable provenance | This specification defines no instance of this class. A declared lower classification is not a reduction (§4.3.7) |

**Identity evidence.** The receiving agent obtains the sender's IdentityRecord
through the signed identity endpoint (ARSIA-Identity.md §1.3) or, at an
infrastructure router, from the context bound at onboarding
(ARSIA-Identity.md §7.6–§7.7). The evidence recorded for an `identity-record` source
is: the SHA-256 of the raw response body bytes that `X-ARSIA-Sig` signs
(`signed_body_sha256`); the signature; the JWK actually used to verify it;
`verified_at`; and the SHA-256 of the RFC 8785 canonical form of the parsed record
(`record_sha256`), which identifies its semantic content. A key identifier and a
verification instant document a verification but do not allow it to be repeated;
the receiving agent therefore MUST retain the raw signed body bytes, retrievable by
`signed_body_sha256`, for as long as any audit record that references them is
retained.

**Retrievability.** A digest identifies content; it does not reconstruct it. The
publisher of a profile catalog (ARSIA-State.md §6; the defining organisation for
extension profiles, §4.3.8 Rule 1) and of `arsia-obligation-rules.json` MUST keep
every published revision retrievable by the digest that identifies it. The publisher
of an ActionDescriptor or of a CapabilityPolicy MUST keep each published revision
retrievable by its digest, and the executing agent MUST retain each risk-assessment
record retrievable by its digest, for as long as any audit record that references
them is retained.

##### 4.3.10.3 The obligation rules

An entry of the obligation rules declares a **scope** (the intents it applies to),
a **trigger** (the fact or field condition that activates it), its
**requirements** (per axis: unambiguous value, restriction or floor) and its
**exceptions** (how an explicit conflicting declaration is handled, when it is not
rejected). The entries are:

| Entry `id` | Scope | Trigger | Requirements | Exceptions |
|------------|-------|---------|--------------|------------|
| `high-risk-request` | `request` | `ai_system_classification` is `"high-risk"`, from the sender's authenticated IdentityRecord or from a per-message declaration | `oversight`: restriction, excludes `"not_required"`; `audit`: `true`; `explainability`: `true` | `audit`: explicit `false` is overridden (Rule 7) |
| `pii-audit` | all intents | effective `pii_involved` is `true` | `audit`: `true` | `audit`: explicit `false` is overridden (Rule 7) |
| `profile-retention-floor` | all intents | the applied profile defines `retention_minimum` | `retention`: floor equal to `retention_minimum` | — |

The `high-risk-request` entry is the **high-risk requirement set**. It is a protocol
technical rule: it does not import the defaults or the retention minimum of the
`EU-AI-ACT-HIGH-RISK` profile, and it does not require prior approval. A per-message
classification may raise obligations — declaring `"high-risk"` triggers the set — but
never lowers them (§4.3.7). The set applies to operations only: a `response`,
`error`, `event`, `pending_approval` or `approval_decision` message is not an
operation, and oversight is never required of it.

The entries correspond one to one to the content of `arsia-obligation-rules.json`.

##### 4.3.10.4 Procedure

For each message, the receiving agent MUST perform the following steps in order:

1. **Fill.** Determine the filled value and fill source of each axis (§4.3.7).
2. **Collect.** Determine the facts of the `identity-record` source and evaluate
   every entry of the obligation rules whose scope includes the message's intent and
   whose trigger holds; add its requirements, each with its source identification.
   Add the `profile-floor` requirement of the applied profile. The executing agent
   also adds the `executor-policy` requirements (§4.3.10.2), before any effect of the
   action. An agent that does not execute the requested action — an infrastructure
   router among them — does not collect `executor-policy` sources.
3. **Compose.** Compose each axis (§4.3.10.5).
4. **Evaluate.** Evaluate sufficiency and conflicts on the composed result
   (§4.3.10.6). A filled value is never rejected before composition. At the
   executing agent, the evaluation includes the review configuration of every
   post-execution mode of the composed oversight set (ARSIA-Actions.md §3.9.1).
5. **Record.** Record the resolution (§4.3.10.7), whether the message is accepted or
   rejected.

##### 4.3.10.5 Per-axis composition

**Defaults and declarations.** A filled value whose fill source is a default is not
a declaration. A default that does not satisfy an unambiguous requirement is replaced
by the required value, without a conflict. A default never becomes an obligation, and
a value is never chosen for a restriction.

**`oversight`.** The composed set is the filled mode, whatever its fill source —
unless it is `"not_required"` — together with every mode that a requirement source
demands. Restrictions are evaluated on the composed set: a restriction excluding
`"not_required"` is satisfied when the set contains at least one other mode, including
a valid mode filled from a profile default (for example `"required_before_execution"`
from `MIFID-II`). When the set contains no such mode — no mode filled other than
`"not_required"`, and no source demanding one — the restriction is unmet and the
message is rejected (§4.3.10.6); a mode is never selected on the sender's behalf.
There is no ordering among modes: a declared post-execution mode never cancels a
requirement for prior approval, and when both are present both apply, each with the
semantics of §4.3.6.5. Separately from sufficiency, an explicit `"not_required"`
declaration conflicts with every requirement or restriction that demands oversight,
and the message is rejected even if a source contributes a mode to the set.

**Review configuration.** When the composed set contains `"required_within_24h"` or
`"required_post_execution"` and the executing agent lacks an element of the review
configuration that mode needs (ARSIA-Actions.md §3.9.1), the `oversight` axis has a
conflict: its `status` is `"conflict"` and its `result` is `null`. The axis's
`declared` and `fill` keep what the message declared and what was filled, with its
fill source — a mode filled from a default stays a default and is never recorded as
a declaration or as a requirement. The conflict item carries `declared` — the value
the message declared, or `null` when `human_oversight` was omitted; `required` —
`{"mode": <the post-execution mode>, "missing": <"review_endpoint" |
"escalation_destination" | "post_execution_review_period">}`; and `sources` — the
requirement sources that demanded the mode, empty when the mode is only a filled
value.

**`audit` and `explainability`.** A requirement of `true` replaces a `false` default.
An explicit `false` declaration conflicts with it; on the `audit` axis the conflict
is resolved by the Rule 7 override (`true`, with a `compliance_warning`), and on the
`explainability` axis the message is rejected.

**`retention`.** Retention requirements are floors on the same retained object. Each
is compared by the instant it produces from that object's own retention anchor
(§4.3.6.4.1); durations are never compared directly. A declared value that satisfies
every floor is the composed retention. A declared value below a floor is rejected
(Rule 4). When no value is declared, the composed retention is the floor whose
`retained_until` is latest. When no value is declared and no floor applies, the
composed retention is the platform default of ARSIA-State.md §7.3 (`P90D`), with fill
source `platform-default`. Requirements that apply to different retained objects are
not composed with each other. A declaration is evaluated against the floors once, when
the request is resolved, from the anchor of the object that is retained then. A record of
the same request that the agent writes later is another retained object: the request is
not evaluated again, and that record is retained at least until each floor counted from
its own anchor (ARSIA-State.md §7.1, `retained_until`). A rejected declaration is never
applied: the audit
record of the rejection is retained under the rule for `effective_retention`
(ARSIA-State.md §7.1), which governs the retention of that evidence and is not an
acceptance or correction of the rejected value.

**`residency`.** Each restriction — a declared or filled `data_residency` and every
residency requirement — is normalized to a set of ISO 3166-1 alpha-2 codes; a
regional code is expanded to its member list (ARSIA-Routing.md §5.2), and the
revision of that list is recorded. An absent value is *no restriction*, which is not
the empty set. The composed result is the intersection of all restrictions; an empty
intersection is a conflict. A state SET that declares `payload.args.data_residency`
for an entry subject to ARSIA-State.md §8.3 rule 1 selects the zone of that entry
within the composed result: the declared zone, normalized as above, MUST be a subset
of the composed result, and a zone that is not is a conflict on this axis. It is
never widened to, nor replaced by, the composed result.

##### 4.3.10.6 Rejection and diagnostics

A message that fails the evaluation is rejected with error code `"invalid_request"`
(§11.2) in every case; the diagnostic is carried in `details`. Each failure has
exactly one diagnostic, and the specific diagnostics of §4.3.8 take precedence over
the generic one:

| Failure | `details` diagnostic |
|---------|----------------------|
| Unknown profile in strict mode (Rule 1) | `unknown_profile: true` |
| Personal data without legal basis (Rule 2) | `missing_legal_basis: true` |
| High-risk oversight restriction unmet: absent, insufficient default or explicit `"not_required"` (Rule 3) | `high_risk_missing_oversight: true`, with `declared` and `sources` |
| Declared retention below a floor (Rule 4) | `insufficient_retention: true`, with the members defined in Rule 4 |
| Classification escalation (Rule 6) | `classification_escalation: true` |
| Special-category data without an Art. 9(2) basis (Rule 8) | `sensitive_requires_art9_basis: true` |
| Any other conflict between an explicit declaration and a requirement, an empty residency intersection, an entry zone outside the composed residency restriction (ARSIA-State.md §8.3), or a post-execution mode lacking its review configuration (§4.3.10.5) | `obligation_conflict: true`, with `axis`, `declared`, `required` and `sources` |

The `details` object of each diagnostic MUST carry exactly the members its rule defines
— the diagnostic member, with the value `true`, and the members listed for it above and
in §4.3.8 — and MAY also carry `localized_description` (§11.1).
`arsia-message.schema.json` defines each of these objects as `error-details-<diagnostic>`,
with the diagnostic's underscores written as hyphens.

When several failures apply, the reported diagnostic is the first in the order of
the rules of §4.3.8, with `obligation_conflict` last; the provenance records every
conflict found. Every rejection produced by this evaluation, for a message of any
intent, MUST produce an audit record (ARSIA-State.md §7.1, `rejection_cause:
"compliance"`) correlated with the rejected message, whatever value of
`audit_required` that message declares.

##### 4.3.10.7 Provenance

The receiving agent MUST record the resolution, in the `obligation_resolution`
member defined in ARSIA-State.md §7.1, on every audit record that State §7.1
designates as covered for an accepted request, and on the audit record of every
rejection. The record holds the resolution inline. It allows each axis to be rebuilt:
the declared value, distinguishing omission from an explicit value; the default used
and its source; each requirement with the identification of its source and, for a
requirement derived from a fact, the fact and its evidence; the composed result,
including accumulated oversight modes; and any override or conflict.

Three situations are recorded distinctly and never by an invented value: an axis
with **no value** (nothing declared or filled, and no requirement); an axis with **no
obligation** (no requirement, whatever its value); and an axis whose **result was not
obtained** because of a conflict. Conflicts raised by validation rules that have no
composition axis (Rules 1, 2, 6 and 8) are recorded with the compliance sub-field or
fact they concern instead of an axis; their diagnostics are unchanged.

On records subject to the audit hash chain (ARSIA-State.md §7.2), the resolution is
part of the committed record content. The retention fields of the record
(`declared_retention`, `effective_retention`, `retention_source`, `retention_anchor`)
are derived from the same resolution as defined in ARSIA-State.md §7.1, which also
covers the retention of rejection records.

The executing agent MUST also carry the resolution in the `obligation_resolution`
member of the payload (§4.4.8) of the `pending_approval` it sends, of the `response`
or `error` with which it reports the outcome of the action, and of the receipt that
ends a transfer or a reversal (ARSIA-Assets.md §3.2.1), so that its signed message
records the effective requirements and their sources. It carries the resolution that
it computed when it resolved the request: a later change of one of its
`executor-policy` sources does not change it. The requester's envelope is never
modified.

### 4.4 Payload Structure

The `payload` object within the envelope carries the application-specific content of
the message. When present, the `payload` object MUST contain a `type` field and MAY
contain additional fields depending on the message intent.

#### 4.4.1 `type` — Payload Type Identifier

- **Type:** string
- **REQUIRED** within the `payload` object.
- **Format:** Reverse domain notation with an optional action path.
- **Pattern:** `^[a-zA-Z][a-zA-Z0-9]*(\.[a-zA-Z][a-zA-Z0-9]*)*(\/[a-zA-Z][a-zA-Z0-9_-]*)*$`
- **Examples:**
  - `"com.example.notes/get"` — Retrieve notes from the example.com notes service.
  - `"arsiaprotocol.echo"` — The ARSIA echo capability (used in conformance testing).
  - `"eu.mifid.risk/assess"` — Request a MiFID II risk assessment.
  - `"com.acme.billing/create-invoice"` — Create an invoice in Acme's billing system.
  - `"com.example.notes/create/rollback"` — Rollback request for a previously
    executed `com.example.notes/create` action (see ARSIA-Actions.md §4.2).
- **Constraints:** The `type` field uniquely identifies the payload schema and
  semantics. The reverse domain notation ensures global uniqueness across
  organisations. The optional path segments (after the first `/`) identify a
  specific action or resource within the domain; additional `/`-separated segments
  MAY be used to address sub-actions such as the rollback convention defined in
  ARSIA-Actions.md §4.2. Implementations MUST reject messages with payload types
  they do not recognise, responding with error code `not_implemented` (§11.2).
- **Errata (ERRATA-01):** An earlier pattern,
  `^[a-zA-Z][a-zA-Z0-9]*(\.[a-zA-Z][a-zA-Z0-9]*)*(\/[a-zA-Z][a-zA-Z0-9_]*)?$`,
  (a) omitted the hyphen from the path-segment character class and (b)
  allowed at most one path segment. Both restrictions contradicted the spec's
  own normative examples (`com.acme.billing/create-invoice` in ARSIA-Actions.md
  §2.1 and `com.example.notes/create/rollback` in ARSIA-Actions.md §4.2). The
  corrected pattern above is a strict superset of the earlier pattern — every
  previously valid `payload.type` value remains valid. The erratum was a text
  correction only; it did not change the wire protocol version, then `1.0`.

> **Informative note.** The `payload.type` format is distinct from the capability string
> grammar defined in ARSIA-Actions.md §1.1. See that section for a comparison of the two
> formats.

#### 4.4.2 `version` — Payload Version

- **Type:** string
- **OPTIONAL.**
- **Format:** Major and minor version, dot-separated.
- **Pattern:** `^(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)$`
- **Constraints:** The `version` field indicates the version of the payload schema
  identified by `type`. **When absent, the version is exactly `"1.0"`** — the base
  version of every payload type. (Draft-01's "latest version known to the receiving
  agent" default was non-deterministic: two receivers knowing different versions
  would execute different semantics for the same bytes; it is removed.) Senders
  invoking any later payload version MUST declare it explicitly. The evolution
  rules of ARSIA-Actions.md §2.4 — MAJOR/MINOR bump semantics, migration
  coexistence, and the `not_implemented` + `supported_versions` error for
  unsupported versions — apply uniformly to **every** payload type (actions,
  receipts, events, notifications), not only to actions. Supported versions are
  discoverable proactively via the ActionDescriptor's `supported_versions` field
  (ARSIA-Actions.md §2.1) for actions, and via documentation for non-action
  payload types.

#### 4.4.3 `args` — Request Arguments

- **Type:** any valid JSON value (object, array, string, number, boolean, or null)
- **OPTIONAL.** SHOULD be present when `intent` is `"request"` or
  `"pending_approval"`.
- **Constraints:** The `args` field carries the input parameters for the requested
  action. The structure and semantics of `args` are defined by the payload type
  schema and are outside the scope of this specification.

#### 4.4.4 `result` — Response Result

- **Type:** any valid JSON value
- **OPTIONAL.** SHOULD be present when `intent` is `"response"`.
- **Constraints:** The `result` field carries the output of a successfully processed
  request. The structure and semantics of `result` are defined by the payload type
  schema.

#### 4.4.5 `data` — Event Data

- **Type:** any valid JSON value
- **OPTIONAL.** SHOULD be present when `intent` is `"event"`.
- **Constraints:** The `data` field carries the content of an event notification. The
  structure and semantics of `data` are defined by the payload type schema.

#### 4.4.6 `error` — Error Details

- **Type:** object
- **REQUIRED** when `intent` is `"error"`.
- **Constraints:** The `error` object describes why processing of a prior message
  failed. It contains the following fields:

  - **`code`** (string, REQUIRED): One of the standard error codes defined in §11.2.

  - **`description`** (string, REQUIRED): A human-readable description of the error.
    This description is intended for developers and operators; it MUST NOT contain
    sensitive information such as internal stack traces, database queries, or
    credentials.

  - **`details`** (object, OPTIONAL): A structured object containing additional
    context about the error. The content of `details` varies by error code. For
    example, a `forbidden` error for a capability that the access token does not cover
    MUST include `required_capabilities` and `provided_capabilities` arrays (§6.4);
    §11.2 states the details of the other causes of that code. A `not_implemented`
    error MUST include `supported_versions` (§7.4). A `rate_limited` error SHOULD
    include `retry_after_seconds`.

#### 4.4.7 Mutual Exclusivity of Content Fields

Exactly one of `args`, `result`, `data`, or `error` MUST be present per message. The
correspondence between intent and content field is:

| Intent               | Expected content field | Notes                        |
|----------------------|-----------------------|------------------------------|
| `request`            | `args`                | Input parameters             |
| `response`           | `result`              | Output value                 |
| `event`              | `data`                | Event notification content   |
| `error`              | `error`               | Error description            |
| `pending_approval`   | `args`                | Same as request              |
| `approval_decision`  | `result`              | Approval or rejection result |

A payload containing more than one content field is structurally invalid:
implementations MUST reject it with error code `invalid_request`. This is a
deliberate Draft-02 hardening — Draft-01's "warn and process the intent's field"
rule made receivers diverge on which content they acted on while the message schema
already rejected the combination; prose and schema now enforce the same hard rule.
A payload with no content field at all is likewise rejected with
`invalid_request`. `explanation` (ARSIA-Actions.md §5.2) and `obligation_resolution`
(§4.4.8) are not content fields.

#### 4.4.8 `obligation_resolution` — Executor Provenance

- **Type:** object, as defined for the `obligation_resolution` member of
  ARSIA-State.md §7.1.
- **REQUIRED** on a `pending_approval` (ARSIA-Actions.md §3.2) and on the `response`
  or `error` with which an executing agent reports the outcome of an action it
  resolved (ARSIA-Actions.md §3.4, §3.7, §4.3), including the asynchronous terminal
  result. It is also REQUIRED on the receipt that ends a transfer or a reversal,
  whether that receipt is the direct response or a subsequent receipt, which is a
  `request` (ARSIA-Assets.md §3.2.1). OPTIONAL on other messages.
- **Scope.** The requirement follows what a message does, not its payload type. An
  *action* is the operation that a `request` asks of its recipient; the *executing
  agent* is the recipient that performs that operation, or refuses it, after it has
  resolved the request (§4.3.10). A payload type reserved to the protocol is not
  exempt: an operation of ARSIA-State.md §3, a transfer, a reversal and the messages
  of an escrow (ARSIA-Assets.md §3, §4.2), an echo, a health check
  (ARSIA-Actions.md §1.4) and a wrapped tool call (Appendix B.1) are actions, like
  those that an application defines. Nor does a payload type that an application
  defines make a message the outcome of an action. The member is not required of a
  message that reports the outcome of no action that its sender resolved:

  - the acknowledgment of the asynchronous pattern (ARSIA-Actions.md §4.3), and a
    receipt that does not end the transfer (ARSIA-Assets.md §3.2.1);
  - the `response` that acknowledges a `request` whose payload only reports
    something to its recipient: a subsequent receipt (ARSIA-Assets.md §3.2.1) or an
    onboarding decision (ARSIA-Identity.md §7.6);
  - an `error` with which an agent rejects a message that it has not resolved, in the
    verifications of §5.2 or in the authorization of §6.4;
  - a relay receipt and a relay error (ARSIA-Routing.md §2.3.3): a broker relays a
    request and executes none;
  - an `event`, an `approval_decision`, and the `error` that answers a decision that
    was rejected (ARSIA-Actions.md §3.4, §3.9.3).

  Core conformance alone does not require compliance field processing (§12.1). An
  agent that is not required to perform an obligation resolution for an operation and
  performs none has no resolution to report. When an executing agent resolves the
  request, the reporting requirements of this section apply. Not required is not
  forbidden: the member stays OPTIONAL on every message that this paragraph names.
- **Signature.** A message carrying `obligation_resolution` MUST be signed by the
  executing agent, whatever its intent. Its receiver MUST verify that signature per
  §5.2 before relying on the resolution, and MUST treat an unsigned or unverifiable
  resolution as absent.
- **Description:** The effective obligation resolution of the request (§4.3.10.7) as
  computed by the executing agent, with its `executor-policy` sources. It is not a
  content field and does not count towards §4.4.7. The agent computes it once, when
  it resolves the request, and every message of the operation that carries it
  carries that resolution, whole and unchanged: it is not computed again when a
  message is issued, delivered again or retrieved. In a subsequent receipt it is the
  resolution of the request that `payload.args.original_request_id` names, not that
  of the receipt, which its recipient resolves as it resolves any message
  (§4.3.10.4).

### 4.5 Message Size Limits

The default maximum size of an ARSIA message envelope, serialized as a UTF-8 JSON
string, is 1,048,576 bytes (1 MiB). This limit applies to the entire serialized
envelope, including all fields and whitespace.

Implementations MAY increase this limit to accommodate use cases that require larger
payloads (e.g., document processing, image analysis metadata). The actual maximum
message size supported by an agent MUST be advertised in the agent's discovery
metadata via the `max_message_bytes` field (§7.1).

Sending agents SHOULD check the recipient's `max_message_bytes` value before sending
messages that may approach or exceed the default limit. Receiving agents MUST reject
messages that exceed their advertised limit with error code `payload_too_large`
(§11.2).

For payloads that inherently exceed practical message size limits, implementations
SHOULD use a reference pattern: include a URL or identifier in the `args` or `result`
field that points to the large content stored externally, rather than embedding the
content directly in the message envelope.

---

## 5. Message Security

ARSIA messages are secured through digital signatures that provide authentication,
integrity, and non-repudiation. This section defines the normative procedures for
signing and verifying ARSIA messages, as well as the optional payload encryption
mechanism.

### 5.1 Digital Signatures (EdDSA)

The primary signing algorithm for ARSIA is Ed25519, an Edwards-curve Digital Signature
Algorithm (EdDSA) using Curve25519. Implementations MUST use a standards-compliant
Ed25519 implementation. The reference implementation uses the `@noble/ed25519` library
for TypeScript and equivalent verified implementations for other languages.

Message canonicalization prior to signing uses the JSON Canonicalization Scheme (JCS)
defined in [RFC 8785]. JCS produces a deterministic byte sequence from any JSON value,
ensuring that semantically identical messages produce identical signing inputs
regardless of field ordering, whitespace, or numeric representation differences in the
original serialization.

#### Signing Procedure (Normative)

The following procedure MUST be followed to produce a digital signature for an ARSIA
message:

**Step 1: Clone the message object.** Create a deep copy of the complete message
envelope as a JSON-compatible object. This copy will be modified for signing; the
original message is preserved.

**Step 2: Populate `security` and remove only `sig`.** Set the `security` object's
metadata fields in the clone — `alg`, `kid`, and, when used, `encrypted`,
`enc_alg`, and `enc_method` — to their final values, then delete **only the
`security.sig` property** from the clone. The rest of the `security` object remains
present in the signing input: `alg`, `kid`, and the encryption metadata are
integrity-protected by the signature, so they cannot be altered in transit without
invalidating it. Only the signature value itself is excluded, because including it
would create a circular dependency. The exclusion is precisely the removal of the
`sig` property — not `sig: null`, not `sig: ""`, and not a partially rebuilt
`security` object; every other property is byte-semantically present before
canonicalization.

*Draft-01 compatibility:* Draft-01 removed the entire `security` object from the
signing input, leaving `alg` and `kid` malleable. A Draft-01 signature never
verifies under the Draft-02 procedure and vice versa; verifiers MUST NOT fall back
to the Draft-01 input on failure (§4.1.1 rule 6, §5.2).

**Step 3: Canonicalize the remaining object.** Apply the JSON Canonicalization Scheme
[RFC 8785] to the modified clone. This produces a deterministic byte sequence (a
UTF-8 encoded string) that serves as the signing input. The JCS procedure:
- Serializes the JSON value with no whitespace.
- Orders object members by their member names, recursively, comparing each name as
  an array of UTF-16 code units treated as unsigned integers, independent of locale
  settings ([RFC 8785] §3.2.3). This order differs from Unicode code point order when
  member names contain characters outside the Basic Multilingual Plane (encoded as
  surrogate pairs).
- Represents numbers in their shortest form per ECMAScript rules.
- Escapes string characters as required by [RFC 8785] §3.2.2.

**Step 4: Sign the canonicalized bytes.** Compute the Ed25519 signature over the
canonicalized byte sequence using the sender's Ed25519 private key. The Ed25519
algorithm produces a 64-byte signature value.

**Step 5: Encode the signature.** Encode the 64-byte signature using base64url encoding
without padding, as specified in [RFC 4648] §5. The resulting string is 86 characters
long.

**Step 6: Insert the signature.** Set `security.sig` in the actual message to the
base64url-encoded signature string from Step 5. The `alg` and `kid` values in the
message MUST be byte-identical to the values that were present in the signing input
at Step 2 (`alg` = `"EdDSA"` for Ed25519; `kid` = the identifier of the signing key
as published in the sender's JWKS endpoint, §7.3).

#### Supported Algorithms

The ARSIA protocol supports three digital signature algorithms, with the following
conformance levels:

| Algorithm   | Identifier | Key Type     | Conformance | Notes                   |
|-------------|-----------|--------------|-------------|--------------------------|
| Ed25519     | `EdDSA`   | OKP/Ed25519  | MUST        | Primary algorithm        |
| ECDSA P-256 | `ES256`   | EC/P-256     | SHOULD      | Broad ecosystem support  |
| RSA PKCS#1  | `RS256`   | RSA (≥2048)  | MAY         | Legacy interop only      |

All conformant ARSIA implementations MUST support Ed25519 signature generation and
verification. ES256 support is RECOMMENDED for interoperability with systems that have
existing ECDSA infrastructure. RS256 support is permitted only for legacy
interoperability and MUST NOT be used for new deployments unless required by external
constraints.

When ES256 is used, the signing and verification procedures are identical to those
described above except that:
- Step 4 uses ECDSA with the P-256 curve and SHA-256 hash per [RFC 7518] §3.4.
- Step 5 produces a signature of exactly 86 characters (64 bytes in the R||S fixed-length concatenation format per [RFC 7515] §A.3).
- Step 6 sets `alg` to `"ES256"`.

When RS256 is used:
- Step 4 uses RSASSA-PKCS1-v1_5 with SHA-256 per [RFC 7518] §3.3.
- The RSA key MUST be at least 2048 bits.
- Step 6 sets `alg` to `"RS256"`.

### 5.2 Signature Verification

Receiving agents MUST verify digital signatures on all messages with `intent` values
of `"request"`, `"response"`, `"pending_approval"`, and `"approval_decision"`.
Signature verification on `"event"` messages is RECOMMENDED but not required, to
accommodate high-throughput event streams where verification latency may be
prohibitive — except for compliance-relevant event payloads (breach notification,
ICT incident, key revocation, on-wire audit events), which MUST be signed and
verified per ARSIA-Identity.md §3.1. Signature verification on `"error"` messages
is RECOMMENDED, and REQUIRED for an `error` that carries `obligation_resolution`
(§4.4.8). Signature verification is also REQUIRED for the post-execution review
events of ARSIA-Actions.md §3.9.3.

#### Message Processing Pipeline (Normative Order)

Signature verification sits inside a staged pipeline. **Pre-signature validation is
limited to what a safe verification needs**; full schema, authorization, and
compliance validation run only after the signature verifies. This bounds the work an
unsigned attacker can trigger, avoids leaking semantic validation errors to
unauthenticated senders, avoids rejecting forward-compatible messages prematurely,
and ensures profile resolution never runs over unauthenticated input. The order is:

1. Enforce transport size limits (§8.1, `payload_too_large`).
2. Parse the JSON document. A recipient MAY limit the nesting depth of the documents
   it parses ([RFC 8259] §9) and MUST reject a document that exceeds its limit with
   error code `invalid_request`, in this step. The limit MUST NOT be lower than 32
   levels. Each open object or array counts one level: the root container is level 1,
   and scalar values add no level. *ARSIA profile:* [RFC 8259] permits depth limits;
   the floor of 32 is an interoperability decision of this specification.
3. Enforce I-JSON conformance ([RFC 7493] §2.1): the document is UTF-8, and no
   member name or string value — written literally or as an escape, at any depth —
   contains a surrogate code point outside a valid surrogate pair, or a
   noncharacter.
4. Reject documents containing duplicate object member names at any depth, compared
   after escape processing ([RFC 7493] §2.3).
5. Check the minimal presence and shape of the fields required to verify: `v`,
   `from`, and the `security` object (`alg`, `kid`, `sig`) when required by the
   intent.
6. Select the version and signing profile from `v` (§4.1.1) — a v2 verification
   failure is never retried under v1 rules.
7. Reconstruct the signing input (Steps 3-4 below).
8. Resolve the signing key (Step 2 below).
9. Enforce algorithm coherence (Step 5 below).
10. Verify the signature (Step 5 below).
11. Only then: full schema and semantic validation of the envelope and payload.
12. Token, capability, and compliance validation (§6.4, §4.3.8).
13. Payload processing.

A document that fails step 2, 3 or 4 MUST be rejected with error code
`invalid_request` (§11.2). `NaN` and `Infinity` are not JSON and fail step 2. Passing
steps 2–4 establishes only that the document is well-formed I-JSON text: it does not
make the message valid, authenticated or authorized. Steps 2–4 add no limit on the
magnitude or precision of JSON numbers; numbers remain subject to the RFC 8785
canonicalization of step 7 and to the constraints of the fields that carry them
(e.g. ARSIA-State.md §2.1.2).

#### Verification Procedure (Normative)

The following procedure MUST be followed to verify the digital signature of an ARSIA
message:

**Step 1: Extract the signature.** Read the `security.sig` field from the message
envelope. Decode the base64url-encoded string (without padding) to obtain the raw
signature bytes. For Ed25519, this MUST produce exactly 64 bytes. If decoding fails or
produces an unexpected length, reject the message with error code `unauthorized`.

**Step 2: Resolve the public key.** Read the `security.kid` field from the message
envelope. Resolve the corresponding public key by fetching the sender's JWKS endpoint
(§7.3) at the origin resolved from the `from` agent identifier per §6.6 — and locating the JWK
entry whose `kid` matches `security.kid`. If the key identifier cannot be resolved
(sender's JWKS is unreachable, or no matching `kid` is found), reject the message with
error code `unauthorized`. Implementations SHOULD cache JWKS responses according to
the `Cache-Control` headers returned by the JWKS endpoint.

**Step 3: Clone and strip only `sig`.** Create a deep copy of the complete message
envelope and remove **only the `security.sig` property** from the copy — the
`security` object itself, with `alg`, `kid`, and any encryption metadata, remains in
place. This produces the same object that was used as signing input by the sender
(§5.1 Step 2). Removing the whole `security` object (the Draft-01 procedure) yields
a different input and MUST NOT be used, even as a fallback after failure.

**Step 4: Canonicalize.** Apply the JSON Canonicalization Scheme [RFC 8785] to the
modified clone, producing the canonical byte sequence.

**Step 5: Check algorithm coherence, then verify.** Before verifying:

- `security.alg` MUST be in the implementation's algorithm allowlist (§5.1
  Supported Algorithms); unknown or disallowed algorithms MUST be rejected with
  `unauthorized`.
- `security.alg` MUST be compatible with the resolved key's type (`kty`/`crv` from
  the JWK): `EdDSA` requires OKP/Ed25519, `ES256` requires EC/P-256, `RS256`
  requires RSA. The verification algorithm is never selected from untrusted input
  alone — it is the intersection of the declared `alg`, the allowlist, and the
  resolved key's type; any mismatch MUST be rejected with `unauthorized`.
- The `security.kid` MUST identify a key belonging to `message.from` (the agent-id
  prefix of the `kid` equals `from`, and the key is published in that agent's
  JWKS).

Then, using the public key resolved in Step 2, verify the signature from Step 1
against the canonical byte sequence from Step 4. For Ed25519, use the Ed25519
verify function. For ES256, use ECDSA verify with P-256/SHA-256. For RS256, use
RSASSA-PKCS1-v1_5 verify with SHA-256. Note that `alg`, `kid`, and the encryption
metadata are themselves part of the verified bytes (§5.1 Step 2): a signature that
verifies proves those fields are the ones the sender signed.

**Step 6: Accept or reject.** If verification succeeds, proceed with message
processing. If verification fails, the receiving agent MUST reject the message with
error code `unauthorized` (§11.2). The error response SHOULD NOT include details about
why verification failed, to avoid leaking information useful to an attacker. The
implementation SHOULD log the failure with sufficient detail for operational debugging
(key ID, algorithm, sender identity).

#### Verification Caching

Implementations MAY cache the result of JWKS lookups and public key resolution to
avoid repeated network requests. Caching interacts with key revocation: a
compromised key continues to produce VALID signatures, so a refresh triggered only
by verification failure never fires for exactly the keys that matter most. The
following rules bound the exposure window:

- **Maximum cache lifetime.** Cached JWKS entries MUST be refreshed when a `kid`
  is encountered that is not present in the cached JWKS, when the cached JWKS's
  `Cache-Control` max-age has expired, and in any case at least once every
  **3600 seconds** — the JWKS endpoint's `max-age` ceiling (§7.3). (Draft-01
  stated both 1 h and 24 h bounds; 3600 s is the single normative ceiling, and it
  is also the worst-case revocation propagation delay for polling-only
  recipients.)
- **Revocation signal.** Removal of a key from the published JWKS is the
  authoritative revocation signal (ARSIA-Identity.md §2.5). After a recipient
  refreshes and no longer finds a `kid`, signatures by that key MUST be rejected —
  including for messages already queued but not yet verified.
- **Emergency rotation.** On compromise, the agent MUST remove the key
  immediately, publish the successor key, and SHOULD additionally emit a signed
  `event` with payload type `arsiaprotocol.identity/key-revocation`
  (ARSIA-Identity.md §2.5) to its known counterparties, naming the revoked `kid` and
  the effective instant. Recipients that authenticate this event
  (ARSIA-Identity.md §2.5) MUST invalidate the cached key at once rather than waiting
  for the next refresh.
- **Stale-key behaviour.** A verification performed against a cached key is only
  as fresh as the cache; implementations MUST record, in the audit record of a
  compliance-relevant message whose signature they verified, the `kid` of the
  verifying key (`verified_kid`) and the instant of the JWKS fetch that supplied that
  key (`jwks_fetched_at`) — the fetch instant, also when the key was served from the
  cache, never the instant of verification or of the record (ARSIA-State.md §7.1) —
  so that post-incident review can bound which acceptances predate revocation
  awareness. A record of a message whose signature was not verified, or failed
  verification, carries neither.
- **Compromise-window accounting.** Operators MUST treat all signatures produced
  by a compromised key as invalid from the compromise instant
  (ARSIA-Identity.md §2.5, §7.3): acceptance during the propagation window does
  not legitimise them, and the audit trail (previous rule) identifies the affected
  messages for remediation.

### 5.3 Payload Encryption (Optional)

ARSIA supports optional payload encryption for messages that carry sensitive content
requiring confidentiality beyond what TLS provides (e.g., end-to-end encryption
through compliance brokers). Any message may carry an encrypted payload, error
messages included.

When payload encryption is enabled, the `security.encrypted` field MUST be set to
`true`, and the `security.enc_alg` and `security.enc_method` fields MUST be present.

#### Encryption Procedure

When `security.encrypted` is `true`:

1. The `payload` field MUST contain a JWE Compact Serialization string [RFC 7516]
   rather than a JSON object. The JWE MUST be produced using the algorithm specified
   in `security.enc_alg` for key encryption and `security.enc_method` for content
   encryption.

2. The RECOMMENDED key encryption algorithm is `ECDH-ES` (Elliptic Curve
   Diffie-Hellman Ephemeral Static) per [RFC 7518] §4.6. The RECOMMENDED content
   encryption method is `A256GCM` (AES-256-GCM) per [RFC 7518] §5.3.

3. The recipient's public encryption key MUST be obtained from the recipient's JWKS
   endpoint (§7.3). Encryption keys are identified by `"use": "enc"` in the JWK
   entry (as opposed to `"use": "sig"` for signing keys).

4. The signing procedure (§5.1) operates on the message with the encrypted payload
   string — the signature covers the JWE string, not the plaintext payload. This
   ensures that brokers and intermediaries can verify the signature without decrypting
   the payload.

#### Decryption Procedure

Recipients receiving a message where `security.encrypted` is `true`:

1. MUST first verify the digital signature per §5.2 (on the envelope containing the
   encrypted payload string).
2. MUST then decrypt the `payload` JWE string using their private encryption key and
   the algorithm specified in `security.enc_alg` and `security.enc_method`.
3. MUST parse the decrypted plaintext under the rules of §5.2 steps 2–4 and MUST
   validate the **decrypted view** of the message: a copy of the received envelope in
   which `payload` is the decrypted object and `security.encrypted` is taken as
   `false`. Every requirement that applies to an unencrypted message applies to that
   view, among them the payload structure of §4.4, the requirements of the message's
   `intent` and `payload.type`, and the error structure of §11.1 when `intent` is
   `"error"`. Encryption exempts no requirement on the payload. The view exists only
   for this validation: the received envelope is unchanged; the signature is verified
   over the received envelope alone (step 1), never over the view; `payload_hash` and
   `plaintext_hash` are computed as §5.3.1 specifies; and audit records document the
   received envelope. Once the validation has succeeded the recipient processes the
   decrypted payload, and its `type` is the `payload.type` that scopes an idempotency
   key (§10.2 item 1).
4. If decryption fails — the `payload` is not a well-formed JWE, its protected header
   does not match `security.enc_alg` and `security.enc_method`, or key agreement or
   authenticated decryption fails — the recipient MUST reject the message with error
   code `unauthorized` (§11.2). If decryption succeeds and the plaintext fails step 3,
   the recipient MUST reject the message with error code `invalid_request`.

#### Encryption Algorithms

The following combinations are defined:

| `enc_alg`          | `enc_method`     | Conformance   | Notes                     |
|--------------------|-----------------|---------------|---------------------------|
| `ECDH-ES`         | `A256GCM`       | RECOMMENDED   | Best performance          |
| `ECDH-ES+A256KW`  | `A256GCM`       | MAY           | Multi-recipient support   |
| `RSA-OAEP-256`    | `A256GCM`       | MAY           | Legacy interop            |

#### 5.3.1 Payload Hashing Under Encryption

When `security.encrypted` is `true`, the `payload` field contains a JWE Compact
Serialization string rather than a JSON object. RFC 8785 (JSON Canonicalization
Scheme) does not apply to strings. Audit records and integrity verification MUST
use the following rules:

**`payload_hash`.** When `security.encrypted` is `true`, `payload_hash` MUST be
`SHA-256(UTF-8(payload))` where `payload` is the JWE Compact Serialization string
as it appears in the message envelope. This hash is verifiable by any party that
observes the message (sender, broker, recipient) without requiring decryption keys.
When `security.encrypted` is `false` or absent, the existing rule applies:
`payload_hash` is `SHA-256(RFC8785(payload))` where `payload` is the canonicalized
JSON object.

**`plaintext_hash`.** When `security.encrypted` is `true`, the sender SHOULD
include a `plaintext_hash` field in its audit record. The value is
`SHA-256(RFC8785(plaintext))` where `plaintext` is the unencrypted payload JSON
object before encryption. The recipient SHOULD include the same field in its audit
record after decryption. ARSIA-Assets.md §6.1.5 requires it of the `asset_transfer`
records of an encrypted AssetTransferRequest or AssetTransferReversal, from the
adoption of that section and with the exception that it states for a message accepted
earlier. ARSIA-Actions.md §5.3 requires it likewise of the records of the messages in
which an executing agent gives an explanation. Where neither section applies, the two
recommendations above stand. `plaintext_hash` MUST NOT be present when
`security.encrypted` is `false` or absent — in that case, `payload_hash` already
contains the hash of the plaintext.

**Dispute resolution.** In the event of a dispute over the content of an encrypted
message:

1. Both parties export their audit records for the message, with the chain evidence
   their conformance level provides (ARSIA-State.md §7.2).
2. Matching `payload_hash` values show that the records identify the same ciphertext,
   subject to the hash's collision resistance. They do not, by themselves, prove
   transmission or receipt.
3. `plaintext_hash` values, if both present and matching, show that both parties
   recorded the same plaintext.
4. If `plaintext_hash` values diverge, the records alone do not establish which is
   authentic: audit records are not individually signed, and a chain shows only what
   ARSIA-State.md §7.2 states. The sender's signature authenticates the bytes the
   sender signed, the JWE string included (§5.3), and authenticated decryption lets a
   party holding the decryption key verify the plaintext that corresponds to it.
   Neither operation authenticates the recipient's record or proves that the recipient
   received the message.

---

## 6. Authorization

ARSIA uses OAuth 2.0 [RFC 6749] with the client credentials grant for agent-to-agent
authorization. Access tokens are JSON Web Tokens (JWTs) [RFC 7519] that encode the
granted capabilities as scopes. This section defines the token structure, request
flow, presentation mechanism, and enforcement rules.

### 6.1 Access Token Structure

ARSIA access tokens are JWTs conforming to [RFC 7519] with the following required
claims:

| Claim   | Type    | Description                                              | Required |
|---------|---------|----------------------------------------------------------|----------|
| `iss`   | string  | Identifier of the Authorization Server that issued the token. | REQUIRED |
| `sub`   | string  | Agent identifier (§3) of the requesting agent.           | REQUIRED |
| `aud`   | string  | Agent identifier (§3) of the target agent.               | REQUIRED |
| `exp`   | number  | Expiration time (NumericDate per [RFC 7519] §2).         | REQUIRED |
| `iat`   | number  | Issued-at time (NumericDate per [RFC 7519] §2).          | REQUIRED |
| `jti`   | string  | Unique token identifier (UUID v4).                       | REQUIRED |
| `scope` | string  | Space-separated list of capability strings.               | REQUIRED |

The following claim is OPTIONAL:

| Claim   | Type    | Description                                              | Required |
|---------|---------|----------------------------------------------------------|----------|
| `cnf`   | object  | Confirmation claim for proof-of-possession per [RFC 9449]. | OPTIONAL |
| `arsia_oversight` | object | Oversight requirement of the gateway CapabilityPolicy (ARSIA-Identity.md §9.1). REQUIRED when `scope` includes a capability that policy marks `oversight_required`. | OPTIONAL |

**`arsia_oversight`.** An object with three members: `requirement` — the mode the
policy demands, `"required_before_execution"`; `capabilities` — the exact capability
strings of `scope` subject to it; and `policy` — its identification: `issuer` (the
agent-id of the gateway that applied it), `version` (its `policy_version`) and
`sha256` (the SHA-256 of its RFC 8785 form). A token whose scope includes a
capability under that requirement MUST carry the claim listing it. A token issued in
exchange for another (ARSIA-Identity.md §9.1) MUST carry, for every capability of its
scope that the original claim lists, the same `requirement` and `policy`. A reduced
scope reduces `capabilities` and never removes the requirement of a remaining
capability.

The `sub` claim MUST match the `from` field of any message presented with this token.
The `aud` claim MUST match the `to` field of any message presented with this token.
The `scope` claim MUST contain, as a space-separated string, capability identifiers
that cover all capabilities listed in the `capabilities` field of any message presented
with this token.

The `scope` value follows [RFC 6749] §3.3: one or more scope tokens separated by
exactly one space (U+0020), with no leading or trailing space. A scope token is one or
more visible ASCII characters other than `"` and `\` (%x21 / %x23-5B / %x5D-7E). The
same grammar applies to the `scope` of a token request and of a token response (§6.2).

Token lifetime SHOULD be short — a maximum of 3600 seconds (1 hour) is RECOMMENDED.
For high-risk compliance profiles, a maximum of 300 seconds (5 minutes) is
RECOMMENDED.

#### Token Signing

Access tokens MUST be signed by the Authorization Server using one of the algorithms
defined in §5.1 (EdDSA, ES256, or RS256). The Authorization Server's signing key MUST
be discoverable via a standard JWKS endpoint (e.g., `{AS_URL}/.well-known/jwks.json`).
Recipients MUST verify the token signature before extracting claims.

### 6.2 Token Request (OAuth 2.0 Client Credentials)

Agents obtain access tokens from an Authorization Server using the OAuth 2.0 client
credentials grant [RFC 6749] §4.4.

#### Request

The agent sends an HTTP POST request to the Authorization Server's token endpoint:

```http
POST /token HTTP/2
Host: as.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=agent%3Aacme.billing
&scope=com.example.notes.read+com.example.notes.write
&audience=agent%3Acontoso.crm
```

Request parameters:

| Parameter      | Type   | Description                                         | Required |
|----------------|--------|-----------------------------------------------------|----------|
| `grant_type`   | string | MUST be `"client_credentials"`.                     | REQUIRED |
| `client_id`    | string | The requesting agent's identifier (§3). URL-encoded.| REQUIRED |
| `scope`        | string | Space-separated list of requested capabilities.      | REQUIRED |
| `audience`     | string | The target agent's identifier (§3). URL-encoded.     | REQUIRED |

Client authentication is performed using one of:
- `client_secret` parameter (for symmetric secrets).
- Mutual TLS (mTLS) client certificate per [RFC 8705].
- Private key JWT per [RFC 7523] §2.2 (RECOMMENDED for ARSIA).

#### Response

On success, the Authorization Server responds:

```http
HTTP/2 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "eyJhbGciOiJFZERTQSIs...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "com.example.notes.read com.example.notes.write"
}
```

Response fields:

| Field          | Type   | Description                                         | Required |
|----------------|--------|-----------------------------------------------------|----------|
| `access_token` | string | The JWT access token.                               | REQUIRED |
| `token_type`   | string | MUST be `"Bearer"` or `"DPoP"`.                     | REQUIRED |
| `expires_in`   | number | Token lifetime in seconds.                          | REQUIRED |
| `scope`        | string | The granted scope (may differ from requested scope). | REQUIRED |

If the Authorization Server denies the request, it responds with an OAuth 2.0 error
per [RFC 6749] §5.2:

```http
HTTP/2 400 Bad Request
Content-Type: application/json

{
  "error": "invalid_scope",
  "error_description": "The requested capability 'com.example.admin' is not available for the target agent."
}
```

### 6.3 Token Presentation

Agents present access tokens to receiving agents via HTTP headers. Two presentation
mechanisms are supported:

#### Bearer Token (Standard)

The simplest presentation mechanism. The access token is sent in the `Authorization`
header:

```http
Authorization: Bearer eyJhbGciOiJFZERTQSIs...
```

Bearer tokens are susceptible to token theft: any party that intercepts the token can
use it. TLS 1.3 (§8.1) mitigates this risk for direct connections. However, for
high-security deployments or when tokens may traverse intermediaries, DPoP is
RECOMMENDED.

#### DPoP (Demonstrating Proof-of-Possession)

DPoP [RFC 9449] binds the access token to the sender's private key, preventing token
replay by other parties. When DPoP is used:

1. The Authorization Server issues a token with `token_type: "DPoP"` and includes a
   `cnf` claim containing the `jkt` (JWK Thumbprint) of the agent's DPoP key.

2. The agent constructs a DPoP proof JWT per [RFC 9449] §4, signed with the same key
   whose thumbprint is in the token's `cnf.jkt` claim.

3. The agent sends both headers:

```http
Authorization: DPoP eyJhbGciOiJFZERTQSIs...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIs...
```

4. The receiving agent MUST verify the DPoP proof as specified in ARSIA-Identity.md
   §3.3 — the checks of [RFC 9449] §4.3, among them that `ath` equals the
   base64url-encoded SHA-256 hash of the presented access token and that the key
   bound by the token's `cnf.jkt` is the proof's key, together with the restrictions
   of the ARSIA profile (EdDSA, the methods `POST` and `GET`, the acceptance window of
   §8.3, single-use `jti`) — and MUST reject a request whose proof fails verification as
   specified there: with error code `unauthorized`, or, under its nonce-challenge
   exception, with the nonce challenge. A request without an envelope is refused as §6.7
   item 5 states. A receiving agent MAY require a server-provided nonce
   (ARSIA-Identity.md §3.3).

A receiving agent MUST NOT accept a DPoP-bound token presented under the `Bearer`
scheme (ARSIA-Identity.md §3.3).

Implementations SHOULD use DPoP for proof-of-possession security, especially when
the compliance profile requires high-risk controls.

### 6.4 Capability Enforcement

The receiving agent MUST enforce capability-based authorization for every request
message. The enforcement procedure is as follows:

1. **Extract the access token** from the `Authorization` header (§6.3).

2. **Verify the token signature** using the Authorization Server's public key.

3. **Validate standard JWT claims:**
   - `iss` MUST exactly match a trusted issuer in the agent's issuer trust
     configuration (§6.5); the signing key MUST be resolved from that issuer's
     configured key origin.
   - `exp` MUST be in the future (with the clock skew tolerance of §8.3 — ±300
     seconds by default, or the applicable compliance profile's
     `clock_skew_seconds`).
   - `iat` MUST be in the past (with the same clock skew tolerance).
   - `sub` MUST equal the message's `from` field.
   - `aud` MUST equal the message's `to` field (the receiving agent's own
     identifier), and MUST be within the audience policy configured for the issuer
     (§6.5).

4. **Extract the granted scope** from the token's `scope` claim. The value MUST
   conform to the grammar of §6.1 as a whole; a token whose `scope` does not conform
   MUST be rejected with error code `unauthorized` (§11.2) before the value is split.
   Other white space MUST NOT be normalised into separators. Split the conforming
   value at its single spaces into a set of capability strings.

5. **Compare against required capabilities.** For each capability listed in the
   message's `capabilities` array (§4.2.3), verify that the granted scope set
   satisfies it per the **capability matching algorithm of ARSIA-Actions.md §1.2**,
   which is the single normative matching rule for this comparison: a scope entry
   satisfies a requested capability by exact string match, or by single-trailing
   wildcard expansion (`prefix.*`) for capabilities outside the reserved
   `arsiaprotocol.` namespace. Reserved (`arsiaprotocol.`) capabilities are
   satisfied ONLY by an exact scope entry — wildcard expansion never applies to the
   reserved namespace. Requested capabilities are always concrete (§4.2.3);
   wildcards appear only in token scopes.

6. **Accept or reject:**
   - If all required capabilities are present in the granted scope: proceed with
     message processing.
   - If any required capability is missing: reject the message with error code
     `forbidden` (§11.2). The error response MUST include the following fields in
     `payload.error.details`:

     <!-- example: arsia-message.schema.json#/$defs/error-details-forbidden -->
     ```json
     {
       "required_capabilities": ["com.example.notes.read", "com.example.notes.write"],
       "provided_capabilities": ["com.example.notes.read"]
     }
     ```

     The `required_capabilities` array lists all capabilities from the message's
     `capabilities` field. The `provided_capabilities` array lists the capabilities
     that were present in the token's scope. This information helps the requesting
     agent or its operator diagnose the authorization failure.

**Oversight claim.** When the token carries `arsia_oversight`, the executing agent
supplies to the effective obligation resolution (§4.3.10.4, step 2) one
`executor-policy` requirement demanding the claim's `requirement` for each capability
of the message's `capabilities` listed in the claim, before any effect of the action.
A token that lacks the claim for a capability that the onboarding decision bound to
it lists in `oversight_required` is handled per ARSIA-Identity.md §7.7.

§6.7 states how this procedure applies to a request that carries no message.

---

### 6.5 Authorization Server Trust

Verifying a token signature with a key published by the token's own issuer proves
only self-consistency — it does not establish that the issuer is entitled to
authorise anything. A receiving agent MUST therefore maintain an explicit **issuer
trust configuration** and MUST evaluate every access token against it. For each
trusted Authorization Server, the configuration records at minimum:

1. **Issuer identifier** — the exact value expected in the token's `iss` claim.
2. **Key origin** — the JWKS endpoint (or pinned keys) for this issuer, obtained
   from explicit configuration or from the issuer's authorization-server metadata
   [RFC 8414] retrieved over TLS from the configured issuer origin. Keys MUST NOT
   be resolved from any URL carried inside the token itself.
3. **Audience policy** — which of the recipient's own identifiers this issuer is
   trusted to audience tokens for.
4. **Allowed algorithms** — the signature algorithms accepted from this issuer.

Token validation (§6.4 step 3) MUST include: the token's `iss` claim MUST exactly
match a configured trusted issuer, and the signing key MUST be resolved from that
issuer's configured key origin. A token whose `iss` is not in the trust
configuration MUST be rejected with error code `unauthorized` — regardless of
whether its signature verifies against any published key. If the configured key
origin is unreachable and no valid cached keys are available, the agent MUST fail
closed (reject with `unauthorized`); it MUST NOT fall back to keys from any other
source. How the trust configuration is provisioned (static configuration,
onboarding per ARSIA-Identity.md §7, or an operator-run registry) is
deployment-specific, but it MUST be provisioned out-of-band from the messages being
validated, over an authenticated channel. Requests to the Authorization Server follow
§8.4. Key caching, revocation, and rotation
interact with this configuration as specified in §7.3 and ARSIA-Identity.md §2.

### 6.6 Agent Identifier Resolution

Signature verification (§5.2), discovery (§7.1), and message delivery (§9.1) all
require mapping an agent identifier (`agent:acme.billing`) to an **origin** — the
`https` base URL that hosts that agent's `/.well-known/arsia` document, JWKS
endpoint, and inbox. The `agent:` identifier is not a hostname, and the ARSIA wire
protocol does not embed origins in identifiers. Resolution is therefore an explicit
mapping, with the normative minimum requirements below.

**Origin.** An origin is the scheme, the host and the port of a URL ([RFC 6454] §4).
Two URLs have the same origin when the three are equal, with the host compared without
regard to case and an absent port taken as 443. An IPv6 address is compared by its value:
two text forms of one address ([RFC 5952]) are the same host. A subdomain is a different
host.

**Endpoint URL.** The URLs that this protocol uses to reach an agent, a broker, a broker
registry or an Authorization Server are *endpoint URLs*. An endpoint URL is an absolute
URI ([RFC 3986]) with these restrictions:

- its scheme is `https`, written in lower case;
- its host is a DNS name in ASCII form, an IPv4 address, or an IPv6 address in brackets. A
  DNS name has at most 253 characters and no final dot, and each label has 1 to 63
  letters, digits and hyphens and neither starts nor ends with a hyphen. A label can start
  with a digit. As an ARSIA restriction, the last label is neither a decimal number nor
  `0x` followed by zero or more hexadecimal digits. A URL parser that follows
  [WHATWG-URL] processes a name that ends in one of these forms as an IPv4 address, and
  either converts it into one or rejects the URL; other parsers can keep it as a name;
- its port, when present, is a decimal number from 1 to 65535 without leading zeros;
- its path and its query, when present, follow [RFC 3986] §3.3 and §3.4: a percent sign is
  always followed by two hexadecimal digits;
- it carries no user information and no fragment.

`endpoint-url` in `arsia-common.schema.json` is this definition. An implementation MUST
NOT send a request to a URL that is not an endpoint URL. The only exception is the
WebSocket endpoint, whose scheme is `wss` (§8.2).

**Requirements:**

1. **Mapping source.** Each deployment maintains an agent directory mapping
   agent-ids to origins. Entries are provisioned by explicit configuration, by the
   onboarding flow (ARSIA-Identity.md §7 — the gateway learns and records the
   agent's origin), or by an operator-run directory service. Every entry MUST be
   obtained over an authenticated TLS channel from a source the operator trusts,
   out-of-band from the messages being validated. Item 6 states the sources that apply to
   brokers and to an agent that is not yet in the directory.
2. **Determinism.** For a given agent-id, resolution MUST be deterministic within a
   deployment: one agent-id maps to exactly one origin at any time. Implementations
   MUST NOT derive origins heuristically from the identifier's segments (e.g.
   guessing DNS names from the org segment).
3. **Consistency check.** The discovery document served at the resolved origin MUST
   declare the same `agent_id` (§7.1); on mismatch, the resolution entry MUST be
   treated as invalid and the message rejected with `unauthorized`.
4. **Failure behavior.** A message whose `from` agent-id cannot be resolved MUST
   NOT be accepted on the strength of an unverifiable signature: the receiving
   agent MUST reject it with error code `unauthorized` (verification requires the
   sender's keys, which require resolution). Resolution failures for the `to` side
   (delivery) surface as `service_unavailable` per §11.2.
5. **Caching.** Resolution entries MAY be cached; cached entries MUST be refreshed
   or revalidated at least as often as the JWKS caching rules of §7.3 require, and
   MUST be invalidated when onboarding revocation (ARSIA-Identity.md §7) removes
   the agent.
6. **URLs of an agent.** An agent serves at its origin its well-known endpoints, its
   JWKS endpoint, its inbox, its WebSocket endpoint (§8.2), and the status and result
   URLs of its asynchronous operations (§8.1, ARSIA-Actions.md §4.3). An agent MUST
   NOT supply, for any of them, a URL at another origin. An implementation MUST NOT
   send a request to a URL supplied for any of them, whoever supplies it, unless the
   origin of that URL is the one established for that agent by the source that has
   authority for it:

   | Agent                                                       | Source of its origin                                        |
   |-------------------------------------------------------------|-------------------------------------------------------------|
   | An agent in the agent directory                             | Its entry in the directory (items 1 to 5).                  |
   | A broker listed by a registry that the operator configured  | The `inbox` of its entry in that registry (ARSIA-Routing.md §7.2). |
   | A broker indicated by any other party                       | One of the two sources above. The indication establishes nothing. |
   | An external agent during its onboarding, while neither of the first two sources gives its origin | `agent_base_url`, provisionally and only for the connections of ARSIA-Identity.md §7.1.4. |

   A message, a transport header, a discovery document, or any other document without that
   authority never establishes the origin against which its own URLs are compared. For the
   WebSocket endpoint the comparison uses the host and the port. Authorization Servers are
   not agents: their endpoints come from the sources of §6.5.

   Item 2 applies whatever the source: one agent-id has one origin. The sources with
   authority are the agent directory and, for the brokers that it lists, a registry
   that the operator configured. They agree when the origins they give for an agent-id
   are the same, as defined above, in whatever form each one writes it. While they give
   different origins for one agent-id, an implementation MUST NOT use any of them: the
   agent-id cannot be resolved, and item 4 applies. Another eligible broker can still
   be chosen (ARSIA-Routing.md §7.2). An indication from any other source, the
   `agent_base_url` of an onboarding included, MUST NOT replace or invalidate by itself
   an origin that a source with authority has established.

This minimal mechanism is deliberately registry-based. A future revision MAY add a
standardised DNS-based convention; any such addition will be additive and MUST NOT
weaken requirements 2-4 and 6.

### 6.7 Requests without an Envelope

Some resources of this protocol are retrieved with `GET`, in a request that carries no
ARSIA envelope. This section states how such a request is authenticated and authorised
when the resource is protected. The protected resources are:

- the status URL and the result URL of an operation (§8.1, ARSIA-Actions.md §4.3,
  ARSIA-Assets.md §3.2.1);
- the audit trail (ARSIA-State.md §7.4);
- the action registry, when the operator requires authentication for it
  (ARSIA-Actions.md §2.3).

This section adds no authentication to the other documents that agents publish, such as
those of §7.

`GET` is the only method of these resources. The agent verifies the method first, and
items 1 to 5 apply to the `GET` requests. The agent MUST answer with HTTP 405 and
`Allow: GET` a request whose method its server recognises and implements, but the
resource does not allow. This is a requirement of this protocol: [RFC 9110] §9.1
recommends that answer, and [RFC 9110] §15.5.6 requires `Allow` in it. For a method that
the server does not recognise or implement, this section adds nothing to [RFC 9110]
§9.1, which recommends HTTP 501. Neither answer depends on the credentials or shows
whether an operation exists. A `GET` whose proof names another method is a different
case, which item 5 row 2 answers.

An agent that serves a protected resource MUST require an access token on every `GET`
request for it, and MUST apply items 1 to 5 to each one: the acceptance of one request
does not authorise another.

1. **Token.** The token is presented as §6.3 states. The agent validates it as §6.4
   (steps 1 to 4) and §6.5 require, and MUST refuse a token that it knows to be revoked
   (ARSIA-Identity.md §7.7, §9.4). There is no message with which to compare the claims:
   `aud` MUST equal the identifier of the agent that serves the resource, and `sub`
   identifies the requesting agent. An infrastructure router to which the original
   request was addressed serves its status and result URLs and is their audience
   (ARSIA-Identity.md §9.1).

2. **Authorization.** The agent MUST refuse the request unless the token meets the row of
   the resource:

   | Resource                   | `sub`                                        | `scope`                                                     |
   |----------------------------|----------------------------------------------|-------------------------------------------------------------|
   | Status URL, result URL     | The `from` of the original request           | Satisfies every capability in the `capabilities` of the original request |
   | Audit trail                | An agent that the operator's policy admits   | `arsiaprotocol.audit.read` or `arsiaprotocol.assets.audit.read`, each with the reach that ARSIA-State.md §7.4 states |
   | Restricted action registry | An agent that the operator's policy admits   | This protocol requires none and defines none for it. The operator's policy can require a capability that exists for another purpose |

   A scope satisfies a capability under the matching rule of ARSIA-Actions.md §1.2, with
   its restriction on wildcards in the reserved namespace (§6.4 step 5). The query of the
   URL never extends what the token permits.

   The token need not be the one presented with the original request: any token that meets
   this section is accepted, a renewed one included. The binding of §4.3.9 joins an
   envelope to the token of the request that carries it, and does not apply here. A
   capability withdrawn at the Authorization Server does not by itself invalidate a token
   already issued: the withdrawal takes effect when that token expires, or when its
   revocation reaches the agent.

3. **Proof.** A DPoP-bound token MUST be presented with a proof made for that request,
   which the agent verifies as ARSIA-Identity.md §3.3 requires: `htm` is `"GET"`, and
   `htu` is the URI of the request without query and fragment. Every such request needs
   a new proof: each poll, each page of a query, each repetition, and the retrieval from
   a `result_url`. Only the comparison of `htu` and the scope of a `jti` leave the query
   out: a request with another query does not make a `jti` usable again. The operation
   requested is the one that the whole URL identifies, its query included, and it is
   that operation that items 2, 4 and 5 concern. Because the proof does not cover the
   query, an agent SHOULD identify the operation in the path of its status and result
   URLs, not in their query.

4. **Time.** When `sub` is the requester of the operation to which a status or result
   URL belongs, the clock skew tolerance for the token and for the proof (§8.3) is the
   one that applies to the original request. In every other case it is the default of
   §8.3, unless the agent applies a stricter one: another agent does not learn from the
   tolerance that the operation exists. These checks concern the token and the proof:
   the `ts` and the `expires_at` of a terminal envelope that the request retrieves are
   not part of them (§8.3).

5. **Refusal.** The first row of this table that applies determines the answer:

   | Row | Condition                                                                             | Answer |
   |-----|---------------------------------------------------------------------------------------|--------|
   | 1   | The token is missing, or is not valid under item 1                                    | 401    |
   | 2   | The proof that the token requires is missing, or fails a check of ARSIA-Identity.md §3.3 that does not concern the nonce | 401    |
   | 3   | Every other check of the proof passes, and the required nonce is missing or not accepted | 401 with the nonce challenge (ARSIA-Identity.md §3.3) |
   | 4   | Status or result URL: the operation does not exist, or `sub` is not its requester     | 404    |
   | 5   | The scope, or the operator's policy, does not permit the request (for a chain, row 8) | 403    |
   | 6   | Status or result URL: the resource has expired                                        | 410    |
   | 7   | Audit trail: the query is not valid (ARSIA-State.md §7.4)                             | 400    |
   | 8   | Audit trail: the query names a chain that the request is not authorised to read whole, or that does not exist when the request has no unrestricted general access (ARSIA-State.md §7.4) | 403    |

   The two cases of row 4 MUST receive the same answer: the same status, the same header
   fields and the same body, with no value that depends on whether the operation exists.
   An agent that no longer knows who requested an expired operation answers 404. For the
   audit trail and the action registry, 404 means that the agent does not serve the
   endpoint, and MUST NOT be used to refuse a request.

   The two cases of row 8 MUST receive the same answer, as those of row 4. Row 7 comes
   before row 8: a query that is not valid receives the same answer whether or not the
   chain that it names exists. Among the cases of row 7, only a cursor depends on the
   content of the audit trail, and ARSIA-State.md §7.4 gives one answer for a record that
   does not exist and one that the request may not read. The 400 concerns the query and
   not the credentials, which the preceding rows accepted: it carries no challenge.

   A 401, a 403 and the 404 of row 4 MUST carry `WWW-Authenticate` with a challenge for
   each scheme that the agent accepts. This uniform rule is a requirement of this protocol,
   and goes beyond those on which it rests:

   - [RFC 9110] §11.6.1 requires the field, with at least one challenge, in a 401, and
     permits it in any other response;
   - [RFC 6750] §3 requires it, for a resource that accepts bearer tokens, when the request
     has no credentials or a token that does not enable the access to the resource. That
     includes a 403 for the scope and an operation of another agent. It does not include an
     operation that does not exist, for which there is no resource;
   - [RFC 9449] §7.1 defines the challenge of the `DPoP` scheme for a 401, and permits it in
     other responses.

   The 404 for an operation that does not exist carries the field because the two cases of
   row 4 have one answer, not because one of these specifications requires it there. When
   the request presented a token, the challenge of its scheme carries the `error` that
   [RFC 6750] §3.1 or [RFC 9449] §7.1 defines: in a 401, `invalid_token`,
   `invalid_dpop_proof` or `use_dpop_nonce`; in a 403 that a token of the same agent with
   another scope would avoid, `insufficient_scope`. Any other 403, and a 404, carry no
   `error`. In row 8 the `error` follows from the token and the policy, never from the
   chain: it is `insufficient_scope` when policy sets no restriction on the agent, because
   a token with `arsiaprotocol.audit.read` would then give unrestricted general access. A
   `Bearer` challenge has at least one parameter ([RFC 6750] §3): one without `error`
   carries another, such as `realm`.

   A refusal is a transport-level response (§11.1.1) and MUST NOT be an ARSIA envelope,
   and carries no ARSIA error code: the codes `unauthorized` and `forbidden` of §6.3,
   §6.4 and ARSIA-Identity.md §3.3 are those of the answer to a message. It does not
   state the outcome of an operation (§8.4 rule 5).

6. **Caching.** Every response to a `GET` request for a protected resource, a refusal
   included, and the 405 above MUST carry `Cache-Control: no-store`. The caching headers
   of ARSIA-Actions.md §2.3 concern the action registry that is served without
   authentication.

## 7. Discovery

ARSIA defines a discovery mechanism that allows agents to advertise their capabilities,
security configuration, compliance support, and operational parameters. Discovery is
the foundation of interoperability: before sending a message, a sender can query the
recipient's discovery endpoints to determine supported capabilities, protocol versions,
public keys, and rate limits.

### 7.1 Discovery Endpoint

Every ARSIA-conformant agent MUST expose a discovery endpoint at the following
well-known URI:

```
GET /.well-known/arsia
```

The discovery endpoint returns an `AgentMetadata` JSON object with the following
fields:

#### Required Fields

| Field                           | Type     | Description                                    |
|---------------------------------|----------|------------------------------------------------|
| `agent_id`                      | string   | The agent's identifier (§3).                   |
| `name`                          | string   | Human-readable display name of the agent.      |
| `version`                       | string   | The agent's software version (e.g., `"2.1.0"`). |
| `protocol_version`              | string   | The ARSIA protocol version supported (e.g., `"2.0"`). |
| `inbox`                         | string   | The absolute URL of the agent's inbox endpoint (§8.1): an endpoint URL at the agent's origin (§6.6). |
| `jwks`                          | string   | The absolute URL of the agent's JWKS endpoint (§7.3): an endpoint URL at the agent's origin (§6.6). |
| `capabilities_supported`        | array    | Array of capability strings that this agent accepts. |
| `max_message_bytes`             | integer  | Maximum message size in bytes that this agent accepts. |
| `request_timeout_ms`            | integer  | Maximum time in milliseconds that this agent will spend processing a request before timing out. |
| `server_min`                    | string   | Minimum ARSIA protocol version this agent supports (e.g., `"2.0"`). |
| `server_max`                    | string   | Maximum ARSIA protocol version this agent supports (e.g., `"2.0"`). |

#### Optional Fields

| Field                           | Type     | Description                                    |
|---------------------------------|----------|------------------------------------------------|
| `features`                      | object   | Feature flags indicating optional protocol support. |
| `rate_limits`                   | object   | Rate limiting parameters.                      |
| `compliance_profiles_supported` | array    | Array of compliance profile name strings.      |
| `iso4217_edition` | string   | OPTIONAL. Edition/date of the ISO 4217 currency catalog used for fixed-scale amount validation (ARSIA-Assets.md §3.1.1), e.g. `"ISO4217:2024-06"`. The receiver's declared edition governs validation on receipt. |
| `strict_compliance` | boolean | OPTIONAL (default `false`). Announces strict compliance mode (§4.3.8 Rule 1): unknown profiles rejected rather than defaulted. Informative for senders; the receiving agent's configuration governs. |

The `features` object, when present, contains:

| Field              | Type    | Default | Description                            |
|--------------------|---------|---------|----------------------------------------|
| `async_responses`  | boolean | `false` | Whether the agent supports asynchronous responses (HTTP 202). |
| `batch_requests`   | boolean | `false` | Whether the agent supports batch request processing. |
| `encryption`       | boolean | `false` | Whether the agent supports payload encryption (§5.3). |

The `rate_limits` object, when present, contains:

| Field                | Type    | Description                                    |
|----------------------|---------|------------------------------------------------|
| `requests_per_minute`| integer | Maximum number of requests accepted per minute. |
| `burst_size`         | integer | Maximum number of requests accepted in a burst. |

The `compliance_profiles_supported` array lists the names of compliance profiles that
this agent can apply when processing messages. Example: `["EU-AI-ACT-HIGH-RISK",
"MIFID-II"]`.

#### Response Headers

The discovery endpoint SHOULD set the following HTTP response headers:

- **`Cache-Control`**: Implementations SHOULD set a `max-age` directive appropriate
  for the rate of change of the agent's metadata. A value of `max-age=3600` (1 hour)
  is RECOMMENDED.

- **`ETag`**: Implementations SHOULD set an `ETag` header to enable conditional
  requests. Clients SHOULD use `If-None-Match` to avoid unnecessary data transfer.

- **`Content-Type`**: MUST be `application/json`.

- **`Access-Control-Allow-Origin`**: Implementations SHOULD set this header to enable
  discovery from browser-based agents. A value of `"*"` is acceptable for public
  agents; restricted agents SHOULD list specific origins.

#### Example Discovery Response

<!-- example: arsia-discovery-response.schema.json -->
```json
{
  "agent_id": "agent:acme.billing",
  "name": "Acme Billing Service",
  "version": "2.1.0",
  "protocol_version": "2.0",
  "inbox": "https://billing.acme.example/v1/arsia/inbox",
  "jwks": "https://billing.acme.example/.well-known/arsia/jwks.json",
  "capabilities_supported": [
    "com.acme.billing.invoice.create",
    "com.acme.billing.invoice.get",
    "com.acme.billing.invoices.list"
  ],
  "features": {
    "async_responses": true,
    "batch_requests": false,
    "encryption": true
  },
  "rate_limits": {
    "requests_per_minute": 120,
    "burst_size": 20
  },
  "max_message_bytes": 1048576,
  "request_timeout_ms": 30000,
  "compliance_profiles_supported": [
    "EU-AI-ACT-HIGH-RISK",
    "MIFID-II"
  ],
  "server_min": "2.0",
  "server_max": "2.0"
}
```

### 7.2 Capability Discovery

ARSIA-conformant agents SHOULD expose a capability discovery endpoint that provides
detailed information about each supported capability:

```
GET /.well-known/arsia/capabilities
```

The response is a JSON array of capability descriptor objects. Each object contains:

| Field                       | Type    | Description                                | Required |
|-----------------------------|---------|--------------------------------------------|----------|
| `capability`                | string  | The capability identifier string.          | REQUIRED |
| `description`               | string  | Human-readable description of the capability. | REQUIRED |
| `risk_level`                | integer | Risk level from 0 (no risk) to 10 (critical). | REQUIRED |
| `rate_limit`                | integer | Per-capability rate limit (requests/minute). | OPTIONAL |
| `requires`                  | array   | Array of prerequisite capability strings.  | OPTIONAL |
| `human_oversight_required`  | boolean | Whether human approval is required.        | REQUIRED |

The `risk_level` field provides a standardised indication of the risk associated with
invoking this capability. Risk levels inform compliance decisions:

| Range | Classification | Examples                                    |
|-------|---------------|---------------------------------------------|
| 0-2   | Low           | Read-only queries, echo, health checks      |
| 3-5   | Medium        | Data modification, configuration changes    |
| 6-8   | High          | Financial transactions, PII processing      |
| 9-10  | Critical      | System administration, irreversible actions |

The `requires` field, when present, lists capabilities that MUST also be present in
the request's `capabilities` array when this capability is invoked. For example, a
`com.acme.billing.refund` capability might require `com.acme.billing.invoice.get` as a
prerequisite.

The `human_oversight_required` field indicates whether the receiving agent will
require human approval (via `pending_approval` / `approval_decision` intents) before
executing this capability, regardless of the compliance profile. When `true`, the
sending agent SHOULD be prepared to handle a `pending_approval` response.

#### Example Capability Discovery Response

<!-- example: arsia-capability-descriptor.schema.json @/* -->
```json
[
  {
    "capability": "com.acme.billing.invoice.create",
    "description": "Create a new invoice for a customer account.",
    "risk_level": 6,
    "rate_limit": 30,
    "requires": [],
    "human_oversight_required": false
  },
  {
    "capability": "com.acme.billing.refund",
    "description": "Process a refund for an existing invoice.",
    "risk_level": 8,
    "rate_limit": 10,
    "requires": ["com.acme.billing.invoice.get"],
    "human_oversight_required": true
  }
]
```

### 7.3 JWKS Endpoint

Every ARSIA-conformant agent MUST expose a JSON Web Key Set (JWKS) endpoint that
publishes the agent's public keys for signature verification:

```
GET /.well-known/arsia/jwks.json
```

The response is a JWK Set per [RFC 7517], containing one or more JWK entries.

#### Ed25519 Key Format

Each Ed25519 public key is represented as a JWK with the following fields:

| Field | Type   | Value                                          | Required |
|-------|--------|------------------------------------------------|----------|
| `kty` | string | `"OKP"` (Octet Key Pair)                       | REQUIRED |
| `crv` | string | `"Ed25519"`                                    | REQUIRED |
| `kid` | string | Key identifier, unique within this JWKS.       | REQUIRED |
| `x`   | string | Base64url-encoded 32-byte public key (no padding). | REQUIRED |
| `use` | string | `"sig"` for signing keys.                      | REQUIRED |

The `kid` (key identifier) MUST follow the pattern `{agent-id}#{key-index}`,
where `{agent-id}` is the agent's full identifier (§3) and `{key-index}` is a short alphanumeric identifier (`[a-zA-Z0-9][a-zA-Z0-9_-]*`, ARSIA-Identity.md §2.2) — sequential labels like `key1` and period labels like `2026q1` are both valid; it is NOT restricted to a sequential
key label. For example:

```
agent:acme.billing#key1
agent:acme.billing#key2
```

This format ensures that key identifiers are globally unique and can be unambiguously
resolved to the owning agent.

#### EC Key Format (for ES256)

Each P-256 public key is represented as a JWK with:

| Field | Type   | Value                                          | Required |
|-------|--------|------------------------------------------------|----------|
| `kty` | string | `"EC"`                                         | REQUIRED |
| `crv` | string | `"P-256"`                                      | REQUIRED |
| `kid` | string | Key identifier.                                | REQUIRED |
| `x`   | string | Base64url-encoded x-coordinate.                | REQUIRED |
| `y`   | string | Base64url-encoded y-coordinate.                | REQUIRED |
| `use` | string | `"sig"` for signing keys.                      | REQUIRED |

#### Encryption Keys

Agents that support payload encryption (§5.3) MUST also publish their encryption
public keys in the JWKS with `"use": "enc"`:

| Field | Type   | Value                                          |
|-------|--------|------------------------------------------------|
| `kty` | string | `"OKP"` or `"EC"` depending on algorithm.     |
| `crv` | string | `"X25519"` for ECDH-ES with Curve25519, or `"P-256"`. |
| `kid` | string | Key identifier (distinct from signing keys).   |
| `x`   | string | Base64url-encoded public key material.         |
| `use` | string | `"enc"` for encryption keys.                  |

#### Key Rotation

Agents MUST support key rotation to limit the impact of key compromise. The following
rules govern key rotation:

1. When rotating keys, the agent MUST publish both the old and new signing keys in
   the JWKS simultaneously for a minimum overlap period of **24 hours**. This ensures
   that messages signed with the old key can still be verified during the transition.

2. After the overlap period, the old key MAY be removed from the JWKS. Messages
   signed with a removed key that arrive after removal will fail verification and
   be rejected.

3. Agents SHOULD generate new signing keys at least every 90 days, even if no
   compromise is suspected.

4. If a key compromise is detected, the compromised key MUST be removed from the
   JWKS immediately (overriding the 24-hour overlap). All tokens and signatures
   produced with the compromised key MUST be considered invalid.

5. The JWKS endpoint SHOULD set `Cache-Control: max-age=3600` to balance freshness
   with caching efficiency. In the event of emergency key rotation, implementations
   SHOULD reduce the max-age temporarily.

#### Example JWKS Response

<!-- example: arsia-jwk-entry.schema.json @/keys/* -->
```json
{
  "keys": [
    {
      "kty": "OKP",
      "crv": "Ed25519",
      "kid": "agent:acme.billing#key1",
      "x": "11qYAYKxCrfVS_7TyWQHOg7hcvPapiMlrwIaaPcHURo",
      "use": "sig"
    },
    {
      "kty": "OKP",
      "crv": "Ed25519",
      "kid": "agent:acme.billing#key2",
      "x": "VTt6kGWJSIWhmR2xJP3HKjfMbNKz7GGretzJ7EQgYzs",
      "use": "sig"
    },
    {
      "kty": "OKP",
      "crv": "X25519",
      "kid": "agent:acme.billing#enc1",
      "x": "Knbm_BcdQr7WIoz-uqit7MlYDw6lSacs-eEhSC4_oeM",
      "use": "enc"
    }
  ]
}
```

### 7.4 Version Negotiation

ARSIA supports version negotiation between agents that may support different protocol
versions. The negotiation mechanism uses the `v` and `min_v` fields in the message
envelope and the `server_min` and `server_max` fields in the discovery response.

#### Negotiation Procedure

1. **Sender preparation.** The sending agent sets:
   - `v`: The protocol version used to construct this message (the sender's preferred
     version).
   - `min_v` (optional): The minimum protocol version the sender is willing to accept
     in a response.

2. **Recipient validation.** The receiving agent checks:
   - `v` against its own supported range (`server_min` through `server_max`).
   - If `min_v` is present, checks that its own `server_max` ≥ `min_v`.

3. **Negotiation succeeds** if and only if all three conditions hold:
   - **Lower bound:** `server_min` ≤ `v`.
   - **Upper bound:** `v` ≤ `server_max`, or `v` has the same major version as
     `server_max` and a newer minor version — such a `v` satisfies the upper bound,
     because a newer minor version within a supported major version is accepted
     under the major-version compatibility rules (§4.1.1 rules 2-3). A `v` whose
     major version differs from that of `server_max` does not satisfy the upper
     bound (§4.1.1 rule 6).
   - **Sender minimum:** `min_v` ≤ `server_max` (the recipient's maximum version
     meets the sender's minimum requirement). If `min_v` is absent, this condition
     is trivially satisfied.

4. **Negotiation fails** if any of these conditions is violated. The recipient MUST respond
   with error code `not_implemented` (§11.2) and MUST include the following fields in
   `payload.error.details`:

   <!-- example: arsia-message.schema.json#/$defs/error-details-not-implemented -->
   ```json
   {
     "supported_versions": {
       "min": "1.0",
       "max": "2.0"
     },
     "requested_version": "2.0",
     "requested_min_version": "1.5"
   }
   ```

#### Backward Compatibility Rules

- Agents MUST accept messages with `v` values within their supported range, even if
  the message contains fields they do not recognise (which were introduced in a later
  minor version). Unknown fields MUST be preserved if the message is forwarded (e.g.,
  by a broker) and SHOULD be ignored during processing.

- Agents MUST NOT send messages with a `v` value higher than the recipient's
  `server_max`, as determined from the discovery endpoint (§7.1). Senders SHOULD
  query the recipient's discovery endpoint before first contact and cache the result.

---

## 8. Transport Bindings

ARSIA is transport-agnostic: the message envelope and all protocol semantics defined
in this specification are independent of the underlying transport mechanism. This
section defines normative bindings for two transports: HTTP/2 (REQUIRED) and WebSocket
(OPTIONAL).

Implementations MAY define additional transport bindings (e.g., gRPC, MQTT, AMQP) as
long as the bindings preserve the full ARSIA message envelope without modification and
enforce the security requirements defined in §5 and §6.

### 8.1 HTTP/2 (REQUIRED)

The HTTP/2 transport binding is the primary transport for ARSIA and MUST be supported
by all conformant implementations.

#### Request

Messages are delivered to the recipient's inbox via HTTP POST:

```http
POST /v1/arsia/inbox HTTP/2
Host: billing.acme.example
Content-Type: application/arsia+json; v=2
Authorization: Bearer eyJhbGciOiJFZERTQSIs...
Idempotency-Key: acme-billing-inv-20260324-001
X-Request-Priority: 7

{ARSIA message envelope as JSON body}
```

**Method:** POST. All message deliveries use POST, regardless of the message intent.

**Path:** `/v1/arsia/inbox`. This is the canonical inbox path. The complete inbox URL
is advertised in the discovery metadata (§7.1). The path includes a version prefix
(`/v1/`) to support future incompatible path changes.

**Content-Type:** `application/arsia+json; v=2`. The media type is
`application/arsia+json` (§14.1) with a required `v` parameter indicating the major
protocol version. Implementations MUST reject requests with an unsupported Content-Type
with HTTP status 415 (Unsupported Media Type).

**Authorization:** Per §6.3. Either `Bearer {token}` or `DPoP {token}` with an
accompanying `DPoP` header.

**Optional Headers:**

| Header               | Type    | Description                                    |
|----------------------|---------|------------------------------------------------|
| `Idempotency-Key`   | string  | Idempotency key (§10). 1-128 characters.       |
| `X-Request-Priority` | integer | Message processing priority, 0-10.             |

> **Note (informative).** When both the `X-Request-Priority` header and the
> `context.priority` envelope field are present, the header value takes precedence.
> See ARSIA-Routing.md §6.3 for the full precedence rule.

#### Response — Synchronous

When the receiving agent processes the request synchronously:

```http
HTTP/2 200 OK
Content-Type: application/arsia+json; v=2

{ARSIA response envelope as JSON body}
```

The response body MUST be a valid ARSIA message envelope with `intent` set to
`"response"`, `"error"`, or `"pending_approval"`, with `correlation_id` and
`root_request_id` (§4.2.4) set to the
`id` of the request message.

#### Response — Asynchronous

When the receiving agent cannot complete processing within the request timeout but
accepts the message for asynchronous processing:

```http
HTTP/2 202 Accepted
Location: https://billing.acme.example/v1/arsia/status/550e8400-e29b-41d4-a716-446655440000
Retry-After: 5
```

The response MUST carry a `Location` header with the status URL: an endpoint URL at the
origin of the responding agent (§6.6), in absolute form. The sender polls it for the
eventual response, under the rules of §8.4. Each request to the status URL, and to a
`result_url`, is authenticated and authorised as §6.7 requires.

> **Relationship to Actions §4.3 (`status_url`).** The protocol defines exactly one
> asynchronous pattern with two equivalent surfaces: the transport surface (this
> section — HTTP 202 + `Location`) and the envelope surface
> (ARSIA-Actions.md §4.3 — an immediate `response` whose `payload.result` carries
> `status_url`). When a receiving agent responds asynchronously over HTTP it MUST
> use 202 + `Location`; it MAY additionally include the envelope-level `response`
> with `status_url`, and when it does the two URLs MUST be identical. Over
> transports without HTTP status semantics (WebSocket, §8.2), the envelope surface
> is the only one and MUST be used. The two surfaces are the same mechanism —
> implementations MUST NOT treat them as alternative protocols with different
> semantics.

The `Retry-After` header indicates the suggested interval (in seconds)
between polling attempts.

The **terminal envelope** of an asynchronous operation is the signed ARSIA envelope that
answers the request once the operation has ended: the terminal result of
ARSIA-Actions.md §3.9.2, the `error` that answers a request whose action never entered
EXECUTING, or the subsequent receipt of ARSIA-Assets.md §3.2.1. It is sent by the agent to
which the request was addressed, and its payload is an outcome of the operation requested: a
transfer receipt, for example, is an outcome only of an operation that ARSIA-Assets.md
answers with one. An application can give the results of its own actions a payload type
other than that of the request.

Some envelopes about an operation do not end it: an `accepted` acknowledgment, a
`pending_approval`, a receipt with status `"pending"` or `"escrowed"`, a relay receipt, and
the `conflict` with which the recipient answers a repeated request while it has no stored
response (§10.3). None of them is a terminal envelope, in either form below.

To a request that §6.7 admits, the status endpoint MUST return:
- HTTP 202 while the operation has not ended. The body, when present, is the status
  object of ARSIA-Actions.md §4.3 with `status` `"running"`
  (`Content-Type: application/json`).
- HTTP 200 when the operation has ended, in one of two forms, which the sender tells
  apart by `Content-Type`:
  - *envelope form* (`application/arsia+json; v=2`): the body is the terminal envelope;
  - *object form* (`application/json`): the body is the status object with `status`
    `"completed"` or `"failed"`, and its `result_url` returns the terminal envelope,
    with HTTP 200 and `Content-Type: application/arsia+json; v=2`.
- HTTP 410 (Gone) if the status resource has expired.

The two forms give the same guarantees. The terminal envelope is the same in both, is
returned unchanged on every retrieval, and is verified and bound to the request as
ARSIA-Actions.md §4.3 (item 5) requires. A status object is not signed: the sender MUST
NOT take the outcome of the operation from it, only from the verified terminal envelope.

An error code alone does not say whether an operation has ended: `conflict` is also the
outcome of an operation that met a state conflict (§11.2). The answer that carries the error
says it. A terminal envelope of intent `error` is the outcome of the operation, whatever its
code, `conflict` included, when it is obtained with HTTP 200 in one of these ways:

- from the status URL;
- from `result_url`;
- in answer to an admissible repetition of the request of an asynchronous operation, whose
  terminal response the recipient has stored (§8.4 rule 5, §10.3).

HTTP 200 does not replace the verification stated above: of the envelope, of its signature,
of the two parties, of its binding to the request, and of its payload as an outcome of the
operation requested. §8.4 rule 5 states how every other answer to a repetition is read.

#### TLS Requirements

All ARSIA HTTP connections MUST use TLS 1.3 [RFC 8446] or later. TLS 1.2 MAY be
accepted as a fallback, but TLS 1.3 MUST be preferred.

HTTP Strict Transport Security (HSTS) [RFC 6797] is RECOMMENDED. When HSTS is enabled,
the `Strict-Transport-Security` header SHOULD include `max-age=31536000` (1 year) and
`includeSubDomains`.

Implementations MUST NOT accept plaintext HTTP connections for any ARSIA endpoint.

### 8.2 WebSocket (OPTIONAL)

The WebSocket transport binding provides a persistent bidirectional channel for
agents that exchange high-frequency messages or require real-time event streaming.

#### Connection Endpoint

```
wss://host/v1/arsia/stream
```

The WebSocket connection MUST use the `wss://` scheme (TLS-encrypted). Plaintext
`ws://` connections MUST NOT be used.

The WebSocket sub-protocol MUST be declared during the HTTP upgrade handshake:

```http
GET /v1/arsia/stream HTTP/1.1
Host: billing.acme.example
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Protocol: arsia-v1
Sec-WebSocket-Version: 13
```

The server MUST respond with the selected sub-protocol:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Protocol: arsia-v1
```

#### Authentication Handshake

After the WebSocket connection is established, the client MUST authenticate before
sending any ARSIA messages:

**Step 1:** Client sends an authentication frame:

<!-- example: arsia-websocket-frame.schema.json -->
```json
{
  "type": "auth",
  "token": "Bearer eyJhbGciOiJFZERTQSIs..."
}
```

The `token` field contains the full Authorization header value (including the scheme
prefix).

**Step 2:** Server validates the token and responds:

On success:

<!-- example: arsia-websocket-frame.schema.json -->
```json
{
  "type": "auth_ok",
  "agent_id": "agent:acme.billing"
}
```

On failure:

<!-- example: arsia-websocket-frame.schema.json -->
```json
{
  "type": "auth_error",
  "code": "unauthorized",
  "description": "Invalid or expired access token."
}
```

If authentication fails, the server MUST close the WebSocket connection with close
code 4001 (Authentication Failed) within 5 seconds of sending the `auth_error` frame.

**Step 3:** After successful authentication, both sides may send ARSIA message
envelopes as JSON text frames. Binary frames MUST NOT be used for ARSIA messages.

#### Heartbeat

The client MUST send a heartbeat frame every 30 seconds to maintain the connection:

<!-- example: arsia-websocket-frame.schema.json -->
```json
{
  "type": "ping"
}
```

The server MUST respond within 5 seconds:

<!-- example: arsia-websocket-frame.schema.json -->
```json
{
  "type": "pong"
}
```

If the server does not receive a ping within 60 seconds, it SHOULD close the
connection with close code 4002 (Idle Timeout). If the client does not receive a pong
within 10 seconds of sending a ping, it SHOULD close the connection and initiate
reconnection.

#### Reconnection

When a WebSocket connection is lost, the client SHOULD attempt to reconnect using
exponential backoff:

| Attempt | Delay     |
|---------|-----------|
| 1       | 1 second  |
| 2       | 2 seconds |
| 3       | 4 seconds |
| 4       | 8 seconds |
| 5       | 16 seconds|
| 6+      | 30 seconds|

The maximum delay between reconnection attempts is 30 seconds. Jitter of ±25% of the
delay value is RECOMMENDED to avoid thundering herd effects when many clients reconnect
simultaneously.

Upon reconnection, the client MUST re-authenticate (Step 1 above). The server MUST NOT
assume that a reconnected client has the same authentication state as a previous
connection.

#### Frame Size

The maximum WebSocket frame size for ARSIA messages is governed by the agent's
`max_message_bytes` value (§4.5). Frames exceeding this limit MUST cause the server to
close the connection with close code 4003 (Message Too Large).

#### Idempotency over WebSocket

The `Idempotency-Key` HTTP header (§10.1) is not available over WebSocket
connections. Agents sending messages over WebSocket MUST use the `idempotency.key`
envelope field (§4.3.2) as the sole mechanism for providing idempotency keys. The
header-vs-envelope precedence rule (§10.4) does not apply to WebSocket transport —
the envelope field is authoritative.

All other idempotency requirements (§10.2, §10.3) apply to WebSocket transport with
the following adaptation: for duplicate detection (§10.3), the server MUST return the
previously stored response envelope as a JSON text frame. The HTTP status code
requirement in §10.3 applies only to HTTP transport.

**Limitation.** A frame carries neither an HTTP status nor `Retry-After`. An `error` that
answers a repeated request over WebSocket can therefore leave open whether it rejects the
repetition (§10.3 items 1 and 2) or is the stored outcome of the operation (§10.3 item 3).
§8.4 rule 5 states what the requester does then.

### 8.3 Request/Response Timing

This section defines the timing parameters that govern ARSIA message exchange.

#### Request Timeout

The default request timeout is **30,000 milliseconds (30 seconds)**. This is the
maximum time a sending agent should wait for a synchronous response before considering
the request failed.

Each agent advertises its actual request timeout via the `request_timeout_ms` field in
the discovery metadata (§7.1). Sending agents SHOULD respect the recipient's advertised
timeout and set their client-side timeout accordingly.

If a synchronous response is not received within the timeout period:
- The sending agent SHOULD treat the request as failed.
- The sending agent SHOULD NOT retry immediately (see §11.3 for retry policy).
- If the agent supports asynchronous responses (§8.1), it MAY check the status URL
  if one was provided.

#### WebSocket Idle Timeout

WebSocket connections that have not exchanged any frames (including heartbeats) for
**60 seconds** are considered idle and SHOULD be closed by the server.

#### Clock Skew Tolerance

ARSIA allows a default clock skew tolerance of **±300 seconds (5 minutes)** for all
timestamp validation. When the applicable compliance profile defines a
`clock_skew_seconds` value, that value MUST be used instead. The profile value MUST NOT
exceed 300 seconds — compliance profiles can only tighten the tolerance, never loosen
it. This tolerance applies to:

- The `ts` field (§4.1.3): A message with a `ts` that differs from the recipient's
  current time by more than the tolerance MAY be rejected. The `ts` of a terminal
  envelope (§8.1) that the requester retrieves, from the status URL or from a
  `result_url`, is not compared with the current time (ARSIA-Actions.md §4.3): such an
  envelope is a persisted, authenticated result whose `ts` records the instant at which
  the operation ended. This exempts no other message and does not widen the tolerance.
- The `expires_at` field (§4.2.2): A message is considered expired when the
  recipient's current time exceeds `expires_at` + the tolerance; at that instant itself it
  is still accepted. The `expires_at` of a subsequent receipt (ARSIA-Assets.md §3.2.1)
  limits its delivery, not its retrieval.
- Access token `exp` and `iat` claims (§6.1) and DPoP proof `iat` (§6.3): Token and
  proof validation apply the same tolerance. For a request without an envelope, §6.7
  item 4 states which tolerance that is.

When a compliance profile specifies `clock_skew_seconds`, the profile-specific tolerance
replaces the 300-second default for all timestamp validation listed above. For example, a
message processed under the MIFID-II profile with `clock_skew_seconds: 60` uses ±60
seconds for `ts` validation, `expires_at` expiration, and access token `exp`/`iat`
claims. Messages without a compliance profile or with a profile that omits
`clock_skew_seconds` use the default ±300-second tolerance.

Implementations SHOULD synchronise their system clocks using NTP or an equivalent
time synchronisation protocol. Agents operating in compliance-sensitive environments
SHOULD use multiple NTP sources and SHOULD log clock drift exceeding 10 seconds.

### 8.4 Outbound Requests

This section applies to every request that an implementation sends under this protocol:
to an agent, brokers included; to a broker registry (ARSIA-Routing.md §7.2); and to an
Authorization Server (§6.2, §6.5). It includes the opening handshake of a WebSocket
connection (§8.2). It prevents another party from choosing the host to which an
implementation connects.

1. **Destination.** Each kind of destination has its own source of trust:

   - *Agents.* A request is sent only to the origin established for the agent by one of the
     sources of §6.6 item 6. A URL received in the course of an operation belongs to one
     agent:

     | URL                                             | Agent to which it belongs                             |
     |-------------------------------------------------|-------------------------------------------------------|
     | `Location` of a 202 response (§8.1)             | The agent to whose inbox the request was sent.        |
     | `status_url` (ARSIA-Actions.md §4.3)            | The agent in `from` of the `response` that carries it. |
     | `result_url` (ARSIA-Actions.md §4.3)            | The agent whose status URL returned it.               |
     | `recipient_status_url` (ARSIA-Routing.md §2.3.3) | The agent in `to` of the relayed request, not the broker that supplies it. |

     When a 202 response carries both `Location` and a `status_url` and the two differ, the
     response gives no status URL: neither of the two is used, also when both are at the
     origin of the agent.

   - *Broker registries.* A request is sent only to the registry that the operator
     configured, or to the well-known endpoint of an agent that serves one, at the origin
     of that agent.
   - *Authorization Servers.* A request is sent only to the endpoints that the operator
     configured for the issuer, or that the issuer's metadata states when it was retrieved
     as §6.5 requires. These endpoints need not share one origin. A URL carried in a token
     or in a message is never one of them.

   A permitted destination does not authorise the operation. In particular, this rule
   grants no exception to the residency requirements of ARSIA-Routing.md §1.2.2.

2. **Connection address.** An implementation MUST NOT open a connection to an IP address
   that is not globally reachable, unless the operator's configuration authorises that
   address for that destination. The IANA special-purpose address registries ([RFC 6890],
   [RFC 8190]) state which addresses are not globally reachable; the most specific entry
   applies, and an entry that states neither true nor false counts as false. An
   authorisation names an origin and the addresses or address ranges admitted for it; it
   does not extend to another origin. The check applies to the address of each connection
   at the moment it is opened: an earlier resolution of the name does not replace it. When
   a proxy of the operator opens the connection, the operator MUST ensure that the proxy
   applies this rule.

   An IPv6 address that carries an IPv4 address is checked as that IPv4 address, both
   for its reachability and against the addresses that the operator authorised for the
   origin. An authorisation that names only the translated IPv6 form does not authorise
   the IPv4 address. This applies to IPv4-mapped addresses, to the well-known
   translation prefix `64:ff9b::/96`, and to the network-specific prefixes ([RFC 6052]
   §2.2) with which the network from which the connection is opened translates between
   IPv4 and IPv6. An address does not show that its prefix is of the last kind. The
   implementation knows these prefixes from the operator's configuration, or learns them
   from the network by a mechanism whose information is trusted in that deployment;
   [RFC 8781] defines one, and this specification requires none in particular. The
   operator of a network that uses a network-specific prefix MUST configure it in the
   implementation, unless the implementation learns it in that way.

3. **Redirects.** An implementation MUST NOT follow a redirect. A response with status
   code 300, 301, 302, 303, 307 or 308 ends the request, also when it names a URL of the
   same origin. A 304 (Not Modified) response to a conditional request is not a redirect
   and keeps its meaning.

4. **Outcome.** A request that rules 1 and 2 do not permit is not sent. That request, and
   one that rule 3 ends, have the outcome that the specifications give to an endpoint that
   cannot be reached: for the keys of an agent or of an issuer, `unauthorized` (§5.2
   Step 2, §6.5); for a delivery, `service_unavailable` to the caller (§6.6 item 4); for
   a relay, the relay error of ARSIA-Routing.md §2.3.3; for onboarding, the outcomes of
   ARSIA-Identity.md §7.1.4.

5. **Status and result URLs.** The retrieval has failed, and the outcome of the operation is
   unknown, when a status or result URL is missing or cannot be used under these rules,
   when an answer is incomplete, and when the envelope obtained is not a terminal envelope
   or fails verification. The requester MUST NOT conclude from it that the operation failed
   or was not executed. A receipt that ends a transfer or a reversal and has no
   `payload.obligation_resolution` is a terminal envelope: ARSIA-Assets.md §3.2.1 states
   what the requester concludes from it.

   A refusal of the retrieval (§6.7 item 5) leaves the outcome unknown in the same way, and
   does not by itself authorise another transmission of the request. The requester can
   retrieve again once it meets the condition that the refusal names: with a new proof that
   carries the nonce of the challenge, or with another token that §6.7 admits.

   To obtain the outcome, the requester MAY send the same request again when it carries an
   `idempotency.key` and is still admissible. A request is admissible while the
   recipient would accept it (§10.3 item 1): until its `expires_at` plus the applicable
   clock skew tolerance (§4.2.2, §8.3), and while its `ts` and the access token
   presented with it pass the recipient's validation (§8.3, §6.4). An envelope that
   carries `authorization` is sent again only with the access token to which it is
   bound (§4.3.9). When that token is unavailable or no longer admissible, the envelope
   MUST NOT be sent again. A requester can stop earlier by its own policy; that does
   not make the request expired. The requester MUST NOT use this recovery for a request
   without an `idempotency.key`, which could be executed twice.

   The recipient treats the repetition as §10.2 and §10.3 state. The requester reads the
   answer as follows:

   | Answer to the repetition                                          | Meaning                                                     |
   |-------------------------------------------------------------------|-------------------------------------------------------------|
   | HTTP 200 with the terminal envelope, verified as §8.1 requires    | The outcome of the operation, also when it is an `error` with the code `conflict`; `Retry-After` is not needed. |
   | HTTP 200 with an envelope that is not terminal, is not an outcome of the operation requested, or fails verification | The outcome is unknown. |
   | HTTP 409 with a valid `conflict` envelope, whose signature verifies (§5.2) and which the recipient addressed to the requester in answer to this request, and with a valid `Retry-After` | The recipient does not have the terminal response yet. The requester follows §11.3. |
   | HTTP 409 in any other case: without an envelope or with one that is incomplete, has another code, answers another request or fails verification; or without a valid `Retry-After` | The outcome is unknown. The answer does not authorise the requester to send the identical request again (§11.3). |
   | Any other answer over HTTP                                        | The outcome is unknown. §11.3 applies to the code of its `error`, while the request is admissible. |
   | Over WebSocket, the terminal envelope, verified as §8.1 requires, when it is a `response`, a subsequent receipt that ends the transfer or the reversal (ARSIA-Assets.md §3.2.1), which is a `request`, or an `error` that shows that it is the outcome of the operation | The outcome of the operation. |
   | Over WebSocket, an `error`, whatever its code, that does not show whether it rejects the repetition or is the stored outcome of the operation | The outcome is unknown, as stated below. |
   | Any other answer over WebSocket                                   | The outcome is unknown.                                     |

   *WebSocket.* From an `error` that does not show which of the two it is, the requester
   MUST NOT conclude that the operation failed or was not executed, and MUST NOT repeat
   the request automatically on the basis of that `error` alone. Its code and its
   description do not show it. Neither does `obligation_resolution`, which other
   messages can carry (§4.4.8). An `error` shows it when it has content that only the
   outcome of the operation can have, such as the `details.oversight_decision` of a
   prior approval that was denied or expired (ARSIA-Actions.md §3.4). The requester can
   use another recovery mechanism of this protocol that is available and authorised.
   This protocol defines no signal over WebSocket that tells the two cases apart
   (§8.2). A subsequent receipt that ends the transfer can only be the outcome. The
   recipient returns to the repetition the terminal envelope that it stored; a delivery
   of the same receipt can be another signed message (ARSIA-Assets.md §3.2.1). Either
   is verified and bound as that section requires, and the transition of one receipt
   is applied once.

---

## 9. Routing and Brokers

ARSIA supports multiple routing topologies to accommodate different deployment
scenarios. This section defines the routing modes, broker requirements, and the
algorithm for selecting the appropriate topology.

### 9.1 Direct Routing

Direct routing is the default and simplest routing mode. In direct routing, Agent A
sends a message directly to Agent B's inbox endpoint via HTTP POST (§8.1). No
intermediary is involved.

```
+---------+    POST /v1/arsia/inbox      +---------+
| Agent A | ---------------------------> | Agent B |
+---------+                              +---------+
```

Direct routing MUST be sufficient for Core conformance (§12.1). An agent that
supports only direct routing and meets all other Core conformance requirements is a
valid ARSIA implementation.

Direct routing requirements:

1. The sending agent MUST resolve the recipient's inbox URL from the discovery
   endpoint (§7.1).

2. The sending agent MUST present a valid access token (§6.3) with the request.

3. The sending agent MUST sign the message (§5.1).

4. The receiving agent MUST verify the signature (§5.2), validate the access token
   (§6.4), and process the message.

5. The receiving agent MUST return a response synchronously (HTTP 200) or indicate
   asynchronous processing (HTTP 202).

### 9.2 Brokered Routing

Brokered routing introduces a Compliance Broker as an intermediary between the sending
and receiving agents. Brokers are used to enforce data residency constraints.

**Decision [CONFIRMED]:** Compliance brokers are OPTIONAL in the ARSIA protocol. They
are REQUIRED only when the `compliance.data_residency` field is set in the message
envelope.

```
+---------+    POST    +----------------+    POST    +---------+
| Agent A  | --------> |   Compliance   | -------->  | Agent B  |
|          |           |     Broker     |            |          |
+---------+            |  (EU zone)     |            +---------+
                       +----------------+
```

When a message envelope contains a `compliance.data_residency` value:

1. **Mandatory broker routing.** The sending agent MUST route the message through a
   Compliance Broker whose physical servers reside entirely within the declared
   residency zone. The sending agent MUST NOT send the message directly to the
   recipient, even if direct connectivity is available.

2. **Broker capability and dual authorization.** A Compliance Broker is an
   ARSIA-conformant agent that declares the capability `arsiaprotocol.broker.relay`
   in its discovery metadata (§7.1) — the broker-only role capability. Senders never
   hold `broker.relay`; a sender is authorised to *use* a broker by the delegable
   capability `arsiaprotocol.broker.use` (ARSIA-Actions.md §1.4). The sender's
   end-to-end token (audienced to the final recipient and hash-bound to the
   envelope via `authorization`, §4.3.9) travels with the message; the broker
   authenticates itself to the recipient with a signed relay attestation. The full
   executable flow is defined in ARSIA-Routing.md §1.2.2/§2.3, and the recipient's
   token validation (§6.4) is identical for direct and brokered delivery.

3. **Envelope integrity.** Brokers MUST NOT modify the contents of the message
   envelope in any way. The message forwarded by the broker to the recipient MUST be
   byte-identical to the message received from the sender (after JSON
   canonicalization). This ensures that the sender's digital signature remains valid
   end-to-end — the recipient verifies the signature against the sender's public key,
   not the broker's.

4. **Audit and attestation obligation.** Brokers MUST attach a signed relay
   attestation to every forwarded message and MUST append an `ArsiaAuditRecord`
   with `event_type: "broker_relay"` for every message they receive for relay,
   including messages they do not forward (ARSIA-Routing.md §7.3 Rule 7), including
   at minimum: the message `id`, `from`, `to`, `ts`, the broker's own agent
   identifier, the relay timestamps, and the data residency zone
   (ARSIA-Routing.md §7.4; ARSIA-State.md §7). Recipients of residency-constrained
   messages MUST require and verify the attestation (ARSIA-Routing.md §7.4.1).

5. **Broker discovery.** Sending agents discover available brokers by querying:

   ```
   GET /.well-known/arsia/brokers?residency={zone}
   ```

   This endpoint MAY be hosted by any ARSIA infrastructure service (e.g., a central
   registry, the sender's own organisation, or a third-party broker directory). The
   response is a JSON array of `BrokerEntry` objects (ARSIA-Routing.md §7.2):

   <!-- example: arsia-broker-entry.schema.json @/* -->
   ```json
   [
     {
       "agent_id": "agent:arsialabs.broker.eu-west",
       "inbox": "https://eu-west.broker.arsiaprotocol.org/v1/arsia/inbox",
       "jurisdiction": "IE",
       "residency_zones": ["EU"],
       "capacity": {
         "requests_per_minute": 10000,
         "current_load_pct": 42
       },
       "health": "healthy",
       "last_health_check": "2026-03-24T10:00:00.000Z"
     }
   ]
   ```

6. **No broker available.** If the sending agent cannot discover a Compliance Broker
   for the required residency zone, it MUST NOT send the message. Instead, the sending
   agent MUST return an error to its caller with error code `service_unavailable`
   (§11.2) and the following details:

   <!-- example: arsia-message.schema.json#/$defs/error-details-service-unavailable-residency -->
   ```json
   {
     "data_residency_violation": true,
     "required_zone": "EU",
     "message": "No compliant broker available for the required data residency zone."
   }
   ```

   This is a hard requirement: violating data residency by sending the message through
   an alternative route is not permitted.

### 9.3 Routing Topology

ARSIA defines three routing topologies:

#### Direct Topology

```
A -> B
```

The default topology. Agent A sends directly to Agent B. No intermediary. Available for
all messages that do not declare a `compliance.data_residency` constraint.

#### Brokered Topology

```
A -> Broker -> B
```

Required when `compliance.data_residency` is set. Agent A sends to a Compliance Broker
within the declared residency zone, and the Broker forwards to Agent B. The Broker MUST
reside within the residency zone.

#### Federated Topology

```
A -> Local Broker -> Cross-Org Broker -> B
```

A multi-hop topology for cross-organisational communication where both organisations
operate their own broker infrastructure. The federated topology is OPTIONAL and is
**out of scope for ARSIA v2.0**. Future versions of this specification may define the
federated topology in ARSIA-Routing.md.

### 9.4 Topology Determination Procedure

The following algorithm is normative. Sending agents MUST implement this logic (or
equivalent) when determining how to route a message:

```
function selectTopology(message):
    // Check if data residency is required
    if message.compliance is present
       AND message.compliance.data_residency is present
       AND message.compliance.data_residency is not empty:

        zone = message.compliance.data_residency

        // Attempt to discover a compliant broker
        broker = discoverBroker(zone)

        if broker is null:
            // No compliant broker available — MUST NOT send
            return ERROR(
                code: "service_unavailable",
                details: {
                    data_residency_violation: true,
                    required_zone: zone
                }
            )

        // Route through the discovered broker
        return BROKERED(broker)

    else:
        // No data residency constraint — direct routing
        return DIRECT
```

The `discoverBroker(zone)` function queries the broker discovery endpoint (§9.2,
step 5) and returns the first available broker in the specified zone, or `null` if
none is found. Implementations MAY implement more sophisticated broker selection
strategies (e.g., load balancing, latency-based selection, failover) as long as the
selected broker resides within the required zone.

---

## 10. Idempotency

Idempotency ensures that duplicate message deliveries — caused by network retries,
client timeouts, or infrastructure failures — do not result in duplicate processing.
ARSIA defines an idempotency mechanism based on unique keys that scope duplicate
detection to a specific sender-recipient-payload tuple.

### 10.1 Idempotency Key Semantics

An idempotency key is a string between 1 and 128 characters in length (inclusive). The
key MUST be unique within the scope of the tuple (`from`, `to`, `payload.type`). That
is, the same idempotency key value may be used by different senders, for different
recipients, or for different payload types without conflict.

The idempotency key MAY contain any printable ASCII character (code points 0x20
through 0x7E). Implementations SHOULD use identifiers that are meaningful to the
sender's domain — for example, an invoice number, a transaction reference, or a UUID.

Idempotency keys may be provided in two locations:

1. **Envelope field:** The `idempotency.key` field within the message envelope
   (§4.3.2).
2. **HTTP header:** The `Idempotency-Key` header in the HTTP request (§8.1).

> **Note:** The HTTP header mechanism is available only over HTTP transport (§8.1).
> Over WebSocket transport (§8.2), the envelope field is the only available mechanism.
> See §8.2 for transport-specific idempotency rules.

### 10.2 Server-Side Storage Requirements

Receiving agents that support idempotency — which is REQUIRED for Core conformance
(§12.1) — MUST implement the following storage behaviour:

1. **Reservation.** After the verifications that precede processing (§5.2, §6, and the
   decryption procedure of §5.3 for an encrypted payload) and before any effect of
   processing a message whose envelope carries `idempotency.key` (§4.3.2), the server
   MUST atomically reserve the key, scoped to the (`from`, `to`, `payload.type`) tuple.
   For a message with an encrypted payload, the `payload.type` of the scope is the
   `type` of the decrypted payload, which the recipient takes only after the decryption
   procedure of §5.3 has succeeded, the validation of the decrypted view included. Of
   two messages with the same scoped key, at most one obtains the reservation,
   whichever instances of the server receive them; the other is a duplicate (§10.3). A
   message that fails those verifications reserves nothing. A key provided only via
   the HTTP header is reserved only when the server chooses to use it (§10.4).

2. **Stored response and safe release.** The server MUST store with the reservation
   the complete envelope of the terminal response the operation produces, whether it
   reports success or an error. A successful response is stored even when the
   operation modified nothing, as for a read. The server MAY instead release the
   reservation, so that a retry is processed as a new request, only when all of the
   following hold: the attempt has ended; the server has established that no effect of
   the operation occurred; no execution remains pending that could still produce one;
   and the attempt produced no response or an error response. An error code does not
   by itself establish that no effect occurred: after a timeout or a
   `service_unavailable` that follows a call to an external system the outcome may be
   undetermined, and the reservation remains. Once an effect has occurred, the
   reservation MUST NOT be released for retry; the association may only be discarded
   under item 5. A reservation whose operation had an effect and has no stored
   response yet — for example after a recovery that confirmed the effect — remains
   reserved until the response is stored.

3. **Retention window.** Except for the safe release permitted by item 2, the server
   MUST retain the reservation and its stored response at least until the latest of:
   - `idempotency.expires_at` (§4.3.2);
   - the end of the message's acceptance window, that instant included. For a message
     that carries `expires_at` (§4.2.2) it is `expires_at` plus the clock skew
     tolerance applicable to the message (§8.3). For a message without `expires_at` it
     is the last instant at which the server would accept the message under its own
     validation of `ts` (§8.3); a server that sets no such limit has no instant under
     this item at which the association may be discarded, and MUST retain it for as
     long as it would accept the message;
   - the instant at which the operation the reservation covers ends with a determined
     outcome.

   When the server uses a key provided only via the HTTP header (§10.4), it MUST
   retain that association for a minimum of 24 hours.

4. **Storage.** The storage mechanism is implementation-defined. Options include
   in-memory caches, database tables, or distributed key-value stores. The storage
   MUST survive server restarts within the retention window for production
   deployments. A reservation does not by itself make an external effect happen
   exactly once: after an interruption between the reservation and the stored
   response, the outcome stays undetermined (item 2) until the implementation resolves
   it.

5. **Discard.** Except for the safe release permitted by item 2, the server MAY
   discard the association only after the retention window has ended, the operation
   has terminated with a determined outcome, and its terminal response has been
   stored. A subsequent request with the same key is then treated as a new request.

### 10.3 Duplicate Detection Behaviour

A message that carries an idempotency key is evaluated in this order (a key matches
a reservation with the same key, the same `from`, the same `to` and the same
`payload.type`):

1. The message passes the verifications that apply to any message, expiration
   (§4.2.2) included. A message rejected there is not executed; its rejection does not
   return a stored response and does not release an existing reservation.

2. If the message is admissible and its scoped key matches a reservation that has no
   stored response — the operation is in progress, its outcome is undetermined, or its
   effect occurred and the response is not yet available (§10.2) — the server MUST NOT
   execute the request and MUST reject it with error code `conflict` (§11.2). Over
   HTTP the status is 409 and the response SHOULD carry a `Retry-After` header
   suggesting when to retry; over WebSocket the error envelope is returned as a JSON
   text frame (§8.2). This error answers the repetition: it is not the response of the
   operation and is never stored or returned as such.

3. If the message is admissible and its scoped key matches a stored response, the
   server MUST return the previously stored response without re-executing the
   request. In that case:
   - the HTTP status code of the duplicate response MUST be identical to the original
     response (HTTP transport only — over WebSocket, the stored response envelope is
     returned as a JSON text frame; see §8.2);
   - the response body MUST be the exact ARSIA envelope that was stored when the
     original request was processed.

   For an operation answered asynchronously (§8.1), the original response is the terminal
   response, not the 202 that preceded it: the duplicate receives HTTP 200 with the
   terminal envelope, also when that envelope is an `error`, whatever its code.

### 10.4 Header vs. Envelope Precedence (HTTP Transport)

The envelope field `idempotency.key` is inside the signed envelope; the HTTP header
`Idempotency-Key` is not. Because idempotency is part of the protocol's replay
defence (§13.2.2), the unsigned transport value MUST NOT be able to override the
signed one. When both are present in the same request:

1. **The signed envelope field is authoritative** for duplicate detection.

2. If the header value differs from the envelope value, the server MUST ignore the
   header, MUST use the envelope value, and SHOULD log the discrepancy for
   operational monitoring. Servers MAY instead reject mismatched requests with
   `invalid_request` under a strict transport policy — but MUST NOT dedupe on the
   header value. (Draft-01 gave the header precedence, which allowed an attacker
   replaying a captured signed envelope to bypass deduplication for the entire
   `expires_at` window simply by attaching a fresh header; Draft-02 closes this.)

3. When the header is present WITHOUT an envelope `idempotency` field, the header
   MAY be used for transport-level deduplication as a best-effort courtesy; it
   provides no replay-defence guarantees.

4. The retention, safe-release and discard rules are those of §10.2.

> **Note:** This section applies only to HTTP transport (§8.1). Over WebSocket
> transport (§8.2), the `Idempotency-Key` header is not available and the envelope
> field is authoritative.

---

## 11. Error Handling

ARSIA defines a structured error handling framework that provides consistent error
semantics across all implementations. This section specifies the error response format,
the standard error code registry, and the retry policy for transient failures.

### 11.1 Error Response Format

An ARSIA error response is a message envelope with the following characteristics:

- **`intent`**: MUST be `"error"`.
- **`correlation_id`**: MUST be set to the `id` of the original message that caused
  the error (§4.2.1).
- **`from`**: The agent identifier of the agent reporting the error.
- **`to`**: The agent identifier of the agent that sent the original message.
- **`payload.type`**: SHOULD be the same as the original message's `payload.type`, or
  `"arsiaprotocol.error"` if the original type is unknown or unparseable.
- **`payload.error`**: MUST be present and MUST conform to §4.4.6.

The `payload.error` object contains:

| Field         | Type   | Description                                    | Required |
|---------------|--------|------------------------------------------------|----------|
| `code`        | string | One of the standard error codes (§11.2).       | REQUIRED |
| `description` | string | Human-readable error description.              | REQUIRED |
| `details`     | object | Structured error context (varies by code).     | OPTIONAL |

The `description` field is intended for developers and operators. It MUST be written
in English — the stable single language for cross-organisation tooling and audit
review. When the originating request carried `context.locale` (§4.3.3), the error
MAY additionally carry a localized rendering in `details.localized_description`;
the English `description` remains authoritative. This member is permitted in every
`details` object, including those whose members are otherwise fixed (§4.3.10.6;
ARSIA-State.md §8.4). The `description` MUST NOT contain sensitive information such as internal implementation
details, stack traces, database queries, file system paths, or credentials.

The `details` field provides machine-readable context that helps the sender diagnose
and resolve the error. The content of `details` varies by error code; specific
requirements are noted in §11.2 below.

### 11.1.1 Scope of Error Envelopes

The error envelope format defined in §11.1 applies to protocol-level errors exchanged
between ARSIA agents. HTTP transport-level errors returned by gateways and servers (such
as 401 Unauthorized or 403 Forbidden) MAY use plain JSON responses with appropriate HTTP
status codes and headers (e.g., `WWW-Authenticate` per RFC 6750 for 401 responses).
These transport-level responses are not ARSIA protocol messages and are not subject to
the envelope signing requirement. A refusal of a request without an envelope is always
one of them (§6.7 item 5).

Implementations SHOULD include a machine-readable error body with at minimum: a `status`
field and a human-readable `reason` field.

### 11.2 Standard Error Codes

The following error codes are defined by the ARSIA protocol. Implementations MUST use
these codes for the described conditions. Implementations MAY define additional
application-specific error codes using the reverse domain notation (e.g.,
`com.example.insufficient-funds`), but MUST NOT redefine the meaning of standard codes.

> **Naming conventions.** Standard ARSIA error codes use `snake_case` (e.g.,
> `invalid_request`). Custom application-specific codes use reverse domain notation with
> dot separators and hyphens (e.g., `com.example.insufficient-funds`). This distinction
> ensures that custom codes are visually and syntactically distinct from standard codes
> and cannot collide with future standard code additions.

| Code                  | HTTP Status | Description                                 | Retryable |
|-----------------------|-------------|---------------------------------------------|-----------|
| `invalid_request`     | 400         | The message envelope is malformed, missing required fields, or contains values that violate the constraints defined in §4. | No |
| `unauthorized`        | 401         | The access token is missing, expired, malformed, or the digital signature verification failed. | No |
| `forbidden`           | 403         | The authenticated sender lacks a required capability, or another protocol rule requires refusal with this code. The required error details depend on the cause. | No |
| `not_found`           | 404         | The target agent or the requested resource does not exist. | No |
| `conflict`            | 409         | The idempotency key collides with an in-progress request, or a state conflict prevents processing. | No † |
| `payload_too_large`   | 413         | The message exceeds the recipient's `max_message_bytes` limit (§4.5). | No |
| `rate_limited`        | 429         | The sender has exceeded the recipient's rate limit. | Yes |
| `internal_error`      | 500         | An unexpected error occurred during message processing. | Yes |
| `not_implemented`     | 501         | The requested feature, capability, payload type, or protocol version is not supported by the recipient. | No |
| `service_unavailable` | 503         | The recipient is temporarily unable to process requests (maintenance, overload, dependency failure). | Yes |
| `certificate_invalid` | 401         | The presented certificate chain fails validation (ARSIA-Identity.md §6.4.3): malformed, untrusted issuer, or constraint violation. | No |
| `certificate_expired` | 401         | A certificate in the presented chain is outside its validity period (ARSIA-Identity.md §6.4.3). | No |
| `key_mismatch`        | 401         | The presented key does not match the certificate or the published JWKS entry (ARSIA-Identity.md §6.4.3). | No |
| `certificate_revoked` | 401         | A certificate in the presented chain is revoked per OCSP/CRL (ARSIA-Identity.md §6.4.3). | No |

† See §11.3 exception for idempotent in-progress signals.

The HTTP status of the table is that of an error that answers the request itself. An
`error` that is the terminal envelope of an asynchronous operation is returned with HTTP
200, whatever its code (§8.1, §10.3).

The four certificate codes are standard codes registered here for the Level 2/3
identity verification flows of ARSIA-Identity.md §6.4; they follow the standard
`snake_case` convention because they are part of this registry, not custom codes.

#### Error-Specific Detail Requirements

The following error codes have specific requirements for the `details` object:

**`forbidden`:** The `details` object is REQUIRED. The members that it MUST include
depend on the cause of the refusal:

| Cause of the refusal | Members that `details` MUST include |
|----------------------|-------------------------------------|
| The access token does not cover every capability that the message lists (§6.4) | `required_capabilities` and `provided_capabilities` |
| A prior approval was denied (ARSIA-Actions.md §3.4, Path 2) | `oversight_decision` with the value `"denied"`, `approver_id`, and `reason`, which is a string or `null` |
| The approval deadline expired (ARSIA-Actions.md §3.4, Path 3) | `oversight_decision` with the value `"expired"`, and `deadline` |
| The risk level of the action exceeds the limit of the capability (ARSIA-Identity.md §7.7) | `risk_level_exceeded` with the value `true`, `max_risk_level` and `action_risk_level` |
| Another rule that requires this code, such as the ownership of a state entry (ARSIA-State.md §3.1.3) or the role of the sender in an escrow (ARSIA-Assets.md §4.1, §4.2.3, §4.2.4) | Those that the section that determines the refusal requires. When it requires none, an empty object is sufficient |

For a capability that the token does not cover:
<!-- example: arsia-message.schema.json#/$defs/error-details-forbidden -->
```json
{
  "required_capabilities": ["cap.one", "cap.two"],
  "provided_capabilities": ["cap.one"]
}
```

For a risk level that exceeds the limit of the capability:
<!-- example: arsia-message.schema.json#/$defs/error-details-risk-level-exceeded -->
```json
{
  "risk_level_exceeded": true,
  "max_risk_level": 3,
  "action_risk_level": 5
}
```

The following rules apply to the `details` of every `forbidden` error, whatever the
cause of the refusal:

- **The two arrays.** They are REQUIRED when the access token does not cover every
  capability that the message lists, and OPTIONAL otherwise. They are always present
  together. `required_capabilities` lists every capability of the message's
  `capabilities` field, and `provided_capabilities` lists the entries of the scope of
  the token that was presented (§6.4), as they are in the token: a wildcard entry is
  listed as that entry and is not expanded into the capabilities that it satisfies.
  Their presence does not show that a capability was missing.
- **Each diagnostic states what occurred.** `oversight_decision` is present only for an
  approval that was denied or that expired: it has no value other than `"denied"` and
  `"expired"`, and the other members are those of that decision or of that deadline
  (ARSIA-Actions.md §3.4). When one of `risk_level_exceeded`, `max_risk_level` and
  `action_risk_level` is present, the three are: `risk_level_exceeded` is `true`, the
  two levels are integers from 0 to 10 (ARSIA-Actions.md §2.1; ARSIA-Identity.md §8.2),
  the limit that was applied and the risk level of the action, and `action_risk_level`
  is greater than `max_risk_level`.
- **The groups of members do not exclude one another.** The two arrays MAY accompany
  the complete diagnostic of another cause.
- **An empty object** is sufficient only when the rule that determines the refusal
  requires no member.
- **`localized_description`** is permitted as §11.1 states.

These requirements apply to `payload.error.details` in an ARSIA error envelope. They do
not apply to a transport-level refusal of a request without an envelope (§6.7, §11.1.1).

**`not_implemented`:** The `details` object MUST include:
<!-- example: arsia-message.schema.json#/$defs/error-details-not-implemented -->
```json
{
  "supported_versions": {
    "min": "1.0",
    "max": "2.0"
  }
}
```
When the error is due to an unsupported payload type, `details` SHOULD also include:
<!-- example: arsia-message.schema.json#/$defs/error-details-not-implemented; partial=/supported_versions -->
```json
{
  "unsupported_type": "com.example.unknown/action"
}
```

**`rate_limited`:** The `details` object SHOULD include:
<!-- example: arsia-message.schema.json#/$defs/error-details-rate-limited -->
```json
{
  "retry_after_seconds": 30,
  "limit": 120,
  "remaining": 0,
  "reset_at": "2026-03-24T14:31:00.000Z"
}
```

**`payload_too_large`:** The `details` object SHOULD include:
<!-- example: arsia-message.schema.json#/$defs/error-details-payload-too-large -->
```json
{
  "max_message_bytes": 1048576,
  "actual_bytes": 2097152
}
```

**`service_unavailable`:** When caused by a data residency violation (§9.2), the
`details` object MUST include:
<!-- example: arsia-message.schema.json#/$defs/error-details-service-unavailable-residency -->
```json
{
  "data_residency_violation": true,
  "required_zone": "EU"
}
```

### 11.3 Retry Policy

This section defines the normative retry behaviour for ARSIA agents when requests
fail.

#### Non-Retryable Errors (4xx except 429)

Errors with codes `invalid_request`, `unauthorized`, `forbidden`, `not_found`,
`conflict`, `payload_too_large`, and `not_implemented` indicate a problem with the
request itself. Retrying the identical request will produce the same error. Sending
agents MUST NOT retry requests that receive these error codes without modifying the
request to address the reported issue.

Exception: when a `conflict` error response includes a `Retry-After` header indicating
that an idempotent request is still in-progress (§10.3), the sending agent SHOULD retry
the identical request after the indicated delay, as the original request has not been
rejected. The exception applies only to an HTTP 409 response with a valid `conflict`
envelope whose signature verifies and which answers this request, and with a valid header.
The value of the header is a number of seconds, which counts from the reception of the
response, or a date ([RFC 9110] §10.2.3) in one of the three formats that a recipient
accepts ([RFC 9110] §5.6.7). The request is sent again only if it is still admissible at
that instant (§8.4 rule 5). A `conflict` without that header does not authorise a
repetition, and a terminal envelope returned with HTTP 200 is the outcome of the
operation, not this signal (§8.1).

#### Rate-Limited Errors (429)

When a `rate_limited` error is received:

1. The sending agent MUST NOT retry immediately.
2. If the HTTP response includes a `Retry-After` header, the sending agent MUST wait
   at least the specified number of seconds before retrying.
3. If `payload.error.details.retry_after_seconds` is present, the sending agent SHOULD
   use this value if no `Retry-After` header is present.
4. If neither value is available, the sending agent SHOULD wait at least 60 seconds.

#### Server Errors (5xx)

When an `internal_error` or `service_unavailable` error is received, the sending agent
SHOULD retry using exponential backoff:

| Parameter     | Value                      |
|---------------|----------------------------|
| Base delay    | 1 second                   |
| Multiplier    | 2x                         |
| Maximum delay | 32 seconds                 |
| Maximum retries | 3                        |
| Jitter        | RECOMMENDED: ±25% of delay |

The retry schedule is:

| Retry | Delay (without jitter) | Delay (with ±25% jitter)  |
|-------|----------------------|---------------------------|
| 1     | 1 second             | 0.75 – 1.25 seconds      |
| 2     | 2 seconds            | 1.50 – 2.50 seconds      |
| 3     | 4 seconds            | 3.00 – 5.00 seconds      |

After 3 failed retries, the sending agent MUST abandon the request and report the
failure to its caller. The failure report SHOULD include the error code and description
from the most recent attempt.

Jitter is RECOMMENDED to prevent synchronized retries from multiple agents
overwhelming a recovering server (thundering herd effect). Implementations SHOULD use
uniform random jitter: `actual_delay = base_delay * (0.75 + random() * 0.5)`.

#### Errors That Answer a Repeated Request over WebSocket

An `error` received over WebSocket in answer to a repeated request can be the rejection
of the repetition or the stored outcome of the operation. When it does not show which of
the two it is (§8.4 rule 5), the outcome is unknown, whatever its code, and the sending
agent MUST NOT retry automatically on the basis of that error alone. The backoff for
`internal_error` and `service_unavailable` and the delays for `rate_limited` do not
apply to it. The report to the caller then states that the outcome is unknown, not that
the operation failed. The policy for an error that answers the first transmission of a
request, and for errors over HTTP, does not change.

---

## 12. Conformance Levels

ARSIA defines three conformance levels that allow implementations to progressively
adopt protocol features. Each level builds upon the previous one.

### 12.1 Core Conformance

An ARSIA implementation that claims Core conformance MUST implement the following:

| Requirement                  | Specification Section | Notes                     |
|------------------------------|----------------------|---------------------------|
| Agent identifier format      | §3                   | Parse and produce valid agent-ids. |
| Message envelope validation  | §4                   | Validate all required, conditional, and optional fields. |
| EdDSA digital signatures     | §5.1, §5.2          | Sign outgoing messages and verify incoming messages using Ed25519. |
| Authorization                | §6                   | Request, present, and validate OAuth 2.0 access tokens with capability scopes. |
| Discovery endpoint           | §7.1                 | Expose `/.well-known/arsia` with all required fields. |
| JWKS endpoint                | §7.3                 | Expose `/.well-known/arsia/jwks.json` with Ed25519 public keys. |
| Version negotiation          | §7.4                 | Implement the version negotiation procedure. |
| HTTP/2 transport             | §8.1                 | Accept and send messages via `POST /v1/arsia/inbox` over TLS 1.3. |
| Outbound requests            | §6.6, §8.4           | Send requests only to permitted destinations and addresses; follow no redirect. |
| Direct routing               | §9.1                 | Route messages directly to recipients. |
| Idempotency                  | §10                  | Store and enforce idempotency keys. |
| Error handling               | §11                  | Produce error responses using standard codes and support the retry policy. |

Core conformance does NOT require:
- Compliance field processing (§4.3.6).
- Brokered routing (§9.2).
- WebSocket transport (§8.2).
- Payload encryption (§5.3).
- Capability discovery endpoint (§7.2).
- ES256 or RS256 signature support.

Implementations at Core conformance that produce audit records SHOULD chain them as
defined in ARSIA-State.md §7.2.

An implementation that meets Core conformance provides a secure, interoperable agent
communication layer without regulatory compliance features.

### 12.2 Compliance Conformance

An ARSIA implementation that claims Compliance conformance MUST meet all Core
conformance requirements (§12.1) and additionally implement the following:

| Requirement                        | Specification Section           | Notes                    |
|------------------------------------|---------------------------------|--------------------------|
| Compliance field processing        | §4.3.6                          | Parse, validate, and enforce the compliance object in message envelopes. |
| At least one compliance profile    | ARSIA-State.md §6               | Implement at least one named compliance profile (e.g., `EU-AI-ACT-HIGH-RISK`). |
| Audit trail                        | ARSIA-State.md §7               | Generate and persist audit records for messages that require auditing. |
| Audit hash chain                   | ARSIA-State.md §7.2             | Chain every audit record and serve chains by identifier (ARSIA-State.md §7.4). |
| Human oversight signaling          | ARSIA-Actions.md §3             | Support the `pending_approval` and `approval_decision` intents. |
| Brokered routing (conditional)     | §9.2                            | Route through compliant brokers when `data_residency` is set. |
| Capability discovery endpoint      | §7.2                            | Expose `/.well-known/arsia/capabilities` with risk levels and oversight flags. |

Compliance conformance is the minimum level required for agents operating under EU
regulatory obligations. An implementation at this level can participate in
compliance-governed agent ecosystems.

### 12.3 Full Conformance

An ARSIA implementation that claims Full conformance MUST meet all Compliance
conformance requirements (§12.2) and additionally implement the following:

| Requirement                        | Specification Section           | Notes                    |
|------------------------------------|---------------------------------|--------------------------|
| Identity primitive                 | ARSIA-Identity.md               | Full agent identity lifecycle management. |
| Routing primitive                  | ARSIA-Routing.md                | Advanced routing including broker failover and topology negotiation. |
| Actions primitive                  | ARSIA-Actions.md                | Full capability model including hierarchical capabilities, risk-based enforcement, and human oversight workflow. |
| State primitive                    | ARSIA-State.md                  | Agent state management, checkpointing, and recovery. |
| Assets primitive                   | ARSIA-Assets.md                 | Digital asset tracking and transfer between agents. |
| All compliance profiles            | ARSIA-State.md §6               | Implement all defined compliance profiles. |
| WebSocket transport                | §8.2                            | Support persistent bidirectional communication. |
| Payload encryption                 | §5.3                            | Support end-to-end payload encryption. |
| ES256 signature support            | §5.1                            | Support ECDSA P-256 in addition to EdDSA. |
| Conformance tests and test vectors | §12.4, the conformance tests of the five primitive specifications, and the ARSIA Protocol test vectors published with this specification revision | Pass every conformance test applicable to a Full implementation. For each test vector exercising an applicable requirement, produce the stated result for the behavior and conditions it tests. |

Full conformance represents a complete implementation of the ARSIA protocol, suitable
for deployment as a reference implementation or as the basis for a commercial agent
platform.

### 12.4 Compliance Field Conformance Tests

The following test cases define conformance requirements for the compliance field
processing defined in §4.3.6–§4.3.8. Each test is identified by a unique `test_id`
and specifies preconditions, actions, and expected results. These tests are normative —
a conformant implementation MUST pass all tests at the Compliance conformance level.

#### CORE-COMPLIANCE-01: pii_involved without legal_basis rejected

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `CORE-COMPLIANCE-01`                                                |
| **description**   | Verify that pii_involved = true without legal_basis is rejected     |
| **preconditions** | Message has `compliance.pii_involved = true` and no `compliance.legal_basis` field. |
| **action**        | Receiving agent validates the compliance field per §4.3.8, Rule 2.  |
| **expected**      | Message is rejected with error code `"invalid_request"` and `details: { "missing_legal_basis": true }`. |

#### CORE-COMPLIANCE-02: Classification escalation rejected

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `CORE-COMPLIANCE-02`                                                |
| **description**   | Verify that per-message classification cannot exceed agent-level classification |
| **preconditions** | Agent's `IdentityRecord.ai_system_classification` is `"minimal-risk"`. Message has `compliance.ai_system_classification = "high-risk"`. |
| **action**        | Receiving agent validates classification per §4.3.8, Rule 6.        |
| **expected**      | Message is rejected with error code `"invalid_request"` and `details: { "classification_escalation": true }`. |

#### CORE-COMPLIANCE-03: MCP wrapping preserves compliance

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `CORE-COMPLIANCE-03`                                                |
| **description**   | Verify that an MCP tool call wrapped in an ARSIA envelope retains compliance enforcement |
| **preconditions** | An MCP tool call is wrapped in an ARSIA message with `payload.type = "arsiaprotocol.mcp/tool-call"` and `compliance.profile = "EU-AI-ACT-HIGH-RISK"`. |
| **action**        | The ARSIA layer processes the message: validates compliance, generates an audit record, and forwards the MCP tool call to the MCP server. |
| **expected**      | An `ArsiaAuditRecord` is generated with `compliance_profile_resolved = "EU-AI-ACT-HIGH-RISK"` and `payload_type = "arsiaprotocol.mcp/tool-call"`. The MCP tool call executes normally on the MCP server. Compliance is enforced by the ARSIA layer, not by MCP. |

#### CORE-COMPLIANCE-04: Profile retention floor rejection (Rule 4)

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `CORE-COMPLIANCE-04`                                                |
| **description**   | Verify below-floor retention declarations are rejected, never clamped |
| **preconditions** | Message declares `compliance.profile = "MIFID-II"` and `compliance.retention = "P365D"`. |
| **action**        | Receiver validates per §4.3.8 Rule 4 (calendar comparison, §4.3.6.4.1). |
| **expected**      | Rejected with `invalid_request`, details incl. `insufficient_retention`, `declared_retention`, `minimum_retention`, both `retained_until` instants, `resolution_source`. Vectors ITV-563/564; boundary pass ITV-561/562; absent-field pass ITV-565. |

#### CORE-COMPLIANCE-05: Unknown profile behaviour (Rule 1)

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `CORE-COMPLIANCE-05`                                                |
| **description**   | Verify unknown-profile handling in both strict modes                 |
| **preconditions** | Message declares an unknown `compliance.profile` (neither standard nor advertised extension). |
| **action**        | Receiver applies §4.3.8 Rule 1 in non-strict, then strict mode (`strict_compliance` in discovery). |
| **expected**      | Non-strict: warning + GDPR-STANDARD defaults, audit record shows `compliance_profile_declared` = the unknown name, `compliance_profile_resolved = "GDPR-STANDARD"`. Strict: rejected `invalid_request` `{unknown_profile: true}`. Vector ITV-416. |

#### CORE-COMPLIANCE-06: Effective oversight resolution (Rule 3)

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `CORE-COMPLIANCE-06`                                                |
| **description**   | Verify Rule 3 checks the EFFECTIVE oversight mode                   |
| **preconditions** | Three messages with `ai_system_classification = "high-risk"`: (a) explicit `human_oversight`; (b) no per-message value, profile EU-AI-ACT-HIGH-RISK; (c) no per-message value, no profile. |
| **action**        | Receiver resolves the effective mode per §4.3.7 and applies Rule 3. |
| **expected**      | (a), (b) accepted; (c) rejected `invalid_request` `{high_risk_missing_oversight: true}`. Vectors ITV-421, ITV-579. |

#### CORE-COMPLIANCE-07: Residency enforcement, both sides (Rule 5)

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `CORE-COMPLIANCE-07`                                                |
| **description**   | Verify broker requirement and recipient-side attestation enforcement |
| **preconditions** | Message with `compliance.data_residency = "EU"`, `authorization` binding present. |
| **action**        | Sender routes via broker (ARSIA-Routing.md §1.2.2); recipient validates the relay attestation (§7.4.1); a second copy is delivered directly (bypass). |
| **expected**      | Brokered copy accepted; direct copy rejected `service_unavailable` `{data_residency_violation: true}` — bypass detectable. Vectors ITV-569/570; ROUTING-02/03 cover the sender side. |

#### CORE-COMPLIANCE-08: PII legal basis incl. special categories (Rules 2, 7, 8)

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `CORE-COMPLIANCE-08`                                                |
| **description**   | Verify legal-basis requirements for personal and sensitive data     |
| **preconditions** | (a) `pii_involved: true` without `legal_basis`; (b) sensitive state entry with an Art. 6(1)-only basis; (c) sensitive entry with an Art. 9(2) condition. |
| **action**        | Receiver applies Rules 2, 7, 8. |
| **expected**      | (a) rejected `{missing_legal_basis: true}` (vector INV-06); (b) rejected per Rule 8 (vectors ITV-553/554); (c) accepted (ITV-555; INV-20 negative). |

#### CORE-COMPLIANCE-09: Post-execution review deadline (`required_within_24h`)

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `CORE-COMPLIANCE-09`                                                |
| **description**   | Verify the within-24h review deadline and its overdue consequence   |
| **preconditions** | An action is executed for a request whose effective oversight set includes `"required_within_24h"` (e.g. the DSA-VLOP or DORA default); the executing agent has a configured review endpoint and escalation destination; no review decision is sent. |
| **action**        | The executing agent opens the review (ARSIA-Actions.md §3.9) and the deadline passes; an authorized decision then arrives. |
| **expected**      | A `review-pending` event identifies the terminal result, with `review_deadline` equal to the execution instant + 24 hours. At the deadline a `review_overdue` record is appended and the overdue notice is sent, its delivery result recorded in a separate `review_escalation` record. The execution's terminal state and records are unchanged. The late decision completes the review as `completed_late` and the `review_overdue` record is kept. |

---

## 13. Security Considerations

This section identifies the primary security threats to ARSIA deployments and
specifies the mitigations provided by the protocol.

### 13.1 Threat Model

The ARSIA threat model considers the following adversaries and attack vectors:

1. **Network interception.** An adversary positioned on the network path between two
   agents (or between an agent and a broker) intercepts ARSIA messages in transit.
   The adversary may attempt to read message contents, extract credentials, or
   correlate message patterns.

2. **Replay attacks.** An adversary captures a valid, signed ARSIA message and
   re-transmits it at a later time to cause duplicate processing, re-execute
   financial transactions, or exploit time-sensitive authorizations.

3. **Capability escalation.** An adversary obtains a valid access token with limited
   scope and attempts to invoke capabilities beyond the token's authorised scope, either
   by modifying the message's `capabilities` field or by exploiting loose enforcement
   in the receiving agent.

4. **Timing attacks.** An adversary exploits clock differences between agents to
   bypass message expiration, extend token lifetimes, or manipulate audit timestamps.

5. **Compromised agents.** An adversary gains control of an agent's private keys
   and uses them to impersonate the agent — signing messages, consuming capabilities,
   and accessing resources authorised for the compromised identity.

6. **Broker compromise.** An adversary gains control of a Compliance Broker and
   attempts to modify relayed messages, drop messages, inject forged messages, or
   exfiltrate message contents while the broker is trusted as an intermediary.

7. **Broker bypass.** A sender required to route through a Compliance Broker
   (`compliance.data_residency` set) delivers directly to the recipient instead,
   defeating the residency control. Mitigation: recipients MUST require and verify
   the relay attestation for residency-constrained messages
   (ARSIA-Routing.md §7.4.1) — a bypassing sender cannot produce one. Residual:
   the attestation is relay evidence by an identified broker, not physical proof
   of every processing location (ARSIA-Routing.md §5.3).

8. **Compromised approver.** An adversary controls an agent holding
   `arsiaprotocol.oversight.approve` — the protocol's most sensitive capability —
   and approves high-risk actions that a human never reviewed. Mitigations: the
   capability is non-delegable (never wildcard-granted, ARSIA-Actions.md §1.2/§1.4);
   Authorization Servers MUST apply additional verification before issuing it;
   `approval_decision` messages are signed by the approver and chain-verified
   (`correlation_id` + `root_request_id`, ARSIA-Actions.md §3.4); every decision is
   audit-recorded with `approver_id`. Residual: a fully compromised approver agent
   with a live token can still approve until revocation (§13.2 key/token
   revocation applies); separation-of-duties for financial flows
   (ARSIA-Assets.md §5.1.2) limits blast radius.

9. **Wrongful PURGE.** An adversary with (or having escalated to)
   `arsiaprotocol.state.purge` irreversibly destroys data ahead of retention
   obligations, or purges to cover tracks. Mitigations: non-delegable capability; a
   PURGE that removes values still within retention is rejected unless it carries a
   `retention_override` identifying the operator's determination, and the executor —
   never the requester — establishes from stored state whether the values are within
   retention (ARSIA-State.md §3.2.2); every PURGE generates an audit event that
   survives the purge (without the purged value) and records whether it removed
   values within retention, until when they were to be retained, and the
   determination referenced; propagation rules bound replica/backup deletion
   windows. Residual: the override makes an early erasure attributable, not lawful —
   the protocol neither verifies that the referenced determination exists nor that it
   is legally correct (ARSIA-State.md §5.3.2), and an adversary holding the
   capability can supply an override; an adversary with both purge capability and
   audit store control defeats local tamper evidence (see ARSIA-State.md §7.2 scope
   statement).

10. **Escrow abuse.** A compromised `release_agent` (or escrow holder) releases
    escrowed value to the wrong party or blocks timeout return. Mitigations:
    release authorization is capability-gated and party-restricted
    (ARSIA-Assets.md §4.2.2); timeout return is mandatory and time-bound
    (§4.2.3); every transition is audit-recorded with `original_audit_id`
    chaining. Residual: the escrow holder is trusted for custody by construction —
    holder compromise is bounded by audit, not prevented.

11. **Residency evasion by recipient.** A recipient accepts a residency-constrained
    message but processes it outside the declared zone. The wire protocol cannot
    detect this (ARSIA-Routing.md §5.1 item 4); the obligation is normative on the
    recipient, evidenced by zone-stored audit records and operational attestation —
    an accepted, explicitly declared residual limitation.

12. **Approval/attestation splicing.** An adversary pairs a signed envelope with a
    different token, proof, or attestation than the sender intended. Mitigation:
    the three-way hash binding — envelope `authorization.token_hash` (signed,
    §4.3.9), attestation `envelope_hash` + `authorization_token_hash`
    (ARSIA-Routing.md §7.4.1), and DPoP proof binding where used.

13. **Destination control (server-side request forgery).** A malicious or compromised
    agent supplies a URL, answers with a redirect, or changes the address of its host name,
    to make an implementation connect to a host of its internal network or of a third
    party. Mitigations: the origin of an agent is resolved out-of-band and its URLs are
    confined to it (§6.6 item 6); addresses that are not globally reachable require the
    operator's authorisation for that origin, checked on the connection itself; and no
    redirect is followed (§8.4). Residual: an agent can still make an implementation open
    a connection to any globally reachable address by pointing its own host name there.
    The TLS handshake then fails unless that address presents a valid certificate for the
    name (ARSIA-Routing.md §2.1.3), and no request is sent.

### 13.2 Mitigations

#### 13.2.1 Network Interception

ARSIA mitigates network interception through mandatory transport encryption:

- All HTTP connections MUST use TLS 1.3 or later (§8.1). TLS 1.3 provides
  forward secrecy, ensuring that compromise of long-term keys does not expose
  previously transmitted messages.
- WebSocket connections MUST use the `wss://` scheme (§8.2), which operates over TLS.
- HTTP Strict Transport Security (HSTS) is RECOMMENDED (§8.1) to prevent TLS
  stripping attacks.
- For messages requiring confidentiality beyond transport-level encryption (e.g.,
  through compliance brokers), payload encryption (§5.3) provides end-to-end
  confidentiality.

#### 13.2.2 Replay Attacks

ARSIA provides multiple defences against replay attacks:

- **Message expiration.** Every request and pending_approval message MUST include an
  `expires_at` timestamp (§4.2.2). Recipients MUST reject messages whose `expires_at`
  has passed (with clock skew tolerance). This bounds the window during which a
  captured message can be replayed.

- **Idempotency keys.** Idempotency (§10) ensures that even if a message is
  successfully replayed within the expiration window, the receiving agent returns the
  previously stored response without re-executing the action. This defence holds only
  because the signed envelope's `idempotency.key` is authoritative for deduplication
  (§10.4): the unsigned `Idempotency-Key` transport header can never override it, so
  an attacker replaying a captured signed envelope cannot bypass deduplication by
  attaching a fresh header. The association is kept for as long as the message
  remains acceptable, except where §10.2 item 2 permits a safe release because no
  effect occurred, so the passing of `idempotency.expires_at` does not reopen the
  window.

- **Token expiration.** Access tokens have limited lifetimes (§6.1). A replayed
  message with an expired token will be rejected at the authorization stage.

- **DPoP proof.** When DPoP is used (§6.3), the receiving agent accepts each proof
  `jti` only once for the same target URI within the proof's acceptance window
  (ARSIA-Identity.md §3.3). This single-use rule is an ARSIA requirement;
  [RFC 9449] §11.1 leaves `jti` tracking to deployments.

#### 13.2.3 Capability Escalation

ARSIA mitigates capability escalation through independent verification:

- The receiving agent verifies the access token's `scope` claim independently of the
  message envelope's `capabilities` field (§6.4). The token scope is the authoritative
  source of granted capabilities.

- Even if an adversary modifies the `capabilities` field in the message envelope, the
  token's scope — which is signed by the Authorization Server and cannot be modified
  without invalidating the signature — determines what the agent is actually
  authorised to do.

- The message's digital signature (§5.1) prevents modification of the `capabilities`
  field after signing. Any modification invalidates the signature. In Draft-02 the
  signing input covers the entire envelope except only `security.sig` — including
  `security.alg`, `security.kid`, the encryption metadata, and the `authorization`
  binding (§4.3.9) — closing the Draft-01 gap in which the whole `security` object
  was outside the signature and `alg`/`kid` were malleable without invalidating it.

#### 13.2.4 Timing Attacks

ARSIA mitigates timing-based attacks through:

- **Clock skew tolerance.** A default tolerance of ±300 seconds, or the applicable
  compliance profile's stricter `clock_skew_seconds`, is applied to all timestamp
  validation (§8.3). This tolerance is conservative enough to accommodate typical
  clock drift while narrow enough to limit the window for time-based exploits.
  Compliance profiles for regulated environments (e.g., MIFID-II, EU-AI-ACT-HIGH-RISK)
  MAY define stricter tolerances via the `clock_skew_seconds` profile default (§8.3).
  The 300-second global default serves as both the fallback and the ceiling — no profile
  may exceed it.

- **NTP synchronisation.** Implementations SHOULD synchronise system clocks using NTP
  or equivalent (§8.3). Agents operating in compliance-sensitive environments SHOULD
  use multiple time sources.

- **Absolute timestamps.** All ARSIA timestamps use absolute UTC values (RFC 3339 with
  `Z` suffix), avoiding ambiguity from timezone offsets or relative time expressions.

#### 13.2.5 Compromised Agents

ARSIA provides mechanisms to limit the impact and duration of agent compromise:

- **Key rotation.** Agents MUST support key rotation (§7.3). Regular key rotation
  (every 90 days RECOMMENDED) limits the window during which compromised keys are
  useful. In the event of detected compromise, keys MUST be revoked immediately.

- **Short token lifetimes.** Access tokens SHOULD have short lifetimes — 1 hour
  maximum, 5 minutes for high-risk profiles (§6.1). Short lifetimes limit the duration
  during which a stolen token can be used.

- **DPoP binding.** DPoP (§6.3) binds tokens to the holder's private key, preventing
  use of stolen tokens by parties that do not possess the corresponding key.

- **Per-message signatures.** Every message is individually signed (§5.1). Compromise
  of an access token alone does not allow message forgery; the adversary must also
  possess the signing key.

#### 13.2.6 Broker Compromise

ARSIA's architecture limits the damage a compromised broker can inflict:

- **Envelope integrity.** Brokers MUST NOT modify message envelopes (§9.2). The
  sender's digital signature is verified by the final recipient against the sender's
  public key, not the broker's. A compromised broker that modifies a message will
  cause signature verification failure at the recipient.

- **End-to-end signatures.** The signing model is end-to-end: the sender signs, and
  the final recipient verifies. Brokers are transparent to the signature verification
  process.

- **Payload encryption.** When payload encryption (§5.3) is used, the payload is
  encrypted with the final recipient's public key. A compromised broker cannot read
  the encrypted payload.

- **Audit trail.** Brokers MUST produce audit records (§9.2). These records, combined
  with end-to-end signatures, allow forensic analysis to detect broker misbehaviour
  (e.g., dropped messages, delayed forwarding).

- **Broker selection.** The topology determination procedure (§9.4) allows senders to
  choose which broker to use. Organisations can operate their own brokers or use
  trusted third-party brokers, reducing reliance on any single broker.

### 13.3 Privacy Considerations

The ARSIA protocol incorporates the following privacy protections:

1. **Agent identifiers are designed to contain no PII (org/service segments, rule §3.3-3); this is a design rule, not a guarantee — a sole proprietor's org segment MAY relate to a natural person, and deployments MUST assess identifier linkability in their GDPR analysis (ARSIA-State.md §7.2).** Agent identifiers (§3) are opaque
   organisational identifiers that MUST NOT contain personally identifiable
   information. The protocol itself defines no association between an agent
   identifier and a natural person; whether one arises in deployment is
   context-dependent, per the linkability assessment above.

2. **Message identifiers are random.** Message identifiers (§4.1.2) are UUID v4
   values generated from cryptographically secure random sources. They do not encode
   sequential information, timestamps, or other metadata that could be used to infer
   message patterns or volumes.

3. **Distributed tracing is opt-in.** The `context.trace_id` and `context.span_id`
   fields (§4.3.3) are OPTIONAL. Agents that do not wish to participate in distributed
   tracing simply omit these fields. Tracing infrastructure MUST NOT be required for
   protocol compliance.

4. **Audit log retention is governed by compliance profiles.** The
   `compliance.retention` field (§4.3.6) explicitly controls how long audit
   records are retained. This allows agents to comply with the storage-limitation
   principle (GDPR Article 5(1)(e)) while meeting sector-specific retention
   obligations.

5. **PII flag.** The `compliance.pii_involved` field (§4.3.6) allows messages to
   declare that they contain or trigger processing of personally identifiable
   information. This flag enables receiving agents to apply appropriate data
   protection measures, including encryption at rest, access logging, and data
   subject access request support.

6. **Legal basis declaration.** The `compliance.legal_basis` field (§4.3.6)
   allows messages to declare the GDPR legal basis for processing, supporting
   accountability requirements under GDPR Article 5(2).

---

## 14. IANA Considerations

### 14.1 Media Type Registration

This specification defines the following media type, to be registered with IANA per
[RFC 6838]:

| Parameter          | Value                           |
|--------------------|---------------------------------|
| Type name          | application                     |
| Subtype name       | arsia+json                      |
| Required parameter | `v` (version string, e.g., "2") |
| Optional parameters| none                            |
| Encoding           | UTF-8                           |
| Security considerations | See §13 of this specification. |
| Interoperability   | This media type is used for ARSIA Protocol messages as defined in this specification. |
| Published spec     | This document.                  |
| Fragment identifier| Per [RFC 6901] (JSON Pointer).  |

Usage example:

```
Content-Type: application/arsia+json; v=2
```

The `v` parameter indicates the major protocol version. Recipients MUST verify that
the `v` parameter equals the major version component of the `v` field within the
message envelope (i.e., the portion before the period). A mismatch SHOULD be treated
as an `invalid_request` error.

### 14.2 Well-Known URI Registration

This specification registers the following well-known URI suffix with IANA per
[RFC 8615]:

| Parameter          | Value                                |
|--------------------|--------------------------------------|
| URI suffix         | arsia                                |
| Change controller  | Arsia Labs                           |
| Specification      | §7.1 of this document.               |
| Related information| Used for ARSIA Protocol agent discovery. |

The well-known URI `/.well-known/arsia` serves the agent discovery metadata defined
in §7.1. Sub-paths under `/.well-known/arsia/` serve additional discovery resources:

| Path                             | Description                      | Section |
|----------------------------------|----------------------------------|---------|
| `/.well-known/arsia`             | Agent metadata                   | §7.1    |
| `/.well-known/arsia/capabilities`| Capability details               | §7.2    |
| `/.well-known/arsia/jwks.json`   | JWK Set (public keys)            | §7.3    |
| `/.well-known/arsia/brokers`     | Broker discovery (query param)   | §9.2    |

---

## 15. References

### 15.1 Normative References

**[RFC 2119]** Bradner, S., "Key words for use in RFCs to Indicate Requirement
Levels", BCP 14, RFC 2119, DOI 10.17487/RFC2119, March 1997.

**[RFC 3339]** Klyne, G. and C. Newman, "Date and Time on the Internet: Timestamps",
RFC 3339, DOI 10.17487/RFC3339, July 2002.

**[RFC 3986]** Berners-Lee, T., Fielding, R., and L. Masinter, "Uniform Resource
Identifier (URI): Generic Syntax", STD 66, RFC 3986, DOI 10.17487/RFC3986, January 2005.

**[RFC 4648]** Josefsson, S., "The Base16, Base32, and Base64 Data Encodings",
RFC 4648, DOI 10.17487/RFC4648, October 2006.

**[RFC 5234]** Crocker, D., Ed. and P. Overell, "Augmented BNF for Syntax
Specifications: ABNF", STD 68, RFC 5234, DOI 10.17487/RFC5234, January 2008.

**[RFC 6052]** Bao, C., Huitema, C., Bagnulo, M., Boucadair, M., and X. Li, "IPv6
Addressing of IPv4/IPv6 Translators", RFC 6052, DOI 10.17487/RFC6052, October 2010.

**[RFC 6454]** Barth, A., "The Web Origin Concept", RFC 6454, DOI 10.17487/RFC6454,
December 2011.

**[RFC 6749]** Hardt, D., Ed., "The OAuth 2.0 Authorization Framework", RFC 6749,
DOI 10.17487/RFC6749, October 2012.

**[RFC 6750]** Jones, M. and D. Hardt, "The OAuth 2.0 Authorization Framework: Bearer
Token Usage", RFC 6750, DOI 10.17487/RFC6750, October 2012.

**[RFC 6797]** Hodges, J., Jackson, C., and A. Barth, "HTTP Strict Transport
Security (HSTS)", RFC 6797, DOI 10.17487/RFC6797, November 2012.

**[RFC 6838]** Freed, N., Klensin, J., and T. Hansen, "Media Type Specifications and
Registration Procedures", BCP 13, RFC 6838, DOI 10.17487/RFC6838, January 2013.

**[RFC 6890]** Cotton, M., Vegoda, L., Bonica, R., Ed., and B. Haberman, "Special-Purpose
IP Address Registries", BCP 153, RFC 6890, DOI 10.17487/RFC6890, April 2013.

**[RFC 6901]** Bryan, P., Ed., Zyp, K., and M. Nottingham, Ed., "JavaScript Object
Notation (JSON) Pointer", RFC 6901, DOI 10.17487/RFC6901, April 2013.

**[RFC 7493]** Bray, T., Ed., "The I-JSON Message Format", RFC 7493,
DOI 10.17487/RFC7493, March 2015.

**[RFC 7515]** Jones, M., Bradley, J., and N. Sakimura, "JSON Web Signature (JWS)",
RFC 7515, DOI 10.17487/RFC7515, May 2015.

**[RFC 7516]** Jones, M. and J. Hildebrand, "JSON Web Encryption (JWE)", RFC 7516,
DOI 10.17487/RFC7516, May 2015.

**[RFC 7517]** Jones, M., "JSON Web Key (JWK)", RFC 7517, DOI 10.17487/RFC7517,
May 2015.

**[RFC 7518]** Jones, M., "JSON Web Algorithms (JWA)", RFC 7518,
DOI 10.17487/RFC7518, May 2015.

**[RFC 7519]** Jones, M., Bradley, J., and N. Sakimura, "JSON Web Token (JWT)",
RFC 7519, DOI 10.17487/RFC7519, May 2015.

**[RFC 7523]** Jones, M., Campbell, B., and C. Mortimore, "JSON Web Token (JWT)
Profile for OAuth 2.0 Client Authentication and Authorization Grants", RFC 7523,
DOI 10.17487/RFC7523, May 2015.

**[RFC 8174]** Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key
Words", BCP 14, RFC 8174, DOI 10.17487/RFC8174, May 2017.

**[RFC 8190]** Bonica, R., Cotton, M., Haberman, B., and L. Vegoda, "Updates to the
Special-Purpose IP Address Registries", BCP 153, RFC 8190, DOI 10.17487/RFC8190, June 2017.

**[RFC 8446]** Rescorla, E., "The Transport Layer Security (TLS) Protocol Version
1.3", RFC 8446, DOI 10.17487/RFC8446, August 2018.

**[RFC 8615]** Nottingham, M., "Well-Known Uniform Resource Identifiers (URIs)",
RFC 8615, DOI 10.17487/RFC8615, May 2019.

**[RFC 8705]** Campbell, B., Bradley, J., Sakimura, N., and T. Lodderstedt, "OAuth
2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens", RFC 8705,
DOI 10.17487/RFC8705, February 2020.

**[RFC 8259]** Bray, T., Ed., "The JavaScript Object Notation (JSON) Data Interchange
Format", STD 90, RFC 8259, DOI 10.17487/RFC8259, December 2017.

**[RFC 8785]** Rundgren, A., Jordan, B., and S. Erdtman, "JSON Canonicalization
Scheme (JCS)", RFC 8785, DOI 10.17487/RFC8785, June 2020.

**[RFC 9110]** Fielding, R., Ed., Nottingham, M., Ed., and J. Reschke, Ed., "HTTP
Semantics", STD 97, RFC 9110, DOI 10.17487/RFC9110, June 2022.

**[RFC 9449]** Fett, D., Campbell, B., Bradley, J., Lodderstedt, T., Jones, M., and
D. Waite, "OAuth 2.0 Demonstrating Proof of Possession (DPoP)", RFC 9449,
DOI 10.17487/RFC9449, September 2023.

**[RFC 9562]** Davis, K., Peabody, B., and P. Leach, "Universally Unique Identifiers
(UUIDs)", RFC 9562, DOI 10.17487/RFC9562, May 2024.

**[ECMA-262]** Ecma International, "ECMAScript Language Specification", Standard
ECMA-262. https://ecma-international.org/publications-and-standards/standards/ecma-262/

**[W3C-TraceContext]** W3C, "Trace Context", W3C Recommendation, February 2020.
https://www.w3.org/TR/trace-context/

**[BCP 47]** Phillips, A., Ed. and M. Davis, Ed., "Tags for Identifying Languages",
BCP 47, RFC 5646, September 2009.

### 15.2 Informative References

**[RFC 5952]** Kawamura, S. and M. Kawashima, "A Recommendation for IPv6 Address Text
Representation", RFC 5952, DOI 10.17487/RFC5952, August 2010.

**[RFC 8781]** Colitti, L. and J. Linkova, "Discovering PREF64 in Router Advertisements",
RFC 8781, DOI 10.17487/RFC8781, April 2020.

**[WHATWG-URL]** WHATWG, "URL", Living Standard. https://url.spec.whatwg.org/

**[EU-AI-Act]** European Parliament and Council, "Regulation (EU) 2024/1689 laying
down harmonised rules on artificial intelligence (Artificial Intelligence Act)",
Official Journal of the European Union, L series, 12 July 2024.

**[EU-AI-Act-2026/1744]** European Parliament and Council, "Regulation (EU) 2026/1744
of 8 July 2026 amending Regulations (EU) 2024/1689, (EU) 2018/1139 and (EU) 2023/1230
as regards the simplification of the implementation of harmonised rules on artificial
intelligence (Digital Omnibus on AI)", Official Journal of the European Union, L
series, 24 July 2026. Art. 1(40) amends Article 113 of Regulation (EU) 2024/1689.

**[GDPR]** European Parliament and Council, "Regulation (EU) 2016/679 on the
protection of natural persons with regard to the processing of personal data and on
the free movement of such data (General Data Protection Regulation)", Official Journal
of the European Union, L 119, 4 May 2016.

**[MiFID-II]** European Parliament and Council, "Directive 2014/65/EU on markets in
financial instruments (MiFID II)", Official Journal of the European Union, L 173,
12 June 2014.

**[MiFIR]** European Parliament and Council, "Regulation (EU) No 600/2014 on markets
in financial instruments (MiFIR)", Official Journal of the European Union, L 173,
12 June 2014.

---

## Appendix A — Complete Message Examples

This appendix provides three complete, valid ARSIA message examples that conform to
the envelope structure defined in §4. These examples serve as reference for
implementors and as the basis for conformance test vectors.

### A.1 Minimal Request

This example shows a minimal ARSIA request message containing only required fields,
the `payload` with a simple echo action, and the `security` object with an EdDSA
signature.

<!-- example: arsia-message.schema.json -->
```json
{
  "v": "2.0",
  "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "ts": "2026-03-24T14:30:00.000Z",
  "from": "agent:arsialabs.demo.client",
  "to": "agent:arsialabs.demo.echo-server",
  "intent": "request",
  "expires_at": "2026-03-24T14:30:30.000Z",
  "capabilities": [
    "arsiaprotocol.echo"
  ],
  "payload": {
    "type": "arsiaprotocol.echo",
    "args": {
      "message": "Hello, ARSIA!"
    }
  },
  "security": {
    "alg": "EdDSA",
    "kid": "agent:arsialabs.demo.client#key1",
    "sig": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk_2Gk7wEeLGSRBNaXrHHf4wECH8hmVJjbfXFBMfiZkAQ"
  }
}
```

**Field analysis:**

| Field          | Value                                      | Requirement     |
|----------------|--------------------------------------------|-----------------|
| `v`            | `"2.0"`                                    | §4.1.1 REQUIRED |
| `id`           | UUID v4                                    | §4.1.2 REQUIRED |
| `ts`           | RFC 3339 with milliseconds and Z           | §4.1.3 REQUIRED |
| `from`         | Valid agent-id with `agent:` prefix        | §4.1.4 REQUIRED |
| `to`           | Valid agent-id with `agent:` prefix        | §4.1.5 REQUIRED |
| `intent`       | `"request"`                                | §4.1.6 REQUIRED |
| `expires_at`   | Required for `intent: "request"` (§4.2.2)  | §4.2.2 COND. REQ. |
| `capabilities` | Required for `intent: "request"` (§4.2.3)  | §4.2.3 COND. REQ. |
| `payload`      | Present with `type` and `args`             | §4.3.4, §4.4 OPTIONAL |
| `security`     | Present with `alg`, `kid`, `sig`           | §4.3.5 OPTIONAL |

Note: The `security.sig` value in this example is illustrative. In a real
implementation, it would be the base64url-encoded Ed25519 signature computed over the
RFC 8785 canonical form of the message with only the `security.sig` property removed —
`alg` and `kid` remain in the signing input — as specified in §5.1 Step 2.

### A.2 Full Request with EU-AI-ACT-HIGH-RISK Compliance Profile

This example shows a complete ARSIA request message using all optional fields,
including the compliance object with the `EU-AI-ACT-HIGH-RISK` profile, distributed
tracing context, and idempotency configuration.

<!-- example: arsia-message.schema.json -->
```json
{
  "v": "2.0",
  "id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "ts": "2026-03-24T10:15:30.000Z",
  "from": "agent:europa.mifid.risk-engine",
  "to": "agent:europa.mifid.compliance-checker",
  "intent": "request",
  "authorization": { "token_hash": "sha-256:abababababababababababababababababababababababababababababababab", "proof_type": "bearer" },
  "min_v": "1.0",
  "expires_at": "2026-03-24T10:16:00.000Z",
  "capabilities": [
    "eu.mifid.risk.assess",
    "eu.mifid.compliance.check"
  ],
  "idempotency": {
    "key": "risk-assessment-2026-03-24-client-7291",
    "expires_at": "2026-03-25T10:15:30.000Z"
  },
  "context": {
    "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
    "span_id": "00f067aa0ba902b7",
    "flags": 1,
    "locale": "pt-PT",
    "priority": 8
  },
  "payload": {
    "type": "eu.mifid.risk/assess",
    "version": "1.0",
    "args": {
      "client_id": "CLT-7291",
      "instrument_type": "derivative",
      "notional_value": 500000.00,
      "currency": "EUR",
      "counterparty_jurisdiction": "DE",
      "assessment_type": "pre-trade",
      "requested_checks": [
        "concentration_risk",
        "counterparty_risk",
        "market_risk"
      ]
    }
  },
  "security": {
    "alg": "EdDSA",
    "kid": "agent:europa.mifid.risk-engine#key1",
    "sig": "XYZ789abc123def456ghi789jkl012mno345pqr678stu901vwx234yza567bcd890efg123hij456klm789nA"
  },
  "compliance": {
    "profile": "EU-AI-ACT-HIGH-RISK",
    "data_residency": "EU",
    "audit_required": true,
    "retention": "P6M",
    "human_oversight": "required_before_execution",
    "explainability_required": true,
    "pii_involved": false,
    "legal_basis": "legal_obligation",
    "ai_system_classification": "high-risk"
  }
}
```

**Field analysis:**

| Field            | Value                                       | Requirement      |
|------------------|---------------------------------------------|------------------|
| `v`              | `"2.0"`                                     | §4.1.1 REQUIRED  |
| `id`             | UUID v4                                     | §4.1.2 REQUIRED  |
| `ts`             | RFC 3339 with milliseconds and Z            | §4.1.3 REQUIRED  |
| `from`           | Valid agent-id                              | §4.1.4 REQUIRED  |
| `to`             | Valid agent-id                              | §4.1.5 REQUIRED  |
| `intent`         | `"request"`                                 | §4.1.6 REQUIRED  |
| `min_v`          | `"1.0"`                                     | §4.3.1 OPTIONAL  |
| `expires_at`     | 30 seconds after `ts`                       | §4.2.2 COND. REQ.|
| `capabilities`   | 2 capabilities, unique                      | §4.2.3 COND. REQ.|
| `idempotency`    | Key + 24h expiry                            | §4.3.2 OPTIONAL  |
| `context`        | Full W3C trace + locale + priority          | §4.3.3 OPTIONAL  |
| `payload`        | With type, version, and args                | §4.3.4, §4.4     |
| `security`       | EdDSA signature                             | §4.3.5 OPTIONAL  |
| `compliance`     | Full EU-AI-ACT-HIGH-RISK profile            | §4.3.6 OPTIONAL  |

**Compliance field analysis:**

| Field                      | Value                           | Effect                   |
|----------------------------|---------------------------------|--------------------------|
| `profile`                  | `"EU-AI-ACT-HIGH-RISK"`        | Loads profile defaults   |
| `data_residency`           | `"EU"`                          | Triggers brokered routing (§9.2) |
| `audit_required`           | `true`                          | Audit record MUST be generated |
| `retention`                | `"P6M"`                        | Six-calendar-month audit retention (EU AI Act Art. 26(6)) |
| `human_oversight`          | `"required_before_execution"`   | Recipient MUST obtain human approval before executing |
| `explainability_required`  | `true`                          | Response MUST include decision explanation |
| `pii_involved`             | `false`                         | No PII in this message   |
| `legal_basis`              | `"legal_obligation"`            | GDPR Art. 6(1)(c)       |
| `ai_system_classification` | `"high-risk"`                   | EU AI Act high-risk system |

Because `compliance.data_residency` is set to `"EU"`, the topology determination procedure
(§9.4) requires this message to be routed through an EU-based Compliance Broker.
Because `compliance.human_oversight` is `"required_before_execution"`, the recipient is
expected to respond with a `pending_approval` message before executing the risk
assessment.

### A.3 Error Response

This example shows an error response to the minimal request in §A.1. The error
indicates that the sender's access token does not include sufficient capabilities.

<!-- example: arsia-message.schema.json -->
```json
{
  "v": "2.0",
  "id": "b8c96a3e-2d4f-4e8a-9b1c-3f5e7d9a0c2b",
  "ts": "2026-03-24T14:30:00.125Z",
  "from": "agent:arsialabs.demo.echo-server",
  "to": "agent:arsialabs.demo.client",
  "intent": "error",
  "correlation_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "root_request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "payload": {
    "type": "arsiaprotocol.echo",
    "error": {
      "code": "forbidden",
      "description": "The access token does not include the required capability. The token scope covers 'arsiaprotocol.health' but the request requires 'arsiaprotocol.echo'. Obtain a new token with the correct scope from the Authorization Server.",
      "details": {
        "required_capabilities": [
          "arsiaprotocol.echo"
        ],
        "provided_capabilities": [
          "arsiaprotocol.health"
        ]
      }
    }
  },
  "security": {
    "alg": "EdDSA",
    "kid": "agent:arsialabs.demo.echo-server#key1",
    "sig": "ABC123def456ghi789jkl012mno345pqr678stu901vwx234yza567bcd890efg123hij456klm789nBcdef0Q"
  }
}
```

**Field analysis:**

| Field            | Value                                         | Requirement       |
|------------------|-----------------------------------------------|-------------------|
| `v`              | `"2.0"`                                       | §4.1.1 REQUIRED   |
| `id`             | UUID v4 (new, unique to this response)        | §4.1.2 REQUIRED   |
| `ts`             | 125ms after the request's `ts`                | §4.1.3 REQUIRED   |
| `from`           | The echo server (responder)                   | §4.1.4 REQUIRED   |
| `to`             | The client (original sender)                  | §4.1.5 REQUIRED   |
| `intent`         | `"error"`                                     | §4.1.6 REQUIRED   |
| `correlation_id` | Matches `id` of the request in §A.1           | §4.2.1 COND. REQ. |
| `payload.type`   | Same as original request                      | §4.4.1 REQUIRED   |
| `payload.error`  | Contains `code`, `description`, `details`     | §4.4.6 REQUIRED   |
| `security`       | EdDSA signature from the echo server          | §4.3.5 OPTIONAL   |

**Error detail analysis:**

The `forbidden` error code maps to HTTP status 403 (§11.2). Per §6.4, the error
details MUST include `required_capabilities` and `provided_capabilities` arrays. In
this example:

- `required_capabilities`: `["arsiaprotocol.echo"]` — the capabilities listed in the
  original request's `capabilities` field.
- `provided_capabilities`: `["arsiaprotocol.health"]` — the capabilities present in the
  sender's access token scope.

This error is not retryable (§11.3). The sending agent must obtain a new access token
from the Authorization Server with the `arsiaprotocol.echo` capability in scope before
re-sending the request.

---

## Appendix B — ARSIA as a Compliance Layer for MCP and A2A

### B.1 ARSIA as a Compliance Layer for MCP

MCP (Model Context Protocol), developed by Anthropic, defines structured communication
between AI models and tools. MCP excels at tool calling — describing available tools,
invoking them with structured arguments, and returning results. However, MCP has no
compliance fields, no audit trail, no human oversight signaling, and no data residency
constraints. An MCP tool call that triggers a high-risk financial operation produces no
audit record, requires no human approval, and imposes no data residency requirement at
the protocol level.

An MCP message wrapped in an ARSIA envelope gains all of these capabilities. The
wrapping is mechanical and requires no modification to MCP itself. The MCP tool call
becomes the payload of an ARSIA message: `payload.type` is set to
`"arsiaprotocol.mcp/tool-call"` and `payload.args` contains the MCP tool call object. The ARSIA
envelope adds the `compliance` field (profile, audit requirements, oversight mode,
residency zone), the `security` field (EdDSA signature, key identifier), and identity
semantics (agent-id, owner accountability via the IdentityRecord). The MCP server
processes the tool call normally — it does not need to understand ARSIA. The ARSIA layer
intercepts the message before it reaches the MCP server, logs the audit record, enforces
compliance validation, and triggers the human oversight flow if required.

This approach requires no changes to MCP itself. An existing MCP deployment can adopt
ARSIA compliance incrementally: wrap the messages that require compliance, leave the rest
unchanged. The ARSIA layer is a middleware that sits between the MCP client and the MCP
server. Over time, as the operator's compliance requirements grow, more messages can be
wrapped — up to and including all messages in a full-compliance deployment.

### B.2 ARSIA as a Compliance Layer for A2A

A2A (Agent-to-Agent Protocol), developed by Google, defines task delegation between
agents. A2A is effective at expressing multi-step workflows where one agent delegates
subtasks to another. Like MCP, A2A lacks compliance primitives — there are no fields for
audit obligations, regulatory profiles, human oversight, or data residency.

Wrapping follows the same pattern as MCP. The A2A task object becomes the payload of an
ARSIA message: `payload.type` is set to `"arsiaprotocol.a2a/task"` and `payload.args` contains
the A2A task object. The ARSIA envelope adds compliance, security, and identity
semantics. The A2A receiving agent processes the task normally.

A2A's task lifecycle — submitted, working, completed — maps naturally to ARSIA's message
lifecycle. An A2A task that requires human oversight maps to ARSIA's
`pending_approval` flow: the ARSIA layer intercepts the task submission, determines that
oversight is required (based on the compliance profile or per-message `human_oversight`
field), responds with a `pending_approval` message, and holds the A2A task in a
"submitted" state until an `approval_decision` is received. Once approved, the A2A task
proceeds to "working" and eventually "completed," with each state transition generating
an audit record.

*End of ARSIA Protocol Core Specification — Draft-02*

---
ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs](https://arsialabs.ai)
