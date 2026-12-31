<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
# ARSIA-State — State Primitive Specification

**Protocol:** ARSIA Protocol
**Version:** 2.0
**Status:** Draft
**Authors:**
- Kirk Patrick (Arsia Labs) — kirk@arsialabs.ai
- Greici Savoldi (Arsia Labs) — greici@arsialabs.ai

**Draft-02 | July 2026 | References: ARSIA-Core.md §4 (message envelope), §4.3.6 (compliance
field definition), §4.3.7 (field inheritance), §4.3.8 (validation rules), §6.4 (capability
enforcement), §9.2 (brokered routing — data residency), ARSIA-Identity.md §1.2 (IdentityRecord)**
**Arsia Labs — arsiaprotocol.org**

---

## Abstract

The State primitive defines how ARSIA Protocol agents declare, access, and manage
persistent memory. It does not mandate a storage backend — it mandates the interface,
the data shapes, the compliance obligations around retained data, and the GDPR
mechanisms (including right to erasure) that every compliant implementation MUST
provide. State is the primitive that answers: what does an agent remember, who can
access it, for how long must it be kept, and where must it be stored. ARSIA sits above
storage engines — PostgreSQL, Redis, S3, or any other backend may implement the State
interface — and below the application layer where agents consume and produce stateful
data. This separation is deliberate: ARSIA is a protocol, not a database.

---

## Status of This Memo

This document specifies Draft-02 of the ARSIA State Primitive. This specification is
a working draft published by Arsia Labs for review and comment. Implementors should
expect breaking changes between draft revisions.

The canonical location for this specification is:

    https://arsiaprotocol.org/spec/state/draft-02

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

1. [State Scope Taxonomy](#1-state-scope-taxonomy)
   1. [Session Scope](#11-session-scope)
   2. [Agent Scope](#12-agent-scope)
   3. [Shared Scope](#13-shared-scope)
   4. [Global Scope](#14-global-scope)
   5. [Scope Summary](#15-scope-summary)
2. [State Entry Format](#2-state-entry-format)
   1. [StateEntry Object](#21-stateentry-object)
   2. [Key Naming Conventions](#22-key-naming-conventions)
   3. [Value Constraints](#23-value-constraints)
   4. [Version Semantics](#24-version-semantics)
3. [State Operations](#3-state-operations)
   1. [Core Operations](#31-core-operations)
   2. [Compliance Operations](#32-compliance-operations)
   3. [Shared State Access Grants](#33-shared-state-access-grants)
   4. [Operation Summary](#34-operation-summary)
4. [Retention and Data Residency](#4-retention-and-data-residency)
   1. [Retention Policy](#41-retention-policy)
   2. [Data Residency Enforcement](#42-data-residency-enforcement)
   3. [Archival](#43-archival)
5. [GDPR Obligations](#5-gdpr-obligations)
   1. [Records of Processing Activities (Art. 30)](#51-records-of-processing-activities-art-30)
   2. [Legal Basis (Art. 6)](#52-legal-basis-art-6)
   3. [Right to Erasure (Art. 17)](#53-right-to-erasure-art-17)
   4. [Data Minimisation (Art. 5(1)(c))](#54-data-minimisation-art-51c)
   5. [Data Portability (Art. 20)](#55-data-portability-art-20)
   6. [Art. 9 Special Categories](#56-art-9-special-categories)
   7. [Breach Notification (Art. 33/34)](#57-breach-notification-art-3334)
6. [Compliance Profiles](#6-compliance-profiles)
   1. [GDPR-STANDARD (Default Baseline)](#61-gdpr-standard-default-baseline)
   2. [EU-AI-ACT-HIGH-RISK](#62-eu-ai-act-high-risk)
   3. [MIFID-II](#63-mifid-ii)
   4. [PAC-AGRICULTURE](#64-pac-agriculture)
   5. [EU-AI-ACT-LIMITED-RISK](#65-eu-ai-act-limited-risk)
   6. [DSA-VLOP](#66-dsa-vlop)
   7. [DORA](#67-dora)
7. [Audit Trail](#7-audit-trail)
   1. [ArsiaAuditRecord Structure](#71-arsiaauditrecord-structure)
   2. [Immutability Requirements](#72-immutability-requirements)
   3. [Audit Record Retention](#73-audit-record-retention)
   4. [Audit Trail Query Endpoint](#74-audit-trail-query-endpoint)
8. [State in the ARSIA Message Envelope](#8-state-in-the-arsia-message-envelope)
   1. [Payload Type Prefix](#81-payload-type-prefix)
   2. [Required Capabilities](#82-required-capabilities)
   3. [Compliance Inheritance](#83-compliance-inheritance)
   4. [Error Codes](#84-error-codes)
9. [State Conformance Tests](#9-state-conformance-tests)
10. [Security Considerations](#10-security-considerations)
    1. [Access Control](#101-access-control)
    2. [Injection and Abuse](#102-injection-and-abuse)
    3. [Side-Channel Risks](#103-side-channel-risks)
    4. [Encryption at Rest](#104-encryption-at-rest)
11. [Implementation Guidance (Informative)](#11-implementation-guidance-informative)
    1. [Storage Backend Selection](#111-storage-backend-selection)
    2. [Temporal Storage](#112-temporal-storage)
    3. [Performance Considerations](#113-performance-considerations)
    4. [Hash Chain](#114-hash-chain)
12. [References](#12-references)
    1. [Normative References](#121-normative-references)
    2. [Informative References](#122-informative-references)

---

## Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when,
and only when, they appear in ALL CAPITALS, as shown here.

---

## 1. State Scope Taxonomy

ARSIA defines four state scopes. Each scope determines the lifecycle, visibility,
persistence requirements, and compliance obligations of the data it contains. Scopes
are hierarchical in terms of durability and compliance burden: session state has the
least obligation, global state has the most restricted access model.

Every state entry (§2) MUST declare exactly one scope. The scope is immutable after
creation — an entry's scope MUST NOT be changed. To move data between scopes, the
agent MUST create a new entry in the target scope and delete the original.

### 1.1 Session Scope

**Purpose.** Session-scoped state holds temporary data bounded to a single
request/response cycle. It exists to support multi-step reasoning chains,
intermediate computations, and transient context that is meaningful only within
the lifecycle of a single interaction.

**Lifetime.** Session state is bound to a correlation chain — the set of messages
linked by `correlation_id` fields (ARSIA-Core.md §4.2.1). A session begins when the
initial request message is sent and ends when one of the following conditions is met:

1. A final response (with `intent` of `"response"`) is delivered to the original
   requester and acknowledged.
2. An error (with `intent` of `"error"`) terminates the chain.
3. The request's `expires_at` timestamp (ARSIA-Core.md §4.2.2) is reached without a
   response.
4. An implementation-defined session timeout elapses. The session timeout MUST NOT
   exceed 24 hours. A session timeout of 1 hour is RECOMMENDED.

When the session ends, all session-scoped state entries associated with that
correlation chain MUST be eligible for immediate removal. Implementations SHOULD
remove session state entries promptly after session termination.

**Visibility.** Session state is visible only to the two agents participating in the
request/response exchange — the agent identified in the `from` field and the agent
identified in the `to` field of the originating request message. Other agents,
including compliance brokers, MUST NOT access session-scoped entries. Only the owner
of a session-scoped entry writes it, and a grant gives no right over it (§3.5).

**Persistence.** Implementations MUST NOT persist session state to durable storage
under normal operating conditions. Session state SHOULD be held in volatile memory
(RAM, in-process cache, or equivalent). If an implementation must use durable storage
for operational reasons (e.g., process restart recovery during a long-running session),
the implementation MUST delete the session state entries upon session termination and
MUST NOT include session state in backup or replication processes.

**Compliance obligations.** Session state carries no retention obligation. Session
state entries MUST NOT generate audit events by default; the single exception is an
envelope with explicit `compliance.audit_required: true`, which takes precedence
(§8.3 rule 4) — compliance obligations are never silently dropped because of a
storage scope. Session state entries are otherwise not subject to
`compliance.retention` or `compliance.data_residency` from the message envelope.
Session state is ephemeral by design — its entire purpose is to hold data that does
not need to outlive the interaction that created it.

**PII in session state.** Despite the ephemeral nature of session state, agents MUST
still declare `pii_classification` on session-scoped entries. If `pii_classification`
is `"personal"`, the agent SHOULD prefer processing the data in-memory without
materialising it to any persistent medium. Implementations MUST ensure that session
state containing personal data is not inadvertently captured in application logs,
debug dumps, or crash reports.

**Example uses.**

- Intermediate computation results during a multi-step reasoning chain.
- Temporary context accumulated during a conversation turn.
- Scratch space for a risk assessment agent computing a score from multiple data
  sources within a single request.

### 1.2 Agent Scope

**Purpose.** Agent-scoped state is persistent data belonging to a single agent's
identity. This is the agent's private memory — its configuration, learned preferences,
accumulated knowledge, and operational data. Agent-scoped state is the most common
scope for long-lived data.

**Lifetime.** Agent-scoped state persists until one of the following conditions is met:

1. The owning agent explicitly deletes the entry via the DELETE operation (§3.1).
2. The owning agent explicitly purges the entry via the PURGE operation (§3.2).
3. The entry's `expires_at` timestamp is reached, and the retention period has also
   elapsed.
4. The retention period (either the entry's `retention` or the compliance
   profile's default retention) expires, and no regulatory hold prevents deletion.

Agent-scoped state MUST survive agent restarts, infrastructure migrations, and routine
maintenance operations. Loss of agent-scoped state due to operational events (as
opposed to explicit deletion or expiry) constitutes a data integrity failure.

**Visibility.** Agent-scoped state is private by default. Agents other than the owning
agent — the agent whose `agent_id` matches the `owner_agent_id` field of the
StateEntry — MUST NOT read or write agent-scoped entries unless an explicit grant has
been issued (§3.3). When a grant is active, the grantee agent MAY
access the entry according to the grant's `access_level` (read or read-write). Even
with a grant, the entry remains owned by the original agent — grants do not transfer
ownership. A grantee with read-write access updates an entry that exists; it does not
create, delete or purge one (§3.5).

**Persistence.** Agent-scoped state MUST be persisted to durable storage. "Durable
storage" means a storage medium that survives process termination, machine restart,
and — for regulated deployments — single-node failure. The specific durability
guarantee (e.g., synchronous replication, WAL-based recovery, multi-region
replication) is an implementation decision, not a protocol requirement. The protocol
requires only that the data is not lost under normal operational conditions.

**Compliance obligations.** Agent-scoped state is subject to the following compliance
rules:

1. **Retention.** The entry's effective retention period is governed by
   `StateEntry.retention` (if set) or the active compliance profile's
   `retention_minimum` (if the entry was created in a compliance context). The entry
   MUST NOT be physically deleted before the effective retention period expires,
   except via PURGE, which within retention requires a recorded retention override
   (§3.2.2, §5.3). See §4.1 for the complete retention policy.

2. **Audit.** If the compliance profile's `audit_required` field is `true` for the
   context in which this entry was created or modified, every SET and DELETE operation
   on this entry MUST generate an audit event. The audit event format is defined in
   §7. At minimum, the audit event MUST
   include: the operation type (`state_set`, `state_delete`), the entry key, the
   `owner_agent_id`, the agent that performed the operation, a timestamp, the
   entry's generation (§2.1.14) and its new version number. The audit event MUST NOT include the entry's value
   unless the compliance profile explicitly requires value-level auditing.

3. **Data residency.** If `StateEntry.data_residency` is set (either explicitly or
   inherited from the compliance profile), the storage backend for this entry MUST
   physically reside within the declared zone. See §4.2 for the complete data
   residency enforcement rules.

**Example uses.**

- Agent configuration and operational parameters.
- Learned preferences from prior interactions.
- Accumulated knowledge and context from previous conversations.
- Client records maintained by a financial advisory agent.
- Model fine-tuning metadata and version history.

### 1.3 Shared Scope

**Purpose.** Shared-scoped state is persistent data that has been explicitly shared
between two or more agents. Shared state enables collaborative workflows where
multiple agents need access to common context — for example, a risk assessment agent
and a compliance checking agent collaborating on a MiFID II workflow, or a team of
agents sharing a common knowledge base.

Shared state is not a broadcast mechanism. It is a controlled, auditable sharing
model where the owning agent explicitly grants access to specific agents for specific
keys or key patterns.

**Lifetime.** Shared-scoped state persists until one of the following conditions is
met:

1. The owning agent explicitly deletes the entry via the DELETE operation (§3.1).
2. The owning agent explicitly purges the entry via the PURGE operation (§3.2).
3. The entry's `expires_at` timestamp is reached, and the retention period has also
   elapsed.
4. The retention period expires, and no regulatory hold prevents deletion.

Grants on shared-scoped entries have their own lifecycle (§3.3). Revoking a grant
does not delete the underlying entry — it merely removes the grantee's access. The
entry continues to exist and is accessible to the owner and any remaining grantees.

**Visibility.** Shared-scoped entries are accessible by:

1. The owning agent (full read-write access, always).
2. Any agent with an active grant for the entry's key or a matching key pattern
   (§3.3). The grant specifies the access level: `"read"` for read-only access or
   `"read_write"` to read and to update the entry; creating, deleting and purging stay
   with the owner (§3.5).

Agents other than the owner that have no active grant MUST NOT be able to access
shared-scoped entries, even if they can guess or enumerate the entry's key.
Implementations MUST enforce access
control at the operation level, not merely at the key discovery level.

**Persistence.** Shared-scoped state MUST be persisted to durable storage with the
same durability guarantees as agent-scoped state. Loss of shared state is particularly
impactful because it affects multiple agents' workflows.

**Compliance obligations.** Shared-scoped state carries the same compliance
obligations as agent-scoped state (retention, audit, data residency), with the
following additions:

1. **Grant audit.** When `audit_required` is `true`, the creation, modification, and
   revocation of grants on shared-scoped entries MUST generate audit events. The grant
   audit event MUST include: the grant ID, the key pattern, the grantee agent ID, the
   access level, the granting agent ID, and a timestamp. This is necessary to maintain
   a complete access trail for regulatory inspection.

2. **Cross-agent PII.** When a shared entry has `pii_classification` of `"personal"`,
   `"sensitive"`, or `"pseudonymised"`, the GDPR Art. 30 records of processing activities (§5.1) MUST
   include all grantee agents as recipients of the personal data. This means that
   granting access to personal data creates a new processing relationship that must be
   documented.

**Example uses.**

- Shared context between a risk assessment agent and a compliance checking agent in a
  MiFID II workflow.
- Common knowledge base shared across a team of specialised agents.
- Cross-agent session state for multi-agent collaboration patterns.
- Shared configuration for agents operated by the same organisation.

### 1.4 Global Scope

**Purpose.** Global-scoped state is read-only ambient context available to all agents
in a deployment. Global state serves as a shared reference layer — it contains data
that all agents may need but that no individual agent owns or controls. Global state
is managed by the platform operator, not by agents.

**Lifetime.** Global state is managed entirely by the platform operator. Agents MUST
NOT create, modify, or delete global-scoped entries through the ARSIA State operations.
The platform operator creates and maintains global state through administrative
channels outside the scope of this specification. Global entries persist until the
platform operator removes them.

**Visibility.** All agents in the deployment MAY read global-scoped entries. Agents
MUST NOT write to global-scoped entries through ARSIA State operations. Global state is
inherently read-only from the perspective of ARSIA agents.

**Persistence.** Platform-managed. The platform operator is responsible for ensuring
appropriate durability, availability, and consistency of global state. The ARSIA
protocol does not prescribe persistence requirements for global state beyond requiring
that it be available for reading by all agents.

**Compliance obligations.** The platform operator is responsible for all compliance
obligations related to global state, including:

1. **Retention and residency.** The platform operator MUST ensure that global state
   entries comply with applicable retention and data residency requirements. ARSIA
   agents treat global state as external reference data and are not responsible for
   its compliance posture.

2. **PII.** Global state SHOULD NOT contain personal data. If global state must
   contain personal or pseudonymised data (which is NOT RECOMMENDED), the platform
   operator bears full GDPR responsibility. Global entries that contain personal data
   MUST have `pii_classification` set to `"personal"`, `"sensitive"`, or
   `"pseudonymised"` so that consuming agents can apply appropriate handling.

3. **Audit.** Read operations on global state do not generate audit events unless the
   consuming agent's compliance profile requires auditing of all data access. The
   platform operator is responsible for auditing modifications to global state through
   administrative channels.

**Example uses.**

- Market data feeds (e.g., real-time currency exchange rates, stock prices).
- Regulatory lookup tables (e.g., EU AI Act Annex III high-risk categories).
- Compliance profile definitions (the canonical set of profiles available in this
  deployment).
- Geographic zone definitions for data residency enforcement.
- Platform-wide configuration (rate limits, feature flags, maintenance windows).

### 1.5 Scope Summary

The following table summarises the four scopes:

| Property             | Session              | Agent                | Shared               | Global               |
|----------------------|----------------------|----------------------|----------------------|----------------------|
| **Creator**          | Owning agent         | Owning agent         | Owning agent         | Platform operator    |
| **Writable by**      | Owning agent         | Owner; grantees with `read_write` (update only, §3.5) | Owner; grantees with `read_write` (update only, §3.5) | Platform operator    |
| **Readable by**      | The two agents of the session (§3.5) | Owning agent + grantees (via GRANT, §3.3) | Owner + grantees     | All agents           |
| **Persistence**      | Volatile (memory)    | Durable              | Durable              | Platform-managed     |
| **Max lifetime**     | Session duration     | Until deleted/expired| Until deleted/expired| Platform-managed     |
| **Retention**        | None                 | Profile-governed     | Profile-governed     | Operator-governed    |
| **Audit required**   | Only if envelope sets `audit_required: true` (§8.3 r4) | If profile says so   | If profile says so   | Operator-managed     |
| **Data residency**   | N/A                  | If set               | If set               | Operator-managed     |
| **PII allowed**      | Yes (ephemeral)      | Yes                  | Yes                  | Not recommended      |

> **Choosing between `shared` scope and `agent` scope with grants.** The two
> mechanisms overlap. In both, an entry has one owner, the agent read from its key,
> and another agent reads or updates it only under a grant of that owner, which the
> owner can revoke (§3.3, §3.5): no entry has two owners. Use **`shared`** for
> entries that are created to be used by several agents: the scope states that
> purpose and brings the obligations of §1.3. Use **`agent` + GRANT** for the state
> of one agent to which it extends revocable, auditable, time-boxed access. In both
> the owner retains PURGE/retention accountability and every grant and revocation
> generates an audit event. When in doubt, prefer `agent` + GRANT — it keeps the
> private state of an agent apart from what it shares, and single-owner
> accountability is what the compliance obligations of §5-§6 assume.

---

## 2. State Entry Format

### 2.1 StateEntry Object

A StateEntry is the fundamental unit of state in the ARSIA Protocol. It is a JSON
object that contains the stored data, its metadata, and its compliance context. Every
state operation (§3) reads, writes, or queries StateEntry objects.

The StateEntry object contains the following fields:

#### 2.1.1 `key` — Entry Key

- **Type:** string
- **REQUIRED.**
- **Format:** Namespaced key in the format `{agent-id}/{scope}/{local-key}`.
- **Pattern:** `^[a-zA-Z0-9:._/\-]+$`, with the form that the reading below requires.
- **Maximum length:** 512 characters.
- **Constraints:** The key is the globally unique identifier for a state entry within
  a deployment. A key has one reading, which gives its owner, its scope and its local
  key, so that entries from different agents and scopes cannot collide.

  **Reading a key.** A key is read from its text alone. The reading does not depend
  on the agent that sends a request, nor on whether an entry exists under the key,
  and nothing is normalised: not the case of a letter, not a period, not a slash.

  1. **Agent identifier.** The key is divided at each forward slash. The first
     segment is an agent identifier without a resource segment: the `agent:` prefix,
     the organisation segment and the sub-segments (ARSIA-Core.md §3.1).

  2. **Scope segment.** When the second segment is a scope word — exactly `session`,
     `agent`, `shared` or `global`, in lower case — the owner is the first segment and
     the scope is the second segment.

  3. **Resource segment.** Otherwise the second segment is the resource segment of
     the owner (ARSIA-Core.md §3.1): the owner is the first two segments with the
     slash between them, and the third segment MUST be a scope word, which is the
     scope.

  4. **Local key.** What follows the slash after the scope segment is the local key,
     an application-defined identifier for the specific data item. It MUST NOT be
     empty. The local key MAY contain additional forward slashes to create a
     hierarchical structure (e.g., `mifid/client-profile/12345`), and any of its
     segments can be a scope word: `agent:acme.billing/agent/shared/report` is the
     entry `shared/report` of `agent:acme.billing`, in the scope `agent`.

  The owner MUST be an agent identifier of ARSIA-Core.md §3, its maximum length of
  256 characters included. A string that cannot be read in this way is not a key: an
  implementation MUST reject an operation whose `key` is not a key with error code
  `"invalid_request"`, before it examines any entry.

  **Owner and scope.** The owner read from a key is compared with another agent
  identifier whole and character by character (ARSIA-Core.md §3.3, rule 4), never as
  the beginning of a string: `agent:acme.billing` is not the owner of a key of
  `agent:acme.billing/invoices`, nor the reverse, and `agent:acme.billing/Agent` is
  an owner like any other identifier with a resource segment. Every entry created
  under a key has the owner read from the key as its `owner_agent_id` (§2.1.3) and
  the scope read from it as its `scope` (§2.1.4), in every generation (§2.1.14). An
  agent can only create entries under its own namespace: implementations MUST reject
  a SET that would create an entry, also one that would create it again after a
  deletion, where the owner read from the key is not the agent identified in the
  `from` field of the request message (§3.1.2). Whether another agent may update a
  live entry is decided by §3.5; an update never changes the owner.

  **Reserved resource segments.** By rule 2, no key has an owner whose resource
  segment is `session`, `agent`, `shared` or `global`. An agent with such an
  identifier remains a valid agent (ARSIA-Core.md §3) and owns no state: no key is in
  its namespace, so it creates no entry (§3.1.2) and issues no grant (§3.3.1). It can
  be the grantee of a grant, as any other agent.

  **State held under an earlier reading.** Before an implementation serves keys under
  this reading, its operator MUST verify that every entry that it holds, in every
  generation that it keeps (§2.1.14), has the `owner_agent_id` and the `scope` read
  from its key, and that every grant has a pattern that §3.3.1 admits for its
  grantor. Where one differs, the operator separates that state from the namespace of
  the owner read from the key before any key is served, and moves what stays in use
  to a key of an owner that may hold it: what was deleted is not created again, no
  audit record is rewritten, and a grant that is still wanted is issued again,
  explicitly and no wider. Reading a key or a pattern differently transfers nothing.
  For as long as the implementation holds such state, it MUST NOT attribute the
  entry, its generations, its history or its audit records to the owner read from
  the key, nor return them in a GET, a QUERY or a SNAPSHOT of that owner or of its
  grantees; it MUST NOT apply the grant; a PURGE by the owner read from the key
  (§3.2.2) MUST NOT remove them; and an entry created under the key takes a
  generation that follows every generation that is still held for that key, whoever
  created it, so that the triple (`key`, `generation`, `version`) still identifies
  one version of one entry (§2.1.14).

  Examples:

  ```
  agent:acme.billing/agent/client-preferences
  agent:acme.billing/session/corr-550e8400/temp-calc
  agent:acme.billing/shared/risk-context-2026Q1
  agent:acme.billing/agent/mifid/client-profile/PT501234567
  ```

  For session-scoped entries, the local key SHOULD include the `correlation_id` (or a
  derivative) of the originating request to ensure uniqueness across concurrent
  sessions:

  ```
  agent:acme.billing/session/{correlation_id}/step-1-result
  ```

  For global-scoped entries, the agent-id prefix SHOULD be the platform operator's
  agent-id or a reserved platform identifier:

  ```
  agent:platform.operator/global/exchange-rates/EUR-USD
  agent:platform.operator/global/compliance-profiles/EU-AI-ACT-HIGH-RISK
  ```

#### 2.1.2 `value` — Entry Value

- **Type:** Any valid JSON value (object, array, string, number, boolean, or null).
- **REQUIRED** for SET operations. Present in GET and QUERY responses. Absent in
  DELETE and PURGE responses.
- **Maximum serialized size:** 1,048,576 bytes (1 MiB) when serialized to a UTF-8
  JSON string.
- **Constraints:** The value is the stored data. It is opaque to the ARSIA protocol —
  the protocol does not interpret or transform the value's application semantics.
  Implementations MUST preserve **JSON value semantics and JSON types** per I-JSON
  [RFC 7493]: the stored value compares equal, value-by-value and type-by-type, to
  the value provided. Implementations are NOT required to preserve the original
  **lexical representation** of JSON numbers: `1.0` and `1` denote the same JSON
  number, and a value stored from the source text `1.0` MAY be returned as `1`.
  Values returned by the protocol MAY use the canonical number serialization
  defined by RFC 8785 (JCS) — which is also the form the signing layer operates on
  (ARSIA-Core.md §5.1), making lexical round-tripping through a sign/verify cycle
  impossible by construction. Consequences:

  1. JSON numbers are interoperable only within IEEE-754 double precision
     (I-JSON): integers outside ±2^53−1 MUST NOT be encoded as JSON numbers in
     values — SET operations containing them MUST be rejected with
     `invalid_request`.
  2. Any value in which trailing zeros, exact decimal precision, or magnitude
     beyond IEEE-754 double range is semantically significant MUST be encoded as a
     JSON **string** by the application ([RFC 8785] §3.1 gives the same guidance).
     Monetary amounts in the Assets primitive use decimal strings normatively
     (ARSIA-Assets.md §2).
  3. Version history (§2.4) and SNAPSHOT (§3.2) compare and return values by JSON
     value, not by source text.

  Implementations MUST reject SET operations where the serialized value exceeds the
  maximum size with error code `payload_too_large` (ARSIA-Core.md §11.2).

  For entries with `pii_classification` of `"personal"`, `"sensitive"`, or
  `"pseudonymised"`, implementations SHOULD encrypt the value at rest (§10.4). The encryption is
  transparent to the ARSIA protocol — the value is encrypted in the storage layer and
  decrypted on read, with no impact on the StateEntry structure visible to agents.

#### 2.1.3 `owner_agent_id` — Owner Agent Identifier

- **Type:** string
- **REQUIRED.**
- **Format:** Agent identifier as defined in ARSIA-Core.md §3.
- **Constraints:** The `owner_agent_id` identifies the agent that created this entry.
  This field is set by the implementation when the entry is first created and is
  immutable thereafter — it MUST NOT be changed by any operation, including SET
  updates. It is the owner read from the entry's key (§2.1.1). An update by another
  agent under a grant does not change it (§3.5).

  Ownership determines access control: an agent-scoped or a shared-scoped entry is
  accessed only by the owning agent, or by an agent to which an active grant gives
  the right, and a session-scoped or a global-scoped entry is read as §3.5 states.
  Ownership also determines compliance responsibility:
  the owning agent's IdentityRecord (ARSIA-Identity.md §1.2) provides the legal
  entity information required for GDPR Art. 30 records.

  For global-scoped entries, `owner_agent_id` is the platform operator's agent
  identifier.

#### 2.1.4 `scope` — Entry Scope

- **Type:** string
- **REQUIRED.**
- **Allowed values:** `"session"`, `"agent"`, `"shared"`, `"global"`
- **Constraints:** The scope determines the lifecycle, visibility, and compliance
  obligations of the entry, as defined in §1. The scope MUST match the scope segment
  of the entry's key: it is the scope read from the key (§2.1.1), and a scope word
  inside the local key is not the scope. The scope is immutable after creation — it
  MUST NOT be changed by any operation.

#### 2.1.5 `created_at` — Creation Timestamp

- **Type:** string
- **REQUIRED.**
- **Format:** RFC 3339 date-time with millisecond precision and UTC timezone
  designator.
- **Pattern:** `^(?!0000)[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]\.[0-9]{3}Z$`
- **Constraints:** The timestamp at which this entry — this generation of its key
  (§2.1.14) — was created. Set by the implementation at creation time and immutable
  for the lifetime of the entry. A SET that recreates a logically deleted key creates
  a new entry with its own `created_at` (§3.1.2); the `created_at` of earlier
  generations is not changed. Used as the baseline for retention period calculation
  (§4.1) of this entry; recreating the key neither changes nor renews the retention
  of earlier generations.

#### 2.1.6 `updated_at` — Last Modification Timestamp

- **Type:** string
- **REQUIRED.**
- **Format:** RFC 3339 date-time with millisecond precision and UTC timezone
  designator.
- **Pattern:** `^(?!0000)[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]\.[0-9]{3}Z$`
- **Constraints:** The timestamp of the most recent modification to this entry. For
  newly created entries, `updated_at` equals `created_at`. Updated by the
  implementation on every SET operation that modifies the entry.

#### 2.1.7 `expires_at` — Expiry Timestamp

- **Type:** string
- **OPTIONAL.**
- **Format:** RFC 3339 date-time with millisecond precision and UTC timezone
  designator.
- **Pattern:** `^(?!0000)[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]\.[0-9]{3}Z$`
- **Constraints:** The explicit expiry timestamp for this entry. After this timestamp,
  the entry MAY be garbage-collected by the implementation, subject to the following
  rules:

  1. If the entry has an effective retention period (from `retention` or the
     compliance profile), the entry MUST NOT be removed until BOTH the `expires_at`
     timestamp has passed AND the retention period (measured from `created_at`) has
     elapsed.

  2. If `expires_at` is `null` (not set), the entry's lifecycle is governed solely by
     the retention period from the compliance profile. If neither `expires_at` nor a
     compliance profile retention period applies, the entry persists indefinitely until
     explicitly deleted.

  3. For session-scoped entries, `expires_at` SHOULD be set to the `expires_at` value
     of the originating request message or the session timeout, whichever is earlier.

  4. Expired entries MUST NOT be returned by GET or QUERY operations. Expired entries
     MAY be returned by SNAPSHOT operations (§3.2) if they existed at the requested
     point in time and the retention period has not elapsed.

#### 2.1.8 `retention` — Retention Override

- **Type:** string
- **OPTIONAL.**
- **Format:** ISO 8601 calendar duration, restricted to the subset defined in
  ARSIA-Core.md §4.3.6.4 (pattern `^P(?=[0-9])([0-9]+Y)?([0-9]+M)?([0-9]+D)?$`).
- **Constraints:** An explicit retention period for this specific entry, overriding
  the compliance profile's retention minimum. The effective retention is resolved as
  follows, using calendar arithmetic anchored at the entry's `created_at`
  (ARSIA-Core.md §4.3.6.4.1):

  1. If `retention` is absent, the effective retention is the profile's
     `retention_minimum` (§6).
  2. If `retention` is declared and `created_at + retention >=
     created_at + retention_minimum`, the declared value is the effective
     retention. Declaring a longer retention than the profile minimum is permitted,
     subject to data-minimisation and storage-limitation obligations.
  3. If `retention` is declared and `created_at + retention <
     created_at + retention_minimum`, the operation MUST be rejected with error
     code `invalid_request` per ARSIA-Core.md §4.3.8 Rule 4. Implementations MUST
     NOT silently raise ("clamp") the declared value to the minimum.

  Retention is measured from the entry's `created_at` (the retention anchor). An
  entry is "within retention" when:

  ```
  now < created_at + effective_retention   (calendar arithmetic)
  ```

  Entries within retention MUST NOT be physically deleted, except via PURGE, which
  within retention requires a recorded retention override (§3.2.2, §5.3).

  **Fixed per generation.** The effective retention of an entry is resolved once,
  when its generation is created (§3.1.2), and is preserved for that generation, also
  when it comes from a profile floor and not from an explicit `retention`, and also
  when no retention period applies. A SET that updates the entry changes neither
  `created_at` nor the preserved retention, and does not restart the period: every
  version of the generation is retained until `created_at +` the preserved retention,
  so a version written late in the period is retained only for the remainder of it. A
  different period requires a new generation (§2.1.14). Session-scoped entries carry
  no retention (§1.1).

  *Draft-01 compatibility:* the Draft-01 integer field `retention_days: N` maps to
  `retention: "PND"` (ARSIA-Core.md §4.3.6.4).

#### 2.1.9 `data_residency` — Data Residency Zone

- **Type:** string
- **OPTIONAL.**
- **Format:** ISO 3166-1 alpha-2 country code or supranational identifier (e.g.,
  `"EU"`, `"PT"`, `"DE"`, `"US"`).
- **Constraints:** The geographic zone where this entry MUST be stored. When set, the
  storage backend for this entry MUST physically reside within the declared zone. See
  §4.2 for the complete enforcement rules.

  If `data_residency` is not set on the entry, the entry inherits the filled data
  residency value of the message that created or last modified it (§8.3 rule 1): the
  `compliance.data_residency` field of the envelope or, when the field is absent, the
  value filled from the applied profile. If neither the entry nor the message
  specifies data residency, no geographic constraint applies. A value set on the
  entry by `payload.args.data_residency` lies within the residency restriction
  composed for the message that set it (§8.3 rule 1).

#### 2.1.10 `pii_classification` — PII Classification

- **Type:** string
- **REQUIRED.**
- **Allowed values:** `"none"`, `"pseudonymised"`, `"personal"`, `"sensitive"`
- **Constraints:** The classification of the data in this entry for GDPR purposes.
  This field determines the compliance obligations that apply to the entry:

  **`"none"`** — The entry does not contain personal data. No GDPR-specific
  obligations apply beyond standard retention and residency rules. This is the
  default classification and SHOULD be used for all non-personal data.

  **`"pseudonymised"`** — The entry contains personal data that has been
  pseudonymised as defined in GDPR Art. 4(5). Pseudonymised data is still personal
  data under GDPR and is subject to GDPR obligations, but the reduced identifiability
  may affect the risk assessment. Pseudonymised entries MUST still comply with data
  residency requirements and retention policies. Implementations SHOULD encrypt
  pseudonymised data at rest.

  **`"personal"`** — The entry directly identifies or can be used to identify a
  natural person. This is the highest classification and triggers the full set of GDPR
  obligations:

  1. The `compliance.legal_basis` field MUST be set in the message envelope that
     creates or updates this entry (§5.2). SET operations for `"personal"` entries
     without a legal basis MUST be rejected.
  2. The entry SHOULD have a data residency: a zone of its own or a zone that it
     inherits (§2.1.9). Personal data to which no geographic constraint applies is
     a compliance risk. When a SET writes a version of an entry classified
     `"personal"` or `"sensitive"` and no geographic constraint applies to the entry
     (§4.2.1), the implementation MUST log a compliance warning. The implementation
     MUST NOT reject the SET solely because no geographic constraint applies to the
     entry, and the stored entry remains valid: this is deliberately not a hard
     rejection, to accommodate transitional deployments. The SET stays subject to
     every other rule, and the refusals that those rules state are unchanged — among
     them a zone declared in `payload.args` that lies outside the restriction
     composed for the message (§8.3 rule 1), a permitted zone that the
     implementation cannot serve (§4.2.3), a missing legal basis (item 1) and the
     requirements of a `"sensitive"` entry.

     *The zone that applies.* When `payload.args.data_residency` is absent, an
     entry that has a zone of its own keeps it. An entry without a zone of its own
     then inherits the filled residency value of the current message, if any
     (§8.3, rule 1). If neither supplies a zone, no geographic constraint applies
     to the entry (§4.2.1). A zone that an entry inherited is not a zone of its
     own: it is that of the message that wrote the version, and a later message
     can fill another zone or none.

     *The warning.* The condition is evaluated at each SET that writes a version —
     the one that creates the entry and each one that updates it — from the
     classification and the zone of that version. A SET that is refused, a write
     that does not occur and the repetition of a result already stored
     (ARSIA-Core.md §10.3) write no version and give no such warning. The warning
     is a local compliance warning of the implementation. It MUST be identifiable
     by its cause, so that it is told apart from the other compliance warnings,
     that of ARSIA-Core.md §4.3.8 Rule 7 among them. This section defines no
     message member, no error code and no audit event for it, and the audit
     records that other rules require are unchanged.

     *Session scope.* This item does not apply to session-scoped entries, which
     inherit no zone from the message (§1.1, §8.3 rule 1). The exception is of
     this item alone: the classification of a session-scoped entry, its other
     obligations and the rules of the message itself are unchanged, and a zone
     declared in `payload.args` is treated as before.
  3. The entry is subject to the right to erasure via PURGE (§5.3).
  4. The entry MUST be included in GDPR Art. 30 records of processing activities
     (§5.1).
  5. Implementations MUST encrypt personal data at rest (§10.4).

  **`"sensitive"`** — The entry contains special category data as defined in GDPR
  Art. 9(1): data revealing racial or ethnic origin, political opinions, religious or
  philosophical beliefs, trade union membership, genetic data, biometric data for
  identification, data concerning health, or data concerning sex life or sexual
  orientation. All obligations of `"personal"` apply, plus:

  1. The `compliance.legal_basis` MUST be one of the Art. 9(2) grounds (see
     Core §4.3.6.8). Art. 6(1) grounds are insufficient for special category data.
  2. The `pii_special_categories` field MUST be present and contain at least one
     category value (§2.1.11).
  3. Implementations MUST encrypt sensitive data at rest.
  4. The entry is subject to stricter access control — implementations SHOULD restrict
     read access to agents with explicit authorization for the specific category of
     sensitive data.

  The `pii_classification` field is immutable within a single version of an entry.
  To change the classification, the agent MUST issue a new SET operation that creates
  a new version with the updated classification. This ensures that the compliance
  context of each version is unambiguous.

#### 2.1.11 `pii_special_categories` — Special Category Types

- **Type:** array of strings
- **REQUIRED** when `pii_classification` is `"sensitive"`. MUST NOT be present when
  `pii_classification` is not `"sensitive"`.
- **Allowed values:** `"health"`, `"biometric"`, `"genetic"`, `"racial_ethnic"`,
  `"political"`, `"religious"`, `"philosophical"`, `"trade_union"`, `"sex_life"`,
  `"sexual_orientation"`
- **Constraints:** MUST contain at least one value. Values cover the categories listed
  in GDPR Art. 9(1), mapped to the article's wording as follows:

  | Value                  | GDPR Art. 9(1) wording                                                   |
  |------------------------|--------------------------------------------------------------------------|
  | `"racial_ethnic"`      | personal data revealing racial or ethnic origin                          |
  | `"political"`          | personal data revealing political opinions                               |
  | `"religious"`          | personal data revealing religious beliefs                                |
  | `"philosophical"`      | personal data revealing philosophical beliefs                            |
  | `"trade_union"`        | personal data revealing trade union membership                           |
  | `"genetic"`            | genetic data                                                             |
  | `"biometric"`          | biometric data for the purpose of uniquely identifying a natural person  |
  | `"health"`             | data concerning health                                                   |
  | `"sex_life"`           | data concerning a natural person's sex life                              |
  | `"sexual_orientation"` | data concerning a natural person's sexual orientation                    |

  This field enables implementations to populate GDPR Art. 30 records of
  processing activities with the specific categories of special data processed.

#### 2.1.12 `version` — Entry Version

- **Type:** integer
- **Minimum value:** 1
- **Set by:** Implementation (not by the agent).
- **Constraints:** The version number provides optimistic concurrency control for
  state entries. The version is set to `1` when the entry is first created and is
  incremented by `1` on every successful SET operation that modifies the entry.

  The version number is used in conjunction with the `expected_version` parameter
  of the SET operation (§3.1) to detect concurrent modifications. When a SET request
  includes `expected_version`, the implementation MUST verify that the current
  version of the live entry (§2.4) equals `expected_version` before applying the
  modification. If the versions do not match, the SET MUST fail with error code
  `"conflict"` (§8.4). The complete precondition rules, including
  `expected_generation` and a key without a live entry, are in §3.1.2, rule 4.

  Within the lifetime of an entry, the version number is monotonically increasing and
  MUST NOT be reset or decremented. When an entry is deleted via DELETE (§3.1) and
  subsequently recreated via SET, the recreated entry is a new entry: it has the next
  generation (§2.1.14) and starts with version `1` (§2.4, §3.1.2) — but the
  implementation MUST retain the version history of the deleted entry for SNAPSHOT
  purposes (§3.2) if the compliance profile requires temporal storage. A version
  number identifies a version only together with the key and the generation: the
  triple (`key`, `generation`, `version`) identifies one version of one entry (§2.4,
  §2.1.14).

#### 2.1.13 `deleted` — Deletion Flag

- **Type:** boolean
- **Set by:** Implementation.
- **Constraints:** When `true`, the entry has been logically deleted via the DELETE
  operation (§3.1). Logically deleted entries are not returned by GET or QUERY
  operations but MAY be returned by SNAPSHOT operations if requested for a point in
  time when the entry was still active. The `deleted` flag is set by the
  implementation when a DELETE operation is processed and MUST NOT be set directly
  by agents.

  Logically deleted entries remain in storage for the duration of their effective
  retention period, available for audit and SNAPSHOT purposes. After the retention
  period expires, the implementation MAY physically remove the entry.

  The `deleted` field is OPTIONAL in the StateEntry representation returned to
  agents. Implementations SHOULD omit it from GET and QUERY responses (since those
  operations never return deleted entries). It is REQUIRED in SNAPSHOT responses
  when the entry was deleted at the requested point in time.

#### 2.1.14 `generation` — Entry Generation

- **Type:** integer
- **Minimum value:** 1
- **REQUIRED.**
- **Set by:** Implementation (not by the agent).
- **Constraints:** The generation distinguishes the successive entries created under
  the same key. An entry keeps one generation for its whole lifetime: SET updates
  and DELETE do not change it.

  A SET that creates an entry (§3.1.2) assigns it the generation that follows the
  highest generation ever assigned under the same key, and generation `1` to the
  first entry of a key. The implementation MUST keep that highest assigned
  generation for as long as it holds any information of the key, in any storage
  tier including archive (§4.1.3, §7.3): the live entry (§2.4); a logically deleted
  entry still stored, in primary or temporal storage (§2.1.13); a version of any
  entry of the key in the temporal store (§2.4); the metadata retained after a PURGE
  (§3.2.2, step 3); or an audit record that carries the key (§7.1). While it holds
  any such information, the implementation MUST NOT assign to a new entry a
  generation number already assigned under the same key; in particular, neither a
  PURGE nor the removal of some generations restarts or rewinds the sequence.

  While any information of a key is held, the triple (`key`, `generation`,
  `version`) identifies exactly one version of one entry.

  **Declared limit.** The uniqueness lasts as long as information of the key is
  held. Only after every piece of information listed above has been physically
  removed can the sequence restart at `1`; a (`generation`, `version`) pair
  observed before that removal can then match an entry created after it. The
  `expected_generation` and `expected_version` preconditions (§3.1.2, rule 4) do not
  protect a client that keeps such a pair across the removal of all information of
  the key.

### 2.2 Key Naming Conventions

This section defines RECOMMENDED naming conventions for the local-key segment of
state entry keys. These conventions are not normative — agents MAY use any key format
that conforms to the pattern defined in §2.1.1 — but following them promotes
consistency and interoperability across ARSIA deployments.

#### General Rules

1. **Lowercase with hyphens.** Use lowercase letters and hyphens for word separation.
   Avoid camelCase, PascalCase, or underscores.

   RECOMMENDED: `client-preferences`
   NOT RECOMMENDED: `clientPreferences`, `client_preferences`

2. **Descriptive names.** Use descriptive, self-documenting names. Avoid abbreviations
   or opaque identifiers.

   RECOMMENDED: `risk-assessment-2026Q1`
   NOT RECOMMENDED: `ra1`

3. **Domain prefix.** For entries that relate to a specific regulatory framework or
   business domain, prefix the local key with the domain identifier.

   Examples:
   ```
   mifid/client-profile
   mifid/risk-assessment/2026Q1
   eu-ai-act/classification-history
   gdpr/consent-records/user-12345
   ```

4. **Temporal suffix.** For entries that are inherently temporal (e.g., assessments,
   snapshots, reports), include a date or period suffix.

   Examples:
   ```
   market-data/daily-summary/2026-03-24
   risk-report/quarterly/2026Q1
   ```

5. **Identifier inclusion.** When an entry relates to a specific external entity
   (e.g., a client, a transaction, a document), include the entity's identifier in
   the key.

   Examples:
   ```
   client/PT501234567/profile
   transaction/TX-2026-03-24-001/status
   ```

#### Reserved Prefix

The prefix `arsiaprotocol.` is reserved for protocol-managed state. Agents MUST NOT create
entries with local keys that start with `arsiaprotocol.` — these keys are used internally by
the implementation for grants (§3.3), metadata, and protocol-level bookkeeping. The local
key is the one that §2.1.1 reads from the key: the prefix is reserved at its beginning,
under an owner with or without a resource segment, and not after a later slash of it.

Reserved key patterns include:

```
arsiaprotocol.grants/{grant-id}        — Grant records (§3.3)
arsiaprotocol.meta/schema-version      — State schema version metadata
arsiaprotocol.meta/migration-log       — Migration history
```

Implementations MUST reject SET operations from agents that attempt to write to keys
whose local key begins with the `arsiaprotocol.` prefix, with error code `"forbidden"`.

> **Note (informative).** This restriction applies to agent-initiated SET operations
> received via the protocol. Internal implementation storage (grant management per
> §3.3.1, audit records per §7.1) MAY use the `arsiaprotocol.` prefix for
> system-managed keys.

### 2.3 Value Constraints

The `value` field of a StateEntry is opaque to the ARSIA protocol. However, the
following constraints apply:

1. **JSON validity.** The value MUST be a valid JSON value per [RFC 8259]. Binary data
   MUST be base64-encoded before storage. Implementations MUST NOT accept non-JSON
   values.

2. **Size limit.** The serialized JSON representation of the value MUST NOT exceed
   1,048,576 bytes (1 MiB). This limit applies to the `value` field alone, not to the
   entire StateEntry. For larger data, agents SHOULD use the reference pattern: store
   the data externally (e.g., in object storage) and store a reference (URL, path, or
   identifier) in the StateEntry value.

3. **No executable content.** Values MUST NOT contain executable code (JavaScript,
   Python, shell commands, etc.) that is intended to be evaluated by the receiving
   agent. Values are data, not instructions. Agents that interpret value contents as
   executable code are responsible for sandboxing and security — the ARSIA protocol
   provides no protection against code injection via state values.

4. **Encoding.** All string values within the JSON MUST be valid UTF-8. Implementations
   MUST reject values containing invalid UTF-8 sequences.

### 2.4 Version Semantics

The version field provides an optimistic concurrency control mechanism that allows
agents to detect and handle concurrent modifications without distributed locks.

#### Version Lifecycle

1. **Creation.** When a new entry is created via SET, the version is set to `1` and
   the entry receives its generation (§2.1.14) — `1` for the first entry of a key.

2. **Update.** Each subsequent SET on the same live entry increments the version by
   exactly `1`. The version after the Nth successful SET of the entry is `N`.

3. **Deletion.** A DELETE operation changes neither the version nor the generation —
   the entry retains its last version number. The `deleted` flag is set to `true`.

4. **Recreation.** If a deleted key is recreated via SET, the new entry has the next
   generation (§2.1.14) and starts at version `1`. The previous version history is
   retained in the temporal store for SNAPSHOT purposes; each of its versions keeps
   the generation it was written in.

5. **Live entry.** The live entry of a key is the entry most recently created under
   it, while that entry is neither logically deleted (§3.1.3), purged (§3.2.2), nor
   physically removed. A key has at most one live entry. SET updates only the live
   entry (§3.1.2); GET and QUERY never return an entry that is not live (§3.1.1,
   §3.1.4).

#### Optimistic Concurrency Control

The `expected_version` parameter on the SET operation (§3.1) enables optimistic
concurrency control:

1. Agent A reads an entry and observes `version: 3`.
2. Agent A sends a SET with `expected_version: 3` and a new value.
3. If no other agent has modified the entry since Agent A's read, the entry is at
   version 3, the SET succeeds, and the new version is `4`.
4. If another agent has modified the entry (version is now `4` or higher), the SET
   fails with error code `"conflict"`. Agent A must re-read the entry, resolve the
   conflict, and retry.
5. Version numbers restart at `1` in each generation. A precondition on
   `expected_version` alone therefore does not detect that the entry was deleted and
   recreated between the read and the write once the new entry has reached the same
   version. An agent that needs that guarantee sends `expected_generation` together
   with `expected_version`; both are checked against the live entry in the same
   atomic check that conditions the write (§3.1.2, rule 4). `expected_generation`
   alone does not detect updates within the same generation. The protection holds
   within the limit declared in §2.1.14.

Both `expected_version` and `expected_generation` are OPTIONAL. When neither is
supplied, the SET operation is unconditional — it overwrites the current value
regardless of concurrent modifications. When either is supplied, the precondition
rules in §3.1.2, rule 4 apply. Unconditional SET is appropriate when the agent is
the sole writer for a key or when last-write-wins semantics are acceptable.

#### Version History

Implementations that support the SNAPSHOT operation (§3.2) MUST retain historical
versions of entries for the duration of the effective retention period. Each version
MUST be associated with:

- The generation of the entry (§2.1.14).
- The version number.
- The value at that version.
- The `updated_at` timestamp of that version.
- The agent that performed the write.

This version history forms the temporal dimension of the state store and enables
point-in-time queries. Within the history of a key, the pair (`generation`,
`version`) identifies each version (§2.1.14).

---

## 3. State Operations

State operations are expressed as standard ARSIA messages. Each operation is a
request/response pair using the message envelope defined in ARSIA-Core.md §4. This
means state operations benefit from all ARSIA primitives: digital signatures
(ARSIA-Core.md §5), capability enforcement (ARSIA-Core.md §6.4), compliance metadata
(ARSIA-Core.md §4.3.6), and audit trail generation (§7).

The target agent for state operations is the agent (or service) that implements the
state store. This may be the agent itself (if it implements its own state backend),
a dedicated state service agent within the deployment, or any ARSIA-conformant agent
that advertises state capabilities. The ARSIA protocol does not prescribe the
deployment topology — it defines only the message interface.

All state operations require appropriate capabilities in the sender's access token
(ARSIA-Core.md §6.1). The capability model is defined in §8.2.

### 3.1 Core Operations

#### 3.1.1 GET — Retrieve a State Entry

The GET operation retrieves a single state entry by its key.

**Request message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"request"`                             |
| `capabilities`       | `["arsiaprotocol.state.read"]`                  |
| `payload.type`       | `"arsiaprotocol.state/get"`                     |
| `payload.args`       | `{ "key": "{entry-key}" }`              |

The `key` field in `payload.args` MUST be the full namespaced key of the entry to
retrieve (§2.1.1).

**Response message (entry found):**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"response"`                            |
| `correlation_id`     | `{id of the request message}`           |
| `payload.type`       | `"arsiaprotocol.state/get"`                     |
| `payload.result`     | `{StateEntry object}`                   |

The `payload.result` contains the complete StateEntry object as defined in §2.1.

**Response message (entry not found):**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"response"`                            |
| `correlation_id`     | `{id of the request message}`           |
| `payload.type`       | `"arsiaprotocol.state/get"`                     |
| `payload.result`     | `null`                                  |

A `null` result indicates that the key does not exist, has been logically deleted,
or has expired. The response does not distinguish between these cases — from the
caller's perspective, the entry is simply not available. It is returned only to an
agent that may read the key (§3.5).

**Access control:**

- The requesting agent MUST have the `arsiaprotocol.state.read` capability in its access
  token.
- For agent-scoped and shared-scoped entries, the requesting agent MUST be either:
  (a) the owning agent of the entry, or (b) an agent with an active grant (§3.3) that
  covers the requested key. The owner is the one read from the key (§2.1.1).
- For global-scoped entries, all agents with `arsiaprotocol.state.read` are permitted to read.
- For session-scoped entries, the requesting agent MUST be one of the two agents in
  the session (the `from` or `to` of the originating request), as §3.5 states.
- If access is denied, the implementation MUST return an error with code `"forbidden"`.
  The right is decided from the key before the entry is examined, and the error is
  the same whether or not an entry exists under the key (§3.5).

**Audit:**

GET operations do not generate audit events under normal compliance profiles. However,
implementations MAY generate audit events for GET operations if the compliance profile
or deployment configuration explicitly requires read-level auditing.

#### 3.1.2 SET — Create or Update a State Entry

The SET operation creates a new state entry or updates an existing one.

**Request message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"request"`                             |
| `capabilities`       | `["arsiaprotocol.state.write"]`                 |
| `payload.type`       | `"arsiaprotocol.state/set"`                     |
| `payload.args`       | See below                               |

The `payload.args` object for SET contains:

| Field                | Type     | Required    | Description                                |
|----------------------|----------|-------------|--------------------------------------------|
| `key`                | string   | REQUIRED    | Full namespaced key (§2.1.1).              |
| `value`              | any JSON | REQUIRED    | The data to store.                          |
| `scope`              | string   | REQUIRED    | One of: `"session"`, `"agent"`, `"shared"`. |
| `pii_classification` | string   | REQUIRED    | One of: `"none"`, `"pseudonymised"`, `"personal"`, `"sensitive"`. |
| `expires_at`         | string   | OPTIONAL    | RFC 3339 expiry timestamp.                  |
| `retention`          | string   | OPTIONAL    | Retention override — ISO 8601 calendar duration per §2.1.8 (e.g. `"P1827D"`). |
| `data_residency`     | string   | OPTIONAL    | ISO 3166 zone override.                    |
| `expected_version`   | integer  | OPTIONAL    | For optimistic concurrency control.        |
| `expected_generation` | integer | OPTIONAL    | For optimistic concurrency control across recreation (§2.4). |

The `scope` field MUST NOT be `"global"` — agents cannot create global-scoped entries
through the SET operation. Attempting to SET a global-scoped entry MUST result in an
error with code `"forbidden"`.

**Response message (success):**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"response"`                            |
| `correlation_id`     | `{id of the request message}`           |
| `payload.type`       | `"arsiaprotocol.state/set"`                     |
| `payload.result`     | `{StateEntry object}`                   |

The `payload.result` contains the complete StateEntry after the SET operation,
including its `generation`, the updated `version`, `updated_at`, and any
implementation-set fields.

**Validation rules:**

1. The requesting agent MUST have the right to write the key (§3.5). The owner read
   from the key (§2.1.1), compared whole with the `from` field of the request message,
   creates and updates its entries: an agent creates entries only in its own
   namespace. An agent to which a `read_write` grant gives the right updates a live
   entry of a covered key, and creates none. Any other SET MUST be rejected with error
   code `"forbidden"`.

2. The `scope` segment of the `key` MUST match the `scope` field in `payload.args`:
   the field is the scope read from the key (§2.1.1). A SET whose `scope` is another
   scope that the operation admits MUST be rejected with error code
   `"invalid_request"` and details
   `{ "scope_mismatch": true, "existing_scope": "{scope}" }`, in which
   `existing_scope` is the scope read from the key. The details are computed from
   the key alone, whether or not an entry exists under it.

3. If `pii_classification` is `"personal"` or `"sensitive"`, the compliance envelope
   of the request message MUST contain `legal_basis`. If `legal_basis` is missing, the
   SET MUST be rejected with error code `"invalid_request"` and details
   `{ "missing_legal_basis": true }`. For `"sensitive"` entries, the `legal_basis`
   MUST additionally be an Art. 9(2) ground (Core §4.3.8, Rule 8).

4. If `expected_version` or `expected_generation` is set, the implementation MUST
   evaluate the preconditions against the live entry of the key (§2.4) in the same
   atomic check that conditions the write; when both are set, both MUST hold:
   - If the key has no live entry — it was never written, or its last entry has been
     logically deleted, purged or physically removed — the SET MUST be rejected with
     error code `"conflict"` and details
     `{ "entry_live": false, "expected_generation": {G}, "expected_version": {M} }`,
     carrying each precondition the request stated. The SET MUST NOT create an
     entry, and the details MUST NOT distinguish a deleted key from a key never
     written (as GET does not, §3.1.1).
   - If `expected_version` is set and differs from the live entry's version, or
     `expected_generation` is set and differs from the live entry's generation, the
     SET MUST be rejected with error code `"conflict"` and the details of §8.4.

5. If `data_residency` is set and lies outside the residency restriction composed
   for the message, the SET MUST be rejected with error code `"invalid_request"` and
   the diagnostic `obligation_conflict` (§8.3 rule 1). If it is permitted but the
   implementation cannot store the entry in the declared zone, the SET MUST be
   rejected with error code `"invalid_request"` and details
   `{ "data_residency_violation": true, "required_zone": "{zone}" }`.

6. If the serialized `value` exceeds 1,048,576 bytes, the SET MUST be rejected with
   error code `"payload_too_large"`.

7. When the SET updates a live entry of a scope other than session (§1.1), the
   preserved retention of its generation (§2.1.8) is not recalculated. The request is
   still validated in full (§8.3; ARSIA-Core.md §4.3.10): in particular, a declared
   retention below a floor is rejected under ARSIA-Core.md §4.3.8 Rule 4, as a
   compliance rejection with its audit record, before this rule is evaluated. Then,
   with every instant computed from the entry's `created_at`
   (ARSIA-Core.md §4.3.6.4.1):
   - (a) the retention value that applies to the request, `payload.args.retention`
     or, when it is absent, the envelope's `compliance.retention` (§8.3 rule 2), when
     present, MUST produce the same instant as the preserved retention. Durations are
     compared by the instant they produce, never as strings (`P1Y` and `P12M` are
     equal);
   - (b) every retention floor that applies to the request (§4.1.1) MUST produce an
     instant not later than the preserved one.

   An entry preserved with no retention period satisfies (a) only when no value
   applies and (b) only when no floor applies. A request that fails (a) or (b) MUST
   be rejected before any write, with error code `"invalid_request"` and the details
   of §8.4; the entry's value, version and preserved retention are unchanged. The
   implementation MUST NOT extend, shorten or re-anchor the preserved retention to
   accept the request, and MUST NOT ignore the value or the floor.

**Behaviour on create vs. update:**

- If the key has no live entry (§2.4) — it was never written, or its last entry has
  been logically deleted (§3.1.3), purged (§3.2.2) or physically removed — SET
  creates a new entry with the generation determined by §2.1.14, `version: 1`,
  `created_at` set to the current time, and `updated_at` equal to `created_at`.
  Earlier generations and their history are not modified.
- If the key has a live entry, SET updates it: increments `version`, sets
  `updated_at` to the current time, and replaces the `value`. The `generation`,
  `created_at`, `owner_agent_id`, and `scope` fields are NOT modified, and neither is
  the retention preserved for the generation (§2.1.8; validation rule 7).
- The scope of an entry is the scope read from its key, for its whole life (§1,
  §2.1.1). A request whose `scope` is another one fails validation rule 2, whether
  the key has an entry or not: no entry has a scope that its key does not state.
- An update by a grantee (§3.5) is an update like any other: the `owner_agent_id` is
  NOT modified. A SET of a grantee for a key that has no live entry creates nothing
  and is rejected with error code `"forbidden"`, also when it states
  `expected_version` or `expected_generation`: the conflict of rule 4 is an answer to
  an agent that may create the entry.

**Audit:**

If `audit_required` is `true` in the compliance context, the SET operation MUST
generate an audit event of type `"state_set"` containing:

| Audit field          | Value                                   |
|----------------------|-----------------------------------------|
| `event_type`         | `"state_set"`                           |
| `key`                | The entry key.                          |
| `owner_agent_id`     | The owning agent.                       |
| `actor_agent_id`     | The agent that performed the SET: the owner, or the grantee of an update (§3.5). |
| `generation`         | The entry's generation (§2.1.14).       |
| `version`            | The new version number.                 |
| `pii_classification` | The entry's PII classification.         |
| `timestamp`          | RFC 3339 timestamp of the operation.    |

The audit event MUST NOT include the entry's `value` unless the compliance profile
explicitly requires value-level auditing (which is NOT RECOMMENDED for entries with
`pii_classification` of `"personal"`, `"sensitive"`, or `"pseudonymised"`).

#### 3.1.3 DELETE — Logical Delete

The DELETE operation marks a state entry as logically deleted. The entry is no longer
returned by GET or QUERY operations but remains in storage for audit and SNAPSHOT
purposes until its retention period expires.

**Request message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"request"`                             |
| `capabilities`       | `["arsiaprotocol.state.write"]`                 |
| `payload.type`       | `"arsiaprotocol.state/delete"`                  |
| `payload.args`       | `{ "key": "{entry-key}" }`              |

**Response message (success):**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"response"`                            |
| `correlation_id`     | `{id of the request message}`           |
| `payload.type`       | `"arsiaprotocol.state/delete"`                  |
| `payload.result`     | `{ "deleted": true, "key": "{entry-key}" }` |

**Behaviour:**

1. The entry's `deleted` flag is set to `true`.
2. The entry's `updated_at` is set to the current time.
3. The entry's `version` and `generation` are NOT changed — deletion is not a value
   change.
4. The entry remains in storage, subject to its effective retention period.
5. Subsequent GET requests for the same key return `null`.
6. Subsequent SNAPSHOT requests for the same key at a point in time before the
   deletion return the entry with its last value and `deleted: false`.

**DELETE is fundamentally different from PURGE (§3.2):**

| Property             | DELETE                 | PURGE                  |
|----------------------|------------------------|------------------------|
| Type                 | Logical                | Physical               |
| Reversible           | Yes (via SNAPSHOT)     | No                     |
| Value retained       | Yes (for audit)        | No (permanently gone)  |
| Subject to retention | Yes                    | Overrides retention    |
| Audit event          | `"state_delete"`       | `"state_purge"`        |
| GDPR mechanism       | No                     | Yes (Art. 17)          |
| Required capability  | `arsiaprotocol.state.write`    | `arsiaprotocol.state.purge`    |

**Access control:**

- The requesting agent MUST be the owning agent of the entry: the owner read from
  the key (§2.1.1).
- Grantees with `"read_write"` access MUST NOT be permitted to DELETE entries —
  DELETE is an owner-only operation.
- If the requesting agent is not the owner, the implementation MUST return an error
  with code `"forbidden"`. The error is the same whether or not an entry exists
  under the key (§3.5).
- A DELETE by the owner of a key that has no live entry — never written, or already
  deleted, purged or removed — succeeds with the response above and changes nothing
  (§3.5).

**Retention protection:**

DELETE is a logical operation — it does not physically remove data. However,
implementations SHOULD respect the distinction between "the entry is logically
deleted and hidden from normal queries" and "the entry's data can be physically
removed." The physical removal of a logically deleted entry's data is governed by
the retention policy (§4.1).

If the entry is within its effective retention period:
- The logical delete succeeds (the entry is hidden from GET/QUERY).
- The entry's data MUST NOT be physically removed until the retention period expires.
- The entry remains available via SNAPSHOT.

If the entry is past its effective retention period:
- The logical delete succeeds.
- The implementation MAY physically remove the entry's data immediately.

**Audit:**

If `audit_required` is `true`, the DELETE operation MUST generate an audit event of
type `"state_delete"`. A DELETE that finds no live entry deletes none and generates
no such event (§3.5). The event contains:

| Audit field          | Value                                   |
|----------------------|-----------------------------------------|
| `event_type`         | `"state_delete"`                        |
| `key`                | The entry key.                          |
| `owner_agent_id`     | The owning agent.                       |
| `actor_agent_id`     | The agent that performed the DELETE.    |
| `generation`         | The entry's generation (§2.1.14).       |
| `version`            | The entry's version at time of deletion.|
| `timestamp`          | RFC 3339 timestamp of the operation.    |

#### 3.1.4 QUERY — Search State Entries

The QUERY operation searches state entries by filter criteria and returns a paginated
list of matching entries.

**Request message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"request"`                             |
| `capabilities`       | `["arsiaprotocol.state.read"]`                  |
| `payload.type`       | `"arsiaprotocol.state/query"`                   |
| `payload.args`       | See below                               |

The `payload.args` object for QUERY contains:

| Field                | Type     | Required    | Description                                |
|----------------------|----------|-------------|--------------------------------------------|
| `scope`              | string   | OPTIONAL    | Filter by scope.                           |
| `owner_agent_id`     | string   | OPTIONAL    | Filter by owning agent.                    |
| `key_prefix`         | string   | OPTIONAL    | Filter by key prefix (prefix match).       |
| `pii_classification` | string   | OPTIONAL    | Filter by PII classification.              |
| `created_after`      | string   | OPTIONAL    | RFC 3339 — entries created after this time.|
| `created_before`     | string   | OPTIONAL    | RFC 3339 — entries created before this time.|
| `limit`              | integer  | OPTIONAL    | Maximum entries to return. Default: 100. Maximum: 1000. |
| `offset`             | integer  | OPTIONAL    | Number of entries to skip. Default: 0.     |

All filter fields are combined with AND logic. When no filters are provided, the
query returns all entries accessible to the requesting agent.

**Response message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"response"`                            |
| `correlation_id`     | `{id of the request message}`           |
| `payload.type`       | `"arsiaprotocol.state/query"`                   |
| `payload.result`     | See below                               |

The `payload.result` object for QUERY contains:

| Field                | Type     | Description                                |
|----------------------|----------|--------------------------------------------|
| `entries`            | array    | Array of StateEntry objects matching the filters. |
| `total`              | integer  | Total number of matching entries (before pagination). |
| `limit`              | integer  | The limit used for this query.             |
| `offset`             | integer  | The offset used for this query.            |

**Access control:**

QUERY returns only what the requesting agent may read (§3.5):

- The requesting agent sees the entries that it owns, the entries that an active
  grant covers, the global-scoped entries, and the entries of a session of which it
  is the other agent.
- The implementation MUST NOT return entries that the requesting agent is not
  authorised to access, regardless of the filter criteria.
- A QUERY is never refused because the requesting agent may read none of the entries
  that its filters select. Those entries are left out, and when none remains the
  result MUST be empty — `entries` empty and `total` 0 —, not an error. A query with
  `owner_agent_id` set to another agent's ID returns the entries of that agent that
  the requesting agent may read, which can be none.

**Ordering and pagination:**

Results MUST be ordered by `created_at` in ascending order (oldest first) and, among
entries with equal `created_at`, by `key` in ascending lexicographic order of its ASCII
bytes — a case-sensitive comparison, independent of any locale or collation. A key has
at most one live entry and QUERY returns live entries only (§2.4), so the two fields
give a total order.

For each request the implementation MUST compute `total` and `entries` over one and the
same set: the entries the requesting agent is authorised to access that match the
filters, as that set stands when the request is processed. It MUST order that set first
and apply `offset` and `limit` afterwards. A page can be empty while `total` is
positive, when `offset` is not less than `total`.

Each request is evaluated on its own. A later request may observe another state, so
pages obtained by successive requests are consistent with each other only while the set
does not change: if an entry of the first page is deleted before the second request,
the same `offset` skips an entry. An agent that needs a reading at one fixed instant
uses SNAPSHOT with `as_of` (§3.2.1), under that operation's own capability. This
ordering is that of QUERY only. Implementations MAY support additional ordering options
in future versions of this specification.

**Performance considerations:**

Implementations SHOULD optimise QUERY for the common case of prefix-based key
lookup. The `key_prefix` filter is expected to be the most frequently used filter
and SHOULD be indexed accordingly.

Implementations MUST enforce the maximum `limit` of 1000 entries per query. Requests
with `limit` exceeding 1000 MUST be clamped to 1000 — not rejected.

### 3.2 Compliance Operations

#### 3.2.1 SNAPSHOT — Point-in-Time State Retrieval

The SNAPSHOT operation retrieves state entries as they existed at a specific point in
time. SNAPSHOT is a compliance-oriented operation that enables regulatory inspection,
audit trail reconstruction, and historical analysis.

**Request message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"request"`                             |
| `capabilities`       | `["arsiaprotocol.state.snapshot"]`              |
| `payload.type`       | `"arsiaprotocol.state/snapshot"`                |
| `payload.args`       | See below                               |

The `payload.args` object for SNAPSHOT contains:

| Field                | Type     | Required    | Description                                |
|----------------------|----------|-------------|--------------------------------------------|
| `as_of`              | string   | REQUIRED    | RFC 3339 timestamp — the point in time to snapshot. |
| `filter`             | object   | OPTIONAL    | Same filter fields as QUERY (§3.1.4).      |

The `as_of` timestamp determines the temporal context of the snapshot. The
implementation MUST return entries as they existed at `as_of`, including:

- Entries that were active at `as_of` but have since been deleted or modified.
- The values and metadata of entries as they were at `as_of`, not their current state.
- Entries with `deleted: true` if they were deleted before `as_of` and the deletion
  occurred within the temporal window of the snapshot.

Each returned entry carries the generation it had at `as_of` (§2.1.14). A key can
therefore appear more than once in a snapshot — a logically deleted earlier
generation and the generation live at `as_of` — and its entries are distinguished by
`generation`.

**Response message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"response"`                            |
| `correlation_id`     | `{id of the request message}`           |
| `payload.type`       | `"arsiaprotocol.state/snapshot"`                |
| `payload.result`     | See below                               |

The `payload.result` object for SNAPSHOT contains:

| Field                | Type     | Description                                |
|----------------------|----------|--------------------------------------------|
| `as_of`              | string   | The `as_of` timestamp from the request (echoed back). |
| `entries`            | array    | Array of StateEntry objects as they existed at `as_of`. |
| `timestamp`          | string   | RFC 3339 timestamp of when the snapshot was generated. |
| `hash`               | string   | `"sha-256:<lowercase hex>"`, computed as below. |

**Snapshot hash.** The `hash` member is computed as follows:

1. Build the JSON object `{"as_of": A, "entries": E}`, where `A` is the `as_of`
   member of the result and `E` is its `entries` array: every member of every
   StateEntry as carried in the result, in the order carried.
2. Canonicalize that object with RFC 8785 (ARSIA-Core.md §5.1) and encode the result
   as UTF-8.
3. `hash` is the string `"sha-256:"` followed by the SHA-256 digest of those bytes,
   written as 64 lowercase hexadecimal characters.

`hash` and `timestamp` are not part of the hashed object. `timestamp` is the instant
at which the snapshot was generated; `as_of` is the historical instant queried. A
recipient verifies the hash by recomputing it from the result it received. The hash
commits to the content and the order of the entries of that response. It does not
show that the response is complete, and two implementations holding the same state
may produce different values: this specification defines no order for `entries`.

**Temporal storage requirement:**

Implementations MUST support the SNAPSHOT operation if `audit_required` is `true` in
any compliance profile active in the deployment. Supporting SNAPSHOT requires temporal
storage — the ability to retain historical versions of entries and query them by
timestamp.

The temporal storage MUST retain historical versions for at least the effective
retention period of each entry. After the retention period expires, historical versions
MAY be purged from the temporal store.

Implementations that do not support SNAPSHOT MUST return error code
`"not_implemented"` with details `{ "feature": "temporal_storage" }` when a SNAPSHOT
request is received.

**Constraints on `as_of`:**

1. The `as_of` timestamp MUST NOT be in the future (beyond the clock skew tolerance
   of ARSIA-Core.md §8.3 — ±300 seconds by default, or the applicable compliance
   profile's `clock_skew_seconds`). Requests with a future `as_of` MUST be
   rejected with error code `"invalid_request"`.

2. The `as_of` timestamp MUST NOT predate the oldest retained version in the temporal
   store. If the requested point in time is older than the available history, the
   implementation MUST return an error with code `"invalid_request"` and details
   `{ "snapshot_unavailable": true, "oldest_available": "{RFC 3339 timestamp}" }`.

**Access control:**

SNAPSHOT requires the elevated `arsiaprotocol.state.snapshot` capability. This capability
is intended for audit, compliance, and regulatory inspection purposes. It MUST NOT
be included in wildcard capability grants (§8.2).

SNAPSHOT respects the same ownership and grant-based access control as GET and QUERY.
The requesting agent can only see historical versions of entries it is authorised to
access. The rights are those of the instant at which the request is processed, not
those of `as_of`; the entries that the agent may not read are left out, and the
`hash` is computed over the entries that are returned (§3.5). A SNAPSHOT has no
`total`, `limit` or `offset`.

**Audit:**

SNAPSHOT operations SHOULD generate audit events when `audit_required` is `true`. The
audit event records that a temporal query was performed, which is relevant for
regulatory oversight (knowing who accessed historical data and when).

#### 3.2.2 PURGE — Physical Erasure

The PURGE operation permanently and irreversibly deletes a state entry and all of its
historical versions. PURGE is the ARSIA Protocol's mechanism for satisfying GDPR
Art. 17 (right to erasure).

**PURGE is fundamentally different from DELETE.** DELETE is a logical operation that
hides an entry from normal queries while retaining it for audit and compliance
purposes. PURGE is a physical operation that removes the entry's value from all
storage, including the temporal store. After a PURGE, the entry's value is
unrecoverable.

**Request message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"request"`                             |
| `capabilities`       | `["arsiaprotocol.state.purge"]`                 |
| `payload.type`       | `"arsiaprotocol.state/purge"`                   |
| `payload.args`       | `{ "key": "{entry-key}", "retention_override": { … } }` |

| Field                                  | Type   | Requirement | Description |
|----------------------------------------|--------|-------------|-------------|
| `key`                                  | string | REQUIRED    | The key of the entry to purge. |
| `retention_override`                   | object | OPTIONAL    | REQUIRED when the PURGE is within retention (see "Retention override" below). |
| `retention_override.reason`            | string | REQUIRED    | The justification for erasing values still within retention (e.g. `"gdpr_art17_erasure"`); 1–1024 characters. |
| `retention_override.determination_ref` | string | REQUIRED    | A reference by which the operator's documented determination can be retrieved (e.g. a case or document identifier); 1–512 characters. |

**Response message (success):**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"response"`                            |
| `correlation_id`     | `{id of the request message}`           |
| `payload.type`       | `"arsiaprotocol.state/purge"`                   |
| `payload.result`     | See below                               |

The `payload.result` object for PURGE contains:

| Field                | Type     | Description                                |
|----------------------|----------|--------------------------------------------|
| `purged`             | boolean  | Always `true` on success.                  |
| `key`                | string   | The key of the purged entry.               |
| `purged_at`          | string   | RFC 3339 timestamp of the purge operation. |

**Purge procedure (normative):**

The implementation MUST execute the following steps when processing a PURGE request:

1. **Validate access.** Verify that the requesting agent has the `arsiaprotocol.state.purge`
   capability and is the owning agent of the entry: the owner read from the key
   (§2.1.1). If either check fails, reject the request with error code `"forbidden"`;
   for an agent that is not the owner, the error is the same whether or not anything
   is stored under the key (§3.5). When the owner purges a key under which the
   implementation holds no generation, and the request repeats no purge, there is
   nothing to purge: the request is answered with error code `"not_found"`, and the
   steps below are not executed (§3.5).

2. **Record the purge event.** Before deleting any data, create a PURGE audit event
   (see below). This event records THAT a purge occurred but MUST NOT contain the
   purged value.

3. **Delete the current entry value.** Remove the entry's `value` from the primary
   storage. The key, metadata fields (without the value), and the PURGE audit event
   are retained.

4. **Delete all historical versions.** Remove all historical values from the temporal
   store for this key, of every generation (§2.1.14). After this step, SNAPSHOT queries for this key at any point in
   time MUST return `null` for the entry's value.

5. **Propagate to replicas.** If the entry has been replicated (within the allowed
   data residency zone), initiate purge propagation to all replicas. Replicas SHOULD
   complete the purge within 24 hours. Full propagation, including backup media
   rotation, SHOULD complete within 30 days.

6. **Revoke grants.** If the entry has any active grants (§3.3), those grants MUST be
   automatically revoked as part of the PURGE operation. Grant revocation audit events
   MUST be generated for each revoked grant.

**Purge audit event:**

Every PURGE operation MUST generate an audit event, regardless of the compliance
profile's `audit_required` setting. PURGE audit events are always mandatory because
they serve the accountability requirement of GDPR Art. 5(2).

| Audit field          | Value                                   |
|----------------------|-----------------------------------------|
| `event_type`         | `"state_purge"`                         |
| `key`                | The key of the purged entry.            |
| `owner_agent_id`     | The owning agent of the purged entry.   |
| `generation`         | The latest generation of the key that the PURGE covers; the PURGE also removes the values of every earlier generation still stored (§2.1.14). |
| `initiator_agent_id` | The agent that requested the PURGE.     |
| `purged_at`          | RFC 3339 timestamp of the purge.        |
| `pii_classification` | The PII classification of the purged entry. |
| `within_retention`     | Whether the PURGE removed values still within retention (see "Retention override"), as determined by the implementation. |
| `entry_retained_until` | The latest retention instant of the generations whose values the PURGE removed, or `null` when none has a retention period. |
| `retention_override`   | The `retention_override` of the request, when it carried one. REQUIRED when `within_retention` is `true`. |
| `reason`             | OPTIONAL — reason for the purge (e.g., `"gdpr_erasure"`, `"data_subject_request"`). |

**Critical constraint:** The PURGE audit event MUST NOT contain the purged value.
The entire purpose of PURGE is to erase the data — recording it in the audit event
would defeat that purpose. The audit event records the fact of erasure, not the
content that was erased.

**Retention override:**

Retention does not by itself make a PURGE impossible: whether erasure prevails over a
retention obligation is a legal determination that the protocol does not make
(§5.3.2). Not making that determination does not, by itself, permit any PURGE. A
PURGE that removes values still within retention is executed only under the
authorization of step 1 together with an explicit determination of the operator,
recorded and bound to the request:

1. Before recording the purge event (step 2), the implementation MUST determine, from
   the state it stores, the set of generations of the key (§2.1.14) whose values the
   PURGE will remove — in primary, temporal or archival storage, whether or not the
   key has a live entry — and, for each, the instant `created_at +` the retention
   preserved for that generation (§2.1.8, §4.1.1). `entry_retained_until` is the latest of
   these instants, or `null` when no generation of the set has a retention period.
   The PURGE is *within retention* when `entry_retained_until` is not `null` and the
   time of the purge precedes it. The implementation MUST NOT take whether the PURGE
   is within retention, or any retention instant, from the request.
2. A PURGE within retention MUST carry `retention_override`. Without it, the PURGE
   MUST be rejected with error code `"invalid_request"` and details
   `{ "within_retention": true, "entry_retained_until": "{T}" }` (§8.4), and nothing
   is removed.
3. The `state_purge` audit event MUST record `within_retention`,
   `entry_retained_until` and, when the request carried it, `retention_override`.
4. The operator MUST keep the determination referenced by `determination_ref`
   retrievable for at least as long as the `state_purge` record is retained.
5. `retention_override` records that the operator stated a determination. It does
   not establish that the determination exists or is legally correct, and the
   implementation is not required to verify it.
6. `retention_override` does not affect the retention of the `state_purge` record,
   which is retained like any audit record (§7.3).
7. The idempotency rules below are unchanged. A repeated PURGE without a later write
   removes nothing and is answered under rule 2, with no new evaluation. A PURGE after
   a later write is evaluated on the set it would remove.

**Elevated capability:**

The `arsiaprotocol.state.purge` capability is elevated. It MUST NOT be included in wildcard
capability grants:

- No wildcard grants `arsiaprotocol.state.purge`: a wildcard within the reserved
  `arsiaprotocol.` namespace (e.g. `arsiaprotocol.state.*`) satisfies no capability
  (ARSIA-Actions.md §1.2, condition 3).
- `arsiaprotocol.state.purge` MUST be explicitly granted in the access token's scope.

This restriction exists because PURGE is an irreversible, destructive operation that
can remove values still within retention, under a recorded retention override (see
above). It should be available only to agents that have been
specifically authorised for erasure operations.

**Idempotency:**

1. **Retransmission.** A PURGE request whose idempotency key matches a stored
   association receives the stored response without the purge being executed again
   (ARSIA-Core.md §10.3).
2. **Repeated PURGE without a later write.** If a PURGE request is received for a key
   that has already been purged and under which no SET has created an entry since
   that purge, the implementation MUST return a successful response (not an error)
   with the same `purged_at` timestamp as that purge, and MUST NOT generate a second
   audit event.
3. **PURGE after a later write.** If a SET has created an entry under the key since
   its last purge (§3.1.2), a PURGE request for that key is a new purge: the
   implementation MUST execute the purge procedure above and MUST generate a new
   audit event, with its own `purged_at` and the generation that purge covers.

The generation sequence of the key continues across a purge (§2.1.14).

### 3.3 Shared State Access Grants

Grants enable controlled sharing of agent-scoped state with other agents. The grant
mechanism provides fine-grained access control that is auditable, time-bounded, and
revocable.

#### 3.3.1 GRANT — Share State with Another Agent

The GRANT operation creates an access grant that allows another agent to read or
read-write specific state entries owned by the granting agent.

**Request message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"request"`                             |
| `capabilities`       | `["arsiaprotocol.state.write"]`                 |
| `payload.type`       | `"arsiaprotocol.state/grant"`                   |
| `payload.args`       | See below                               |

The `payload.args` object for GRANT contains:

| Field                | Type     | Required    | Description                                |
|----------------------|----------|-------------|--------------------------------------------|
| `key_pattern`        | string   | REQUIRED    | The key or key prefix to share.            |
| `grantee_agent_id`   | string   | REQUIRED    | Agent identifier of the recipient.         |
| `access_level`       | string   | REQUIRED    | `"read"` or `"read_write"`.                |
| `valid_until`        | string   | OPTIONAL    | RFC 3339 expiry timestamp for the grant. `null` means no expiry (revoke manually). |

**Key pattern semantics:**

The `key_pattern` field specifies which entries the grant covers. A pattern is read
as a key is read (§2.1.1): its owner and its scope are those of that one reading, and
a resource segment never lets a scope word be read as anything else. The scope of a
pattern MUST be `agent` or `shared`. It supports two matching modes:

1. **Exact match.** When the pattern does not end with `*`, it is a whole key
   (§2.1.1) and matches that single specific key.

   Example: `"agent:acme.billing/agent/risk-context-2026Q1"` — grants access to
   exactly that one key.

2. **Prefix match.** When the pattern ends with `*`, what precedes that `*` names the
   owner and the scope whole — the owner, a slash, the scope segment and a slash —
   and the pattern matches all keys of that owner and scope that start with it. What
   follows the scope segment can be empty: the pattern then matches every key of the
   owner in that scope.

   Example: `"agent:acme.billing/agent/risk-*"` — grants access to all keys under
   the granting agent's namespace that start with `agent:acme.billing/agent/risk-`.

A pattern has no `*` but the last character of a prefix, and a prefix is the
beginning of a key that §2.1.1 admits: an exact pattern has at most the 512 characters
of a key, and a prefix at most 513 with its asterisk. `agent:acme.billing/agent/session/*` is a
pattern of the scope `agent`, for the local keys that begin with `session/`;
`agent:acme.billing/session/agent/*` is of the scope `session` and is not admitted;
`agent:acme.billing/agent/` is neither a key nor a prefix. A pattern matches no key
whose local key begins with the reserved prefix (§2.2): a grant does not reach what
the implementation keeps there.

The pattern MUST start with the granting agent's agent-id prefix. The owner read
from the pattern (§2.1.1) is that agent, compared whole. An agent MUST NOT
grant access to keys it does not own. Implementations MUST reject GRANT requests
where the key pattern prefix does not match the `from` field of the request message.

The two refusals are told apart. A GRANT whose pattern is not one that this section
admits — it is not read as a key is read, its scope is not `agent` or `shared`, it
has an asterisk that is not its last character, or it is longer than a key of 512
characters with its one asterisk — MUST be rejected with error code
`"invalid_request"`, whoever sends it. A GRANT whose pattern is admitted and whose
owner is not the agent identified in the `from` field MUST be rejected with error
code `"forbidden"`: the agent has no right over those keys. The `details` of that
error are those of ARSIA-Core.md §11.2 for a rule that requires no member.

**Response message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"response"`                            |
| `correlation_id`     | `{id of the request message}`           |
| `payload.type`       | `"arsiaprotocol.state/grant"`                   |
| `payload.result`     | See below                               |

The `payload.result` object for GRANT contains:

| Field                | Type     | Description                                |
|----------------------|----------|--------------------------------------------|
| `grant_id`           | string   | UUID v4 identifier for this grant.         |
| `key_pattern`        | string   | The key pattern, exactly as the request gave it. |
| `grantee_agent_id`   | string   | The grantee agent (echoed from request).   |
| `access_level`       | string   | The access level (echoed from request).    |
| `valid_until`        | string   | The grant expiry (echoed from request, or `null`). |
| `created_at`         | string   | RFC 3339 timestamp of grant creation.      |

**Internal storage:**

Grants are stored internally as StateEntry objects in the granting agent's namespace
with scope `"agent"` and the reserved key prefix `arsiaprotocol.grants/`:

```
agent:acme.billing/agent/arsiaprotocol.grants/{grant-id}
```

The value of a grant entry is a JSON object containing the grant metadata (key
pattern, grantee, access level, valid_until, created_at). This storage model means
that grants are subject to the same durability and retention guarantees as any other
agent-scoped entry.

**Grant enforcement:**

When a grantee agent sends a state operation (GET, SET, QUERY) for an entry it does
not own, the implementation MUST verify that an active grant exists:

1. Find all grants from the entry's owner — the owner read from the key (§2.1.1) —
   to the requesting agent, compared whole.
2. For each grant, check if the entry's key matches the grant's `key_pattern` (exact
   or prefix match).
3. Verify that the grant's `access_level` permits the requested operation (e.g.,
   `"read"` permits GET but not SET; `"read_write"` permits GET and the SET that
   updates a live entry).
4. Verify that the grant has not been revoked and has not expired (`valid_until` is
   absent, is `null` or is in the future).
5. If no matching active grant is found, reject a GET or a SET with error code
   `"forbidden"`; a QUERY or a SNAPSHOT is not rejected, and leaves the entry out of
   its result (§3.5).

Grant enforcement occurs at operation time, not at connection time. A grant that
expires between two operations within the same session will cause the second
operation to fail. Each grant is judged on its own: when one of two grants that
cover a key is revoked or expires, the other still gives its right (§3.5).

**Audit:**

If `audit_required` is `true`, GRANT operations MUST generate an audit event of type
`"state_grant"` containing:

| Audit field          | Value                                   |
|----------------------|-----------------------------------------|
| `event_type`         | `"state_grant"`                         |
| `grant_id`           | The UUID of the grant.                  |
| `key_pattern`        | The key pattern shared.                 |
| `grantor_agent_id`   | The agent that issued the grant.        |
| `grantee_agent_id`   | The agent that received the grant.      |
| `access_level`       | `"read"` or `"read_write"`.             |
| `valid_until`        | The grant expiry or `null`.             |
| `timestamp`          | RFC 3339 timestamp of the operation.    |

#### 3.3.2 REVOKE — Remove an Access Grant

The REVOKE operation removes a previously issued grant, immediately terminating the
grantee's access.

**Request message:**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"request"`                             |
| `capabilities`       | `["arsiaprotocol.state.write"]`                 |
| `payload.type`       | `"arsiaprotocol.state/revoke"`                  |
| `payload.args`       | `{ "grant_id": "{grant-uuid}" }`        |

**Response message (success):**

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| `intent`             | `"response"`                            |
| `correlation_id`     | `{id of the request message}`           |
| `payload.type`       | `"arsiaprotocol.state/revoke"`                  |
| `payload.result`     | `{ "revoked": true, "grant_id": "{grant-uuid}" }` |

**Behaviour:**

1. Revocation is immediate. The grantee loses access on the next operation. Any
   in-flight operations that were initiated before the revocation but arrive after
   it MUST be rejected when the revoked grant was the only one that gave the grantee
   the right: a GET or a SET with error code `"forbidden"`, while a QUERY or a
   SNAPSHOT no longer returns the entries that only that grant let the agent read
   (§3.5). When another grant in force still gives the right, the operation is not
   rejected: the revocation of one grant does not remove another.

2. The grant entry in internal storage is logically deleted (not purged). The grant
   metadata remains available for audit purposes.

3. Revocation of a non-existent or already-revoked grant MUST return a successful
   response (idempotent). It MUST NOT generate a second revocation audit event.

**Access control:**

An agent other than the grantor agent (the agent that issued the original GRANT)
MUST NOT revoke a grant.
Implementations MUST verify that the `from` field of the REVOKE request matches the
grantor of the specified grant. If the requesting agent is not the grantor, the
implementation MUST return an error with code `"forbidden"`.

**Audit:**

If `audit_required` is `true`, REVOKE operations MUST generate an audit event of type
`"state_revoke"` containing:

| Audit field          | Value                                   |
|----------------------|-----------------------------------------|
| `event_type`         | `"state_revoke"`                        |
| `grant_id`           | The UUID of the revoked grant.          |
| `grantor_agent_id`   | The agent that revoked the grant.       |
| `grantee_agent_id`   | The agent that lost access.             |
| `timestamp`          | RFC 3339 timestamp of the revocation.   |

### 3.4 Operation Summary

The following table summarises all state operations:

| Operation  | Payload type            | Capability              | Description                    |
|------------|------------------------|-------------------------|--------------------------------|
| GET        | `arsiaprotocol.state/get`      | `arsiaprotocol.state.read`      | Retrieve entry by key          |
| SET        | `arsiaprotocol.state/set`      | `arsiaprotocol.state.write`     | Create or update entry         |
| DELETE     | `arsiaprotocol.state/delete`   | `arsiaprotocol.state.write`     | Logical delete                 |
| QUERY      | `arsiaprotocol.state/query`    | `arsiaprotocol.state.read`      | Search entries by filter       |
| SNAPSHOT   | `arsiaprotocol.state/snapshot` | `arsiaprotocol.state.snapshot`  | Point-in-time retrieval        |
| PURGE      | `arsiaprotocol.state/purge`    | `arsiaprotocol.state.purge`     | Physical erasure (GDPR)        |
| GRANT      | `arsiaprotocol.state/grant`    | `arsiaprotocol.state.write`     | Share state with another agent |
| REVOKE     | `arsiaprotocol.state/revoke`   | `arsiaprotocol.state.write`     | Remove a shared access grant   |

### 3.5 Authorization of State Operations

This section states in one place who may perform each operation and how a refusal is
answered. The access-control paragraphs of §3.1 to §3.3 apply it.

**Order.** A state operation is a message, and is received as any message is
(ARSIA-Core.md §5.2). An implementation MUST decide in this order, and the first step
that refuses determines the answer:

1. *The message is validated* (ARSIA-Core.md §5.2, step 11): the envelope, and the
   payload of the operation — its arguments, as §3 defines them for the operation,
   its `key`, which MUST be a key (§2.1.1), the pattern of a GRANT (§3.3.1), and the
   `scope` of a SET, which MUST be the scope read from its key (§3.1.2). A message
   that fails is answered with `"invalid_request"`: a SET without its `value` and a
   REVOKE without its `grant_id` fail here, whatever the token. This step is decided
   from the message alone.
2. *The token, the capabilities and the compliance of the message are validated*
   (ARSIA-Core.md §5.2, step 12; §6.4; §8.2.2). A token that is not accepted is
   answered with `"unauthorized"`, and a capability that the token does not cover with
   `"forbidden"` and the two capability arrays (ARSIA-Core.md §11.2). The obligations
   of the request are resolved (ARSIA-Core.md §4.3.10).
3. *The right of the requesting agent is decided* — the agent identified in the
   `from` field —, for the operation, from the key, from the grants and, for a session
   key, from the session. The owner and the scope are those read from the key
   (§2.1.1). An agent without the right MUST be answered with `"forbidden"` (Refusal,
   below).
4. *The entry is examined, and the rules of the operation are applied.* An
   implementation MUST NOT give an answer or a diagnostic that depends on what is
   stored under the key before step 3 has given the requesting agent the right that
   the diagnostic presupposes: preconditions, conflicts, versions, generations and
   retention are examined only for an agent that may perform the operation.

A request whose `key` is not a key and whose token does not cover its capability is
answered with `"invalid_request"`: step 1 comes first. An answer of step 3 or of step
4 reports the outcome of a request that the implementation resolved, and carries that
resolution as ARSIA-Core.md §4.4.8 requires, whether or not an entry exists under the
key. An answer of step 1 or of step 2 rejects a message that the implementation has
not resolved: the resolution is not required of it, and the member stays optional
there (ARSIA-Core.md §4.4.8).

**Right over a key.**

| Scope of the key  | GET | SET that updates a live entry | SET that creates an entry | DELETE | PURGE |
|-------------------|-----|-------------------------------|---------------------------|--------|-------|
| `agent`, `shared` | The owner; an agent to which a grant gives the right | The owner; an agent to which a `read_write` grant gives the right | The owner | The owner | The owner |
| `session`         | The owner; the other agent of the session of the entry | The owner | The owner | The owner | The owner |
| `global`          | Every agent | No agent | No agent | No agent | No agent |

No agent writes a global-scoped entry through these operations (§1.4), and none
writes under the reserved prefix (§2.2): a SET of the scope `global`, and a SET whose
local key begins with the reserved prefix, are answered with `"forbidden"` at step 3.
The operations schema refuses the two forms; the code is nevertheless `"forbidden"`,
that of a right that no agent has, and not `"invalid_request"`.

**Grants.** A grant gives the requesting agent a right over a key only when all of
the following hold at the instant at which the request is processed: its grantor is
the owner read from the key; its `grantee_agent_id` is the requesting agent, compared
whole; its pattern covers the key (§3.3.1); its `access_level` permits the
operation — `"read"` permits GET, and `"read_write"` permits GET and the SET that
updates a live entry —; it has not been revoked; and its `valid_until` is absent,
is `null`, or is later than that instant. An implementation MUST judge each grant on
its own: the revocation or the expiry of one grant leaves the rights that another
gives.

A grant MUST NOT be taken to give a right over a session key or a global key, nor the
right to create an entry, to create one again after a deletion, to delete or to
purge. An update under a grant MUST leave the entry with its owner: `owner_agent_id`
is not changed, and the agent that performed the update is the `actor_agent_id` of
the audit event and the `updated_by` of a later conflict (§8.4).

**Session.** Only the owner writes a session-scoped entry. The other agent of the
session of an entry reads that entry while it is live, when the implementation has
established that the requesting agent is the other agent of the session in which the
entry was created (§1.1). The implementation MUST establish that from the exchange
itself, which it can verify, and MUST NOT take it from the text of the key or from a
grant. When the key has no live entry, or the implementation has not established it,
that agent has no right over the key. An entry created again under the same key in
another session does not carry the participants of the earlier one. In a SNAPSHOT
that agent is returned the generation that was created in its session, and only
while that generation is the live entry: a generation of the key that was created in
another session is not returned to it.

**Refusal.** An agent that has no right over the key for the operation MUST be
answered with error code `"forbidden"`. The `details` are those of ARSIA-Core.md
§11.2 for a rule that requires no member: an empty object is sufficient, and the
rules of that section apply to the two capability arrays. For the same request, the
same grants and the same session, the error MUST NOT depend, in any of its members,
on whether an entry exists under the key or on anything that is stored of it: not its
existence, its scope, its owner, its version, its generation, its timestamps or its
deletion. This is a requirement on the error — its code, the members of its
`details`, and the resolution that it carries —, not on the envelopes: each refusal
is a message of its own, with its own `id`, `ts`, `correlation_id` and signature.
This holds for an agent that may not read the
key, and for an agent that may read it and attempts an operation that its right never
permits: a DELETE or a PURGE by a grantee, a SET by a grantee whose level is
`"read"`, a write by the other agent of a session.

Two refusals depend on the entry, by the rules above, and neither tells an agent
what it may not know. An agent to which a `read_write` grant gives the right to
update sends a SET for a covered key that has no live entry: the SET MUST be answered
with `"forbidden"`, also when it states preconditions, and MUST NOT create an entry.
That agent may read the key, so the answer tells it nothing that a GET does not. The
implementation decides the right and the presence of a live entry in the same atomic
step as the write. And the other agent of a session reads the entry of that session
only while it is live: when it is not, its GET is answered with `"forbidden"`, as
that of any agent without a right over the key.

**With a right.**

- GET returns the entry, or `null` when the key has no live entry (§3.1.1). `null`
  MUST NOT be returned to an agent that may not read the key.
- A DELETE by the owner of a key that has no live entry MUST succeed. The response is
  that of a DELETE, `{ "deleted": true, "key": "{entry-key}" }`. Nothing is changed:
  the implementation MUST NOT create an entry or a generation, alter a version, or
  generate a `state_delete` event, for no entry was deleted. The response does not
  distinguish a key never written from one already deleted (as GET does not). The
  audit of the message itself, where the compliance context requires it (§7.1,
  §8.3), is not affected.
- A PURGE by the owner follows §3.2.2 whenever the implementation holds a generation
  of the key whose values it has not purged, with or without a live entry, and
  whenever the request repeats a purge (§3.2.2, Idempotency). When the implementation
  holds no generation of the key and the request repeats no purge — as when nothing
  was ever written under the key —, there is nothing to purge: the PURGE MUST be
  answered with error code `"not_found"` (ARSIA-Core.md §11.2), and the
  implementation MUST NOT make up a generation or a `state_purge` event for it.
- A PURGE that removes values revokes the grants of the entry (§3.2.2, step 6): every
  grant of the owner that is in force and whose pattern covers the key, the grant of
  that key alone and the grant of a prefix alike, each with its revocation event. A
  grant of a prefix is revoked whole, also for the other keys that it covers. A
  grantee therefore has no right over an entry that the owner creates again under
  the key, until the owner issues a grant again. A PURGE that is refused — within
  retention, without the determination of §3.2.2 — removes nothing and revokes
  nothing, and neither does a repetition or a retransmission of a PURGE.

**QUERY.** A QUERY names no key and MUST NOT be refused for the lack of a right over
an entry. The entries that the requesting agent may not read under the table above,
as its rights stand at the instant at which the request is processed, MUST be left
out before the result is counted, ordered and paged (§3.1.4). When none remains,
`entries` is empty and `total` is 0. Only a missing capability is answered with
`"forbidden"`; a request whose arguments are not valid is refused at step 1, as any
request is.

**SNAPSHOT.** A SNAPSHOT MUST NOT be refused for the lack of a right over an entry
either. It selects the versions of `as_of` (§3.2.1) and MUST return only those of the
entries that the requesting agent may read at the instant at which the request is
processed: a grant that was in force at `as_of` and is not in force now gives
nothing. Its result has `as_of`, `entries`, `timestamp` and `hash`, and nothing else:
it is not counted or paged as a QUERY is, and its `hash` MUST be computed over the
entries that are returned to that agent, in the order returned. The filter of the
request selects among those entries. The two constraints on `as_of` (§3.2.1) are
rules of the operation, of step 4: a request that they refuse is answered with
`"invalid_request"` after its capability was verified, and the oldest version that
the temporal store retains is that of the store, whatever the requesting agent may
read.

**GRANT and REVOKE.** A grant is issued by the owner read from its pattern (§3.3.1),
and revoked by the agent that issued it (§3.3.2).

---

## 4. Retention and Data Residency

### 4.1 Retention Policy

Retention policy determines how long state entries MUST be kept before they may be
physically removed. Retention is a compliance-critical concern: financial regulations
(MiFID II), AI governance regulations (EU AI Act), and general data protection
regulations (GDPR) all impose specific retention requirements that vary by regulation,
sector, and use case.

#### 4.1.1 Retention Hierarchy

The effective retention period for a state entry is determined by the following
hierarchy, from highest to lowest priority:

1. **Profile retention minimum.** The compliance profile's `retention_minimum`
   value (an ISO 8601 calendar duration, §6) sets the profile floor, a requirement of
   the profile. Whether the floor maps a legal period or is a choice of the profile is
   recorded per profile in the catalog (`retention_basis`, `retention_reference`;
   §6). The entry MUST NOT be physically deleted before this period expires, whatever
   its entry-level settings (`retention`, `expires_at`), except via PURGE, which within
   retention requires a recorded retention override (§3.2.2).

2. **Entry-level override.** The `StateEntry.retention` field, if set, overrides
   the profile minimum — but only upward. An entry-level retention explicitly below
   the profile minimum MUST be rejected per ARSIA-Core.md §4.3.8 Rule 4 (no
   clamping, §2.1.8).

3. **Entry expiry.** The `StateEntry.expires_at` field sets an explicit expiry
   timestamp. The entry becomes eligible for removal when BOTH `expires_at` has
   passed AND the effective retention period has elapsed.

The effective retention is resolved when the generation of the entry is created, and
is preserved for that generation (§2.1.8), as (calendar arithmetic per ARSIA-Core.md
§4.3.6.4.1, anchored at the entry's `created_at`):

```
if entry.retention is absent:
    effective_retention = profile.retention_minimum ?? none
elif created_at + entry.retention >= created_at + (profile.retention_minimum ?? "P0D"):
    effective_retention = entry.retention
else:
    reject invalid_request        # Core §4.3.8 Rule 4 — never clamp
```

The entry is "within retention" when:

```
now < state_entry.created_at + effective_retention   (calendar arithmetic)
```

When no compliance profile retention minimum applies and no entry-level
retention is set, the entry has no minimum retention period and may be deleted at
any time.

#### 4.1.2 Default Retention per Compliance Profile

The following retention defaults are defined for the standard ARSIA compliance
profiles. These values are normative for this specification and will be formally
defined in §6:

**GDPR-STANDARD:**

| Parameter              | Value                                  |
|------------------------|----------------------------------------|
| `retention_minimum`    | None (no mandatory minimum).           |
| Behaviour              | Entries expire per their `expires_at` field. If no `expires_at` is set, the platform-defined default applies. |
| RECOMMENDED default    | 90 days when no `expires_at` is set.   |
| Rationale              | GDPR Art. 5(1)(e) — storage limitation principle. Data should not be kept longer than necessary. |

**EU-AI-ACT-HIGH-RISK:**

| Parameter              | Value                                  |
|------------------------|----------------------------------------|
| `retention_minimum`    | `"P6M"` (six calendar months)          |
| Behaviour              | Entry data MUST NOT be physically removed before `created_at + P6M` (six calendar months, ARSIA-Core.md §4.3.6.4.1). Logical deletion (§3.1.3) is permitted — it hides the entry from GET/QUERY but the data is retained in the temporal store. |
| Rationale              | EU AI Act Art. 26(6) — deployers of high-risk AI systems must keep automatically generated logs for a period appropriate to the intended purpose of the high-risk AI system, of at least six months (applicable to Annex III high-risk systems from 2 December 2027, Article 113(c)). |
| Exception              | PURGE within retention requires a recorded retention override (§3.2.2); whether erasure prevails is the operator's determination (§5.3.2). |

**MIFID-II:**

| Parameter              | Value                                  |
|------------------------|----------------------------------------|
| `retention_minimum`    | `"P1827D"` (profile floor; never shorter than five calendar years, §6.3) |
| Behaviour              | Entry data MUST NOT be physically removed before 1827 days from creation. Logical deletion is permitted — data is retained in temporal store. |
| Rationale              | Profile floor (§6.3). Five-year periods apply to the relevant data relating to orders and transactions in financial instruments (MiFIR Art. 25(1)) and to the records of telephone conversations and electronic communications covered by MiFID II Art. 16(7); applying the floor to every entry of the profile is an ARSIA choice. |
| Exception              | PURGE within retention requires a recorded retention override (§3.2.2); whether erasure prevails is the operator's determination (§5.3.2). The `state_purge` record is retained for the full 1827-day period; the override does not shorten it. |

**PAC-AGRICULTURE:**

| Parameter              | Value                                  |
|------------------------|----------------------------------------|
| `retention_minimum`    | `"P1096D"` (3 years, accounts for leap years) |
| Behaviour              | Entry data MUST NOT be physically removed before 1096 days from creation. Logical deletion is permitted — data is retained in temporal store. |
| Rationale              | EU 2021/2116 Art. 51 (access to documents) with Implementing Regulation (EU) 2022/128 Art. 34 — supporting documents kept at least 3 years from the anchoring events (account clearance, final payment, recovery). P1096D from record creation is a conservative approximation of those event-anchored clocks (statement subject to legal review). |
| Exception              | PURGE within retention requires a recorded retention override (§3.2.2); whether erasure prevails is the operator's determination (§5.3.2). |

**EU-AI-ACT-LIMITED-RISK:**

| Parameter              | Value                                  |
|------------------------|----------------------------------------|
| `retention_minimum`    | `"P90D"`                               |
| Behaviour              | Entry data MUST NOT be physically removed before 90 days from creation. Logical deletion is permitted — data is retained in temporal store. |
| Rationale              | EU AI Act Art. 50 does not prescribe a retention period. 90 days covers a reasonable compliance verification period for transparency obligations. |
| Exception              | PURGE within retention requires a recorded retention override (§3.2.2); whether erasure prevails is the operator's determination (§5.3.2). |

**DSA-VLOP:**

| Parameter              | Value                                  |
|------------------------|----------------------------------------|
| `retention_minimum`    | `"P1096D"` (3 years, accounts for leap years) |
| Behaviour              | Entry data MUST NOT be physically removed before `created_at + P1096D`. Logical deletion is permitted — data is retained in temporal store. |
| Rationale              | DSA Art. 34(3) — supporting documents of risk assessments preserved for at least 3 years after the performance of the risk assessments. Mapping the profile floor to this document-retention rule is a statement subject to legal review. |
| Exception              | PURGE within retention requires a recorded retention override (§3.2.2); whether erasure prevails is the operator's determination (§5.3.2). |

**DORA:**

| Parameter              | Value                                  |
|------------------------|----------------------------------------|
| `retention_minimum`    | `"P1827D"` (conservative policy; never shorter than five calendar years, §6.7) |
| Behaviour              | Entry data MUST NOT be physically removed before 1827 days from creation. Logical deletion is permitted — data is retained in temporal store. |
| Rationale              | Conservative policy (§6.7): DORA Art. 6(5) does not establish a retention period for the records covered by the profile; `P1827D` is a technical policy defined by ARSIA, motivated by five annual reviews of the ICT risk management framework. Delegated Regulation (EU) 2024/1774 Arts. 12(2) and 22(d) tie log and incident-evidence retention to purpose, criticality and risk assessment. |
| Exception              | PURGE within retention requires a recorded retention override (§3.2.2); whether erasure prevails is the operator's determination (§5.3.2). The `state_purge` record is retained for the full 1827-day period; the override does not shorten it. |

#### 4.1.3 Post-Retention Lifecycle

After the effective retention period expires, the entry enters the post-retention
phase. The implementation MAY handle post-retention entries in one of two ways:

1. **Archival.** Move the entry to cold storage (lower-cost, higher-latency storage
   tier). Archived entries MUST remain available for regulatory inspection via the
   SNAPSHOT operation for an additional 12 months after archival. After the 12-month
   archival period, the entry MAY be permanently deleted.

2. **Deletion.** Permanently delete the entry. This is appropriate when no archival
   requirement applies and the entry has no further regulatory value.

Implementations MUST document their post-retention behaviour in their operational
documentation. Regulated deployments SHOULD prefer archival over immediate deletion
to provide a buffer for late-arriving regulatory requests.

#### 4.1.4 Retention and Logical Deletion

When an entry is logically deleted via the DELETE operation (§3.1.3) while still
within its retention period:

1. The entry is hidden from GET and QUERY operations (logical deletion takes effect
   immediately).
2. The entry's data MUST be retained in the temporal store for the remainder of the
   retention period.
3. The entry remains accessible via SNAPSHOT for the retention period.
4. After the retention period expires, the entry MAY be physically removed.

This means that logical deletion does not accelerate physical removal. An agent can
hide data from normal operations, but cannot circumvent regulatory retention
requirements through logical deletion.

### 4.2 Data Residency Enforcement

Data residency enforcement ensures that state entries are stored in the geographic
zone declared by the entry's `data_residency` field or the compliance profile's
`data_residency` field. This is a hard requirement: violating data residency is a
compliance failure.

#### 4.2.1 Residency Determination

The effective data residency for a state entry is determined as follows:

1. If `StateEntry.data_residency` is set, it takes precedence, within the composed
   restriction of the message that set it (§8.3 rule 1).
2. If not set, the filled data residency value of the message that created or last
   modified the entry is used (§2.1.9).
3. If neither is set, no geographic constraint applies.

When a data residency constraint is active:

1. **Storage location.** The storage backend for this entry MUST physically reside
   within the declared zone. "Physically reside" means that the primary storage
   location of the data is within the geographic boundaries of the zone. This
   includes all storage tiers: primary storage, replicas, backups, and WAL/journal
   files.

2. **Replication.** Cross-zone replication of the entry is PROHIBITED unless all
   replicas are within the declared zone. For example, an entry with
   `data_residency: "EU"` may be replicated between `eu-west-1` and `eu-central-1`,
   but MUST NOT be replicated to `us-east-1`.

3. **Processing.** The data MUST be processed (read, transformed, aggregated) within
   the declared zone. Processing the data outside the zone — even transiently —
   violates the residency constraint.

4. **Backup.** Backup copies of the data MUST be stored within the declared zone.
   Backup media that leaves the zone (e.g., for offsite disaster recovery) MUST be
   encrypted, and the encryption keys MUST be managed within the zone.

#### 4.2.2 Residency Verification

Implementations MUST provide a mechanism for operators and auditors to verify that
data residency constraints are enforced. The following verification approaches are
RECOMMENDED:

1. **Self-declaration.** The implementation documents its storage regions in its
   IdentityRecord (ARSIA-Identity.md §1.2) or its discovery metadata
   (ARSIA-Core.md §7.1). This is the minimum acceptable verification.

2. **Attestation.** For regulated deployments, SOC 2 Type II or equivalent third-party
   attestation covering the geographic scope of the storage infrastructure. This is
   RECOMMENDED for implementations that handle personal data under GDPR or financial
   data under MiFID II.

3. **Technical enforcement.** Infrastructure-level controls (e.g., cloud provider
   region pinning, network policies that prevent cross-region data transfer) that
   make residency violations technically impossible rather than merely policy-
   prohibited.

#### 4.2.3 Residency Violation Handling

If an implementation cannot honour a data residency constraint (because it does not
have storage infrastructure in the declared zone), it MUST reject the SET operation
with error code `"invalid_request"` and the following details:

<!-- example: arsia-message.schema.json#/$defs/error-details-service-unavailable-residency -->
```json
{
  "data_residency_violation": true,
  "required_zone": "EU",
  "available_zones": ["US", "AP"]
}
```

Implementations MUST NOT silently store data in the wrong zone. A clear, deterministic
failure is always preferable to a silent compliance violation.

### 4.3 Archival

Archival is the process of moving state entries from primary (hot) storage to
secondary (cold) storage after the initial retention period has passed but before
the data is permanently deleted.

#### 4.3.1 Archival Triggers

An entry becomes eligible for archival when:

1. The effective retention period has expired (§4.1.1).
2. The entry has not been accessed (GET, QUERY) for a configurable inactivity period.
   The RECOMMENDED inactivity threshold is equal to the effective retention period.

Implementations MAY archive entries proactively based on storage capacity or cost
constraints, even before the inactivity threshold is reached, as long as the entry
remains accessible via SNAPSHOT for the required archival period.

#### 4.3.2 Archival Guarantees

Archived entries MUST remain available for regulatory inspection via the SNAPSHOT
operation for an additional 12 months after the archival date. During this 12-month
archival period:

1. SNAPSHOT queries that include the archived entry's time range MUST return the
   entry.
2. The implementation MAY increase the response latency for archived entries (cold
   storage is expected to be slower).
3. The implementation SHOULD document the expected latency for archived entry access.

After the 12-month archival period, the entry MAY be permanently deleted.

#### 4.3.3 Archival and PURGE

PURGE (§3.2.2) overrides archival. When an entry is purged:

1. The entry's value MUST be removed from both primary and archival storage.
2. The archival record (if any) MUST be purged along with the primary record.
3. Only the PURGE audit event is retained.

---

## 5. GDPR Obligations

This section maps ARSIA State primitives to specific GDPR articles and defines the
normative requirements for implementations that process personal data. ARSIA provides
the protocol mechanisms — the operator bears the legal responsibility for GDPR
compliance.

### 5.1 Records of Processing Activities (Art. 30)

GDPR Art. 30 requires controllers to maintain a record of processing activities under
their responsibility. When state entries have `pii_classification` of `"personal"`,
`"sensitive"`, or `"pseudonymised"`, the ARSIA State primitive provides the raw data necessary to
populate Art. 30 records.

**Data elements available from ARSIA:**

| Art. 30 Requirement              | ARSIA Source                                       |
|----------------------------------|----------------------------------------------------|
| Controller identity              | `owner_agent_id` → IdentityRecord → `owner_id`, `owner_name` |
| Categories of data subjects      | Derivable from key naming conventions (§2.2) and application context |
| Categories of personal data      | `pii_classification` + key naming + application context |
| Purpose of processing            | `payload.type` of the message that created the entry |
| Categories of recipients         | Active grants on the entry (§3.3) → grantee agent IDs → IdentityRecords |
| Transfers to third countries     | `data_residency` + grantee jurisdictions (from IdentityRecords) |
| Retention period                 | `retention` or the profile's `retention_minimum`    |
| Security measures                | Encryption at rest (§10.4), access control (§10.1)   |

**Operator responsibility:** ARSIA provides the raw data elements listed above. The
operator MUST maintain the actual Art. 30 register — ARSIA does not generate the
register automatically. The operator is responsible for:

1. Aggregating the data elements from ARSIA into a coherent Art. 30 record.
2. Maintaining the register in the format required by their supervisory authority.
3. Making the register available to the supervisory authority on request.
4. Updating the register when processing activities change (e.g., when new grants
   are issued or revoked).

Implementations SHOULD provide tooling (reports, exports, APIs) that facilitate the
operator's Art. 30 compliance, but such tooling is outside the scope of this
specification.

### 5.2 Legal Basis (Art. 6)

GDPR Art. 6 requires that the processing of personal data has a lawful basis.
The ARSIA Protocol enforces this requirement through the `compliance.legal_basis`
field in the message envelope.

**Normative requirement:** When `pii_classification` is `"personal"` or `"sensitive"`
on a SET operation, the `compliance.legal_basis` field in the message envelope that
carries the SET request MUST be set. For `"personal"` entries, the basis MUST be one
of the following values, corresponding to GDPR Art. 6(1) sub-paragraphs:

| Value                    | GDPR Article | Description                          |
|--------------------------|-------------|--------------------------------------|
| `"consent"`              | Art. 6(1)(a) | Data subject has given consent.      |
| `"contract"`             | Art. 6(1)(b) | Necessary for contract performance.  |
| `"legal_obligation"`     | Art. 6(1)(c) | Necessary for a legal obligation.    |
| `"vital_interests"`      | Art. 6(1)(d) | Necessary to protect vital interests.|
| `"public_task"`          | Art. 6(1)(e) | Necessary for a public interest task.|
| `"legitimate_interests"` | Art. 6(1)(f) | Necessary for legitimate interests.  |

For `"sensitive"` entries, the basis MUST be one of the Art. 9(2) grounds defined in
Core §4.3.6.8: `"explicit_consent"`, `"employment_social_security"`,
`"vital_interests_incapacity"`, `"legitimate_activities"`, `"manifestly_public"`,
`"legal_claims"`, `"substantial_public_interest"`, `"health_medicine"`,
`"public_health"`, `"archiving_research"`. An Art. 6(1) ground is insufficient for
special category data and MUST be rejected (Core §4.3.8, Rule 8).

**Enforcement:** Implementations MUST reject SET operations for entries with
`pii_classification` of `"personal"` or `"sensitive"` when `compliance.legal_basis` is missing from
the message envelope. The error response MUST use error code `"invalid_request"` with the
`missing_legal_basis` details of ARSIA-Core.md §4.3.8, Rule 2. The details MAY also carry
`pii_classification`; when present, it MUST be the `pii_classification` of the entry that
the SET declares. The authoritative human-readable explanation is carried in
`payload.error.description`, in English (ARSIA-Core.md §11.1). The details object does not
carry a `message` member; it MAY carry `localized_description` under that section:

<!-- example: arsia-message.schema.json#/$defs/error-details-missing-legal-basis -->
```json
{
  "missing_legal_basis": true,
  "pii_classification": "personal"
}
```

**Legal basis for pseudonymised data:** The `legal_basis` requirement applies to
entries with `pii_classification` of `"personal"` or `"sensitive"` (§3.1.2 —
sensitive entries require an Article 9(2) condition). Entries with
`pii_classification` of `"pseudonymised"` SHOULD include a legal basis but are not
required to. This reflects the reduced (but not eliminated) GDPR obligations for
pseudonymised data.

**Legal basis immutability:** The legal basis declared in the message envelope that
creates a state entry is recorded as part of the entry's compliance context. If the
legal basis for processing changes (e.g., a data subject withdraws consent), the
operator MUST either delete the entry or update it with a new SET that carries the
new legal basis.

### 5.3 Right to Erasure (Art. 17)

GDPR Art. 17 grants data subjects the right to obtain the erasure of personal data
concerning them without undue delay. The ARSIA PURGE operation (§3.2.2) is the
protocol-level mechanism for fulfilling this right.

#### 5.3.1 Erasure Procedure

The following procedure is normative for fulfilling a GDPR Art. 17 erasure request
through the ARSIA Protocol:

**Step 1: Request reception.** A data subject (or their representative) submits an
erasure request to the operator. The mechanism for receiving erasure requests is
outside the scope of this specification — it may be a web form, an email, a postal
letter, or any other channel the operator provides.

**Step 2: Identification.** The operator identifies all StateEntry objects that
contain the data subject's personal data. This may involve:

- Querying entries by `pii_classification` of `"personal"`.
- Searching entry values for identifiers associated with the data subject.
- Consulting the Art. 30 register to determine which processing activities involve
  the data subject's data.

The identification process is the operator's responsibility. ARSIA provides the QUERY
operation (§3.1.4) to facilitate this, but the operator must determine which entries
to purge.

**Step 3: Exception check.** The operator determines whether any exceptions under
GDPR Art. 17(3) apply. Exceptions include:

- (a) Exercise of the right of freedom of expression and information.
- (b) Compliance with a legal obligation.
- (c) Reasons of public interest in the area of public health.
- (d) Archiving purposes in the public interest, scientific or historical research,
  or statistical purposes.
- (e) Establishment, exercise, or defence of legal claims.

If an exception applies, the operator MAY decline the erasure request (in whole or
in part) and MUST inform the data subject of the grounds for refusal.

**Step 4: PURGE execution.** For each identified entry where no exception applies,
the operator issues a PURGE request (§3.2.2). The PURGE operation physically deletes
the entry's value from all storage, including the temporal store. When values of an
identified entry are still within retention, the PURGE carries a `retention_override`
that references the determination made under Step 3 and §5.3.2 (§3.2.2).

**Step 5: Backup propagation.** The implementation SHOULD complete purge propagation
to backup media within 30 days (RECOMMENDED). This timeline accounts for normal
backup rotation cycles. The operator MUST document the expected backup propagation
timeline and communicate it to the data subject if requested.

**Step 6: Confirmation.** The operator confirms the erasure to the data subject. The
operator may reference the PURGE audit events as evidence of erasure.

#### 5.3.2 Conflict: Erasure vs. Retention

GDPR Art. 17 erasure may conflict with retention obligations under other Union or
Member State law (for example MiFIR Art. 25(1) for the relevant data relating to orders
and transactions in financial instruments, §6.3). The ARSIA Protocol handles this
conflict as follows:

**Protocol position:** ARSIA provides the PURGE mechanism but does not adjudicate the
legal conflict. The operator MUST make the legal determination based on the specific
circumstances. When the operator determines that erasure proceeds while values are
still within retention, the PURGE carries a `retention_override` that identifies that
determination (§3.2.2); the protocol records the determination and does not verify
that it exists or that it is legally correct.

**Practical guidance (informative):**

1. **Art. 17(3)(b).** The right to erasure does not apply to the extent that
   processing is necessary for compliance with a legal obligation which requires
   processing by Union or Member State law to which the controller is subject. Whether
   a retention obligation meets that condition is assessed per record and per
   obligation; a profile retention floor does not by itself establish it.

2. **MiFIR and MiFID II.** MiFIR Art. 25(1) (the relevant data relating to all orders
   and all transactions in financial instruments, five years) and MiFID II Art. 16(7)
   (the records of telephone conversations and electronic communications it covers,
   five years and, where requested by the competent authority, up to seven years) may
   ground an Art. 17(3)(b) assessment for the records they cover. That argument is
   limited to those records: the MIFID-II profile floor (§6.3) extends retention to
   every record under the profile as an ARSIA choice and does not make every such
   record subject to those provisions. Other records may be subject to other legal
   retention obligations, assessed on their own terms.

3. **EU AI Act.** Art. 26(6) may likewise ground an Art. 17(3)(b) assessment for the
   logs it covers.

4. **Pseudonymisation.** Pseudonymisation reduces identifiability but does not by
   itself fulfil an erasure request or take the data outside the GDPR: personal data
   which have undergone pseudonymisation and could be attributed to a natural person
   by the use of additional information are information on an identifiable natural
   person (GDPR recital 26). An operator can weigh pseudonymisation as a
   risk-reduction measure within its determination; the protocol does not treat it as
   satisfying both obligations.

5. **When erasure proceeds within retention.** The PURGE is executed with a
   `retention_override` (§3.2.2). Its audit event records that erasure occurred, when,
   under which referenced determination, and until when the removed values were to be
   retained, and is retained for the retention of its own record (§7.3). It does not
   preserve the removed records and does not by itself satisfy a retention obligation
   that applied to them.

**Key design principle:** ARSIA provides the mechanism (PURGE for erasure, a recorded
retention override for erasure within retention, retention policies for regulatory
retention, audit events for accountability). The legal determination of which
obligation prevails in a specific case is the operator's responsibility.

### 5.4 Data Minimisation (Art. 5(1)(c))

GDPR Art. 5(1)(c) requires that personal data be "adequate, relevant and limited to
what is necessary in relation to the purposes for which they are processed." The ARSIA
State primitive supports data minimisation through the following mechanisms:

**Agent-level limits.** Implementations SHOULD enforce configurable limits per agent:

| Limit                        | RECOMMENDED default | Description                    |
|------------------------------|---------------------|--------------------------------|
| Maximum entry count          | 10,000              | Total state entries per agent. |
| Maximum total storage size   | 100 MiB             | Total value bytes per agent.   |
| Maximum personal data entries| 1,000               | Entries with `pii_classification` of `"personal"`. |

These limits are implementation-defined and SHOULD be configurable by the platform
operator. They are not protocol-level limits — the protocol does not enforce them
directly. However, implementations SHOULD apply them as safeguards against unbounded
data accumulation.

**Session state enforcement.** Session-scoped entries (§1.1) MUST expire when the
session ends. This is a structural data minimisation measure: data that is only needed
for a single interaction is automatically removed when the interaction completes.

**Expiry defaults.** Implementations SHOULD apply a default expiry to entries that do
not have an explicit `expires_at` or `retention`:

- Session scope: session duration (MUST).
- Agent scope: 90 days (RECOMMENDED).
- Shared scope: 90 days (RECOMMENDED).

These defaults ensure that forgotten data does not accumulate indefinitely. Agents
that need longer retention MUST explicitly set `expires_at` or `retention`.

> **Informative note — why State uses RECOMMENDED, not MUST, for the 90-day default.**
> State entries serve application-level purposes, so the data owner controls retention
> policy. By contrast, broker relay audit records (ARSIA-Routing.md §7.4) carry a
> mandatory 90-day minimum within a MUST-level storage block, because they prove routing
> compliance and carry regulatory weight. Compliance profiles can override both defaults
> via the `retention` field.

**Warnings.** Implementations SHOULD issue warnings (via ARSIA event messages or
operational logging) when an agent approaches its storage limits. The warning SHOULD
be issued when the agent reaches 80% of any configured limit.

### 5.5 Data Portability (Art. 20)

GDPR Art. 20 grants data subjects the right to receive their personal data in a
structured, commonly used, and machine-readable format. The ARSIA QUERY operation
(§3.1.4), combined with PII classification filtering, provides the mechanism for data
portability requests.

**Procedure (informative):**

1. The operator identifies entries containing the data subject's personal data (same
   identification process as §5.3.1, Step 2).
2. The operator uses QUERY with appropriate filters to extract the entries.
3. The StateEntry JSON format is itself a structured, machine-readable format. The
   operator exports the entries and provides them to the data subject.

ARSIA does not define a specific export format for portability — the StateEntry JSON
structure is the native format. Operators MAY transform entries into other formats
(CSV, XML, etc.) as required by their data subject access request procedures.

> **Informative note — JSON as Art. 20 format.** The StateEntry JSON structure is
> itself "structured, commonly used, and machine-readable" as required by
> Art. 20(1). The protocol therefore satisfies the portability format obligation
> natively — no additional export format is required at the protocol level.
> Operators may provide sector-specific formats (e.g., FHIR for healthcare,
> ISO 20022 for finance) as a convenience, but this is an application-layer concern.

### 5.6 Art. 9 Special Categories

State entries with `pii_classification` of `"sensitive"` carry special category data as
defined in GDPR Art. 9(1). The `pii_special_categories` array (§2.1.11) identifies which
specific categories of sensitive data the entry contains (e.g., `"health"`,
`"biometric"`, `"genetic"`).

The cross-object validation rule in Core §4.3.8, Rule 8 ensures that SET operations
for sensitive entries declare an Art. 9(2) legal basis in the compliance envelope.
Art. 6(1) grounds are insufficient for special category data — the SET is rejected if
an Art. 6(1) basis is provided.

Implementations creating GDPR Art. 30 records of processing activities (§5.1) SHOULD
include the `pii_special_categories` values in the "categories of personal data" field
of the record. This enables regulators to verify that the operator has identified and
documented the special categories of data being processed.

### 5.7 Breach Notification (Art. 33/34)

GDPR Art. 33 requires the controller to notify the competent supervisory authority
of a personal data breach without undue delay and, where feasible, not later than
72 hours after becoming aware of it. Art. 34 requires the controller to communicate
the breach to the affected data subjects when the breach is likely to result in a
high risk to their rights and freedoms. The ARSIA Protocol provides a structured
message format for breach notifications between agents within the ARSIA network.

**Payload type:** `arsiaprotocol.compliance/breach-notification`
**Intent:** `"event"` (fire-and-forget, one-way)
**Schema:** `arsia-breach-notification.schema.json`

The `notification_target` field acts as a discriminator:

- `"supervisory_authority"` — controller agent notifying a DPA liaison agent
  (Art. 33 notification).
- `"data_subject"` — controller agent notifying a data subject communication agent
  (Art. 34 notification).

**REQUIRED fields:** `notification_target`, `breach_id`, `nature_of_breach`,
`awareness_timestamp`, `dpo_contact`, `likely_consequences`, `measures_taken`. These
fields correspond to the minimum information required by both Art. 33(3) and
Art. 34(2): the nature of the breach (Art. 33(3)(a)), the name and contact details of
the data protection officer or other contact point (Art. 33(3)(b)), the likely
consequences (Art. 33(3)(c)) and the measures taken or proposed (Art. 33(3)(d)).
Art. 34(2) requires the communication to the data subject to contain at least the
information and measures referred to in points (b), (c) and (d) of Art. 33(3), so
`dpo_contact` is REQUIRED for both notification targets.

**SHOULD fields for supervisory authority notifications:** `categories_of_data`,
`categories_of_data_subjects`, `approximate_data_subject_count`,
`approximate_record_count`. These fields carry the detailed information that
Art. 33(3)(a) expects, where possible, in notifications to the supervisory authority.

**SHOULD fields for data subject notifications:** `remediation_advice`. Art. 34(2)
requires the controller to describe the measures taken and recommend steps the data
subject can take to protect themselves.

The `breach_id` field enables correlation of multiple notifications about the same
breach — for example, an initial notification followed by updates as more
information becomes available, per Art. 33(4).

> **Informative note — operational vs. protocol scope.** The 72-hour deadline
> (Art. 33(1)) is an operational obligation of the controller. The ARSIA Protocol
> carries the notification payload between agents; enforcement of the deadline is
> the controller's responsibility. The `awareness_timestamp` field provides the
> reference point from which the 72-hour window is measured.

---

## 6. Compliance Profiles

A compliance profile is a named set of default values for the compliance
sub-fields defined in ARSIA-Core.md §4.3.6, plus a list of regulatory
references that the profile addresses. Profiles are defined in
`arsia-compliance-profiles.json` and loaded by the receiving agent at startup
or on first reference. Profile defaults are applied per ARSIA-Core.md §4.3.7.

Profile members are defaults, substituted per message (ARSIA-Core.md §4.3.7), except
`retention_minimum`, which is a requirement (a floor). Requirements are composed per
ARSIA-Core.md §4.3.10.

### 6.1 GDPR-STANDARD (Default Baseline)

**Applied when:** No profile is explicitly declared in the `compliance` field, or when
`compliance.profile` is `"GDPR-STANDARD"`. This is the minimum compliance level. Every
ARSIA agent with a `compliance` field defaults to this profile.

**Defaults:**

| Field                     | Default Value     |
|---------------------------|-------------------|
| `audit_required`          | `false`           |
| `retention_minimum`       | `null`            |
| `retention_basis`         | `"technical_default"` |
| `human_oversight`         | `"not_required"`  |
| `explainability_required` | `false`           |
| `pii_involved`            | `false`           |
| `data_residency`          | `null`            |

When `retention_minimum` is `null`, audit record retention (if audit records are generated)
is governed by `expires_at` from the message envelope or by the platform's default
retention policy. A retention period of 90 days is RECOMMENDED as a platform default.

**Regulatory mapping:**

- **GDPR Art. 5** — Principles relating to processing of personal data (lawfulness,
  fairness, transparency, purpose limitation, data minimisation, accuracy, storage
  limitation, integrity and confidentiality, accountability). These principles apply to
  all processing of personal data, regardless of profile.
- **GDPR Art. 6** — Lawfulness of processing. The `legal_basis` field (§2.1.8)
  implements the requirement that processing must have a lawful basis.

When this profile is active and `pii_involved` is `true`:

- `legal_basis` MUST be set (enforced by §8.3, Rule 3).
- The operator SHOULD maintain GDPR Article 30 records of processing activities for all
  interactions involving personal data. The `ArsiaAuditRecord` (§7.1) provides the
  protocol-level component of this record; the operator must supplement it with
  controller-specific information (purpose of processing, categories of data subjects,
  categories of recipients).
- `audit_required` is always effectively `true`, even when the profile default is
  `false` or the sender explicitly sets it to `false`. The receiving agent overrides
  the value and logs a compliance warning (Core §4.3.8, Rule 7). This ensures GDPR
  Article 5(2) accountability: processing of personal data must produce evidence of
  compliance.

### 6.2 EU-AI-ACT-HIGH-RISK

**Applied when:** `compliance.profile` is `"EU-AI-ACT-HIGH-RISK"`. The profile is intended
for agents whose operators classify them as high-risk (ARSIA-Identity.md §1.2).

**Defaults:**

| Field                     | Default Value                    |
|---------------------------|----------------------------------|
| `audit_required`          | `true`                           |
| `retention_minimum`       | `"P6M"` (six calendar months)    |
| `retention_basis`         | `"regulatory"` — EU AI Act Art. 26(6) |
| `human_oversight`         | `"required_before_execution"`    |
| `explainability_required` | `true`                           |
| `pii_involved`            | `false`                          |
| `data_residency`          | `null`                           |
| `clock_skew_seconds`      | `120`                            |

The `data_residency` default is `null` because the EU AI Act does not mandate data
residency. However, `"EU"` is RECOMMENDED for agents deployed by EU-based operators, as
it ensures audit records remain accessible to national supervisory authorities.

Chapter III, Sections 2 and 3 of the EU AI Act (including Articles 12, 13, 14, 17, 19
and 26) apply from 2 December 2027 for Annex III systems and from 2 August 2028 for
Annex I systems (Article 113(c), as amended by Regulation (EU) 2026/1744). Until then,
this profile's controls are ARSIA technical choices anticipating those obligations.

**Regulatory mapping:**

**EU AI Act Art. 13 — Transparency and provision of information to deployers.**
`explainability_required` defaults to `true`. Every response to a message under this
profile MUST include a `payload.explanation` object with `reasoning`, `confidence`, and
`inputs_used` fields as defined in ARSIA-Actions.md §5.2. ARSIA-Actions.md §5.1 states
which response that is when an action is acknowledged before it ends. This implements
the requirement that high-risk AI systems be "designed and developed in such a way as to
ensure that their operation is sufficiently transparent to enable deployers to interpret
the system's output and use it appropriately."

**EU AI Act Art. 14 — Human oversight.** `human_oversight` defaults to
`"required_before_execution"`. The default can be replaced per message, never by
`"not_required"` for a high-risk request (ARSIA-Core.md §4.3.10.3). When the effective
oversight set of a request includes `"required_before_execution"`
(ARSIA-Core.md §4.3.10), the `pending_approval` / `approval_decision` flow defined in
ARSIA-Actions.md §3 applies and the action MUST NOT execute until a human approves it
through an agent with the `arsiaprotocol.oversight.approve` capability.
Pre-execution approval is this profile's default for implementing human oversight; it
is not a literal requirement of Article 14. Article 14
requires oversight measures that "shall be commensurate with the risks, level of
autonomy and context of use of the high-risk AI system" (Article 14(3)), and that enable
the natural persons to whom human oversight is assigned, as appropriate and
proportionate, "to decide, in any particular situation, not to use the high-risk AI
system or to otherwise disregard, override or reverse the output of the high-risk AI
system" (Article 14(4)(d)). The pre-execution approval flow is the way this profile
provides that capability.

**EU AI Act Art. 17 — Quality management system.** `audit_required` defaults to `true`.
Every action under this profile generates an `ArsiaAuditRecord` (§7.1). The audit trail
serves as a record-keeping component of the quality management system required by
Article 17, whose point (1)(k) covers "systems and procedures for record-keeping of all
relevant documentation and information".

**EU AI Act Art. 12 — Record-keeping.** The ARSIA audit trail (§7) provides automatic
event logging that can support the record-keeping capability required by Article 12(1);
whether a system meets Article 12 is determined for that system, not by the protocol.
Article 12(1) requires that high-risk AI systems be designed with automatic event
logging, and the `ArsiaAuditRecord` structure is the protocol's means for it.
Article 12 complements Article 17 (quality management): Article 17 mandates the
quality management system, while Article 12(1) requires that high-risk AI systems
"technically allow for the automatic recording of events (logs) over the lifetime of the
system". Providers keep those logs under Article 19(1).

**EU AI Act Art. 26(6) — Deployer logging obligations.** `retention_minimum` is
`"P6M"` — six **calendar** months, computed per ARSIA-Core.md §4.3.6.4.1 (not a fixed
180 days: six calendar months can span up to 184 days). This floor matches the minimum
period of Article 26(6); it does not by itself establish that a deployer meets
Article 26(6), which also depends on the logs under its control and on the system's
intended purpose. Article 26(6) reads:
"deployers of high-risk AI systems shall keep the logs automatically generated by that
high-risk AI system to the extent such logs are under their control, for a period
appropriate to the intended purpose of the high-risk AI system, of at least six months."

**EU AI Act Annex III — List of high-risk AI systems.** The profile is intended for
agents whose operators classify them as high-risk (ARSIA-Identity.md §1.2);
classification under Article 6 and Annex III is the provider's determination, recorded
but not verified by the protocol. A high-risk agent need not declare this profile: the
high-risk requirement set applies whatever profile it declares
(ARSIA-Core.md §4.3.10.3). A receiving agent that receives this profile from an agent
not classified as high-risk SHOULD log a compliance warning.

> **Note on `pii_involved` default.** The default is `false` because the EU AI Act does
> not universally require personal data processing. However, many Annex III categories
> inherently involve personal data (biometric identification, employment,
> creditworthiness assessment, access to public services). Operators deploying agents in
> these categories SHOULD set `pii_involved` to `true` per-message and provide an
> appropriate `legal_basis`. The `false` default avoids imposing GDPR obligations on
> high-risk AI applications that do not process personal data (e.g., industrial safety
> systems, environmental monitoring).

### 6.3 MIFID-II

**Applied when:** `compliance.profile` is `"MIFID-II"`. For agent-assisted financial
services subject to the Markets in Financial Instruments Directive.

**Defaults:**

| Field                     | Default Value                    |
|---------------------------|----------------------------------|
| `audit_required`          | `true`                           |
| `retention_minimum`       | `"P1827D"`                       |
| `retention_basis`         | `"profile_floor"` — MiFIR Art. 25(1) and MiFID II Art. 16(7) for the records they cover; extended to every record of the profile (ARSIA choice) |
| `human_oversight`         | `"required_before_execution"`    |
| `explainability_required` | `true`                           |
| `pii_involved`            | `true`                           |
| `legal_basis`             | `"contract"`                     |
| `data_residency`          | `"EU"`                           |
| `clock_skew_seconds`      | `60`                             |

**Regulatory mapping:**

**Retention — profile floor `"P1827D"`.** The MIFID-II `retention_minimum` is a
profile floor (`retention_basis: "profile_floor"`), not the transcription of a single
legal period. Its grounding is:

- **MiFIR (Regulation (EU) No 600/2014) Art. 25(1):** investment firms keep at the
  disposal of the competent authority, for five years, the relevant data relating to
  all orders and all transactions in financial instruments which they have carried
  out, whether on own account or on behalf of a client.
- **MiFID II Art. 16(7):** the records of telephone conversations and electronic
  communications covered by that provision are kept for five years and, where
  requested by the competent authority, for up to seven years.
- **ARSIA choice:** the profile applies the floor to every record under the profile —
  state entries, audit records and the records of ARSIA-Assets.md §6.1, including
  records that neither provision covers — anchored at the record's creation
  (ARSIA-Core.md §4.3.6.4.1). MiFIR Art. 25(1) states no anchor.
- **Value:** `P1827D` is a fixed day count. Under the calendar arithmetic of
  ARSIA-Core.md §4.3.6.4.1 it is never shorter than `P5Y` from the same anchor and
  exceeds it by zero to two days (over the 146,097 anchors of a 400-year Gregorian
  cycle: 0 days for 34,310, 1 day for 108,499, 2 days for 3,288). It is a profile
  policy, neither an exact conversion of "five years" nor a statement of legal
  sufficiency: scope, anchor and any longer period that applies to a record (the
  seven years of Art. 16(7) on request, a national requirement) remain to be assessed
  (ARSIA-Assets.md §6.1.2).

Commission Delegated Regulation (EU) 2017/565 Art. 72 governs how the records required
by Article 16(6) of Directive 2014/65/EU are retained — in a medium that allows the
competent authority to access them readily and to reconstitute each key stage of the
processing of each transaction, with corrections and prior contents ascertainable and
without manipulation — and, with Annex I, the minimum list of records to be kept. It
sets no retention period and is not a source of the floor.

**DORA Art. 17 — ICT-related incident management.** Infrastructure failures during
financial operations generate incident events as defined in ARSIA-Assets.md §6.2.
The ARSIA audit trail captures these events; the operator's incident management process
consumes them for DORA Article 17 compliance.

**DORA Art. 19 — Reporting of major ICT-related incidents.** Major incidents MUST be
reported to competent authorities. ARSIA generates the structured incident event
(ARSIA-Assets.md §6.2.2); the reporting obligation falls on the operator. ARSIA
provides the data — it does not perform the regulatory submission.

**PSD2 Art. 97 — Strong customer authentication.** Under PSD2 Art. 97(1), strong
customer authentication (SCA) is applied by the payment service provider to the payer,
using two or more independent elements categorised as knowledge, possession and
inherence (Art. 4(30)). The human oversight flow is not SCA and does not satisfy it:
when the effective oversight set includes `"required_before_execution"`, it adds an
operator-side human approval before execution, alongside the SCA that the payment
service provider applies. ARSIA-Assets.md
§6.3 describes how the protocol's technical controls can serve as SCA elements in an
operator's PSD2 design; whether they satisfy SCA in a given deployment is the payment
service provider's legal determination.

**GDPR Art. 6(1)(b) — Contractual basis.** `legal_basis` defaults to `"contract"`
because financial services processing is typically necessary for the performance of a
contract between the financial institution and its client.

**MIFID-II profile interaction with ARSIA-Assets.md:** When this profile is active, all
`AssetTransferRequest` messages (ARSIA-Assets.md §3.1) MUST generate MiFID II audit
records per ARSIA-Assets.md §6.1. The audit record MUST contain the members that
ARSIA-Assets.md §6.1.1 requires for its stage.

### 6.4 PAC-AGRICULTURE

**Applied when:** `compliance.profile` is `"PAC-AGRICULTURE"`. For agents operating
under the EU Common Agricultural Policy — subsidy management, paying agency interactions,
and conditionality verification.

**Defaults:**

| Field                     | Default Value                |
|---------------------------|------------------------------|
| `audit_required`          | `true`                       |
| `retention_minimum`       | `"P1096D"`                   |
| `retention_basis`         | `"regulatory"` — EU 2021/2116 Art. 51; EU 2022/128 Art. 34 |
| `human_oversight`         | `"required_post_execution"`  |
| `explainability_required` | `true`                       |
| `pii_involved`            | `false`                      |
| `data_residency`          | `"EU"`                       |

**Regulatory mapping:**

**EU 2021/2116 Art. 51 and Implementing Regulation (EU) 2022/128 Art. 34 —
Conservation of supporting documents.** Paying agencies keep the supporting documents
relating to payments and checks at the Commission's disposal (Art. 51); the storage
periods are set by Implementing Regulation (EU) 2022/128 Art. 34: at least 3 years
following the year in which the Commission clears the accounts (EAGF), at least
3 years following the year of final payment (EAFRD), and, in cases of irregularity,
at least 3 years following the year of full recovery. This is the basis for the
`retention_minimum` value. Note that these statutory clocks are event-anchored
(clearance, final payment, recovery), not anchored to record creation: `P1096D`
counted from record creation is a conservative approximation, and operators may need
to retain records longer when the anchoring events occur later (statement subject to
legal review). The value 1096 accounts for the worst case of one leap year within any
three consecutive calendar years, ensuring the retention floor is never shorter than
three calendar years.

**EU 2021/2116 Arts. 8-9 — Accreditation of paying agencies.** `audit_required`
defaults to `true`. The audit trail serves as evidence for paying agency accreditation.
The competent authority issues, reviews and withdraws the accreditation of paying
agencies (Art. 8(1)(a)), and Member States accredit as paying agencies only departments
or bodies whose administrative organisation and system of internal control provide
sufficient guarantees that payments are legal, regular and properly accounted for
(Art. 9(2)) — the
`ArsiaAuditRecord` (§7.1) provides the protocol-level component of this evidence.

**Explainability — profile choice.** `explainability_required` defaults to `true` as
this profile's technical choice. Regulation (EU) 2021/2116 Art. 54 (annual performance
clearance), previously given as the basis for this default, was deleted by Regulation
(EU) 2025/2649, Art. 2, point (10), in respect of agricultural financial year 2025 and
all subsequent agricultural financial years (Art. 4); no other legal basis is asserted
for this default. Agent actions that affect subsidy calculations or eligibility
determinations MUST produce explanations.

**EU 2021/2116 Art. 59 — Protection of EU financial interests.** Member states must
take all necessary measures to protect the financial interests of the Union. The
combination of `audit_required: true`, the 3-year retention floor, and mandatory
explainability implements this obligation at the protocol level.

**Human oversight — `"required_post_execution"`.** CAP operations (subsidy calculations,
payment processing, eligibility checks) execute and are then audited post-hoc by paying
agencies and certification bodies. Pre-execution approval is not mandated at the
individual transaction level; the oversight model is ex-post verification, consistent
with the CAP assurance framework. Under this default, an executing agent opens a
post-execution review whose deadline is its announced `post_execution_review_period`
(ARSIA-Actions.md §2.1, §3.9); an agent with no such period rejects the request before
executing it.

**Data residency — `"EU"`.** The Common Agricultural Policy is EU-internal. All CAP
data — subsidy calculations, eligibility records, payment data — must be processed and
stored within the EU.

**PII — `false` as default.** CAP primarily deals with farm data, subsidy amounts, and
compliance records. When farmer personal data is involved, the sender SHOULD set
`pii_involved` to `true` per-message and provide an appropriate `legal_basis`.

> **Note on EU 2021/2115 (CAP Strategic Plans).** The conditionality framework
> referenced by EU 2021/2116 is defined in EU Regulation 2021/2115, which establishes
> the strategic plan requirements and conditionality rules that paying agencies must
> verify.

### 6.5 EU-AI-ACT-LIMITED-RISK

**Applied when:** `compliance.profile` is `"EU-AI-ACT-LIMITED-RISK"`. For agents
classified as limited-risk AI systems under EU AI Act Art. 50.

**Defaults:**

| Field                     | Default Value     |
|---------------------------|-------------------|
| `audit_required`          | `true`            |
| `retention_minimum`       | `"P90D"`          |
| `retention_basis`         | `"conservative_policy"` — EU AI Act Art. 50 prescribes no period |
| `human_oversight`         | `"not_required"`  |
| `explainability_required` | `true`            |
| `pii_involved`            | `false`           |
| `data_residency`          | `null`            |

**Regulatory mapping:**

**EU AI Act Art. 50(1) — Chatbot disclosure.** Providers of AI systems intended to
interact directly with natural persons must ensure that the AI system is designed and
developed in such a way that the natural person is informed that they are interacting
with an AI system. This is the core transparency obligation for limited-risk systems.

**EU AI Act Art. 50(2) — Synthetic content marking.** Providers of AI systems that
generate synthetic audio, image, video, or text content must ensure that the outputs
are marked in a machine-readable format and are detectable as artificially generated or
manipulated.

**EU AI Act Art. 50(3) — Emotion recognition and biometric categorisation disclosure.**
Deployers of emotion recognition systems or biometric categorisation systems must
inform the natural persons exposed thereto of the operation of the system.

**EU AI Act Art. 50(4) — Deepfake disclosure.** Deployers of AI systems that generate
or manipulate image, audio, or video content constituting a deep fake must disclose that
the content has been artificially generated or manipulated.

**Explainability — `true`.** The core Art. 50 obligation IS transparency. Every
response under this profile MUST include a `payload.explanation` object with
`reasoning`, `confidence`, and `inputs_used` fields as defined in ARSIA-Actions.md
§5.2. ARSIA-Actions.md §5.1 states which response that is when an action is
acknowledged before it ends. For Art. 50 systems, the explanation serves as both the
transparency mechanism and the compliance evidence.

**Human oversight — `"not_required"`.** Art. 50 imposes transparency obligations, not
human oversight requirements. Unlike high-risk systems (Art. 14), limited-risk systems
do not require human-in-the-loop or human-on-the-loop mechanisms.

**Audit — `true`.** Evidence of compliance with transparency obligations must be
retained. The audit trail answers: did the system disclose its AI nature? Did it mark
synthetic content? The `ArsiaAuditRecord` (§7.1) captures this evidence.

**Retention — 90 days.** Art. 50 does not prescribe a retention period. 90 days covers
a reasonable compliance verification period and aligns with the GDPR-STANDARD
recommendation for general-purpose retention.

### 6.6 DSA-VLOP

**Applied when:** `compliance.profile` is `"DSA-VLOP"`. For agents operating as or on
behalf of Very Large Online Platforms under the Digital Services Act (EU 2022/2065).

**Defaults:**

| Field                     | Default Value          |
|---------------------------|------------------------|
| `audit_required`          | `true`                 |
| `retention_minimum`       | `"P1096D"`             |
| `retention_basis`         | `"profile_floor"` — derived from DSA Art. 34(3) document retention (statement subject to legal review) |
| `human_oversight`         | `"required_within_24h"`|
| `explainability_required` | `true`                 |
| `pii_involved`            | `true`                 |
| `legal_basis`             | `"legal_obligation"`   |
| `data_residency`          | `null`                 |

**Regulatory mapping:**

**DSA Art. 34 — Risk assessment.** VLOPs must identify, analyse, and assess systemic
risks stemming from the design, functioning, and use of their services at least once a
year. Agent actions that affect content moderation, recommendation, or advertising
systems MUST produce audit records that feed into the annual risk assessment.
Art. 34(3) requires providers to preserve the supporting documents of the risk
assessments for at least three years after their performance; this is the basis for
`retention_minimum` (see below).

**DSA Art. 35 — Mitigation of risks.** VLOPs must put in place reasonable,
proportionate, and effective mitigation measures tailored to the systemic risks
identified under Art. 34. The audit trail provides evidence that mitigation measures
were implemented and effective.

**DSA Art. 37 — Independent audit.** VLOPs must be subject to an independent audit at
least once a year to assess compliance with Chapter III obligations. Art. 37 imposes
no retention period; `retention_minimum` is `"P1096D"` (3 years, worst case including
a leap day — consistent with the 1827/1096 doctrine), derived from the Art. 34(3)
document-retention rule. Audit records kept under that floor remain available across
consecutive annual audit cycles, enabling cross-reference between risk assessments and
verification that mitigation measures from the prior audit were implemented. Mapping
the profile floor to Art. 34(3), which covers the supporting documents of risk
assessments, is a statement subject to legal review.

**DSA Art. 38 — Recommender system transparency.** VLOPs must offer at least one
option for each recommender system that is not based on profiling. `explainability_required`
defaults to `true` — agent actions involving recommendation must explain the basis of
the recommendation.

**DSA Art. 42 — Transparency reporting.** VLOPs must publish transparency reports at
least every six months. The audit trail provides the data for these reports.

**DSA Art. 15 — Transparency reporting (all providers).** Basic transparency reporting
obligations apply to all intermediary service providers and are strengthened for VLOPs.

**DSA Art. 40 — Data access for researchers.** VLOPs must provide vetted researchers
access to data for the purpose of conducting research on systemic risks. The audit trail
and state entries may be subject to researcher access requests.

**Human oversight — `"required_within_24h"`.** Content moderation decisions require
timely human review. Art. 17 requires a statement of reasons for every content
moderation decision, and Art. 20 requires an internal complaint-handling system —
both imply human involvement within a reasonable timeframe. Under this default, each
executed action opens a post-execution review due 24 hours after execution
(ARSIA-Actions.md §3.9).

**PII — `true`.** VLOPs inherently process user personal data. Content moderation,
advertising, and recommendation all involve personal data processing.

**Legal basis — `"legal_obligation"`.** DSA compliance is a legal obligation under
EU law. Processing of personal data in the course of DSA compliance falls under
GDPR Art. 6(1)(c).

**Data residency — `null`.** The DSA does not mandate EU-only data storage.
GDPR data residency requirements apply separately and should be set per-message
when applicable.

### 6.7 DORA

**Applied when:** `compliance.profile` is `"DORA"`. For agents operating within ICT
incident management workflows for financial entities subject to the Digital Operational
Resilience Act (EU 2022/2554).

**Defaults:**

| Field                     | Default Value          |
|---------------------------|------------------------|
| `audit_required`          | `true`                 |
| `retention_minimum`       | `"P1827D"`             |
| `retention_basis`         | `"conservative_policy"` — DORA Art. 6(5) does not establish a retention period for the records covered by the profile |
| `human_oversight`         | `"required_within_24h"`|
| `explainability_required` | `false`                |
| `pii_involved`            | `false`                |
| `data_residency`          | `"EU"`                 |
| `clock_skew_seconds`      | `60`                   |

**Regulatory mapping:**

**DORA Art. 5 — ICT risk management governance.** The management body of the financial
entity must define, approve, oversee, and be accountable for the implementation of the
ICT risk management framework. `audit_required` defaults to `true` — all ICT incident
management actions produce audit records for governance review.

**DORA Art. 6 — ICT risk management framework.** Financial entities must establish and
maintain an ICT risk management framework. Art. 6(5) requires the framework to be
documented and reviewed at least once a year (periodically in the case of
microenterprises), upon the occurrence of major ICT-related incidents, and following
supervisory instructions or conclusions derived from digital operational resilience
testing or audit processes, and to be continuously improved on the basis of lessons
derived from implementation and monitoring.

**DORA Art. 11 — Response and recovery.** Financial entities must put in place an ICT
business continuity policy and ICT response and recovery plans. Agent actions within
incident response workflows feed into this obligation.

**DORA Art. 17 — ICT-related incident management process.** Financial entities must
define, establish, and implement an ICT-related incident management process to detect,
manage, and notify ICT-related incidents. The ARSIA audit trail captures the
protocol-level component of this process.

**DORA Art. 18 — Classification of ICT-related incidents.** Financial entities must
classify ICT-related incidents based on specified criteria including duration, number
of users affected, and data losses. The `ArsiaAuditRecord` (§7.1) captures the
classification metadata.

**DORA Art. 19 — Reporting of major ICT-related incidents.** Art. 19(4) requires an
initial notification and intermediate and final reports within the time limits laid
down under Art. 20. Commission Delegated Regulation (EU) 2025/301, Art. 5(1)(a), sets
the limit for the initial notification: as early as possible, but in any case within
four hours from the classification of the incident as major and no later than 24 hours
from the moment the financial entity became aware of it. ARSIA generates structured
incident events; the reporting obligation falls on the operator.

**DORA Art. 28 — General principles for third-party ICT risk.** Financial entities must
manage ICT third-party risk as an integral component of their ICT risk management
framework. Agent interactions with third-party services produce audit records for the
third-party risk register.

**Retention — conservative policy `"P1827D"`.** The DORA `retention_minimum` is a
conservative policy of the profile (`retention_basis: "conservative_policy"`), not the
transcription of a legal period. Art. 6(5) does not establish a retention period for
the records covered by the profile. P1827D is a technical policy defined by ARSIA. The
catalog's `retention_reference` (`"DORA:6(5)"`) names the review obligation the policy
is chosen against, not a source of the period.

- **Motivation (ARSIA choice):** five annual reviews of the ICT risk management
  framework. It is a chosen motivation, not a legal obligation and not a guarantee that
  every review the regulation requires is covered: reviews also follow major
  ICT-related incidents and supervisory findings, and microenterprises review
  periodically.
- **Value:** `P1827D` is a fixed day count. Under the calendar arithmetic of
  ARSIA-Core.md §4.3.6.4.1 it is never shorter than `P5Y` from the same anchor and
  exceeds it by zero to two days (§6.3). That margin is arithmetic; it does not show
  that five years are necessary or appropriate for any record.
- **Not automatically more appropriate:** Commission Delegated Regulation (EU)
  2024/1774 requires financial entities to set the retention period of logs taking into
  account the business and information security objectives, the reason for recording
  the event in the logs and the results of the ICT risk assessment (Art. 12(2)(a) and
  the final subparagraph of Art. 12(2)), and to retain evidence relating to ICT-related
  incidents for no longer than necessary for the purposes for which the data are
  collected, commensurate with the criticality of the affected functions and assets and
  with any applicable retention requirement under Union law (Art. 22(d)). A longer
  retention is therefore not by itself more appropriate. Where those requirements, or
  the GDPR storage-limitation principle, lead to a shorter period for a record, the
  profile floor can be longer than they allow; the operator assesses this before
  adopting the profile (§5.3).

**Human oversight — `"required_within_24h"`.** Delegated Regulation (EU) 2025/301,
Art. 5(1)(a), requires the initial notification of a major incident within four hours
of its classification as major and no later than 24 hours from awareness, implying
rapid human involvement. Under this default, each executed action opens a
post-execution review due 24 hours after execution (ARSIA-Actions.md §3.9). The review
deadline is an ARSIA control: the notification periods of Delegated Regulation (EU)
2025/301 Art. 5 run independently and never wait for it.

**Explainability — `false`.** DORA is about operational resilience, not AI transparency.
ICT incident records require completeness and accuracy, not explainability in the
AI Act sense.

**PII — `false` as default.** ICT incident records may or may not contain personal
data. When an incident involves personal data (e.g., a data breach), the sender SHOULD
set `pii_involved` to `true` per-message and provide an appropriate `legal_basis`.

**Clock skew — 60 seconds.** The four-hour initial notification limit (Delegated
Regulation (EU) 2025/301, Art. 5(1)(a)) demands clock
precision in incident timestamping. This matches the MIFID-II profile's
`clock_skew_seconds` value, reflecting the shared financial sector requirement for
temporal accuracy.

**Data residency — `"EU"`.** DORA applies to EU financial entities. ICT incident
records must be processed and stored within the EU.

---

## 7. Audit Trail

The audit trail is the backbone of ARSIA compliance. Every compliance-relevant event
produces an `ArsiaAuditRecord` — a structured, immutable, queryable record that links
the event to the originating message, the participating agents, the compliance profile,
and the human oversight status. The audit trail enables regulators, auditors, and
operators to reconstruct the full lifecycle of any regulated interaction.

> **Transport Independence.** Audit record generation applies to all
> ARSIA messages regardless of the underlying transport mechanism
> (HTTP, WebSocket, or any future transport). The audit layer operates
> on the ARSIA envelope, not on the transport frame. See ARSIA-Core.md
> §8.2 for transport-specific semantics.

### 7.1 ArsiaAuditRecord Structure

The `ArsiaAuditRecord` is a JSON object with the following fields. All fields are
REQUIRED unless marked OPTIONAL.

#### `record_id`

- **Type:** string (UUID v4)
- **REQUIRED.**
- **Description:** Unique identifier for this audit record. Generated by the agent that
  creates the record.

#### `message_id`

- **Type:** string (UUID v4)
- **REQUIRED.**
- **Description:** The `id` field of the ARSIA message that this record documents.
  Links the audit record to the originating message.

#### `event_type`

- **Type:** string
- **Enum:** `"request"`, `"response"`, `"event"`, `"error"`, `"pending_approval"`,
  `"approval_decision"`, `"approval_expired"`, `"state_set"`, `"state_delete"`,
  `"state_grant"`, `"state_revoke"`, `"state_purge"`, `"asset_transfer"`,
  `"broker_relay"`, `"key_rotation"`, `"rollback"`, `"ict_incident"`,
  `"compliance_warning"`, `"review_pending"`, `"review_decision"`,
  `"review_overdue"`, `"review_escalation"`, `"decision_rejected"`
- **REQUIRED.**
- **Description:** The type of event being audited. Values correspond to protocol
  operations:

  `"request"` — An inbound request message was processed.
  `"response"` — A response message was generated.
  `"event"` — An event intent message (unidirectional notification, e.g. consent withdrawal, breach alert). No response expected.
  `"error"` — An error occurred during processing.
  `"pending_approval"` — An action was held for human oversight.
  `"approval_decision"` — A human oversight decision was made.
  `"approval_expired"` — An approval deadline expired without a decision (ARSIA-Actions.md §3.4).
  `"state_set"` — A state entry was created or modified (§3.1.2).
  `"state_delete"` — A state entry was logically deleted (§3.1.3). A DELETE that
  finds no live entry deletes none and has no such record (§3.5).
  `"state_grant"` — Access was granted to a state entry (§3.3.1).
  `"state_revoke"` — Access was revoked from a state entry (§3.3.2).
  `"state_purge"` — A state entry was purged under GDPR Art. 17 (§3.2).
  `"asset_transfer"` — An asset transfer was processed (ARSIA-Assets.md §3).
  `"broker_relay"` — A message was relayed by a Compliance Broker
  (ARSIA-Routing.md §7.4).
  `"key_rotation"` — A key rotation or revocation occurred
  (ARSIA-Identity.md §2.4, §2.5).
  `"rollback"` — An action was rolled back (ARSIA-Actions.md §4.2).
  `"ict_incident"` — A DORA incident was recorded (ARSIA-Assets.md §6.2.3).
  `"compliance_warning"` — A compliance warning was logged, e.g. an overridden
  `audit_required` on a message with `pii_involved: true` (ARSIA-Core.md §4.3.8,
  Rule 7), or a failed escalation of an overdue review (ARSIA-Actions.md §3.9.4).
  `"review_pending"` — A post-execution review was opened (ARSIA-Actions.md §3.9).
  `"review_decision"` — A post-execution review decision was recorded
  (ARSIA-Actions.md §3.9).
  `"review_overdue"` — A post-execution review obligation reached its deadline without
  a decision (ARSIA-Actions.md §3.9.4).
  `"review_escalation"` — The result of escalating an overdue review obligation
  (ARSIA-Actions.md §3.9.4).
  `"decision_rejected"` — A received `approval_decision` or post-execution review
  decision was rejected and not admitted to its flow (ARSIA-Actions.md §3.4, §3.9.3).

#### `from_agent`

- **Type:** string (agent-id)
- **REQUIRED.**
- **Description:** The agent-id of the message sender.

#### `to_agent`

- **Type:** string (agent-id)
- **REQUIRED.**
- **Description:** The agent-id of the message recipient.

#### `intent`

- **Type:** string
- **REQUIRED.**
- **Description:** The `intent` field from the originating message (ARSIA-Core.md §4.1).

#### `payload_type`

- **Type:** string
- **REQUIRED.**
- **Description:** The `payload.type` field from the originating message. On an
  `asset_transfer` record it identifies the operation the record documents (see the
  extension table).

#### `payload_hash`

- **Type:** string
- **REQUIRED.**
- **Description:** SHA-256 hash of the payload from the originating message. When
  `security.encrypted` is `false` or absent, this is `SHA-256(RFC8785(payload))` —
  the hash of the RFC 8785 canonicalized payload JSON object. When
  `security.encrypted` is `true`, this is `SHA-256(UTF-8(payload))` — the hash of
  the JWE Compact Serialization string as it appears in the envelope. The audit
  trail stores the hash, not the raw payload. Where a specification requires the
  payload itself to be kept, it says so (ARSIA-Assets.md §6.1.5, ARSIA-Actions.md
  §5.3). Any party with access to the message can verify integrity without decryption
  keys. See ARSIA-Core.md §5.3.1.

#### `plaintext_hash`

- **Type:** string (64-char lowercase hex)
- **OPTIONAL.** Present ONLY when the originating message has `security.encrypted`
  set to `true`. MUST NOT be present when `security.encrypted` is `false` or absent.
  ARSIA-Assets.md §6.1.5 makes it REQUIRED of the `asset_transfer` records of an
  encrypted AssetTransferRequest or AssetTransferReversal, from the adoption of that
  section and with the exception that it states for a message accepted earlier.
  ARSIA-Actions.md §5.3 makes it REQUIRED, on the same terms, of the records of an
  encrypted message in which an executing agent gives an explanation: the
  `pending_approval` and `response` records, and the `approval_expired` record that
  documents such a `pending_approval`. Each of the two requirements is of the agents
  that implement its section (ARSIA-Core.md §12.3). Where neither applies, the member
  stays OPTIONAL in the record of an encrypted message, and is never present in
  another. A record does not state whether its message was encrypted: the schema
  verifies the form of the member, and these rules are verified with the message.
- **Description:** SHA-256 hash of the RFC 8785 canonicalized plaintext payload JSON
  object. Computed by the sender before encryption and by the recipient after
  decryption. Matching `plaintext_hash` values in the audit records of both parties
  show that both recorded the same plaintext. They do not show, by themselves, what
  was transmitted or received, and diverging values do not establish which record is
  authentic: ARSIA-Core.md §5.3.1 states what these hashes establish.

#### `compliance_profile_declared`

- **Type:** string or null
- **REQUIRED.**
- **Description:** The compliance profile name **as declared** in the message's
  `compliance.profile` field. `null` when the message carried a `compliance` field
  without a `profile`, and the string `"none"` when the message had no `compliance`
  field at all. This field records what the sender claimed, before any resolution.

#### `compliance_profile_resolved`

- **Type:** string
- **REQUIRED.**
- **Description:** The compliance profile name **actually applied** after the
  precedence chain of ARSIA-Core.md §4.3.7: the declared profile when known; the
  `GDPR-STANDARD` default when the message carried a `compliance` field without a
  `profile` or with an unknown profile name in non-strict mode; and `"none"` when
  the message had no `compliance` field and no profile-derived obligations were
  applied. Together with `compliance_profile_declared`, this allows the audit trail
  to prove which obligation set was actually enforced, and to expose any divergence
  between declaration and application.

#### `declared_retention`

- **Type:** string (ISO 8601 calendar duration per ARSIA-Core.md §4.3.6.4) or null
- **REQUIRED.**
- **Description:** The `retention` value declared in the message's `compliance`
  field, or `null` if none was declared.

#### `effective_retention`

- **Type:** string (ISO 8601 calendar duration per ARSIA-Core.md §4.3.6.4)
- **REQUIRED** when any retention obligation applies; `null` otherwise.
- **Description:** The retention actually applied to this record after resolution
  (declared value if valid, otherwise the profile's `retention_minimum`). Because
  below-minimum declarations are rejected (ARSIA-Core.md §4.3.8 Rule 4), a
  non-null `effective_retention` satisfies
  `retention_anchor + effective_retention >= retention_anchor + retention_minimum`
  from the anchor of the instant at which the request was resolved. A record of the
  same request that is written later keeps the resolved value, and meets the minimum
  from its own anchor through `retained_until` (below).

#### `retention_anchor`

- **Type:** string (RFC 3339 with millisecond precision and UTC timezone designator)
- **REQUIRED** when `effective_retention` is non-null.
- **Description:** The instant from which retention is measured for this record —
  the record's own creation instant (`processed_at`), per ARSIA-Core.md §4.3.6.4.1.

#### `retention_source`

- **Type:** string
- **Enum:** `"per-message"`, `"profile-minimum"`, `"platform-default"`, `"none"`
- **REQUIRED.**
- **Description:** How `effective_retention` was resolved: `"per-message"` when the
  declared value was applied; `"profile-minimum"` when the field was absent and the
  profile's `retention_minimum` was applied; `"platform-default"` when no profile
  retention applied and a platform policy governs; `"none"` when no retention
  obligation applies.

When a record carries `obligation_resolution`, its retention fields are derived from
that resolution (ARSIA-Core.md §4.3.10.7) and MUST NOT diverge from it:

- `declared_retention` is the declared value of the `retention` axis, or `null` when
  it was omitted — including a declaration that was rejected;
- when the `retention` axis is `resolved`, `effective_retention` and
  `retention_anchor` are its result, and `retention_source` follows its fill source:
  `"per-message"` (message), `"profile-minimum"` (the floor applied without a
  declaration), `"platform-default"` (§7.3) or `"none"` (axis with no value);
- a record that the agent writes for a request after the instant at which it resolved
  it — the record of a later stage of a transfer, or of the timeout of an escrow
  (ARSIA-Assets.md §4.3, §6.1.1) — holds the resolution with which the request was
  accepted. The agent does not evaluate the request again for that record: not with
  the facts, the sources and the requirements that it has then, and not against the
  anchor of that record. The result of the `retention` axis of that record alone is
  its own: its `anchor` is the `processed_at` of the record and its `retained_until`
  that anchor plus the resolved `duration`. A record that was written is not changed;
- when the `retention` axis is `conflict` — a rejected declaration (ARSIA-Core.md
  §4.3.8 Rule 4) — the record is the evidence of the rejection, and its
  `effective_retention`, `retention_anchor` and `retention_source` follow the rule of
  `effective_retention` above (the profile's `retention_minimum`); they are the
  retention of that evidence, not an acceptance or correction of the rejected value,
  which stays recorded in `declared_retention` and in the conflict.

#### `obligation_resolution`

- **Type:** object
- **REQUIRED** on:
  - every **covered** record of an accepted request — a record whose `intent` is
    `"request"` and whose `event_type` is one of `request`, `state_set`,
    `state_delete`, `state_purge`, `state_grant`, `state_revoke`, `asset_transfer`
    or `rollback`; and
  - every record whose `rejection_cause` is `"compliance"`.

  Other records — including `broker_relay` (a relay, not a resolution),
  `compliance_warning` (supplementary to a covered record) and `key_rotation`
  (self-initiated, ARSIA-Identity.md §2.4) — do not carry it. This member does not
  make auditing universal: it is required on a covered record whenever that record is
  produced. Each covered record holds the resolution inline; no record refers to
  another for it.
- **Description:** The effective obligation resolution of the request
  (ARSIA-Core.md §4.3.10). Its members are:

  | Member | Type | Required | Content |
  |--------|------|----------|---------|
  | `outcome` | `"accepted"` or `"rejected"` | REQUIRED | `"rejected"` exactly when the record has `rejection_cause: "compliance"`. |
  | `profile` | object | REQUIRED | `declared` (the value of `compliance_profile_declared`), `applied` (the value of `compliance_profile_resolved`) and `source` — the applied profile's name and the SHA-256 of the RFC 8785 form of its catalog entry, or `null` when no profile was applied. |
  | `facts` | array | REQUIRED (possibly empty) | Authenticated facts used by the resolution. Each item: `fact` (`"ai_system_classification"`), `value`, `declared` (the per-message classification, or `null`) and `evidence` — `agent_id`, `signed_body_sha256`, `signature`, `jwk`, `verified_at` and `record_sha256` (ARSIA-Core.md §4.3.10.2). |
  | `axes` | object | REQUIRED, with one member for each of `oversight`, `audit`, `explainability`, `retention` and `residency` | Per axis: `status`, `declared`, `fill`, `requirements`, `result`, `override` and `conflict`, as defined below. |
  | `conflicts` | array | REQUIRED, non-empty, when `outcome` is `"rejected"` | Every conflict found. Each item: `diagnostic` (as in ARSIA-Core.md §4.3.10.6); `axis` — one of the five axes, or `null` for a conflict raised by a validation rule without a composition axis (ARSIA-Core.md §4.3.8 Rules 1, 2, 6 and 8); `field` — the compliance sub-field or fact concerned (`profile`, `legal_basis`, `ai_system_classification`), REQUIRED when `axis` is `null`; `declared`; `required`; and `sources` (possibly empty). |

  Each member of `axes` is an object with these members:

  - `status` — `"resolved"` (the axis has a composed result), `"no-value"` (the axis
    has no effective value and imposes nothing: nothing was declared or filled and no
    requirement applies, or — for `residency` — no effective restriction results,
    including from a filled `null` default) or `"conflict"` (the result was not
    obtained because of a conflict).
  - `declared` — `{"present": false}` when the sub-field was omitted, or
    `{"present": true, "value": <value>}` when it was declared, including a value
    that was then rejected.
  - `fill` — `{"value": <value>, "source": <fill source>}`, with source `"message"`,
    `"profile-default"`, `"no-profile-default"` or, for `retention` only,
    `"platform-default"`; a filled `null` (for example a profile's `data_residency`
    default) is recorded as `{"value": null, "source": <fill source>}`. `fill` is
    `null` only when the sub-field was not filled.
  - `requirements` — the requirements applied, each with its `kind` (`value`,
    `restriction` or `floor`) and constraint, its `source` (`class`, `id`, `sha256`)
    and, when derived from a fact, the index of that fact. An empty array means the
    axis carries **no obligation**, whatever its value.
  - `result` — present with a value only when `status` is `"resolved"`: for
    `oversight`, an array of modes; for `audit` and `explainability`, a boolean; for
    `retention`, `duration`, `anchor` and `retained_until`; for `residency`, the
    non-empty array of normalized ISO 3166-1 alpha-2 codes allowed, with the
    member-list `revision` and `sha256` used. When `status` is `"no-value"` or
    `"conflict"`, `result` is `null`. For `residency` the representation is unique:
    no effective restriction is `"no-value"` with `result: null` (also when it comes
    from a `null` default, whose provenance stays in `fill`); a non-empty allowed set
    is `"resolved"` with the normalized codes; an empty intersection is `"conflict"`
    with `result: null`.
  - `override` — `true` only when the Rule 7 audit override was applied; otherwise
    `false`.
  - `conflict` — the conflict item of this axis when `status` is `"conflict"`;
    otherwise `null`.

  The resolution records which obligations applied; it is not evidence that they
  were fulfilled (ARSIA-Core.md §4.3.10.1). On chained records (§7.2) it is part of
  the committed record content.

#### `rejection_cause`

- **Type:** string
- **Enum:** `"compliance"`
- **OPTIONAL.** Present only on the audit record of a rejection produced by
  compliance validation (ARSIA-Core.md §4.3.8 and §4.3.10.6), for a message of any
  intent.
- **Description:** Identifies a compliance rejection. A record with
  `rejection_cause: "compliance"` MUST have `event_type` `"error"`, MUST carry
  `obligation_resolution` with `outcome` `"rejected"` and a non-empty `conflicts`,
  and MUST carry `correlation_id` set to the `id` of the rejected message. Every
  rejection produced by compliance validation MUST produce such a record, whatever
  value of `audit_required` the rejected message declares. The restriction to
  `request` messages belongs only to the high-risk requirement set
  (ARSIA-Core.md §4.3.10.3), not to the auditing of rejections.

#### `rejection_code`

- **Type:** string
- **Enum:** `"unauthorized"`, `"forbidden"`, `"invalid_request"`
- **OPTIONAL.** Present exactly on `decision_rejected` records.
- **Description:** The error code of the first verification step the rejected
  decision failed (ARSIA-Actions.md §3.4, §3.9.3); a duplicate or late decision
  (ARSIA-Core.md §4.2.1) has `invalid_request` only when it failed no earlier step.
  The record keeps the `correlation_id` and `root_request_id` the decision carried, as
  received; their presence documents the attempt and does not show that the binding
  was valid.

#### `verified_kid`

- **Type:** string (`kid`)
- **OPTIONAL.**
- **Description:** The `kid` of the key with which the log owner successfully
  verified the audited message's signature (ARSIA-Core.md §5.2). It is never present
  for a message whose signature was not verified or failed verification. Present
  together with `jwks_fetched_at`.

#### `jwks_fetched_at`

- **Type:** string (RFC 3339 with millisecond precision, UTC)
- **OPTIONAL** in the schema; REQUIRED at runtime per ARSIA-Core.md §5.2 (see the note
  on the per-event-type extension table).
- **Description:** The instant of the JWKS fetch that supplied the key identified by
  `verified_kid` — also when that key was served from the cache — never the instant of
  verification or of the record. Present together with `verified_kid`.

#### `human_oversight_status`

- **Type:** string
- **Enum:** `"not_required"`, `"pending"`, `"approved"`, `"denied"`, `"expired"`
- **OPTIONAL.**
- **Description:** The status of human oversight for this event.

  `"not_required"` — Human oversight was not triggered for this event.
  `"pending"` — The event is awaiting human approval.
  `"approved"` — A human approved the action.
  `"denied"` — A human denied the action.
  `"expired"` — The approval deadline passed without a decision.

#### `approver_id`

- **Type:** string (agent-id)
- **Condition:** REQUIRED when `human_oversight_status` is `"approved"` or `"denied"`, and
  on every `approval_decision` record (ARSIA-Actions.md §3.5). Absent on any other
  `asset_transfer` record (ARSIA-Assets.md §6.1.1).
- **Description:** The agent-id of the agent that issued the `approval_decision`. This
  field provides accountability for oversight decisions.

#### `processed_at`

- **Type:** string (RFC 3339 with millisecond precision and UTC timezone designator)
- **REQUIRED.**
- **Description:** The timestamp at which this event was processed and the audit record
  was created.

#### `retained_until`

- **Type:** string (RFC 3339 with millisecond precision and UTC timezone designator)
- **REQUIRED.**
- **Description:** The date until which this audit record MUST be retained. Computed as
  `retention_anchor + effective_retention` using calendar arithmetic (ARSIA-Core.md
  §4.3.6.4.1). A record that has a longer minimum of its own has the later of the
  instants, and its other retention fields keep the result of the resolution. There are
  two such minimums: that of a MiFID II audit record (ARSIA-Assets.md §6.1.2); and, for
  a record that is written after the request was resolved, each retention floor of the
  resolution counted from the anchor of that record. Calendar arithmetic can make the
  second one later: a declared `P181D` meets a `P6M` floor from 28 February 2026, when
  both end on 28 August, and not from 1 March 2026, when it ends on 29 August and the
  floor on 1 September. A record of 1 March of a request that was accepted on 28
  February MUST be retained until 1 September; its `declared_retention` and its
  `effective_retention` stay `P181D`, and the request stays accepted. This raises no
  declared retention: a new request with that declaration, resolved from 1 March, is
  rejected (ARSIA-Core.md §4.3.8 Rule 4). After this date, the record MAY be archived
  (§7.3) or deleted, subject to the archival rules.

#### `data_residency`

- **Type:** string
- **OPTIONAL.**
- **Description:** The geographic zone where this audit record is stored. When present,
  MUST match the message's `compliance.data_residency` value. Audit records for
  messages with data residency constraints MUST be stored within the declared zone.

#### `operator_id`

- **Type:** string
- **REQUIRED.**
- **Description:** The `owner_id` from the IdentityRecord (ARSIA-Identity.md §1.2) of
  the agent that owns this audit log. This establishes legal accountability for the
  audit record.

#### `counterparty_owner_id`

- **Type:** string
- **Condition:** REQUIRED when the audited message had effective
  `compliance.audit_required: true` and the counterparty's IdentityRecord is
  resolvable; OPTIONAL otherwise.
- **Description:** The `owner_id` from the IdentityRecord of the **other** party to
  the audited message (the sender's owner when this log belongs to the recipient,
  and vice versa). Together with `operator_id`, this implements
  ARSIA-Identity.md §4.1: audit records for audited interactions identify the
  accountable owners of BOTH parties. When the counterparty's IdentityRecord
  cannot be resolved at processing time, implementations MUST record the
  counterparty agent-id (`from_agent`/`to_agent`) and SHOULD backfill
  `counterparty_owner_id` when resolution succeeds — by appending a correction
  record (§7.2), never by mutating the original. The pseudonymisation note on
  `operator_id` applies equally here.

> **Note.** Implementations SHOULD use organisational identifiers (LEI, VAT number,
> DUNS) rather than personal identifiers for `operator_id`. When a personal identifier
> is unavoidable (e.g., sole proprietor), deployments SHOULD use pseudonymisation
> (e.g., a non-reversible reference identifier) to avoid conflicts between the
> append-only audit requirement (§7.2) and data subject erasure obligations
> (GDPR Art. 17). Pseudonymised identifiers can still be personal data (GDPR recital
> 26). Where a retention obligation under applicable law covers the record — for
> example MiFIR Art. 25(1), whose order and transaction records include details of
> the identity of the client — an erasure request is assessed under GDPR Art. 17(3)(b)
> per §5.3.2; the protocol does not determine that retention prevails.

#### `hash_chain`

- **Type:** string (64-char lowercase hex)
- **Condition:** REQUIRED at the Compliance and Full conformance levels
  (ARSIA-Core.md §12.2, §12.3); OPTIONAL at Core conformance, where it is
  RECOMMENDED. Present together with the other chain fields (`hash_chain`,
  `chain_id`, `chain_seq`, `chain_format`) or not at all (§7.2).
- **Description:** The record's chain value, computed as defined in §7.2 (Hash
  chain).

#### `chain_id`

- **Type:** string (UUID v4)
- **Condition:** REQUIRED at the Compliance and Full conformance levels
  (ARSIA-Core.md §12.2, §12.3); OPTIONAL at Core conformance, where it is
  RECOMMENDED. Present together with the other chain fields (`hash_chain`,
  `chain_id`, `chain_seq`, `chain_format`) or not at all (§7.2).
- **Description:** Identifier of the chain the record belongs to (§7.2). All
  entries of a chain carry the same `chain_id`.

#### `chain_seq`

- **Type:** integer
- **Minimum value:** 1
- **Condition:** REQUIRED at the Compliance and Full conformance levels
  (ARSIA-Core.md §12.2, §12.3); OPTIONAL at Core conformance, where it is
  RECOMMENDED. Present together with the other chain fields (`hash_chain`,
  `chain_id`, `chain_seq`, `chain_format`) or not at all (§7.2).
- **Description:** The record's position in its chain (§7.2): `1` for the first
  entry, and the previous entry's position plus 1 for each subsequent entry.

#### `chain_format`

- **Type:** integer
- **Value:** `1`
- **Condition:** REQUIRED at the Compliance and Full conformance levels
  (ARSIA-Core.md §12.2, §12.3); OPTIONAL at Core conformance, where it is
  RECOMMENDED. Present together with the other chain fields (`hash_chain`,
  `chain_id`, `chain_seq`, `chain_format`) or not at all (§7.2).
- **Description:** The chain-format version — the construction of §7.2 used to
  compute `hash_chain`. This specification defines format `1`.

#### `sub_type`

- **Type:** string
- **Enum:** `"escrow_created"`, `"escrow_released"`, `"escrow_returned"`,
  `"escrow_disputed"`
- **OPTIONAL.** Present when `event_type` is `"asset_transfer"` and the record
  documents an escrow lifecycle transition.
- **Description:** The escrow transition the record documents
  (ARSIA-Assets.md §4.3.1–§4.3.4). Its value selects the extension fields listed
  in the table below.

#### Per-event-type extension fields (normative)

Beyond the base fields above, an `ArsiaAuditRecord` carries additional REQUIRED
fields determined by its `event_type`. These extensions are normative — a record
missing its event type's extensions is invalid — and are machine-enforced by
`arsia-audit-record.schema.json`, which is the authoritative field-by-field
definition. The table below lists, per record type, the extension fields and the
prose that originates them. Its REQUIRED column is kept exactly equal to the
schema's conditional requirements, and the repository consistency checker verifies
that equality; every row is enforced by the schema.

| Record type | REQUIRED extension fields | Conditional / OPTIONAL extension fields | Originating prose |
|-------------|---------------------------|-----------------------------------------|-------------------|
| `event_type` = `request` | — | `risk_level` (first record of an oversight cycle) | ARSIA-Actions.md §3.5, Record 1 |
| `event_type` = `pending_approval` | `correlation_id`, `root_request_id`, `approval_deadline` | — | ARSIA-Actions.md §3.5, Record 2 |
| `event_type` = `approval_decision` | `correlation_id`, `root_request_id`, `decision`, `approver_id` | `reason` (string or null) | ARSIA-Actions.md §3.5, Record 3 |
| `event_type` = `approval_expired` | `correlation_id`, `root_request_id`, `decision`, `timestamp` | `reason` (string or null) | ARSIA-Actions.md §3.5, Record 3 (expiry) |
| `event_type` = `response` or `error` | — | `correlation_id`, `root_request_id`, `outcome` (final record of an oversight cycle) | ARSIA-Actions.md §3.5, Record 4 |
| `event_type` = `state_set` | `key`, `owner_agent_id`, `actor_agent_id`, `generation`, `version`, `pii_classification`, `timestamp` | `legal_basis` (when `pii_classification` is `personal` or `sensitive`); OPTIONAL: `pii_special_categories` (the entry's categories, when `sensitive`) | §3.1.2; §8.3 rule 3; §2.1.11 |
| `event_type` = `state_delete` | `key`, `owner_agent_id`, `actor_agent_id`, `generation`, `version`, `timestamp` | — | §3.1.3 |
| `event_type` = `state_purge` | `key`, `owner_agent_id`, `initiator_agent_id`, `generation`, `purged_at`, `pii_classification`, `within_retention`, `entry_retained_until` | `reason`; `retention_override` (REQUIRED when `within_retention` is `true`, §3.2.2) | §3.2.2 |
| `event_type` = `state_grant` | `grant_id`, `key_pattern`, `grantor_agent_id`, `grantee_agent_id`, `access_level`, `valid_until`, `timestamp` | — | §3.3.1 |
| `event_type` = `state_revoke` | `grant_id`, `grantor_agent_id`, `grantee_agent_id`, `timestamp` | — | §3.3.2 |
| `event_type` = `asset_transfer` | `payment_reference` | `original_audit_id` (as ARSIA-Assets.md §3.2.1 states; REQUIRED for a reversal, row below); OPTIONAL: `amount`, `currency_or_unit`, `asset_type`, `payer_agent`, `payee_agent`, `human_oversight_status`, `exemption_reason`, `transfer_status` and, only with it, `receipt_message_id`, `initiated_at`, `provider_reference`, `settled_at`, `actual_amount`, `failure_reason` (REQUIRED when `transfer_status` is `failed`); `error_message_id` (only without `transfer_status`); `approver_id` (only when the oversight status is `approved` or `denied`), `approval_timestamp` (only when it is `approved`) | ARSIA-Assets.md §3.2.1, §3.3.2, §4.3, §6.1.1 |
| `event_type` = `asset_transfer` and `compliance_profile_resolved` = `MIFID-II` | `amount`, `currency_or_unit`, `asset_type`, `payer_agent`, `payee_agent`, `human_oversight_status` | `transfer_status` (REQUIRED with `sub_type`); `initiated_at` (REQUIRED with `transfer_status`); `actual_amount` (REQUIRED when it is `completed`); `approval_timestamp` (REQUIRED when the oversight status is `approved`); `error_message_id` (REQUIRED without `transfer_status` when the oversight status is `not_required`) | ARSIA-Assets.md §6.1.1 |
| `event_type` = `asset_transfer` and `payload_type` = `arsiaprotocol.assets/transfer-reversal` | `payment_reference`, `original_audit_id` | — | ARSIA-Assets.md §3.3.2 |
| `sub_type` = `escrow_created` | `payment_reference`, `amount`, `currency_or_unit`, `release_agent`, `timeout_at`, `payer_agent`, `payee_agent` | — | ARSIA-Assets.md §4.3.1 |
| `sub_type` = `escrow_released` | `payment_reference`, `released_by`, `release_trigger`, `original_audit_id` | — | ARSIA-Assets.md §4.3.2 |
| `sub_type` = `escrow_returned` | `payment_reference`, `timeout_at`, `original_audit_id` | exactly as applicable: `actual_timeout` (timeout) or `cancellation_reason` (cancellation), never both | ARSIA-Assets.md §4.3.3, §4.2.4 |
| `sub_type` = `escrow_disputed` | `payment_reference`, `disputed_by`, `dispute_reason`, `arbitration_agent`, `original_audit_id` | — | ARSIA-Assets.md §4.3.4 |
| `event_type` = `broker_relay` | `broker_agent_id`, `message_ts`, `residency_zone`, `received_at`, `forwarding_result` | `attestation_id`, `forwarded_at`, `relay_latency_ms` (present together when the broker initiated forwarding; REQUIRED when `forwarding_result` is `success`; ARSIA-Routing.md §7.4.2) | ARSIA-Routing.md §7.3 Rule 7, §7.4.2; ARSIA-Core.md §9.2 |
| `event_type` = `key_rotation` | — | `reason` (`"revocation"` for a key revocation) | ARSIA-Identity.md §2.5 |
| `event_type` = `rollback` | `original_message_id`, `action_id`, `partial_rollback` | — | ARSIA-Actions.md §4.2 (Rollback Audit) |
| `event_type` = `review_pending` | `correlation_id`, `root_request_id`, `execution_message_id`, `result_hash`, `review_deadline` | — | ARSIA-Actions.md §3.9.5 |
| `event_type` = `review_overdue` | `correlation_id`, `root_request_id`, `review_mode`, `review_deadline` | — | ARSIA-Actions.md §3.9.5 |
| `event_type` = `review_escalation` | `correlation_id`, `root_request_id`, `review_mode`, `escalation_result`, `escalation_attempts` | — | ARSIA-Actions.md §3.9.5 |
| `event_type` = `review_decision` | `correlation_id`, `root_request_id`, `review_outcome`, `reviewer_id`, `late` | `reason` (string or null) | ARSIA-Actions.md §3.9.5 |
| `event_type` = `decision_rejected` | `correlation_id`, `root_request_id`, `rejection_code` | — | ARSIA-Actions.md §3.4, §3.9.3 |
| `human_oversight_status` = `approved` or `denied` | `approver_id` | — | §7.1 (`approver_id`) |
| any record type | — | `deployer_id` (when the log owner's IdentityRecord sets a `deployer_id` different from its `owner_id`) | ARSIA-Identity.md §4.4 |
| `intent` = `request` and `event_type` ∈ `request`, `state_set`, `state_delete`, `state_purge`, `state_grant`, `state_revoke`, `asset_transfer`, `rollback` (covered record) | `obligation_resolution` | — | ARSIA-Core.md §4.3.10.7 |
| `rejection_cause` = `compliance` | `obligation_resolution`, `correlation_id` (and `event_type` = `error`) | — | ARSIA-Core.md §4.3.10.6 |
| `obligation_resolution`.`outcome` = `rejected` | `rejection_cause` | — | §7.1 (`rejection_cause`) |
| `event_type` = `ict_incident` | `incident_type`, `affected_service`, `started_at`, `estimated_impact`, `severity`, `original_payment_reference` | `resolved_at` (as in the event: absent, `null` or a timestamp) | ARSIA-Assets.md §6.2.2, §6.2.3 |
| `verified_kid` present | `jwks_fetched_at` | — | ARSIA-Core.md §5.2 (stale-key behaviour) |
| `jwks_fetched_at` present | `verified_kid` | — | ARSIA-Core.md §5.2 (stale-key behaviour) |
| `rejection_code` present | — (and `event_type` = `decision_rejected`) | — | §7.1 (`rejection_code`) |

The schema enforces that `verified_kid` and `jwks_fetched_at` appear together. Whether
a record must carry them depends on whether the log owner verified the audited
message's signature, which the record alone does not state: that obligation is
ARSIA-Core.md §5.2's, checked at runtime.

Whether an `asset_transfer` record must carry `plaintext_hash` depends on whether its
message was encrypted, which the record alone does not state either: that obligation is
ARSIA-Assets.md §6.1.5's, checked at runtime. So is the obligation of ARSIA-Actions.md
§5.3 for the `pending_approval`, `approval_expired` and `response` records that it names.

`asset_transfer` records carry their escrow transition in `sub_type`, which is reserved
to escrow; `amount` is a canonical decimal string. On every `asset_transfer` record,
`payment_reference` is the reference of the transfer the record belongs to: a plain
transfer's own reference, the escrow transfer's reference on escrow records, and the
original transfer's reference on a reversal record. A record whose `payload_type` is
`"arsiaprotocol.assets/transfer-reversal"` is the reversal record of ARSIA-Assets.md
§3.3.2. `original_audit_id` is the `record_id` of the record it links to: the escrow
creation record (ARSIA-Assets.md §4.3.2–§4.3.4), or, on a reversal record, the
original transfer's record, which the original receipt's `audit_id` references
(ARSIA-Assets.md §3.2.1 states the link of every other record). A query by
`payment_reference` can return several records of one transfer, one for each stage; it does
not by itself identify a single record, which the receipt's `audit_id` does.

The financial members of an `asset_transfer` record — the parties, the requested and the
processed amounts, the status, the instants and the references of the transfer, and the
`error` that refused it — are defined in ARSIA-Assets.md §6.1.1. Any `asset_transfer`
record MAY carry them, and the members of an execution are absent when no receipt reports
one. Where ARSIA-Assets.md §6.1 applies they are REQUIRED as that section states. The
schema verifies it when the applied profile is `MIFID-II`; the other conditions of that
section are not visible in the record. `arsia-mifid-audit-record.schema.json`, a
specialisation of the schema of this record, states the rules for every record to which
the section applies. Like every other member, they are part of the content that the chain
value commits to (§7.2).

**Asset transfer records written before the migration.** The members of ARSIA-Assets.md
§6.1.1 were added to the `asset_transfer` records when agents had already written records
without them. The *migration* of an agent is the moment from which it writes every
`asset_transfer` record under that section. A *former record* is an `asset_transfer`
record that the agent wrote before its migration, whatever the transfer that it documents.
It keeps its content, its position and its chain value: the agent MUST NOT change it, add a
member to it or replace its chain value (§7.2). A verifier computes that value again in
order to compare it, as for any record. The three conditions of ARSIA-Assets.md §6.1
decide, as for a new record, whether a former record is the audit record of that section,
and so whether §7.4 counts it when a filter cannot evaluate it. The migration concerns the
members of a record. Whether the agent keeps the payload that a record documents does not
follow from it: ARSIA-Assets.md §6.1.5 has a reference of its own, the adoption of that
section, which can be another moment.

Whether a record is a former one follows from its origin, and MUST NOT be concluded from
its members. A new record can have none of the added members: that of a transfer to which
ARSIA-Assets.md §6.1 does not apply needs none. A new record that lacks a required member
is a defect, whatever else it lacks. At its migration the agent MUST fix the evidence of
the origin, which does not change afterwards:

- for each chain (§7.2), its *migration position*: the `chain_seq` that its last entry had
  at that moment. The `asset_transfer` records up to that position are the former ones of
  the chain. A chain that begins later has no migration position;
- for the `asset_transfer` records without chain fields, the list of their `record_id`s.

The operator's audit policy MUST state the migration positions, with the chains of the log
(§7.2).

The agent MUST verify every `asset_transfer` record that it writes with the schema of this
record and, where ARSIA-Assets.md §6.1 applies by any of its three conditions, with
`arsia-mifid-audit-record.schema.json`. The form of a former record is an exception for
reading alone: `arsia-audit-query-response.schema.json` admits it in a response that shows
the origin of the record (§7.4). A record that the agent writes never benefits from that
exception. The two forms can have the same members, as the record of a transfer to which
ARSIA-Assets.md §6.1 does not apply and that has only `payment_reference`: the schemas
accept it when it is written because it meets the present contract, not because of its
form.

On an escrow record (`sub_type` present), the base fields `message_id`, `from_agent`,
`to_agent`, `intent`, `payload_type` and `payload_hash` document the message of the
transition named in ARSIA-Assets.md §4.3; for an escrow timeout, which has no incoming
message, they document the AssetTransferRequest that created the escrow, while
`record_id` and `processed_at` identify the timeout record and its processing.
`from_agent` and `to_agent` are envelope agents; the payer and payee of the escrowed
transfer are `payer_agent` and `payee_agent` of the escrow creation record.

An `ict_incident` record carries the fields of the ICT incident candidate event's
`payload.data` (ARSIA-Assets.md §6.2.2) with the same types, values and limits, so the
incident can be queried without the payload. `resolved_at` is present in the record
exactly when it is present in the event, with the same value. The fields record the
technical classification of the candidate; whether it is a reportable DORA incident
remains the operator's determination (ARSIA-Assets.md §6.2.4). `message_id`, `from_agent` and `to_agent` are base fields
and are therefore not repeated in the `broker_relay` row.

The lifecycle events of ARSIA-Routing.md §4.1 (`dispatch`, `dispatch_failed`,
`delivery_failed`, `expired`, `request_received`, `response_sent`) belong to the
operational routing log and are deliberately NOT part of this enum — see the audit
classification note in ARSIA-Routing.md §4.1; `broker_relay` is the single
crossover.

Implementations implementing from this prose MUST consult the schema for the exact
extension list per event type; the schema and this table are maintained together,
and a divergence between them is a specification defect.

### 7.2 Immutability Requirements

Audit records MUST be append-only. The following requirements are normative.

**No UPDATE operations.** Once an `ArsiaAuditRecord` is written, it MUST NOT be
modified. If additional information becomes available after the record is created (for
example, a `human_oversight_status` transitioning from `"pending"` to `"approved"`), the
implementation MUST create a new audit record for the new event rather than updating the
existing record. The two records are linked by `message_id` and can be correlated during
audit queries.

**No DELETE operations.** Audit records MUST NOT be deleted before `retained_until`,
with the sole exception of archival after `retained_until` as defined in §7.3.
Implementations MUST NOT provide any mechanism — API, administrative tool, or database
operation — to delete audit records within the retention period.

**Append-only storage.** Implementations MUST use an append-only storage mechanism for
audit records. The audit store MUST enforce INSERT-only semantics — application roles
MUST NOT have permission to UPDATE or DELETE audit records. The store MUST provide
durable persistence with replication. PostgreSQL is one suitable backend; alternative
implementations (append-only log stores, immutable object storage) are acceptable
provided they satisfy these constraints.

**Permanent deletion path.** Permanent deletion under §7.3 MUST be performed only
through an operator-controlled maintenance path that is separate from application
roles; that path MUST write the tombstone for a deleted chained record (Hash chain,
below).

**Hash chain.** Audit records are linked into hash chains. At the Compliance and Full
conformance levels (ARSIA-Core.md §12.2, §12.3), every audit record MUST carry the
chain fields `hash_chain`, `chain_id`, `chain_seq`, and `chain_format` (§7.1) and MUST
be chained as defined below; at Core conformance, chaining is RECOMMENDED. The four
chain fields MUST be present together or not at all.

- *Chains.* An audit log MAY consist of several chains (for example, one per storage
  partition). Each record belongs to exactly one chain, identified by its `chain_id`.
  The operator's audit policy MUST document the chains of the log.
- *Position.* Within a chain, entries are ordered by `chain_seq` alone: the first
  entry has `chain_seq` 1, and each subsequent entry has the previous entry's
  `chain_seq` plus 1, with no gaps and no duplicates. Timestamps and query cursors
  play no part in chain order.
- *Chain value.* The chain value of the record `R` at position n is computed as
  follows:
  1. Let `R'` be the complete record — every member, including accepted extension
     fields and the chain fields `chain_id`, `chain_seq`, and `chain_format` — with
     only its `hash_chain` member removed. No other member is excluded: derived
     fields such as `payload_hash`, `plaintext_hash`, `retention_anchor`, and
     `retained_until` are stored values and are included as stored.
  2. Let `P` be the chain value of the entry at position n−1 (the `hash_chain` of that
     record, or of the tombstone that replaced it), or JSON `null` when n = 1.
  3. Build the JSON object `{"previous_chain_value": P, "record": R'}`.
  4. Canonicalize that object with RFC 8785 (ARSIA-Core.md §5.1) and encode the
     result as UTF-8.
  5. The chain value is the SHA-256 digest of those bytes, written as 64 lowercase
     hexadecimal characters, and is stored in the record's `hash_chain`.

  Because the chain value includes `P`, and `P` covers the preceding record in full,
  each chain value commits to its own record, to the previous chain value and,
  transitively, to every earlier record of the chain; the chain context (`chain_id`,
  `chain_seq`, `chain_format`) is committed as members of `R'`.
- *Chain format.* `chain_format` identifies the construction above; this
  specification defines format `1`. All entries of a chain carry the same
  `chain_format`.
- *Corrections.* A correction or completion is always a new record appended to a
  chain, never a rewrite of an existing record or of its chain value.
- *Tombstones.* When a chained record is permanently deleted (§7.3), the maintenance
  path above replaces it at its position with a tombstone
  (`arsia-audit-chain-tombstone.schema.json`) containing exactly `chain_id`,
  `chain_seq`, `chain_format`, `hash_chain` (the deleted record's chain value), and
  `previous_chain_value` (the value `P` used to compute it). A tombstone carries no
  field of the deleted record; it holds only chain position and chain values, from
  which the deleted content cannot be recovered. A tombstone MUST persist for as long
  as its chain exists.
- *Verification.* A verifier holding an independently obtained head — a `chain_id`,
  a position h, and the chain value at h — retrieves the chain by its `chain_id`
  (§7.4) and MUST reject the chain if any of the following holds:
  1. positions 1 to h are not each present exactly once, consecutively;
  2. an entry carries a `chain_id` other than the head's, or a `chain_format` that
     differs from the other entries or that the verifier does not support. The
     identifiers are compared by value: the case of the hexadecimal digits does not
     count. The chain value is computed over the text that the record has, which the
     comparison does not change;
  3. the recomputed chain value of a record differs from its stored `hash_chain`;
  4. a tombstone's `previous_chain_value` differs from the chain value of the entry
     at the preceding position, or is not `null` at position 1;
  5. the chain value at position h differs from the held head value.

  Entries beyond h lie outside the verified prefix: the verifier reports them and
  does not reject the chain because of them. The verifier reports every tombstone
  position. Without an independently held head, the same procedure establishes only
  the internal consistency of what was retrieved.

**Tamper-evidence scope (normative honesty).** Append-only storage plus the hash
chain provides a bounded property. What IS detected, by a verifier who independently
holds a chain head obtained before the attack and applies the verification procedure
above:

- modification of any member of any record at or before the held head, including
  the head record itself;
- removal of a record before the held head that leaves no tombstone, and insertion
  of an entry before the held head;
- reordering of entries before the held head;
- an entry taken from another chain.

What is NOT detected by these mechanisms alone:

- **complete rewrite** by the log owner: records are not individually signed, and
  chain values are computed from record contents and chain context alone, with no
  secret or external input, so an owner (or an adversary with write access to the
  store) can regenerate the entire chain consistently;
- **tail truncation**: deleting the newest records and presenting the shortened
  chain as current, when the verifier holds no later head;
- **write-time omission**: events never recorded leave no chain evidence;
- **fork/equivocation**: maintaining two internally consistent chains and showing
  different ones to different auditors;
- **omission of a chain**: withholding an entire chain of the log, which a verifier
  can notice only against the operator's documented chains or an independently held
  head of that chain;
- **legitimacy of a deletion**: a tombstone attests that a deletion occurred at that
  position, not that it was legitimate; a verifier cannot confirm expiry without the
  record.

Implementations MUST NOT claim stronger properties than the above. Deployments
requiring protection against owner-level rewrite need external anchoring —
periodic publication of the chain head to an independent witness (counterparty,
regulator endpoint, or transparency log) and/or per-record signatures — which this
specification permits but does not mandate; when such anchoring is deployed, its
scope and cadence MUST be documented in the operator's audit policy. The relay
attestation chain (ARSIA-Routing.md §7.4.1) and counterparty audit records provide
partial cross-evidence: a record present in a counterparty's trail cannot be
silently removed from one's own without creating a detectable discrepancy.

**GDPR Art. 17 interaction (qualified).** Whether audit records fall within GDPR's
scope is a fact-dependent legal question, not a protocol property. The design
minimises personal data: `payload_hash` stores a one-way hash rather than the
payload. However, a hash is not automatically anonymous — under the CJEU's
contextual approach (EDPS v SRB, C-413/23 P, judgment of 4 September 2025),
whether pseudonymised data is personal data for a given party depends on that
party's reasonable means of re-identification, so hashing remains
pseudonymisation where linkability remains — and audit records also
carry agent identifiers (`operator_id`, `approver_id`, `from_agent`, `to_agent`)
that, together with context, MAY relate to identifiable natural persons (see the
`operator_id` pseudonymisation note, §7.1). Consequently:

- Records that do contain or link to personal data are in GDPR scope; erasure
  requests are then assessed under Article 17(3)(b), which exempts processing
  necessary for compliance with a legal obligation — the usual outcome for records
  whose retention Union law requires (for example EU AI Act Art. 26(6), MiFIR
  Art. 25(1)) is retention under that exemption, documented case by case, not a blanket
  immunity.
- Operators MUST assess linkability in context, record the assessment in their
  Article 30 register, and apply §5.3 (erasure-vs-retention conflict rules) when a
  data-subject request arrives.
- Nothing in this section is legal advice or a compliance determination; it
  describes the technical controls the protocol provides for operators' own GDPR
  programmes (statement subject to legal review).

### 7.3 Audit Record Retention

Retention periods are governed by the compliance profile active at the time the audit
record was created (§6):

| Profile              | Minimum Retention          |
|----------------------|----------------------------|
| EU-AI-ACT-HIGH-RISK  | `P6M` (six calendar months) |
| MIFID-II             | `P1827D` (profile floor, §6.3) |
| PAC-AGRICULTURE      | `P1096D` (3 years)         |
| DSA-VLOP             | `P1096D` (3 years)         |
| DORA                 | `P1827D` (conservative policy, §6.7) |
| Default              | `P90D` (platform default)  |

The **Default** row applies when no profile is active, or when the active profile is
GDPR-STANDARD or EU-AI-ACT-LIMITED-RISK (neither of which defines a retention period
exceeding the platform minimum).

**After `retained_until`:** Records MAY be moved to cold storage (archive). Archived
records MUST remain available for regulatory inspection for an additional 12 months
after the archival date. This grace period ensures that records are not lost during
transitions between retention periods and regulatory inspections.

**After 12 months in archive:** Records MAY be permanently deleted. Deletion of
archived records is at the operator's discretion and SHOULD be documented in the
operator's data retention policy. Permanent deletion of a chained record MUST leave a
tombstone at its chain position, written by the maintenance path of §7.2.

**Extending retention:** An operator MAY extend retention beyond the profile minimum by
setting a higher `retention` value per-message or by configuring a platform-wide
retention policy. Extended retention does not require protocol-level signaling — the
operator simply retains the records for longer.

### 7.4 Audit Trail Query Endpoint

Implementations that support the Compliance conformance level MUST serve the audit trail
at the following well-known URI:

```
GET /.well-known/arsia/audit
```

**Required capability:** `arsiaprotocol.audit.read`, or `arsiaprotocol.assets.audit.read`
for the records of asset transfers only (ARSIA-Actions.md §1.4).

At the Compliance and Full conformance levels, the served records carry the chain
fields of §7.2.

**Query parameters:**

| Parameter              | Type    | Description                                          |
|------------------------|---------|------------------------------------------------------|
| `from_agent`           | string  | Filter by sender agent-id (exact match).             |
| `to_agent`             | string  | Filter by recipient agent-id (exact match).          |
| `after`                | string  | RFC 3339 timestamp — return records whose `processed_at` is later than this instant (exclusive). |
| `before`               | string  | RFC 3339 timestamp — return records whose `processed_at` is earlier than this instant (exclusive). |
| `event_type`           | string  | Filter by event type (exact match).                  |
| `compliance_profile`   | string  | Filter by compliance profile (exact match on `compliance_profile_resolved`, §7.1). |
| `human_oversight_status` | string | Filter by oversight status (exact match).           |
| `payment_reference`    | string  | Filter by payment reference (for asset audit — ARSIA-Assets.md §6.1.4). |
| `payer_agent`          | string  | Filter by the payer of the transfer (exact match).   |
| `payer_agent_prefix`   | string  | Filter by a prefix of the payer's agent-id, by segments (Financial filters, below). |
| `payee_agent`          | string  | Filter by the payee of the transfer (exact match).   |
| `payee_agent_prefix`   | string  | Filter by a prefix of the payee's agent-id, by segments (Financial filters, below). |
| `transfer_status`      | string  | Filter by the status of the transfer in the record (exact match). |
| `initiated_after`      | string  | RFC 3339 timestamp — return records whose `initiated_at` is later than this instant (exclusive). |
| `initiated_before`     | string  | RFC 3339 timestamp — return records whose `initiated_at` is earlier than this instant (exclusive). |
| `currency_or_unit`     | string  | Filter by currency code or unit identifier (exact match). |
| `amount_min`           | string  | Return records whose `amount` is this value or more (inclusive). Requires `currency_or_unit`. |
| `amount_max`           | string  | Return records whose `amount` is this value or less (inclusive). Requires `currency_or_unit`. |
| `limit`                | integer | Maximum records to return. Default: 100. Maximum: 1000. |
| `after_record_id`      | string  | Cursor for queries without `chain_id` — return the records that follow this `record_id` in the order stated below. |
| `chain_id`             | string  | Return the entries of this chain — records and tombstones (§7.2) — ordered by `chain_seq` ascending. |
| `after_chain_seq`      | integer | Cursor for queries with `chain_id` — return entries whose `chain_seq` is greater than this value. |

An agent that serves this endpoint MUST support every parameter of the table. A record is
returned only when it satisfies every filter of the query. A record without the member
that a filter names does not satisfy that filter.

**Reading the query.** The agent MUST read the query component of the URL in this order:

1. The component matches the `query` grammar of [RFC 3986] §3.4 and has no literal `+`. A
   plus sign is written `%2B`, and a space `%20`. [RFC 3986] gives `+` no meaning of its
   own, while the decoding of HTML forms, which many servers apply, reads it as a space:
   without a literal `+`, the two read the query in the same way.
2. The component is separated at each `&` into parameters, and each parameter at its first
   `=` into a name and a value. An empty part, such as the one between two consecutive
   `&`, is not a parameter.
3. Each name and each value is percent-decoded once, after the separation, and the result
   is valid UTF-8. A `%26` or a `%3D` is therefore a character of a name or a value, never
   a separator, and `%2531` is the text `%31`.
4. Names are compared after the decoding, and their case counts: `limit` and `%6Cimit` are
   one name, and `Limit` is another.

**Valid queries.** The agent MUST refuse with HTTP 400 (ARSIA-Core.md §6.7 item 5) a query
that does not meet all of these rules. It MUST NOT ignore, correct or complete a part of
such a query:

- The query can be read as stated above.
- Every name is in the table of parameters, and none is given more than once, in whatever
  encoding.
- Every parameter has a value: neither the `=` nor the text after it is missing.
- Every value is of the type and in the domain of its parameter, as the next table states.
- `after` is not later than `before`, nor `initiated_after` than `initiated_before`. When
  the two are the same instant, the query is valid and selects no record, because both
  limits are exclusive.
- `amount_min` is not greater than `amount_max`. When the two are equal, the query is valid
  and selects the records with that amount, because both limits are inclusive. Neither is
  given without `currency_or_unit`: amounts of different currencies or units cannot be
  compared.
- `chain_id` is accompanied only by `after_chain_seq` and `limit`, and `after_chain_seq`
  is given only with `chain_id`. A filter would return a chain in part, which this section
  forbids (Access to a chain, below).
- `after_record_id` identifies a record that the request is authorised to read (Order and
  cursor, below).

| Parameters                             | Valid values                                                    |
|----------------------------------------|-----------------------------------------------------------------|
| `from_agent`, `to_agent`, `payer_agent`, `payee_agent` | An agent-id (ARSIA-Core.md §3).                 |
| `payer_agent_prefix`, `payee_agent_prefix` | An agent-id, or `agent:` followed by an `org-segment` alone (ARSIA-Core.md §3.1). |
| `after`, `before`, `initiated_after`, `initiated_before` | An [RFC 3339] `date-time`, with any offset and any number of digits in its fraction. Instants are compared, not texts, and every digit counts. A leap second (`23:59:60` in UTC) is later than the second 59 before it and earlier than the midnight that follows it. |
| `event_type`, `human_oversight_status` | One of the values that §7.1 lists for the member.               |
| `transfer_status`                      | `pending`, `completed`, `failed` or `escrowed` (ARSIA-Assets.md §3.2.1). |
| `currency_or_unit`                     | A text that matches one of the two patterns of ARSIA-Assets.md §3.1.1. |
| `amount_min`, `amount_max`             | A decimal that follows the grammar of ARSIA-Assets.md §3.1.1, with at most 16 digits in its integer part and 8 in its fraction. It can be zero. |
| `compliance_profile`                   | A text of 1 character or more. The agent need not know the profile. |
| `payment_reference`                    | A text of 1 to 128 characters.                                  |
| `after_record_id`, `chain_id`          | A UUID v4. UUIDs are compared by value: the case of the hexadecimal digits does not count. |
| `limit`                                | An integer of 1 or more.                                        |
| `after_chain_seq`                      | An integer of 0 or more.                                        |

An integer is written in ASCII decimal digits, without a sign, a fraction, an exponent or
leading zeros.

A valid value that no record has is not an error: the agent answers with HTTP 200, an
empty `records` and a `total` of 0.

A `limit` above 1000, however large, is valid, and the agent MUST reduce it to 1000;
`has_more` shows that there is more. This is the only adjustment of a query.

**Financial filters.** `from_agent` and `to_agent` concern the envelope of the message
that the record documents. The parties of a transfer are `payer_agent` and `payee_agent`,
which can be other agents (ARSIA-Assets.md §3.1.1).

- A prefix is compared by segments, and the case counts. It selects an agent-id that is
  equal to it, or that continues it with a `.` or a `/`. `agent:acme` selects
  `agent:acme.billing` and `agent:acme.billing/invoices`, but not `agent:acmecorp.billing`
  or `agent:Acme.billing`. A prefix that has a resource segment selects only itself.
- The exact filter and the prefix filter of one party can be given together. As for any
  other filters, a record is returned when it satisfies the two.
- `amount_min` and `amount_max` are compared with `amount`, the requested amount, and not
  with `actual_amount`. The comparison is of decimal values and exact, without binary
  floating point: `1500` and `1500.00` are the same limit. The scale that a currency
  requires of an amount is not required of a limit.
- The filters select records, and records are historical: each one shows the stage of the
  transfer at which it was written (ARSIA-Assets.md §6.1.1). `transfer_status=pending` can
  return the record of a transfer that was completed later. `payment_reference` gives the
  others.

**Response format:**

```json
{
  "records": [ ... ArsiaAuditRecord objects ... ],
  "total": 42,
  "has_more": true,
  "next_cursor": "record-id-of-last-returned-record"
}
```

The `records` array contains `ArsiaAuditRecord` objects, ordered by `processed_at`
ascending and then by `record_id` (Order and cursor, below). For a query with `chain_id`,
it instead contains that chain's entries — records and tombstones — ordered by `chain_seq`
ascending, and `next_cursor` holds the `chain_seq` of the last returned entry, to be
passed as `after_chain_seq`. Tombstones are returned only by queries with `chain_id`. A
response that contains a tombstone is therefore a chain response: every entry in it MUST
carry `chain_id` and `chain_seq`, and `next_cursor`, when present, MUST be a `chain_seq`.
The response schema enforces this structural coherence. Whether a response matches the
query parameters — no tombstone in the response to a query without `chain_id`, and only
the entries of the queried chain — is an obligation of the serving implementation that the
response alone cannot show. Chained records are not limited to chain queries: at the
Compliance and Full conformance levels every served record carries the chain fields. The
`total` field contains the total number of records matching the query filters (regardless
of `limit` and of the cursor), among those that the request is authorised to read (Access
control, below). For a query with `chain_id`, it counts the entries of the chain,
tombstones included. The `has_more` field indicates whether additional records exist
beyond the current page. `next_cursor` is REQUIRED while `has_more` is `true`. For a query
without `chain_id`, it contains the `record_id` of the last record in the current page, to
be passed as `after_record_id` in the next request. A page whose `has_more` is `true` has
at least one entry, because `limit` is never below 1. The response schema enforces both
rules.

**Former records in a response.** The agent MUST serve the former records (§7.1) like any
other, as they were written. They can lack members that the present contract requires, so
the response shows their origin:

- In the response to a query with `chain_id`, `migration_chain_seq` is the migration
  position of the chain. It is REQUIRED in every page when the chain has a former record,
  and absent otherwise. A tombstone is not a record: a chain whose former records were all
  deleted has none. The position stays that of an entry of the chain, also when that entry
  was deleted afterwards, because a tombstone keeps its position (§7.2).
- In the response to any other query, `migration_record_ids` contains the `record_id` of
  each former record of the page, once. It is REQUIRED when the page has one, and absent
  otherwise. It gives no position: that would tell an agent with restricted access how
  many entries a chain had.

A client MUST NOT take a record for a former one because of its members. A client SHOULD
verify what the response states about the origin of the records:

- in the pages of a chain that it retrieves whole, that `migration_chain_seq` is the same
  in every page, that it is the position of an entry of the chain, a tombstone included,
  and not greater than `total`, and that the chain has an `asset_transfer` record up to
  that position; that no `asset_transfer` record up to that position has a member that was
  added later; and that every later one meets the present contract;
- in the pages of another query, that `migration_record_ids` names only `asset_transfer`
  records of the page, each once, its identifiers compared as UUIDs, and that every
  `asset_transfer` record that it does not name meets the present contract;
- in every page, that each member belongs to its kind of query — `migration_chain_seq` to
  a query with `chain_id`, `migration_record_ids` and `former_records` to any other — and
  has the type that the response schema gives it. A member of another type shows nothing.

The response schema requires one of the two members when a record has only the former
form, but it cannot compare positions and identifiers. These checks concern the content of
the records, and the chain values their integrity (§7.2): one does not replace the other.
What the response states about the origin is, like the records, a statement of the owner
of the log.

**Former records and filters.** A filter can name a member that a former record lacks only
because it was written before the migration. The agent does not return that record, and
MUST NOT leave it out without saying so. `former_records` is the number of former records
that meet all of these conditions:

- The request is authorised to read them. The authorization and the restrictions of policy
  apply before the count.
- They are of transfers to which ARSIA-Assets.md §6.1 applies, by any of its three
  conditions. A record does not show the second and the third: the agent determines them
  as for a new transfer, and counts the record when it can no longer determine them. The
  count is then conservative: it can include records of transfers to which the section
  did not apply, and never leaves out one to which it applied.
- They lack a member that a filter of the query names and that ARSIA-Assets.md §6.1.1
  gives to their stage. The record of a transfer that is held for approval, denied or
  expired has no `transfer_status` and no `initiated_at` in the present contract either:
  it does not satisfy a filter by them, and is not counted.
- The filters that name the members that they lack could select them together: with values
  of those members in the form of the present contract and admitted for their stage, they
  would satisfy each of those filters. Filters that no record satisfies together count
  none: an `initiated_after` and an `initiated_before` without a millisecond between them,
  which is the precision of the instants of a record (ARSIA-Core.md §4.1.3); an exact party
  that does not begin with the prefix of the same party; a `currency_or_unit` and amounts
  that no transfer has together (ARSIA-Assets.md §3.1.1): a unit of another kind than the
  `asset_type` of the record, an amount of the record without the scale of that currency
  or unit, or an `amount_min` and an `amount_max` without an amount of that scale between
  them that is greater than zero. The scale is the one that the agent applies to a new
  transfer: the exponent of the currency, or at most the fraction digits of the asset type.
  A record without `asset_type` can be of any type, and the agent counts the record when it
  cannot determine the exponent of a currency. The stage bounds the values too: the receipt
  of an escrow transition has the status of that transition (ARSIA-Assets.md §4.3), only an
  escrow transition is `"escrowed"`, a reversal is `"completed"` or `"failed"`
  (ARSIA-Assets.md §3.3.2), and a stage with a receipt, which each escrow transition has,
  has the oversight `"not_required"` or `"approved"` (ARSIA-Assets.md §6.1.1).
- They satisfy every filter that can be evaluated for them.

Each record counts once, also when several filters cannot be evaluated. The number is of
the whole query, like `total`: neither the cursor nor `limit` changes it. These records
are not in `records`, `total` or `has_more`. `former_records` is REQUIRED when there is
one, and absent otherwise. The response to a query with `chain_id`, which has no filters,
never has it.

**Order and cursor.** The records of a query without `chain_id` are ordered by
`processed_at`, ascending. Records with the same `processed_at` are ordered by the value
of the UUID in their `record_id`, ascending, which is the order of its hexadecimal digits
whatever their case. The agent MUST use this total order in every page.

`after_record_id` names a position in that order, not a stored query. The page contains
the records that follow that position and satisfy the filters of the same request. The
record that the cursor identifies need not satisfy them. The agent MUST refuse with HTTP
400 an `after_record_id` that identifies no record that the request is authorised to read.
It MUST give the same answer — the same status, header fields and body — whether the
record never existed, was deleted or is not accessible to the request. An empty page would
instead tell the client that the trail ends there.

`after_chain_seq` names a position of the chain. `0` precedes the first entry, and gives
the same answer as the absence of the parameter. A value equal to the last position of the
chain, or greater, is valid: no entry follows it, `has_more` is `false`, and `total` is,
as always, the number of entries of the chain. A client that has obtained n entries and
receives a `total` lower than n knows that the chain has lost entries (§7.2).

**Consistency between pages.** Each page is a request of its own. The agent keeps no
snapshot of a query: it evaluates the authorization, the filters, the cursor and `total`
over the audit trail as it stands when it processes the request. Pages are consistent with
each other only while the trail and the authorization do not change:

- A record created between two pages is returned when it follows the cursor, and not when
  it precedes it. Records can be created in another order than that of their
  `processed_at`, for example by several instances of one agent.
- `total` can differ from one page to the next.
- When the authorization is reduced between two pages, the next page contains only records
  that the request can still read. When it is extended, the records that precede the
  cursor are not returned.
- When the record of the cursor is deleted or stops being accessible, the query is refused
  with HTTP 400. The client starts the query again. It can also continue from the last
  `processed_at` that it obtained, with an `after` one millisecond earlier, because that
  limit is exclusive, and discard the records that it already has.

The pages of a query without `chain_id` do not show that no record is missing. Within the
limits of §7.2, the retrieval and the verification of the chains show it.

**Access control.** Each request is authenticated and authorised as ARSIA-Core.md §6.7
requires: the receiving agent MUST verify that the token of the requesting agent grants one
of the two capabilities. The records that the request is authorised to read are:

- with `arsiaprotocol.audit.read`, the records of the audit trail;
- with `arsiaprotocol.assets.audit.read` and without `arsiaprotocol.audit.read`, only the
  records whose `event_type` is `"asset_transfer"`.

Policy can restrict a requesting agent further, to the records within a time range, a
compliance profile, a set of event types, a set of agent-ids or a range of payment
references, and the receiving agent MUST enforce the restrictions that apply to the
request (ARSIA-Actions.md §1.4, ARSIA-Assets.md §5.1.7). The instants of a time range are
compared as those of the filters (Valid queries, above).

The receiving agent MUST determine the authorised records before it applies the filters,
the count and the pagination. `records`, `total`, `has_more`, `next_cursor`,
`migration_record_ids` and `former_records` MUST depend on the authorised records alone. A
filter that points to other records returns none of them, and a cursor that points to one
is refused like a cursor that points to no record: neither shows that they exist.

Access tokens with one of these capabilities SHOULD have a short lifetime (RECOMMENDED
maximum: 300 seconds) to limit exposure of sensitive audit data.

**Financial data in the records.** `arsiaprotocol.audit.read` gives access to every
record, and those of asset transfers carry the parties, the amounts and the references of
each transfer (ARSIA-Assets.md §6.1.1). An operator that grants it, also to an onboarding
gateway (ARSIA-Identity.md §7.3), grants access to these data unless policy restricts the
agent. The agent MUST NOT serve a record without some of its members, or with other
values, in order to withhold them: the chain value of that record would not verify (§7.2),
and the response would present it as complete. What an agent may not read is withheld by
restricting the records. An operator can keep the records of asset transfers in chains of
their own (§7.2), so that an agent that may not read them can still retrieve every other
chain whole.

**Payloads.** A record has the hash of the payload of its message, not the payload (§7.1).
Neither capability alone authorises recovery of the documented payloads governed by
ARSIA-Assets.md §6.1.5, and this endpoint does not return them: they are recovered as that
section states. The same holds for the documented payloads governed by ARSIA-Actions.md
§5.3.

**Access to a chain.** A query with `chain_id` returns a chain for its verification
(§7.2), which needs every entry. The receiving agent MUST refuse the query with HTTP 403
unless the request is authorised to read every entry of the chain, whatever the page
requested, and MUST NOT leave out of the chain the entries that the request may not
read. A chain that the request may read whole is returned in pages, like any other
query. A tombstone carries no field of the record that it replaced, so only
`arsiaprotocol.audit.read` without further restriction authorises it. The records
returned by a query without `chain_id` are not a chain, although they carry the chain
fields, and do not show its integrity.

A request has **unrestricted general access** when its token grants
`arsiaprotocol.audit.read` and policy sets no restriction on the requesting agent. To such
a request the agent answers a query for a chain that does not exist with HTTP 200, an
empty `records` and a `total` of 0. To any other request the agent MUST answer that query
as it answers one for a chain that the request may not read whole: with the same HTTP 403,
the same header fields and the same body, without a value that depends on whether the
chain exists or on what it contains (ARSIA-Core.md §6.7 item 5). The requesting agent can
still know of a chain from the `chain_id` of the records that it is authorised to read.

---

## 8. State in the ARSIA Message Envelope

State operations are expressed as standard ARSIA messages, transmitted through the
same channels and subject to the same validation as any other ARSIA message. This
section defines the payload type conventions, capability model, compliance inheritance
rules, and error codes specific to state operations.

### 8.1 Payload Type Prefix

All state operations use the payload type prefix `arsiaprotocol.state/`. The complete set of
payload types is:

| Payload type             | Operation | Description                      |
|--------------------------|-----------|----------------------------------|
| `arsiaprotocol.state/get`        | GET       | Retrieve entry by key.           |
| `arsiaprotocol.state/set`        | SET       | Create or update entry.          |
| `arsiaprotocol.state/delete`     | DELETE    | Logical delete.                  |
| `arsiaprotocol.state/purge`      | PURGE     | Physical erasure.                |
| `arsiaprotocol.state/query`      | QUERY     | Search entries by filter.        |
| `arsiaprotocol.state/snapshot`   | SNAPSHOT  | Point-in-time retrieval.         |
| `arsiaprotocol.state/grant`      | GRANT     | Share state access.              |
| `arsiaprotocol.state/revoke`     | REVOKE    | Remove shared access.            |

The `arsiaprotocol.state/` prefix is reserved by the ARSIA Protocol. Implementations MUST NOT
define custom state operations under this prefix. Extensions to the state primitive
MUST use a different prefix (e.g., `com.example.state/custom-operation`).

### 8.2 Required Capabilities

State operations require the following capabilities in the sender's access token:

| Capability              | Operations                           | Description                    |
|------------------------|--------------------------------------|--------------------------------|
| `arsiaprotocol.state.read`     | GET, QUERY                           | Read state entries.            |
| `arsiaprotocol.state.write`    | SET, DELETE, GRANT, REVOKE           | Modify state entries and grants. |
| `arsiaprotocol.state.purge`    | PURGE                                | Physical erasure (elevated).   |
| `arsiaprotocol.state.snapshot`  | SNAPSHOT                             | Temporal queries (elevated).   |

#### 8.2.1 Capability Hierarchy

The State capabilities — `arsiaprotocol.state.read`, `arsiaprotocol.state.write`,
`arsiaprotocol.state.purge`, and `arsiaprotocol.state.snapshot` — are in the reserved
`arsiaprotocol.` namespace and are therefore matched by exact scope entries only, per
the single normative matching rule of ARSIA-Actions.md §1.2 (condition 3). A wildcard
such as `arsiaprotocol.state.*` grants none of them: Authorization Servers do not
issue it and state implementations treat it as satisfying nothing (ARSIA-Actions.md
§1.2).

`arsiaprotocol.state.purge` and `arsiaprotocol.state.snapshot` are elevated
capabilities. They MUST be explicitly granted in the access token's `scope` claim.
They cannot be obtained through wildcards. This restriction is normative and MUST be
enforced by both Authorization Servers (when issuing tokens) and by state
implementations (when validating tokens).

**Rationale:** PURGE is an irreversible, destructive operation that can remove values
still within retention, under a recorded retention override (§3.2.2). SNAPSHOT provides access to historical data that may have been
logically deleted. Both operations require explicit authorisation because their misuse
has regulatory consequences.

> **Note (informative).** This section adds no wildcard semantics of its own: the
> non-delegable capability mechanism of ARSIA-Actions.md §1.2 (condition 3) and §1.4
> is the rule, enforced at the PEP layer and complemented by the Authorization Server
> policy described above.

#### 8.2.2 Capability Enforcement

State implementations MUST enforce capabilities per ARSIA-Core.md §6.4. The
enforcement procedure is:

1. Extract the access token from the request (ARSIA-Core.md §6.3).
2. Verify the token (ARSIA-Core.md §6.4, steps 1-3).
3. Extract the `scope` claim and parse it into a set of capability strings.
4. Verify that the required capability for the requested operation is present in the
   scope set.
5. If the required capability is missing, reject the request with error code
   `"forbidden"` and details:

   <!-- example: arsia-message.schema.json#/$defs/error-details-forbidden -->
   ```json
   {
     "required_capabilities": ["arsiaprotocol.state.purge"],
     "provided_capabilities": ["arsiaprotocol.state.read", "arsiaprotocol.state.write"]
   }
   ```

### 8.3 Compliance Inheritance

When a state operation message carries a `compliance` object in the envelope, the
compliance metadata applies to the state entry being created or modified. The
following inheritance rules are normative:

1. **Data residency.** This rule applies to entries of every scope except session
   (§1.1).

   *Selection.* The zone of the entry is determined as in §2.1.9. A
   `payload.args.data_residency` present in the SET is the entry's own zone. When
   `payload.args` does not contain it, the SET does not change an entry's own zone:
   an entry that already has one keeps it, and an entry that has none inherits the
   message's filled data residency value (ARSIA-Core.md §4.3.7), which includes a
   value filled from the applied profile and not only the literal
   `compliance.data_residency` field. Omitting `payload.args.data_residency`
   therefore never leaves such an entry without the restriction that applies to the
   message.

   *Validation.* A `payload.args.data_residency` present in the SET MUST lie within
   the residency restriction that the effective obligation resolution composes for
   the message (ARSIA-Core.md §4.3.10.5): normalized to a set of ISO 3166-1 alpha-2
   codes (a regional code expanded per ARSIA-Routing.md §5.2), it MUST be a subset of
   the composed restriction. Precedence selects an equal or narrower zone; it never
   widens what the message allows. A value that is not a subset MUST be rejected with
   error code `"invalid_request"` and the diagnostic `obligation_conflict` on the
   `residency` axis (ARSIA-Core.md §4.3.10.6); neither value is applied. When the
   composed restriction is *no restriction*, any zone may be declared.

   This rejection is distinct from `data_residency_violation` (§4.2.3), which reports
   a permitted zone that the implementation cannot serve. This rule defines no
   additional check of an entry's stored zone against the restriction of a later
   message that carries no `payload.args.data_residency`; the restrictions that
   already apply to that message and to the entry (§4.2; ARSIA-Core.md §4.3.6.2)
   remain in force.

2. **Retention.** This rule applies to entries of every scope except session
   (§1.1). The value that applies to a SET is `payload.args.retention` or, when it is
   absent, the envelope's `compliance.retention`. When the SET creates the entry, the
   entry MUST inherit that value, which is resolved against the profile's
   `retention_minimum` per §2.1.8: absent → profile minimum; explicitly below the
   minimum (calendar comparison, ARSIA-Core.md §4.3.6.4.1) → the operation MUST be
   rejected per ARSIA-Core.md §4.3.8 Rule 4. There is no silent clamping. The result
   is preserved for the generation (§2.1.8). When the SET updates the entry, the same
   value, when present, and the floors of the request are checked for compatibility
   with the preserved retention (§3.1.2 rule 7); they never replace it.

3. **Legal basis.** The `compliance.legal_basis` field from the envelope MUST be checked
   when `pii_classification` is `"personal"` (§5.2). The legal basis MUST NOT be stored
   on the StateEntry itself — it is part of the message's compliance context and MUST be
   recorded in the audit event.

4. **Audit.** If the envelope's `compliance.audit_required` is `true`, all state
   operations in that message MUST generate audit events, regardless of the
   implementation's default audit configuration — **including operations on
   session-scoped entries**: this rule takes precedence over the session-scope
   no-audit default of §1.1. If the envelope does not set `audit_required: true`,
   session-scoped operations generate no audit events (§1.1). An operation that
   changes nothing has no event of a change: a DELETE that finds no live entry
   generates no `state_delete` event, and a PURGE that is answered with `"not_found"`
   no `state_purge` event (§3.5). The record of the message itself (§7.1) is written
   as for any message.

5. **Compliance profile.** If the envelope references a `compliance.profile`, the
   profile's defaults MUST be applied for any compliance fields not explicitly set.

### 8.4 Error Codes

State operations use the standard ARSIA error codes defined in ARSIA-Core.md §11.2,
plus the following state-specific error codes:

| Error code         | HTTP status | Description                                 |
|--------------------|------------|----------------------------------------------|
| `conflict`         | 409        | Optimistic concurrency conflict: a precondition (`expected_version`, `expected_generation`) does not hold for the live entry, or the key has no live entry (§3.1.2, rule 4). |
| `invalid_request`  | 400        | Validation failure. Details object specifies the reason (e.g., `missing_legal_basis`, `scope_mismatch`, `data_residency_violation`, `obligation_conflict`, `retention_fixed`, `snapshot_unavailable`). |
| `forbidden`        | 403        | Access denied. The requesting agent has no right over the key for the operation — it is not the owner and no active grant gives it the right (§3.5) —, or lacks the required capability. |
| `not_found`        | 404        | A PURGE by the owner of a key under which the implementation holds no generation and that repeats no purge (§3.5). No other state operation uses this code: a GET of a key without a live entry returns `null`. |
| `payload_too_large`| 413        | The serialized value exceeds 1 MiB.          |
| `not_implemented`  | 501        | The requested operation is not supported (e.g., SNAPSHOT when temporal storage is not available). |
| `unauthorized`     | 401        | Authentication failure. Invalid or missing access token. |

**Conflict error details:**

When a SET fails because a precondition does not hold for the live entry, the error
response MUST include the following details: the live entry's `current_generation`
and `current_version`, each precondition the request stated (`expected_generation`,
`expected_version`), and the live entry's `updated_at` and `updated_by` (the agent of
its last write):

<!-- example: arsia-message.schema.json#/$defs/error-details-conflict-version -->
```json
{
  "current_generation": 2,
  "current_version": 5,
  "expected_generation": 1,
  "expected_version": 3,
  "updated_at": "2026-03-24T15:30:00.000Z",
  "updated_by": "agent:acme.risk-assessor"
}
```

When the key has no live entry, the details MUST consist of `"entry_live": false` and
each precondition the request stated, and MUST NOT include `current_generation`,
`current_version`, `updated_at` or `updated_by`:

<!-- example: arsia-message.schema.json#/$defs/error-details-conflict-absent -->
```json
{
  "entry_live": false,
  "expected_generation": 1,
  "expected_version": 3
}
```

This information allows the requesting agent to understand the conflict and resolve
it (e.g., by re-reading the entry and merging the changes).

**PURGE retention details:** When a PURGE is rejected because it is within retention
and carries no `retention_override` (§3.2.2), the error details MUST consist of
`within_retention` (`true`) and `entry_retained_until`:

<!-- example: arsia-message.schema.json#/$defs/error-details-retention-override -->
```json
{ "within_retention": true, "entry_retained_until": "2031-04-27T14:00:00.000Z" }
```

**Fixed retention details:** When a SET that updates an entry is rejected under
§3.1.2 rule 7, the error details MUST consist of `retention_fixed` (`true`),
`entry_retained_until` (`created_at +` the preserved retention, or `null` when the
generation has no retention period) and `required_retained_until` (the instant that
the value or the floor that failed produces from the same `created_at`):

<!-- example: arsia-message.schema.json#/$defs/error-details-retention-fixed -->
```json
{
  "retention_fixed": true,
  "entry_retained_until": "2027-04-27T14:00:00.000Z",
  "required_retained_until": "2028-04-27T14:00:00.000Z"
}
```

The absent-entry conflict details, PURGE retention details and fixed-retention details
MAY additionally carry `localized_description` under ARSIA-Core.md §11.1; their other
permitted members remain those specified above.

---

## 9. State Conformance Tests

The following test cases define conformance requirements for the State primitive. Each
test is identified by a unique `test_id` and specifies preconditions, actions, and
expected results. These tests are normative — a conformant implementation MUST pass
all tests at the applicable conformance level.

### STATE-01: SET and GET round-trip

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-01`                                                         |
| **description** | Verify that a state entry can be created and retrieved.            |
| **preconditions** | Agent A has capabilities `arsiaprotocol.state.write` and `arsiaprotocol.state.read`. No entry exists at key `agent:a.test/agent/config`. |
| **action**      | 1. Agent A sends SET with key `"agent:a.test/agent/config"`, value `{ "theme": "dark" }`, scope `"agent"`, pii_classification `"none"`. 2. Agent A sends GET with key `"agent:a.test/agent/config"`. |
| **expected**    | GET returns a StateEntry with: `key` = `"agent:a.test/agent/config"`, `value` = `{ "theme": "dark" }`, `scope` = `"agent"`, `owner_agent_id` = `"agent:a.test"`, `pii_classification` = `"none"`, `generation` = `1`, `version` = `1`, `created_at` and `updated_at` are equal and are valid RFC 3339 timestamps. |

### STATE-02: DELETE hides entry from GET

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-02`                                                         |
| **description** | Verify that a logically deleted entry is not returned by GET.      |
| **preconditions** | Entry exists at key `"agent:a.test/agent/temp-data"` with value `{ "temp": true }`. |
| **action**      | 1. Agent A sends DELETE with key `"agent:a.test/agent/temp-data"`. 2. Agent A sends GET with key `"agent:a.test/agent/temp-data"`. |
| **expected**    | DELETE returns `{ "deleted": true, "key": "agent:a.test/agent/temp-data" }`. GET returns `null`. |

### STATE-03: PURGE removes entry permanently and creates audit event

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-03`                                                         |
| **description** | Verify that PURGE physically removes data and generates an audit event without the value. |
| **preconditions** | Entry exists at key `"agent:a.test/agent/gdpr/user-12345"` with `pii_classification` = `"personal"`, value `{ "name": "João Silva", "vat": "PT501234567" }`. Agent A has `arsiaprotocol.state.purge` capability. Compliance profile has `audit_required` = `true`. |
| **action**      | 1. Agent A sends PURGE with key `"agent:a.test/agent/gdpr/user-12345"`. 2. Agent A sends GET with key `"agent:a.test/agent/gdpr/user-12345"`. 3. Query the audit trail for events with key `"agent:a.test/agent/gdpr/user-12345"`. |
| **expected**    | PURGE returns `{ "purged": true, "key": "agent:a.test/agent/gdpr/user-12345", "purged_at": "{timestamp}" }`. GET returns `null`. Audit trail contains a `"state_purge"` event with `key`, `owner_agent_id`, `initiator_agent_id`, `purged_at`, and `pii_classification`. The audit event MUST NOT contain the value `{ "name": "João Silva", "vat": "PT501234567" }`. |

### STATE-04: QUERY with scope filter

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-04`                                                         |
| **description** | Verify that QUERY correctly filters entries by scope.              |
| **preconditions** | Agent A owns 5 entries with scope `"agent"` and 3 entries with scope `"shared"`. All entries are active (not deleted, not expired). |
| **action**      | Agent A sends QUERY with `scope` = `"agent"`.                     |
| **expected**    | Response contains `entries` with exactly 5 StateEntry objects, all with `scope` = `"agent"`. `total` = `5`. No entries with `scope` = `"shared"` are included. |

### STATE-05: Retention enforcement — entry protected before retention expires

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-05`                                                         |
| **description** | Verify that entries are protected during their retention period.   |
| **preconditions** | Entry created with `retention` = `"P6M"`. Compliance profile is `EU-AI-ACT-HIGH-RISK` (profile `retention_minimum` = `"P6M"`). Entry was created less than six calendar months ago. Implementation supports SNAPSHOT. |
| **action**      | 1. Agent A sends DELETE for the entry. 2. Agent A sends GET for the entry. 3. Agent A sends SNAPSHOT with `as_of` = 1 second after the entry's `created_at`. |
| **expected**    | DELETE succeeds (returns `{ "deleted": true, ... }`). GET returns `null` (entry is logically deleted). SNAPSHOT returns the entry with its original value (entry's data is still retained in temporal storage). The implementation MUST NOT physically remove the entry before `created_at + P6M` (calendar arithmetic). |

### STATE-06: Data residency violation rejected

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-06`                                                         |
| **description** | Verify that a SET with a data residency constraint that cannot be honoured is rejected. |
| **preconditions** | Implementation storage is configured for zone `"US"` only. No EU storage backend is available. |
| **action**      | Agent A sends SET with key `"agent:a.test/agent/eu-data"`, value `{ "data": "test" }`, scope `"agent"`, pii_classification `"none"`, data_residency `"EU"`. |
| **expected**    | Error response with code `"invalid_request"` and details containing `{ "data_residency_violation": true, "required_zone": "EU" }`. No entry is created. |

### STATE-07: Shared state grant and cross-agent access

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-07`                                                         |
| **description** | Verify that a grant enables cross-agent read access.               |
| **preconditions** | Agent A owns entry at key `"agent:a.test/agent/shared-data"` with value `{ "context": "risk-assessment" }`. Agent B (`agent:b.test`) has `arsiaprotocol.state.read` capability but no grant from Agent A. |
| **action**      | 1. Agent B sends GET for key `"agent:a.test/agent/shared-data"`, and for a key of Agent A under which no entry exists, `"agent:a.test/agent/no-such-data"`. (Both should fail.) 2. Agent A sends GRANT with `key_pattern` = `"agent:a.test/agent/shared-data"`, `grantee_agent_id` = `"agent:b.test"`, `access_level` = `"read"`. 3. Agent B sends GET for key `"agent:a.test/agent/shared-data"`. (Should succeed.) |
| **expected**    | Step 1: Error with code `"forbidden"`, with the same code and the same `details` for the two keys. Step 2: GRANT returns `{ "grant_id": "{uuid}", ... }`. Step 3: GET returns the StateEntry with value `{ "context": "risk-assessment" }`. |

### STATE-08: SNAPSHOT returns correct point-in-time state

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-08`                                                         |
| **description** | Verify that SNAPSHOT returns historical state, not current state.  |
| **preconditions** | Implementation supports temporal storage. Entry created at T1 with value `"v1"`. Entry updated at T2 (where T2 > T1) with value `"v2"`. Agent has `arsiaprotocol.state.snapshot` capability. |
| **action**      | Agent A sends SNAPSHOT with `as_of` = T1 + 1 second (a time between T1 and T2). |
| **expected**    | SNAPSHOT returns the entry with value `"v1"` (the state at the requested point in time, before the T2 update). The entry's `generation` in the snapshot is `1`, its `version` is `1`, and `updated_at` is approximately T1. |

### STATE-09: Personal data requires legal basis

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-09`                                                         |
| **description** | Verify that SET rejects personal data without a legal basis.       |
| **preconditions** | Agent A has `arsiaprotocol.state.write` capability.                       |
| **action**      | Agent A sends SET with key `"agent:a.test/agent/personal/user-99"`, value `{ "email": "user@example.com" }`, scope `"agent"`, pii_classification `"personal"`. The message envelope does NOT contain `compliance.legal_basis`. |
| **expected**    | Error response with code `"invalid_request"` and details `{ "missing_legal_basis": true }`. No entry is created. |

### STATE-10: Optimistic concurrency control (conflict detection)

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-10`                                                         |
| **description** | Verify that SET with `expected_version` detects concurrent modifications. |
| **preconditions** | Entry exists at key `"agent:a.test/agent/counter"` with value `{ "count": 1 }`, version `1`. |
| **action**      | 1. Agent A reads the entry (version = 1). 2. Agent B updates the entry to `{ "count": 2 }` (version becomes 2). 3. Agent A sends SET with key `"agent:a.test/agent/counter"`, value `{ "count": 10 }`, `expected_version` = `1`. |
| **expected**    | Agent A's SET fails with error code `"conflict"` and details `{ "current_generation": 1, "current_version": 2, "expected_version": 1, "updated_at": "{T}", "updated_by": "agent:b.test" }`. The entry retains Agent B's value `{ "count": 2 }` at version `2`. |

### STATE-11: Profile defaults applied when field is missing

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-11`                                                          |
| **description**   | Verify that profile defaults fill missing compliance sub-fields     |
| **preconditions** | Message has `compliance.profile = "EU-AI-ACT-HIGH-RISK"` but no `audit_required` field. |
| **action**        | Receiving agent processes the message and determines the effective `audit_required` value. |
| **expected**      | `audit_required` defaults to `true` (from EU-AI-ACT-HIGH-RISK profile). An `ArsiaAuditRecord` is generated for this message. |

### STATE-12: Per-message override of profile default

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-12`                                                          |
| **description**   | Verify that per-message values override profile defaults            |
| **preconditions** | Message has `compliance.profile = "EU-AI-ACT-HIGH-RISK"` and `compliance.retention = "P365D"`. |
| **action**        | Receiving agent processes the message and computes `retained_until`. |
| **expected**      | Audit record has `retained_until` = retention anchor + P365D (calendar arithmetic per ARSIA-Core.md §4.3.6.4.1), `declared_retention = "P365D"`, `effective_retention = "P365D"`, `retention_source = "per-message"`. P365D exceeds the profile minimum of P6M, so it is accepted. |

### STATE-13: MIFID-II retention floor enforced

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-13`                                                          |
| **description**   | Verify that the MIFID-II retention floor of P1827D is enforced by rejection |
| **preconditions** | Message has `compliance.profile = "MIFID-II"` and `compliance.retention = "P365D"`. |
| **action**        | Receiving agent validates retention per ARSIA-Core.md §4.3.8 Rule 4 (profile retention floor). |
| **expected**      | Message is rejected with error code `"invalid_request"` and details including `insufficient_retention: true`, `profile: "MIFID-II"`, `declared_retention: "P365D"`, `minimum_retention: "P1827D"`, `retention_anchor`, `declared_retained_until`, `minimum_retained_until`, `resolution_source: "per-message"`. No clamping occurs. |

### STATE-14: Audit record immutability

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-14`                                                          |
| **description**   | Verify that audit records cannot be updated or deleted              |
| **preconditions** | An `ArsiaAuditRecord` has been created for a processed message.     |
| **action**        | Attempt to UPDATE the `human_oversight_status` field of the existing record. Attempt to DELETE the record. |
| **expected**      | Both operations are rejected. The implementation does not provide UPDATE or DELETE operations on audit records. New oversight events generate new audit records linked by `message_id`. |

### STATE-15: Audit trail query with filters

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-15`                                                          |
| **description**   | Verify that the audit query endpoint returns correctly filtered results |
| **preconditions** | 20 audit records exist. 5 have `compliance_profile_resolved = "MIFID-II"`. The requesting agent holds a valid token for the receiving agent, with the capability `arsiaprotocol.audit.read` and no record-level restriction. |
| **action**        | `GET /.well-known/arsia/audit?compliance_profile=MIFID-II&limit=10`, with that token (ARSIA-Core.md §6.7) |
| **expected**      | Response contains exactly 5 records. `has_more` is `false`. `total` is `5`. All returned records have `compliance_profile_resolved = "MIFID-II"`. |

### STATE-16: Recreation after DELETE starts a new generation

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-16`                                                         |
| **description** | Verify that recreation after DELETE starts a new generation and that a stale precondition is rejected. |
| **preconditions** | Implementation supports temporal storage. Agent A has `arsiaprotocol.state.write` and `arsiaprotocol.state.snapshot`. |
| **action**      | 1. Agent A sends SET for `"agent:a.test/agent/profile"` with value `"v1"` at T1, and with value `"v2"` at T2. 2. Agent A sends DELETE at T3. 3. Agent A sends SET with value `"w1"` at T4. 4. Agent A sends SET with `expected_generation` = `1` and `expected_version` = `1`. 5. Agent A sends SNAPSHOT with `as_of` between T2 and T3, and SNAPSHOT with `as_of` after T4. |
| **expected**    | Step 3 returns `generation` `2`, `version` `1`, `created_at` approximately T4. Step 4 fails with `"conflict"` and details `{ "current_generation": 2, "current_version": 1, "expected_generation": 1, "expected_version": 1, "updated_at": "{T4}", "updated_by": "agent:a.test" }`. The first SNAPSHOT returns `generation` `1`, `version` `2`, value `"v2"`. The second SNAPSHOT returns `generation` `2`, `version` `1`, value `"w1"`; if it also returns the logically deleted earlier entry (§3.2.1), that entry carries `generation` `1` and `deleted: true`. |

### STATE-17: PURGE repetition and PURGE after a later write

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-17`                                                         |
| **description** | Verify PURGE repetition and PURGE after a later write.             |
| **preconditions** | Agent A owns `"agent:a.test/agent/record"` and has `arsiaprotocol.state.purge` and `arsiaprotocol.state.write` (step 3 is a SET). The entry has no retention period (no profile `retention_minimum`, no `retention`). |
| **action**      | 1. Agent A sends PURGE for the key (new idempotency key). 2. Agent A sends PURGE for the key again (new idempotency key). 3. Agent A sends SET for the key. 4. Agent A sends PURGE for the key (new idempotency key). |
| **expected**    | Step 2 returns the `purged_at` of step 1, and no second `state_purge` record exists. Step 3 creates an entry whose `generation` is the purged generation plus `1`. Step 4 returns a new `purged_at` and produces a second `state_purge` record carrying the generation created in step 3. |

### STATE-18: PURGE within retention requires a retention override

| Field           | Value                                                              |
|-----------------|--------------------------------------------------------------------|
| **test_id**     | `STATE-18`                                                         |
| **description** | Verify that a PURGE of values within retention requires a retention override, determined from stored state. |
| **preconditions** | Agent A created `"agent:a.test/agent/record"` at T0 under `compliance.profile = "MIFID-II"` (effective retention `P1827D`). Agent A has `arsiaprotocol.state.purge`. |
| **action**      | 1. Agent A sends PURGE without `retention_override` at T0 + 30 days. 2. Agent A sends PURGE with `retention_override` `{ "reason": "gdpr_art17_erasure", "determination_ref": "DPO-2026-0042" }`. |
| **expected**    | Step 1 fails with `"invalid_request"` and details `{ "within_retention": true, "entry_retained_until": "{T0 + P1827D}" }`; GET still returns the entry, and no `state_purge` record exists. Step 2 succeeds; its `state_purge` record carries `within_retention: true`, `entry_retained_until` = T0 + P1827D and the `retention_override` as sent, and its own retention fields are those of §7.3. |

### STATE-19: Access to the audit trail

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-19`                                                          |
| **description**   | Verify that the capability of the token bounds the records, the counts, the pages and the chains that an audit query returns (§7.4) |
| **preconditions** | The audit trail is one chain of 6 entries: 3 records with `event_type` `"asset_transfer"`, 2 other records, and 1 tombstone. No record-level restriction applies. Token G grants `arsiaprotocol.audit.read`; token F grants only `arsiaprotocol.assets.audit.read`; token N grants neither. |
| **action**        | (a) Query without filters and with `limit=2`, with G, and the following pages. (b) The same with F. (c) Query with `event_type=request`, with F. (d) Query with the `chain_id` of the chain, with G and with F. (e) Any query with N, and without a token. |
| **expected**      | (a) `total` is 5 and the pages contain the 5 records. (b) `total` is 3, the pages contain the 3 asset transfer records, and `has_more` and `next_cursor` concern only them. (c) `total` is 0 and `records` is empty. (d) With G, the 6 entries; with F, HTTP 403. (e) HTTP 403 with N and HTTP 401 without a token. No refusal is an ARSIA envelope, and no refusal is HTTP 404. |

### STATE-20: Queries of the audit trail

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-20`                                                          |
| **description**   | Verify how the audit query endpoint reads a query, which queries it refuses, and how it continues a query from a cursor (§7.4) |
| **preconditions** | The audit trail of STATE-19, in which two of the records have the same `processed_at`. The value of one `payment_reference` is `A+B`. Tokens G and F are those of STATE-19. For (c), a trail with more than 1000 records that G can read, 1001 for example: over a shorter one, an agent that does not reduce the limit gives the same answer. |
| **action**        | (a) Queries with an unknown parameter, a repeated one (also as `limit` and `%6Cimit`), one without a value, `limit=0`, an `event_type` that §7.1 does not list, a literal `+`, an invalid percent-encoding, an `after` later than `before`, and `chain_id` together with a filter. (b) `payment_reference=A%2BB`, a valid `payment_reference` that no record has, and `after` equal to `before`. (c) `limit=5000`, over the longer trail. (d) With G, every page of a query with `limit=1`. (e) With F, an `after_record_id` that identifies a record of another type, and one that identifies no record. (f) With G, the `chain_id` of the chain with `after_chain_seq` `0`, equal to its last position, and greater. (g) The `chain_id` of a chain that does not exist, with G and with F, and, with F, that of the chain of the preconditions. (h) A query of (a) without a token, with a token that grants neither capability, and, with F, with the `chain_id` of the chain of the preconditions and with that of a chain that does not exist. |
| **expected**      | (a) HTTP 400 for each. (b) The record; HTTP 200 without records and with `total` 0; the same. (c) HTTP 200 with exactly 1000 records, `has_more` `true`, the `record_id` of the last one in `next_cursor`, and the number of all the records of the trail in `total`. (d) Each record once, the two of the same instant in the order of their `record_id`. (e) HTTP 400, one answer for the two. (f) The 6 entries; HTTP 200 without entries, with `total` 6 and `has_more` `false`, for the other two. (g) With G, HTTP 200 without entries and with `total` 0. With F, HTTP 403, one answer for the two chains. (h) HTTP 401, HTTP 403, and HTTP 400, one answer for the two chains. |

### STATE-21: One reading of a key

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-21`                                                          |
| **description**   | Verify that the owner and the scope of an entry are those read from its key, whoever sends the request (§2.1.1) |
| **preconditions** | Agent A is `agent:a.test`, Agent R is `agent:a.test/agent` and Agent C is `agent:a.test/channel`. Each has `arsiaprotocol.state.write` and `arsiaprotocol.state.read`. No entry exists under the keys of the actions. |
| **action**        | (a) A sends SET with key `agent:a.test/agent/agent/x` and scope `"agent"`. (b) R sends SET with the same key and scope. (c) A sends SET with key `agent:a.test/agent/shared/y` and scope `"shared"`; then with scope `"agent"`; then with scope `"shared"` again. (d) C sends SET with key `agent:a.test/channel/shared/z` and scope `"shared"`. (e) A sends GET with key `agent:a.test/user/profile`, and with key `agent:a.test/agent/`. (f) A sends GRANT with `key_pattern` `agent:a.test/session/agent/*`, and with `agent:a.test/agent/session/*`, to Agent C with `access_level` `"read"`. (g) R sends GRANT with `key_pattern` `agent:a.test/agent/x*` to Agent C. |
| **expected**      | (a) The entry is created with `owner_agent_id` `agent:a.test` and `scope` `"agent"`. (b) The SET is rejected with `"forbidden"`: the owner read from the key is `agent:a.test`, R creates no entry, and the entry of (a) is unchanged. (c) The first and the third SET are rejected with `"invalid_request"` and the same details, `{ "scope_mismatch": true, "existing_scope": "agent" }`; the second creates the entry `shared/y` in the scope `"agent"`. (d) The entry is created with `owner_agent_id` `agent:a.test/channel` and `scope` `"shared"`. (e) Each is rejected with `"invalid_request"`: the first key has no scope segment and the second no local key. (f) The first GRANT is rejected with `"invalid_request"`, its pattern being of the scope `"session"`; the second returns a grant whose `key_pattern` is exactly `agent:a.test/agent/session/*`. (g) The GRANT is rejected with `"forbidden"`: the pattern is one that §3.3.1 admits, and its owner is `agent:a.test`, not R. |

### STATE-22: Authorization of state operations

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-22`                                                          |
| **description**   | Verify who may perform each operation on a key, and that a refusal does not depend on what is stored (§3.5) |
| **preconditions** | Agent A (`agent:a.test`) owns a live entry under `agent:a.test/agent/k1`, and no entry was ever written under `agent:a.test/agent/k2`. Agent B (`agent:b.test`) holds a grant of A with `key_pattern` `agent:a.test/agent/k*` and `access_level` `"read_write"`; Agent C (`agent:c.test`) holds none. A, B and C have `arsiaprotocol.state.read`, `arsiaprotocol.state.write` and `arsiaprotocol.state.purge`. Token N covers no State capability. |
| **action**        | (a) C sends GET, SET, DELETE and PURGE for `k1`, and the same four for `k2`. (b) B sends GET for `k1` and for `k2`. (c) B sends SET for `k1`, then SET for `k2`, with and without `expected_version`. (d) B sends DELETE and PURGE for `k1` and for `k2`. (e) A sends DELETE for `k2`; A sends PURGE for `k2`. (f) C sends QUERY with `owner_agent_id` `agent:a.test`; B sends the same QUERY. (g) A revokes the grant; B sends GET and SET for `k1`. (h) A request of C with token N, for `k1`; and a GET of C with token N and key `agent:a.test/user/x`. |
| **expected**      | (a) Each of the eight is answered with `"forbidden"`, and the answers for `k1` and for `k2` have the same code and the same `details`. (b) The entry; `null`. (c) The entry is updated, its `owner_agent_id` is still `agent:a.test`, and the audit event names B as `actor_agent_id`; the SET for `k2` is answered with `"forbidden"` both times, and no entry is created. (d) Each is answered with `"forbidden"`, the same for `k1` and for `k2`. (e) The DELETE succeeds with `{ "deleted": true, "key": "agent:a.test/agent/k2" }`, with no entry, no generation and no `state_delete` event; the PURGE is answered with `"not_found"`, with no `state_purge` event. (f) For C, `entries` is empty and `total` is 0, with no error; for B, the entry of `k1`. (g) Both are answered with `"forbidden"`. (h) `"forbidden"` with the two capability arrays; `"invalid_request"`, the key being no key. |

### STATE-23: Personal data without a data residency

| Field             | Value                                                               |
|-------------------|---------------------------------------------------------------------|
| **test_id**       | `STATE-23`                                                          |
| **description**   | Verify that an admissible SET of personal data is stored whichever data residency applies to it, and that the compliance warning is logged exactly when a version is written to which no geographic constraint applies (§2.1.10) |
| **preconditions** | Agent A is `agent:a.test`, with `arsiaprotocol.state.write`. No entry exists under the keys of the actions. The implementation has storage in the zone `PT` and none in the zone `JP`. Every message carries `compliance.profile` `"GDPR-STANDARD"` and `compliance.legal_basis` `"consent"`; `compliance.data_residency` is absent unless the action states it. Every SET has scope `"agent"` and pii_classification `"personal"` unless the action states another. The session of the key of (g) is active. The message of (a) is still admissible when it is sent again in (h) (ARSIA-Core.md §10.3). The compliance warnings that the implementation logs can be read. |
| **action**        | (a) A sends SET with key `agent:a.test/agent/p1` and no `data_residency`, in a message that carries an `idempotency.key`. (b) A sends SET for `p1` again, with another value. (c) A sends SET for `p1` with `data_residency` `"PT"`. (d) A sends SET for `p1` without `data_residency`. (e) A sends SET with key `agent:a.test/agent/p2` and no `data_residency`, in a message whose `compliance.data_residency` is `"PT"`; then SET for `p2` again, in a message without `compliance.data_residency`. (f) A sends SET with key `agent:a.test/agent/p3` and `data_residency` `"FR"`, in a message whose `compliance.data_residency` is `"PT"`; and SET with key `agent:a.test/agent/p4` and `data_residency` `"JP"`. (g) A sends SET with key `agent:a.test/session/p5`, scope `"session"` and no `data_residency`. (h) A sends the message of (a) again, with the same `idempotency.key`. |
| **expected**      | (a) Version 1 is written; no geographic constraint applies to it, and a compliance warning for the residency of personal data is logged. (b) Version 2 is written, and a second such warning is logged. (c) Version 3 is written with `PT` as the zone of the entry itself; no such warning. (d) Version 4 is written; the entry keeps the zone `PT`; no such warning. (e) The first SET writes version 1, which inherits `PT`, with no such warning; the second writes version 2, to which no geographic constraint applies, and the warning is logged. (f) The first SET is rejected with `"invalid_request"` and the diagnostic `obligation_conflict` on the `residency` axis; the second with `"invalid_request"` and details `{ "data_residency_violation": true, "required_zone": "JP" }`. Neither writes a version, and no residency warning is logged for them. (g) The entry is stored; no residency warning is logged. (h) The stored response of (a) is returned (ARSIA-Core.md §10.3); no version is written and no further warning is logged. A version is written by the SETs of (a) to (e) and of (g), which no rule refuses, and by no other: no SET of the test is rejected because no geographic constraint applies to its entry. |

---

## 10. Security Considerations

### 10.1 Access Control

State access control is layered:

1. **Transport-level authentication.** All state operation messages are ARSIA messages
   and MUST be transmitted over TLS 1.3 or later (ARSIA-Core.md §8.1).

2. **Message-level authentication.** All state operation messages MUST be signed per
   ARSIA-Core.md §5.1. The signature proves the identity of the requesting agent.

3. **Token-based authorization.** All state operation messages MUST carry a valid
   access token with the required capabilities (§8.2).

4. **Entry-level access control.** The state implementation enforces ownership and
   grant-based access control per the rules defined in §3.1 and §3.3.

These layers are cumulative. An agent must pass all four layers to perform a state
operation. A failure at any layer results in rejection.

**Principle of least privilege.** Agents SHOULD request only the capabilities they
need. An agent that only reads state SHOULD request `arsiaprotocol.state.read` only
(wildcards within the reserved namespace satisfy nothing — ARSIA-Actions.md §1.2).
An agent that never needs to purge data SHOULD NOT be granted
`arsiaprotocol.state.purge`.

### 10.2 Injection and Abuse

**Key injection.** The key format (§2.1.1) restricts allowed characters to
`[a-zA-Z0-9:._/\-]`, which excludes control characters, the null byte and white space.
Implementations MUST validate keys against the pattern and the reading of §2.1.1 before
processing any operation.
The pattern does not make a key safe to use as a path: dots and slashes are allowed, and
`agent:acme.echo-client/agent/../../other/secret` is a valid key. A key is a logical
identifier. It has the meaning this specification gives it — the owner, the scope and
the local key that §2.1.1 reads from it, and the reserved local prefix (§2.2) — and no
segment has a
meaning for a file system or for any other storage namespace: `.` and `..` are ordinary
segments. An implementation whose backend maps keys to paths, object names or another
hierarchical namespace MUST treat every segment as data, MUST keep each operation
confined to the storage space authorised for that operation, whatever the key contains,
and MUST preserve the identity of keys: different keys map to different stored objects.

**Value injection.** State values are opaque JSON. Implementations MUST NOT interpret
or execute value contents. Values MUST be treated as data, not as code or commands.
Agents that consume state values MUST validate and sanitise the values before using
them in any context where injection is possible (SQL queries, shell commands, HTML
rendering, etc.).

**Denial of service.** The per-agent storage limits (§5.4) and per-query result limits
(§3.1.4) mitigate unbounded resource consumption. Implementations SHOULD additionally
enforce rate limits on state operations, consistent with the agent's `rate_limits`
from its discovery metadata (ARSIA-Core.md §7.1).

**Enumeration attacks.** An agent SHOULD NOT be able to discover the existence of
entries it cannot access. A QUERY and a SNAPSHOT MUST leave out the entries that the
agent may not read and MUST NOT report an error for them: their result is empty when
the agent may read none (§3.5). A GET, a SET, a DELETE and a PURGE of an agent
without a right over the key MUST be answered with `"forbidden"`, and that answer
MUST be the same whether or not an entry exists under the key (§3.5): the refusal
tells the agent what it already knows, that it has no right. A missing capability is
answered with `"forbidden"` and the two capability arrays (§8.2.2).

### 10.3 Side-Channel Risks

**Timing attacks.** Implementations SHOULD use constant-time comparison for key
lookups when the key may reveal information about other agents' entries. In practice,
this is most relevant for the QUERY operation where an agent queries with a
`key_prefix` that could match entries owned by other agents.

**Storage size inference.** Agents SHOULD NOT be able to infer the storage usage of
other agents. QUERY result counts MUST only reflect entries accessible to the
requesting agent, not the total number of entries in the system.

### 10.4 Encryption at Rest

Encryption-at-rest obligations scale with the PII classification. Implementations
MUST encrypt state entry values at rest when `pii_classification` is `"personal"`;
for `"sensitive"` entries all obligations of `"personal"` apply and, additionally,
implementations MUST use **authenticated encryption** (an AEAD construction such as
AES-GCM or ChaCha20-Poly1305 — defined here; §2.1.10 defines the classification
levels, not the cipher requirements). Implementations SHOULD
encrypt values at rest when `pii_classification` is `"pseudonymised"`. Encryption at
rest for entries with `pii_classification` of `"none"` is RECOMMENDED but not
required.

**Key management.** Encryption keys for at-rest encryption MUST be managed according
to the same key management requirements as ARSIA signing keys
(ARSIA-Identity.md §2.1): no plaintext storage in production, HSM or cloud KMS
RECOMMENDED.

**Encryption scope.** At-rest encryption applies to the `value` field of the
StateEntry. Metadata fields (key, scope, timestamps, version) are NOT required to be
encrypted, as they are needed for index operations. However, implementations SHOULD
encrypt the `key` field when it may contain PII-derived identifiers (e.g., keys that
include client tax numbers).

---

## 11. Implementation Guidance (Informative)

This section provides non-normative guidance for implementors. The recommendations
are based on operational experience with state management in regulated environments.

### 11.1 Storage Backend Selection

The ARSIA State primitive is intentionally storage-agnostic. The following table
provides guidance on storage backend selection:

| Backend          | Suitable for                           | Temporal storage | Notes                        |
|------------------|----------------------------------------|-----------------|------------------------------|
| PostgreSQL       | Agent/Shared scope, regulated          | Yes (via temporal tables or event sourcing) | Best for compliance-heavy deployments. Supports SNAPSHOT natively with temporal features. |
| Redis            | Session scope, high-throughput         | No (without custom extension) | Excellent for session state with TTL-based expiry. Not suitable for compliance-requiring durability. |
| S3 / Object store| Large values, archival                 | Yes (via versioning) | Good for archival and large binary-referenced data. Higher latency for reads. |
| SQLite           | Development, single-agent              | Limited          | Suitable for development and testing. Not recommended for production regulated deployments. |
| DynamoDB         | Cloud-native, auto-scaling             | Yes (via point-in-time recovery) | Good for cloud deployments with configurable region pinning for data residency. |
| CockroachDB      | Multi-region, strong consistency       | Yes (via AS OF SYSTEM TIME) | Excellent for multi-region deployments with data residency requirements. |

Implementations MAY use multiple backends — for example, Redis for session state and
PostgreSQL for agent and shared state. The ARSIA interface is uniform regardless of
the backend.

### 11.2 Temporal Storage

SNAPSHOT support requires temporal storage — the ability to query historical versions
of entries. Several approaches are available:

1. **Temporal tables (PostgreSQL).** PostgreSQL's system-versioned temporal tables
   (SQL:2011) provide native point-in-time queries. This is the RECOMMENDED approach
   for PostgreSQL-based implementations.

2. **Event sourcing.** Store every state change as an immutable event. Reconstruct
   state at any point in time by replaying events up to the desired timestamp. This
   approach is more complex but preserves every state transition as an append-only
   event log (tamper evidence remains bounded by §7.2).

3. **Version table.** Maintain a separate table of (key, generation, version, value,
   timestamp) tuples. SNAPSHOT queries filter by timestamp. Simpler than event sourcing but
   requires periodic cleanup.

4. **Object store versioning.** S3 and compatible object stores support object
   versioning natively. Each version has a timestamp. SNAPSHOT queries list versions
   and select the appropriate one.

The choice of temporal storage approach is an implementation decision. The ARSIA
protocol requires only that the SNAPSHOT operation returns correct results per §3.2.1.

### 11.3 Performance Considerations

**Key indexing.** The `key` field MUST be indexed for efficient GET operations. The
`key_prefix` filter in QUERY benefits from a prefix index (e.g., a B-tree index on
the key column in PostgreSQL, or a range key in DynamoDB).

**Pagination.** The QUERY operation supports offset-based pagination. For large result
sets, offset-based pagination can be inefficient. Implementations MAY additionally
support cursor-based pagination as a non-standard extension, using a custom field in
the `payload.args`.

**Caching.** Implementations MAY cache frequently-read entries (especially
global-scoped entries) in memory. Cache invalidation MUST respect version semantics:
a cached entry MUST be invalidated when a SET operation changes the entry. For
global-scoped entries that change infrequently, a TTL-based cache with a 60-second
refresh interval is RECOMMENDED.

**Batch operations.** This specification does not define batch SET or batch DELETE
operations. Implementations that need batch operations for performance reasons MAY
define them as extensions under a custom payload type prefix. Batch operations MUST
generate individual audit events for each affected entry — a single batch audit event
is not sufficient for regulatory compliance.

### 11.4 Hash Chain

Audit records are linked by the hash chain of §7.2: each record's `hash_chain` commits
to the record itself, to the previous chain value and to the chain context, providing
bounded tamper evidence (modification, removal, insertion and reordering against an
independently held head — see §7.2 for the construction, the verification procedure
and the explicit exclusions) without external infrastructure. The chain is REQUIRED
at the Compliance and Full conformance levels and RECOMMENDED at Core
(ARSIA-Core.md §12). It enables offline tamper detection and cross-system audit
verification; external anchoring of chain heads remains optional (§7.2).

---

## 12. References

### 12.1 Normative References

- **ARSIA-Core.md** — ARSIA Protocol Core Specification, Draft-02.
  §3 (Agent Identifier Format), §4 (Message Envelope), §4.2.1 (Correlation ID),
  §4.2.2 (Expiration), §4.3.6 (Compliance Field Definition),
  §4.3.7 (Field Inheritance), §4.3.8 (Validation Rules),
  §5 (Message Security), §6.4 (Capability Enforcement),
  §6.7 (Requests without an Envelope), §8.1 (HTTP/2 Transport), §8.3 (Timing),
  §9.2 (Brokered Routing — Data Residency), §11.2 (Error Codes).

- **ARSIA-Identity.md** — ARSIA Identity Primitive, Draft-02.
  §1.2 (IdentityRecord — `owner_id`, `owner_name` for Art. 30 records),
  §2.1 (Key Pair Requirements — key management for encryption at rest).

- **ARSIA-Actions.md** — ARSIA Actions Primitive, Draft-02.
  §1.1 (Capability Naming).

- **RFC 2119** — Key words for use in RFCs to Indicate Requirement Levels.
  Bradner, S. March 1997. BCP 14.

- **RFC 3339** — Date and Time on the Internet: Timestamps.
  Klyne, G. and C. Newman. July 2002.

- **RFC 3986** — Uniform Resource Identifier (URI): Generic Syntax.
  Berners-Lee, T., Fielding, R., and L. Masinter. January 2005. STD 66.

- **RFC 8174** — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words.
  Leiba, B. May 2017. BCP 14.

- **RFC 8259** — The JavaScript Object Notation (JSON) Data Interchange Format.
  Bray, T. December 2017.

- **RFC 8785** — JSON Canonicalization Scheme (JCS).
  Rundgren, A., Jordan, B., and S. Erdtman. June 2020.

- **RFC 9562** — Universally Unique IDentifiers (UUIDs).
  Davis, K., Peabody, B., and P. Leach. May 2024.

### 12.2 Informative References

- **GDPR** — Regulation (EU) 2016/679 of the European Parliament and of the Council.
  - Art. 4(5) — Definition of pseudonymisation.
  - Art. 5(1)(c) — Data minimisation principle.
  - Art. 5(1)(e) — Storage limitation principle.
  - Art. 5(2) — Accountability principle.
  - Art. 6 — Lawfulness of processing.
  - Art. 17 — Right to erasure ('right to be forgotten'); Art. 17(3)(b) — compliance
    with a legal obligation.
  - Recital 26 — pseudonymised data.
  - Art. 20 — Right to data portability.
  - Art. 30 — Records of processing activities.

- **EU AI Act** — Regulation (EU) 2024/1689.
  - Art. 13 — Transparency and provision of information to deployers.
  - Art. 14 — Human oversight.
  - Art. 26(6) — Obligations of deployers — automatic logging retention (6 months).
  - Art. 113 — Entry into force and application (point (c) as amended by Regulation
    (EU) 2026/1744).

- **Regulation (EU) 2026/1744** of the European Parliament and of the Council of 8 July
  2026 amending Regulations (EU) 2024/1689, (EU) 2018/1139 and (EU) 2023/1230 as regards
  the simplification of the implementation of harmonised rules on artificial
  intelligence (Digital Omnibus on AI).
  - Art. 1(40) — Amendment of Article 113 of Regulation (EU) 2024/1689.

- **MiFID II** — Directive 2014/65/EU.
  - Art. 16(6) — records of all services, activities and transactions.
  - Art. 16(7) — recording of telephone conversations and electronic communications
    (five years; up to seven where requested by the competent authority).

- **MiFIR** — Regulation (EU) No 600/2014 of the European Parliament and of the
  Council of 15 May 2014 on markets in financial instruments.
  - Art. 25(1) — obligation to maintain records (orders and transactions, five years).

- **Common Agricultural Policy (CAP)** — Regulation (EU) 2021/2116.
  - Record-keeping requirements for agricultural subsidies and payments.

- **Regulation (EU) 2025/2649** of the European Parliament and of the Council of
  19 December 2025 amending Regulation (EU) 2021/2115 as regards the conditionality
  system, types of intervention in the form of direct payment, types of intervention in
  certain sectors and rural development and annual performance reports and Regulation
  (EU) 2021/2116 as regards suspensions of payments, annual performance clearance and
  controls and penalties.
  - Art. 2, point (10) — Deletion of Article 54 of Regulation (EU) 2021/2116.
  - Art. 4 — Entry into force and application.

- **Commission Delegated Regulation (EU) 2017/565** — supplementing MiFID II as regards
  organisational requirements and operating conditions for investment firms.
  - Art. 72 — retention of records: medium and form (Article 16(6) of Directive
    2014/65/EU); sets no period.

- **DORA** — Regulation (EU) 2022/2554 of the European Parliament and of the Council
  of 14 December 2022 on digital operational resilience for the financial sector.
  - Art. 17 (ICT-related incident management).
  - Art. 19 (reporting of major ICT-related incidents).

- **Commission Delegated Regulation (EU) 2025/301** of 23 October 2024 supplementing
  Regulation (EU) 2022/2554 with regard to regulatory technical standards specifying
  the content and time limits for the initial notification of, and intermediate and
  final report on, major ICT-related incidents, and the content of the voluntary
  notification for significant cyber threats.
  - Art. 5(1)(a) (time limit for the initial notification).

- **PSD2** — Directive (EU) 2015/2366 of the European Parliament and of the Council of
  25 November 2015 on payment services in the internal market.
  - Art. 97 (strong customer authentication).

- **ISO 3166-1** — Codes for the representation of names of countries and their
  subdivisions — Part 1: Country codes. Alpha-2 codes used for data residency zones.

- **SQL:2011** — ISO/IEC 9075:2011. Temporal features (system-versioned temporal
  tables) referenced in implementation guidance (§11.2).

---
ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs](https://arsialabs.ai)
