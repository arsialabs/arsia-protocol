<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
# ARSIA-State — Requirements Traceability Matrix

| ID | § | Modal | Layer | Kind | Requirement | Schema | Vector |
|----|---|-------|-------|------|-------------|--------|--------|
| STATE-§1-01 | 1 | MUST | sdk | structural | Every state entry (§2) MUST declare exactly one scope. | arsia-state-entry | ITV-21, ITV-22, ITV-179 |
| STATE-§1-02 | 1 | MUST_NOT | sdk | behavioural_negative | The scope is immutable after creation — an entry's scope MUST NOT be changed. | — | ITV-179 |
| STATE-§1-03 | 1 | MUST | sdk | procedural | To move data between scopes, the agent MUST create a new entry in the target scope and delete the original | — | — |
| STATE-§1.1-01 | 1.1 | MUST_NOT | sdk | behavioural_negative | The session timeout MUST NOT exceed 24 hours. | — | — |
| STATE-§1.1-02 | 1.1 | RECOMMENDED | sdk_enabled | behavioural_positive | A session timeout of 1 hour is RECOMMENDED. | — | — |
| STATE-§1.1-03 | 1.1 | MUST | sdk | behavioural_positive | When the session ends, all session-scoped entries for that correlation chain MUST be eligible for immediate removal | — | — |
| STATE-§1.1-04 | 1.1 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD remove session state entries promptly after session termination | — | — |
| STATE-§1.1-05 | 1.1 | MUST_NOT | sdk_enabled | behavioural_negative | Other agents, including compliance brokers, MUST NOT access session-scoped entries. | — | ITV-180, ITV-971, ITV-972, ITV-973, ITV-978, ITV-979, ITV-983, ITV-984 |
| STATE-§1.1-06 | 1.1 | MUST_NOT | deployment | behavioural_negative | Session state MUST NOT be persisted to durable storage under normal operating conditions | — | — |
| STATE-§1.1-07 | 1.1 | SHOULD | deployment | behavioural_positive | Session state SHOULD be held in volatile memory (RAM, in-process cache, or equivalent) | — | — |
| STATE-§1.1-08 | 1.1 | MUST | deployment | procedural | Implementations using durable storage for session state MUST delete those entries upon session termination | — | — |
| STATE-§1.1-09 | 1.1 | MUST_NOT | deployment | behavioural_negative | Session state in durable storage MUST NOT be included in backup or replication processes | — | — |
| STATE-§1.1-10 | 1.1 | MUST_NOT | sdk | behavioural_negative | Session state entries MUST NOT generate audit events. | — | ITV-181 |
| STATE-§1.1-11 | 1.1 | MUST | sdk | behavioural_positive | Session-scoped entries MUST declare pii_classification regardless of ephemeral nature | arsia-state-entry | — |
| STATE-§1.1-12 | 1.1 | SHOULD | sdk_enabled | behavioural_positive | Agents SHOULD process personal session state in-memory without materialising to persistent media | — | — |
| STATE-§1.1-13 | 1.1 | MUST | deployment | behavioural_positive | Session state with personal data MUST NOT be captured in logs, debug dumps, or crash reports | — | — |
| STATE-§1.2-01 | 1.2 | MUST | deployment | behavioural_positive | Agent-scoped state MUST survive agent restarts, infrastructure migrations, and routine maintenance | — | — |
| STATE-§1.2-02 | 1.2 | MUST_NOT | sdk_enabled | behavioural_negative | Agents other than the one whose agent_id matches owner_agent_id MUST NOT read or write agent-scoped entries unless an explicit grant has been issued | — | STV-02, ITV-182, ITV-951, ITV-961 |
| STATE-§1.2-03 | 1.2 | MAY | sdk_enabled | behavioural_positive | Grantee agents MAY access agent-scoped entries per the grant's access_level (read or read-write) | — | ITV-182, ITV-953, ITV-957 |
| STATE-§1.2-04 | 1.2 | MUST | deployment | behavioural_positive | Agent-scoped state MUST be persisted to durable storage | — | — |
| STATE-§1.2-05 | 1.2 | MUST_NOT | sdk | behavioural_negative | Agent-scoped entries MUST NOT be physically deleted before retention expires, except via PURGE with a recorded retention override (§3.2.2) | — | ITV-183 |
| STATE-§1.2-06 | 1.2 | MUST | sdk | procedural | SET and DELETE on agent-scoped entries MUST generate audit events when audit_required is true | — | ITV-184, ITV-185 |
| STATE-§1.2-07 | 1.2 | MUST | sdk | behavioural_positive | Audit events MUST include operation type, entry key, owner_agent_id, actor, timestamp, generation, and version | arsia-audit-record | ITV-184 |
| STATE-§1.2-08 | 1.2 | MUST_NOT | sdk | behavioural_negative | Audit events MUST NOT include the entry value unless value-level auditing is required | — | ITV-185 |
| STATE-§1.2-09 | 1.2 | MUST | deployment | behavioural_positive | Agent-scoped entry storage MUST physically reside within the declared data_residency zone | arsia-state-entry | — |
| STATE-§1.3-01 | 1.3 | MUST_NOT | sdk | behavioural_negative | Agents other than the owner that have no active grant MUST NOT access shared-scoped entries, even by key guessing | — | ITV-186, ITV-982 |
| STATE-§1.3-02 | 1.3 | MUST | sdk | behavioural_positive | Implementations MUST enforce access control at the operation level, not merely at key discovery | — | ITV-186, ITV-187 |
| STATE-§1.3-03 | 1.3 | MUST | deployment | behavioural_positive | Shared-scoped state MUST be persisted to durable storage with agent-scoped durability guarantees | — | — |
| STATE-§1.3-04 | 1.3 | MUST | sdk | procedural | Grant creation, modification, and revocation MUST generate audit events when audit_required is true | — | ITV-188 |
| STATE-§1.3-05 | 1.3 | MUST | sdk | behavioural_positive | Grant audit events MUST include grant ID, key pattern, grantee, access level, grantor, and timestamp | arsia-audit-record | ITV-188 |
| STATE-§1.3-06 | 1.3 | MUST | operational_policy | behavioural_positive | Art. 30 records MUST list all grantee agents as recipients when shared entries contain PII | — | — |
| STATE-§1.4-01 | 1.4 | MUST_NOT | sdk | behavioural_negative | Agents MUST NOT create, modify, or delete global-scoped entries through ARSIA State operations | arsia-state-operations | ITV-190 |
| STATE-§1.4-02 | 1.4 | MAY | sdk_enabled | behavioural_positive | All agents in the deployment MAY read global-scoped entries | — | ITV-189 |
| STATE-§1.4-03 | 1.4 | MUST_NOT | sdk_enabled | behavioural_negative | Agents MUST NOT write to global-scoped entries through ARSIA State operations. | — | ITV-190 |
| STATE-§1.4-04 | 1.4 | MUST | external | behavioural_positive | Platform operator MUST ensure global state complies with retention and data residency requirements | — | — |
| STATE-§1.4-05 | 1.4 | SHOULD_NOT | sdk_enabled | behavioural_positive | Global state SHOULD NOT contain personal data | — | — |
| STATE-§1.4-06 | 1.4 | NOT_RECOMMENDED | external | behavioural_positive | Storing personal or pseudonymised data in global state is NOT RECOMMENDED; operator bears GDPR responsibility | — | — |
| STATE-§1.4-07 | 1.4 | MUST | sdk | behavioural_positive | Global entries with personal data MUST set pii_classification to "personal" or "pseudonymised" | arsia-state-entry | — |
| STATE-§2.1.1-01 | 2.1.1 | REQUIRED | sdk | structural | StateEntry.key field is REQUIRED | arsia-state-entry | — |
| STATE-§2.1.1-02 | 2.1.1 | MUST | sdk | behavioural_positive | Implementations MUST reject a SET that would create an entry, also again after a deletion, where the owner read from the key is not the agent identified in the from field of the request message | — | ITV-195, ITV-941, ITV-942, ITV-958, ITV-959, ITV-961 |
| STATE-§2.1.1-03 | 2.1.1 | MUST | sdk | behavioural_positive | When the second segment of a key is no scope word, it is the resource segment of the owner and the third segment MUST be a scope word, which is the scope | arsia-state-entry, arsia-state-operations | ITV-934, ITV-943, INV-528 |
| STATE-§2.1.1-04 | 2.1.1 | MAY | sdk_enabled | behavioural_positive | The local key MAY contain additional forward slashes to create a hierarchical structure | — | — |
| STATE-§2.1.1-05 | 2.1.1 | SHOULD | sdk_enabled | behavioural_positive | Session-scoped entry keys SHOULD include the correlation_id for uniqueness across sessions | — | — |
| STATE-§2.1.1-06 | 2.1.1 | SHOULD | external | behavioural_positive | Global-scoped entry keys SHOULD use the platform operator's agent-id as prefix | — | — |
| STATE-§2.1.1-07 | 2.1.1 | MUST_NOT | sdk | structural | Key MUST NOT exceed 512 characters (maximum length). | arsia-state-entry | ITV-523, ITV-524 |
| STATE-§2.1.1-08 | 2.1.1 | MUST_NOT | sdk | structural | The local key, which follows the slash after the scope segment, MUST NOT be empty | arsia-state-entry, arsia-state-operations | INV-529 |
| STATE-§2.1.1-09 | 2.1.1 | MUST | sdk | behavioural_positive | The owner read from a key MUST be an agent identifier of ARSIA-Core.md §3, its maximum length of 256 characters included | — | ITV-944 |
| STATE-§2.1.1-10 | 2.1.1 | MUST | sdk | behavioural_negative | An operation whose key is not a key MUST be rejected with invalid_request, before any entry is examined | arsia-state-operations | ITV-944, INV-519, INV-528, INV-529 |
| STATE-§2.1.1-11 | 2.1.1 | MUST | operational_policy | procedural | Before an implementation serves keys under this reading, its operator MUST verify that every entry that it holds, in every generation that it keeps, has the owner_agent_id and the scope read from its key, and that every grant has a pattern that §3.3.1 admits for its grantor | — | — |
| STATE-§2.1.1-12 | 2.1.1 | MUST_NOT | sdk | behavioural_negative | State held under an earlier reading MUST NOT be attributed to the owner read from the key, nor returned in a GET, a QUERY or a SNAPSHOT of that owner or of its grantees | — | — |
| STATE-§2.1.1-13 | 2.1.1 | MUST_NOT | sdk | behavioural_negative | A grant whose pattern §3.3.1 does not admit for its grantor MUST NOT be applied | — | — |
| STATE-§2.1.1-14 | 2.1.1 | MUST_NOT | sdk | behavioural_negative | A PURGE by the owner read from the key MUST NOT remove state held under an earlier reading, and an entry created under the key takes a generation that follows every generation still held for it | — | — |
| STATE-§2.1.2-01 | 2.1.2 | REQUIRED | sdk | structural | StateEntry.value field is REQUIRED for SET operations | arsia-state-operations | STV-01 |
| STATE-§2.1.2-02 | 2.1.2 | MUST | sdk | behavioural_negative | Implementations MUST store and return values exactly as provided, preserving JSON type fidelity | — | ITV-192, ITV-193 |
| STATE-§2.1.2-03 | 2.1.2 | MUST_NOT | sdk | behavioural_negative | A stored number like 1.0 MUST NOT be returned as 1 if the original included the decimal point | — | ITV-192, ITV-193 |
| STATE-§2.1.2-04 | 2.1.2 | MAY | sdk | behavioural_negative | Implementations MAY normalise numbers per standard JSON parsing rules | — | — |
| STATE-§2.1.2-05 | 2.1.2 | MUST | sdk | behavioural_positive | SET MUST be rejected with payload_too_large when serialised value exceeds 1 MiB | — | ITV-194 |
| STATE-§2.1.2-06 | 2.1.2 | SHOULD | deployment | behavioural_positive | Values with pii_classification "personal" or "pseudonymised" SHOULD be encrypted at rest | — | — |
| STATE-§2.1.3-01 | 2.1.3 | REQUIRED | sdk | structural | StateEntry.owner_agent_id field is REQUIRED | arsia-state-entry | ITV-195 |
| STATE-§2.1.3-02 | 2.1.3 | MUST_NOT | sdk | behavioural_negative | owner_agent_id is set at creation and MUST NOT be changed by any operation including SET | — | ITV-195, ITV-957 |
| STATE-§2.1.4-01 | 2.1.4 | REQUIRED | sdk | structural | StateEntry.scope field is REQUIRED | arsia-state-entry | ITV-21, ITV-22 |
| STATE-§2.1.4-02 | 2.1.4 | MUST | sdk | behavioural_positive | The scope MUST match the scope segment of the entry's key: it is the scope read from the key (§2.1.1), and a scope word inside the local key is not the scope. | arsia-state-entry, arsia-state-operations | STV-01, ITV-196, ITV-936, INV-520 |
| STATE-§2.1.4-03 | 2.1.4 | MUST_NOT | sdk | behavioural_negative | The scope is immutable after creation — it MUST NOT be changed by any operation. | — | ITV-196 |
| STATE-§2.1.5-01 | 2.1.5 | REQUIRED | sdk | structural | StateEntry.created_at field is REQUIRED (RFC 3339, millisecond precision, UTC) | arsia-state-entry | — |
| STATE-§2.1.6-01 | 2.1.6 | REQUIRED | sdk | structural | StateEntry.updated_at field is REQUIRED (RFC 3339, millisecond precision, UTC) | arsia-state-entry | — |
| STATE-§2.1.7-01 | 2.1.7 | OPTIONAL | sdk_enabled | behavioural_positive | StateEntry.expires_at field is OPTIONAL (RFC 3339 expiry timestamp) | arsia-state-entry | — |
| STATE-§2.1.7-02 | 2.1.7 | MAY | sdk_enabled | behavioural_positive | Expired entries MAY be garbage-collected after expires_at, subject to retention rules | — | — |
| STATE-§2.1.7-03 | 2.1.7 | MUST_NOT | sdk | behavioural_negative | Entries MUST NOT be removed until both expires_at has passed AND retention period has elapsed | — | ITV-197 |
| STATE-§2.1.7-04 | 2.1.7 | SHOULD | sdk_enabled | behavioural_positive | Session entries' expires_at SHOULD match the request's expires_at or session timeout (earlier wins) | — | ITV-198 |
| STATE-§2.1.7-05 | 2.1.7 | MUST_NOT | sdk | behavioural_negative | Expired entries MUST NOT be returned by GET or QUERY operations. | — | ITV-199 |
| STATE-§2.1.7-06 | 2.1.7 | MAY | sdk_enabled | behavioural_positive | SNAPSHOT MAY return expired entries if they existed at the requested time and retention has not elapsed | — | — |
| STATE-§2.1.8-01 | 2.1.8 | OPTIONAL | sdk_enabled | behavioural_positive | StateEntry.retention field is OPTIONAL (integer, minimum 1) | arsia-state-entry | ITV-138 |
| STATE-§2.1.8-02 | 2.1.8 | MUST_NOT | sdk | behavioural_negative | The effective retention MUST NOT be less than the compliance profile's minimum. | arsia-state-entry | INV-08 |
| STATE-§2.1.8-03 | 2.1.8 | MUST_NOT | sdk | behavioural_negative | Entry-level retention MUST NOT reduce retention below the compliance profile minimum | — | INV-08 |
| STATE-§2.1.8-04 | 2.1.8 | MUST_NOT | sdk | behavioural_negative | Entries within retention MUST NOT be physically deleted, except via PURGE with a recorded retention override (§3.2.2) | — | ITV-200 |
| STATE-§2.1.9-01 | 2.1.9 | OPTIONAL | sdk_enabled | behavioural_positive | StateEntry.data_residency field is OPTIONAL (ISO 3166-1 or supranational code) | arsia-state-entry | ITV-138 |
| STATE-§2.1.9-02 | 2.1.9 | MUST | deployment | behavioural_positive | data_residency declares the geographic zone where the entry MUST be stored | arsia-state-entry | — |
| STATE-§2.1.9-03 | 2.1.9 | MUST | deployment | behavioural_positive | Storage backend MUST physically reside within the declared data_residency zone | — | — |
| STATE-§2.1.10-01 | 2.1.10 | REQUIRED | sdk | structural | StateEntry.pii_classification field is REQUIRED (none, pseudonymised, personal, or sensitive) | arsia-state-entry | — |
| STATE-§2.1.10-02 | 2.1.10 | SHOULD | sdk_enabled | behavioural_positive | pii_classification "none" SHOULD be used for all non-personal data | — | — |
| STATE-§2.1.10-03 | 2.1.10 | MUST | sdk | behavioural_positive | Pseudonymised entries MUST still comply with data residency requirements and retention policies | — | — |
| STATE-§2.1.10-04 | 2.1.10 | SHOULD | deployment | behavioural_positive | Implementations SHOULD encrypt pseudonymised data at rest. | — | — |
| STATE-§2.1.10-05 | 2.1.10 | MUST | sdk | behavioural_positive | compliance.legal_basis MUST be set in the envelope creating or updating personal entries | arsia-compliance-field, arsia-message | ITV-201 |
| STATE-§2.1.10-06 | 2.1.10 | MUST | sdk | behavioural_positive | SET operations for "personal" entries without a legal basis MUST be rejected. | — | ITV-201 |
| STATE-§2.1.10-07 | 2.1.10 | SHOULD | sdk_enabled | behavioural_positive | An entry classified personal or sensitive SHOULD have a data residency: a zone of its own or a zone that it inherits (§2.1.9); the recommendation does not apply to session-scoped entries | — | ITV-993, ITV-994, ITV-995, ITV-999, ITV-1004 |
| STATE-§2.1.10-08 | 2.1.10 | MUST | sdk | behavioural_positive | When a SET writes a version of an entry classified personal or sensitive, of a scope other than session, and no geographic constraint applies to the entry, the implementation MUST log a compliance warning: at each such write, from the classification and the zone of that version, and for no SET that writes no version | — | ITV-994, ITV-996, ITV-997, ITV-998, ITV-1000, ITV-1001, ITV-1002, ITV-1003, ITV-1004, ITV-1007, ITV-1012 |
| STATE-§2.1.10-09 | 2.1.10 | MUST | operational_policy | behavioural_positive | Personal entries MUST be included in GDPR Art. 30 records of processing activities | — | — |
| STATE-§2.1.10-10 | 2.1.10 | MUST | deployment | behavioural_positive | Implementations MUST encrypt personal data at rest (§10.4). | — | — |
| STATE-§2.1.10-11 | 2.1.10 | MUST | sdk | behavioural_positive | Changing pii_classification requires a new SET creating a new version with the updated value | — | ITV-203 |
| STATE-§2.1.10-12 | 2.1.10 | MUST | sdk | behavioural_negative | "sensitive" entries: legal_basis MUST be an Art. 9(2) ground (Core §4.3.8, Rule 8) | arsia-compliance-field, arsia-message | ITV-555, INV-20 |
| STATE-§2.1.10-13 | 2.1.10 | MUST | sdk | structural | "sensitive" entries: pii_special_categories MUST be present with at least one value | arsia-state-entry, arsia-state-operations | INV-21 |
| STATE-§2.1.10-14 | 2.1.10 | MUST | deployment | behavioural_positive | "sensitive" entries: implementations MUST encrypt data at rest | — | — |
| STATE-§2.1.10-15 | 2.1.10 | SHOULD | deployment | behavioural_positive | "sensitive" entries: implementations SHOULD restrict read access to authorized agents for the specific category | — | — |
| STATE-§2.1.10-16 | 2.1.10 | MUST_NOT | sdk | behavioural_negative | The implementation MUST NOT reject a SET solely because no geographic constraint applies to the entry, and the stored entry remains valid; the SET stays subject to every other rule, whose refusals — among them a zone outside the restriction composed for the message, a zone that cannot be served, a missing legal basis, the requirements of a sensitive entry — are unchanged | arsia-state-operations, arsia-state-entry | ITV-202, ITV-992, ITV-996, ITV-1005, ITV-1006, ITV-1007, ITV-1012, INV-535 |
| STATE-§2.1.10-17 | 2.1.10 | MUST | sdk | behavioural_positive | The compliance warning for the residency of personal data MUST be identifiable by its cause, apart from the other compliance warnings, that of Core §4.3.8 Rule 7 among them | — | ITV-1011, ITV-1013 |
| STATE-§2.1.11-01 | 2.1.11 | REQUIRED | sdk | structural | pii_special_categories is REQUIRED when pii_classification is "sensitive" | arsia-state-entry, arsia-state-operations | INV-21 |
| STATE-§2.1.11-02 | 2.1.11 | MUST_NOT | sdk | behavioural_negative | pii_special_categories MUST NOT be present when pii_classification is not "sensitive" | arsia-message, arsia-state-entry, arsia-state-operations | INV-22, INV-237, INV-238 |
| STATE-§2.1.11-03 | 2.1.11 | MUST | sdk | structural | pii_special_categories MUST contain at least one value from the GDPR Art. 9(1) enum | arsia-state-entry | — |
| STATE-§2.1.12-01 | 2.1.12 | MUST | sdk | behavioural_positive | SET with expected_version MUST verify current version matches before applying the update | arsia-state-operations | — |
| STATE-§2.1.12-02 | 2.1.12 | MUST | sdk | behavioural_positive | SET MUST fail with error code "conflict" when expected_version does not match current version | arsia-message | ITV-82 |
| STATE-§2.1.12-03 | 2.1.12 | MUST_NOT | sdk | behavioural_negative | Entry version number is monotonically increasing and MUST NOT be reset or decremented within an entry's lifetime | arsia-state-entry | — |
| STATE-§2.1.12-04 | 2.1.12 | MUST | sdk | behavioural_positive | Recreated entries are a new generation starting at version 1; prior version history retained for SNAPSHOT | — | ITV-204, ITV-681 |
| STATE-§2.1.13-01 | 2.1.13 | MAY | sdk_enabled | behavioural_positive | Logically deleted entries MAY appear in SNAPSHOT results for times when they were active | — | ITV-206 |
| STATE-§2.1.13-02 | 2.1.13 | MUST_NOT | sdk | behavioural_negative | The deleted flag MUST NOT be set directly by agents; only the implementation sets it on DELETE | arsia-state-entry | STV-03 |
| STATE-§2.1.13-03 | 2.1.13 | MAY | sdk_enabled | behavioural_positive | After the retention period expires, the implementation MAY physically remove the entry | — | — |
| STATE-§2.1.13-04 | 2.1.13 | OPTIONAL | sdk_enabled | behavioural_positive | StateEntry.deleted field is OPTIONAL in representations returned to agents | arsia-state-entry | ITV-138, ITV-205 |
| STATE-§2.1.13-05 | 2.1.13 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD omit the deleted field from GET and QUERY responses | — | ITV-205 |
| STATE-§2.1.13-06 | 2.1.13 | REQUIRED | sdk | behavioural_positive | The deleted field is REQUIRED in SNAPSHOT responses for entries deleted at the queried time | — | ITV-206 |
| STATE-§2.1.14-01 | 2.1.14 | REQUIRED | sdk | structural | StateEntry.generation is REQUIRED (integer ≥ 1, implementation-set) | arsia-state-entry | INV-81, INV-82 |
| STATE-§2.1.14-02 | 2.1.14 | MUST_NOT | sdk | behavioural_negative | While any information of the key is held, a generation number already assigned under the key MUST NOT be assigned to a new entry, also after a PURGE or a partial removal | — | ITV-680, ITV-681 |
| STATE-§2.1.14-03 | 2.1.14 | MUST | sdk | behavioural_positive | The implementation MUST keep the highest generation assigned under a key for as long as it holds any information of the key (evidence: R17 (h)) | — | ITV-680 |
| STATE-§2.2-01 | 2.2 | RECOMMENDED | sdk_enabled | behavioural_positive | Naming conventions for the local-key segment of state entry keys are RECOMMENDED | — | — |
| STATE-§2.2-02 | 2.2 | MAY | sdk_enabled | structural | Agents MAY use any key format conforming to the §2.1.1 pattern; naming conventions are non-normative | arsia-state-entry | — |
| STATE-§2.2-03 | 2.2 | RECOMMENDED | sdk_enabled | behavioural_positive | Lowercase-with-hyphens key naming (e.g., client-preferences) is RECOMMENDED | — | — |
| STATE-§2.2-04 | 2.2 | NOT_RECOMMENDED | sdk_enabled | behavioural_positive | camelCase and underscore key naming (e.g., clientPreferences, client_preferences) is NOT RECOMMENDED | — | — |
| STATE-§2.2-05 | 2.2 | RECOMMENDED | sdk_enabled | behavioural_positive | Descriptive, self-documenting key names (e.g., risk-assessment-2026Q1) are RECOMMENDED | — | — |
| STATE-§2.2-06 | 2.2 | NOT_RECOMMENDED | sdk_enabled | behavioural_positive | Abbreviated or opaque key names (e.g., ra1) are NOT RECOMMENDED | — | — |
| STATE-§2.2-07 | 2.2 | MUST_NOT | sdk | behavioural_negative | Agents MUST NOT create entries with local keys starting with the reserved arsiaprotocol. prefix: the local key is the one that §2.1.1 reads from the key | arsia-state-operations | ITV-207, ITV-208, ITV-938, INV-521 |
| STATE-§2.2-08 | 2.2 | MUST | sdk | behavioural_positive | SET operations to keys whose local key begins with the arsiaprotocol. prefix MUST be rejected with "forbidden" | arsia-state-operations | ITV-207, ITV-208, INV-521 |
| STATE-§2.3-01 | 2.3 | MUST | sdk | behavioural_positive | StateEntry.value MUST be a valid JSON value per RFC 8259 | — | ITV-209, ITV-210 |
| STATE-§2.3-02 | 2.3 | MUST | sdk | behavioural_positive | Binary data MUST be base64-encoded before storage. | — | — |
| STATE-§2.3-03 | 2.3 | MUST_NOT | sdk | behavioural_negative | Implementations MUST NOT accept non-JSON values. | — | ITV-210 |
| STATE-§2.3-04 | 2.3 | MUST_NOT | sdk | behavioural_negative | Serialised JSON value MUST NOT exceed 1,048,576 bytes (1 MiB) | — | ITV-211 |
| STATE-§2.3-05 | 2.3 | SHOULD | sdk_enabled | behavioural_positive | Data exceeding the size limit SHOULD use the reference pattern (store externally, keep reference) | — | — |
| STATE-§2.3-06 | 2.3 | MUST_NOT | sdk | behavioural_negative | Values MUST NOT contain executable code intended for evaluation by receiving agents | — | — |
| STATE-§2.3-07 | 2.3 | MUST | sdk | behavioural_positive | All string values within the JSON MUST be valid UTF-8 | — | ITV-212, ITV-213 |
| STATE-§2.3-08 | 2.3 | MUST | sdk | behavioural_positive | Implementations MUST reject values containing invalid UTF-8 sequences. | — | ITV-212, ITV-213 |
| STATE-§2.4-01 | 2.4 | OPTIONAL | sdk_enabled | behavioural_positive | Both expected_version and expected_generation are OPTIONAL; when neither is supplied, SET is unconditional | arsia-state-operations | ITV-112, ITV-676 |
| STATE-§2.4-02 | 2.4 | MUST | sdk | behavioural_positive | SNAPSHOT-supporting implementations MUST retain version history for the effective retention period | — | ITV-214 |
| STATE-§2.4-03 | 2.4 | MUST | sdk | behavioural_positive | Each version MUST be associated with generation, version number, value, updated_at timestamp, and actor agent | — | ITV-214, ITV-677 |
| STATE-§3.1.1-01 | 3.1.1 | MUST | sdk | behavioural_positive | GET payload.args.key MUST be the full namespaced key of the entry to retrieve | arsia-state-operations | STV-02, ITV-172, ITV-180 |
| STATE-§3.1.1-02 | 3.1.1 | MUST | sdk | behavioural_positive | GET requests MUST carry the arsiaprotocol.state.read capability in the access token | — | STV-02 |
| STATE-§3.1.1-03 | 3.1.1 | MUST | sdk | behavioural_positive | For agent-scoped and shared-scoped entries, GET requests MUST come from the entry owner or an agent with a matching active grant | — | STV-02, ITV-949, ITV-953 |
| STATE-§3.1.1-04 | 3.1.1 | MUST | sdk | behavioural_positive | Session-scoped GET MUST come from one of the two agents in the session (from or to) | — | ITV-215, ITV-971, ITV-972 |
| STATE-§3.1.1-05 | 3.1.1 | MUST | sdk | behavioural_positive | Denied GET requests MUST return error code "forbidden", the same whether or not an entry exists under the key | arsia-message | ITV-951, ITV-952 |
| STATE-§3.1.1-06 | 3.1.1 | MAY | sdk_enabled | behavioural_positive | Implementations MAY generate GET audit events if the profile requires read-level auditing | — | — |
| STATE-§3.1.2-01 | 3.1.2 | REQUIRED | sdk | structural | SET payload.args.key field is REQUIRED | arsia-state-operations | ITV-47 |
| STATE-§3.1.2-02 | 3.1.2 | REQUIRED | sdk | structural | SET payload.args.value field is REQUIRED | arsia-state-operations | ITV-47, INV-534 |
| STATE-§3.1.2-03 | 3.1.2 | REQUIRED | sdk | structural | SET payload.args.scope field is REQUIRED | arsia-state-operations | ITV-47, ITV-48, ITV-110, ITV-111 |
| STATE-§3.1.2-04 | 3.1.2 | REQUIRED | sdk | structural | SET payload.args.pii_classification field is REQUIRED | arsia-state-operations | ITV-47, ITV-108, ITV-109 |
| STATE-§3.1.2-05 | 3.1.2 | OPTIONAL | sdk_enabled | behavioural_positive | SET payload.args.expires_at field is OPTIONAL | arsia-state-operations | ITV-112 |
| STATE-§3.1.2-06 | 3.1.2 | OPTIONAL | sdk_enabled | behavioural_positive | SET payload.args.retention field is OPTIONAL | arsia-state-operations | ITV-112 |
| STATE-§3.1.2-07 | 3.1.2 | OPTIONAL | sdk_enabled | behavioural_positive | SET payload.args.data_residency field is OPTIONAL | arsia-state-operations | ITV-112 |
| STATE-§3.1.2-08 | 3.1.2 | OPTIONAL | sdk_enabled | behavioural_positive | SET payload.args.expected_version field is OPTIONAL | arsia-state-operations | ITV-112 |
| STATE-§3.1.2-09 | 3.1.2 | MUST_NOT | sdk | behavioural_negative | SET scope MUST NOT be "global"; agents cannot create global-scoped entries via SET | arsia-state-operations | ITV-49, ITV-216 |
| STATE-§3.1.2-10 | 3.1.2 | MUST | sdk | behavioural_positive | SET with scope "global" MUST return error code "forbidden" | — | ITV-216 |
| STATE-§3.1.2-11 | 3.1.2 | MUST | sdk | behavioural_positive | The requesting agent MUST have the right to write the key (§3.5): the owner read from the key creates and updates its entries, a read_write grantee updates a live entry and creates none, and any other SET MUST be rejected with forbidden | — | STV-01, ITV-940, ITV-941, ITV-942, ITV-957, ITV-958, ITV-961 |
| STATE-§3.1.2-12 | 3.1.2 | MUST | sdk | behavioural_positive | The scope segment of the key MUST match the scope field in payload.args: the field is the scope read from the key (§2.1.1). | arsia-state-operations | STV-01, ITV-219, ITV-936, INV-525, INV-526 |
| STATE-§3.1.2-13 | 3.1.2 | MUST | sdk | behavioural_positive | SET for personal entries MUST include legal_basis in the compliance envelope | arsia-compliance-field | ITV-217 |
| STATE-§3.1.2-14 | 3.1.2 | MUST | sdk | behavioural_positive | SET without legal_basis for personal entries MUST be rejected with "invalid_request" | — | ITV-201 |
| STATE-§3.1.2-15 | 3.1.2 | MUST | sdk | behavioural_positive | SET MUST fail with "conflict" when a precondition mismatches the live entry, returning the current generation and version and the stated preconditions | arsia-message | ITV-678 |
| STATE-§3.1.2-16 | 3.1.2 | MUST | sdk | behavioural_positive | SET MUST be rejected with "invalid_request" when the declared data_residency zone is unavailable | arsia-message | — |
| STATE-§3.1.2-17 | 3.1.2 | MUST | sdk | behavioural_positive | SET MUST be rejected with "payload_too_large" when value exceeds 1,048,576 bytes | — | ITV-218 |
| STATE-§3.1.2-18 | 3.1.2 | MUST | sdk | behavioural_positive | A SET whose scope is another scope that the operation admits MUST be rejected with invalid_request and the details scope_mismatch and existing_scope, the scope read from the key, whether or not an entry exists under it | — | ITV-219, INV-525, INV-526 |
| STATE-§3.1.2-19 | 3.1.2 | MUST | sdk | procedural | SET MUST generate a "state_set" audit event when audit_required is true | arsia-audit-record | ITV-220, ITV-527 |
| STATE-§3.1.2-20 | 3.1.2 | MUST_NOT | sdk | behavioural_negative | SET audit events MUST NOT include the entry value unless value-level auditing is required | arsia-audit-record | ITV-221 |
| STATE-§3.1.2-21 | 3.1.2 | NOT_RECOMMENDED | sdk | behavioural_positive | Value-level auditing of personal or pseudonymised entries is NOT RECOMMENDED | — | — |
| STATE-§3.1.2-22 | 3.1.2 | OPTIONAL | sdk_enabled | behavioural_positive | SET payload.args.expected_generation field is OPTIONAL | arsia-state-operations | ITV-676, INV-83 |
| STATE-§3.1.2-23 | 3.1.2 | MUST | sdk | behavioural_positive | Preconditions are evaluated against the live entry in one atomic check; when both are set, both MUST hold | — | ITV-678 |
| STATE-§3.1.2-24 | 3.1.2 | MUST | sdk | behavioural_positive | A conditional SET on a key without a live entry MUST be rejected with conflict and entry_live false | arsia-message | ITV-679 |
| STATE-§3.1.2-25 | 3.1.2 | MUST_NOT | sdk | behavioural_negative | A conditional SET on a key without a live entry MUST NOT create an entry | — | ITV-679 |
| STATE-§3.1.2-26 | 3.1.2 | MUST_NOT | sdk | behavioural_negative | Absent-entry conflict details MUST NOT distinguish a deleted key from a key never written | — | ITV-679 |
| STATE-§3.1.2-27 | 3.1.2 | MUST | sdk | behavioural_negative | SET MUST be rejected with invalid_request and the diagnostic obligation_conflict when data_residency lies outside the residency restriction composed for the message (§8.3 rule 1) | — | INV-207, INV-208, INV-209 |
| STATE-§3.1.2-28 | 3.1.2 | MUST | sdk | behavioural_positive | On an update of a non-session entry, the retention value that applies to the request (payload.args.retention, else compliance.retention), when present, MUST produce the same instant as the preserved retention, compared from created_at and never as strings | arsia-state-operations | ITV-719, ITV-720, ITV-722 |
| STATE-§3.1.2-29 | 3.1.2 | MUST | sdk | behavioural_positive | On an update of a non-session entry, every retention floor that applies to the request MUST produce, from created_at, an instant not later than the preserved one | — | ITV-721 |
| STATE-§3.1.2-30 | 3.1.2 | MUST | sdk | behavioural_negative | An update that fails the retention compatibility rules MUST be rejected before any write with invalid_request and the details of §8.4; value, version and preserved retention are unchanged | arsia-message | ITV-720, ITV-721, ITV-722 |
| STATE-§3.1.2-31 | 3.1.2 | MUST_NOT | sdk | behavioural_negative | The implementation MUST NOT extend, shorten or re-anchor the preserved retention to accept an update | — | ITV-721, ITV-723 |
| STATE-§3.1.2-32 | 3.1.2 | MUST_NOT | sdk | behavioural_negative | The implementation MUST NOT ignore the retention value or the floor of an update that is incompatible with the preserved retention | — | ITV-720, ITV-721 |
| STATE-§3.1.3-01 | 3.1.3 | MUST | sdk | behavioural_positive | The requesting agent MUST be the owning agent of the entry. | — | STV-03, ITV-173, ITV-929, ITV-962 |
| STATE-§3.1.3-02 | 3.1.3 | MUST_NOT | sdk | behavioural_negative | Grantees with read_write access MUST NOT DELETE entries; DELETE is owner-only | — | STV-03, ITV-963 |
| STATE-§3.1.3-03 | 3.1.3 | MUST | sdk | behavioural_positive | DELETE by a non-owner MUST return error code "forbidden", the same whether or not an entry exists under the key | arsia-message | ITV-929, ITV-933, INV-518, ITV-962 |
| STATE-§3.1.3-04 | 3.1.3 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD distinguish logical deletion (hidden) from physical removal eligibility | — | ITV-222 |
| STATE-§3.1.3-05 | 3.1.3 | MUST_NOT | sdk | behavioural_negative | Logically deleted entry data MUST NOT be physically removed until retention expires | — | ITV-222 |
| STATE-§3.1.3-06 | 3.1.3 | MAY | sdk_enabled | behavioural_positive | Past-retention deleted entries MAY be physically removed immediately | — | — |
| STATE-§3.1.3-07 | 3.1.3 | MUST | sdk | procedural | DELETE MUST generate a "state_delete" audit event when audit_required is true; a DELETE that finds no live entry deletes none and generates no such event | arsia-audit-record | ITV-97, ITV-223, ITV-528, ITV-964 |
| STATE-§3.1.4-01 | 3.1.4 | OPTIONAL | sdk_enabled | behavioural_positive | QUERY payload.args.scope filter is OPTIONAL | arsia-state-operations | ITV-50, ITV-116, ITV-117 |
| STATE-§3.1.4-02 | 3.1.4 | OPTIONAL | sdk_enabled | behavioural_positive | QUERY payload.args.owner_agent_id filter is OPTIONAL | arsia-state-operations | ITV-115 |
| STATE-§3.1.4-03 | 3.1.4 | OPTIONAL | sdk_enabled | behavioural_positive | QUERY payload.args.key_prefix filter is OPTIONAL | arsia-state-operations | ITV-115 |
| STATE-§3.1.4-04 | 3.1.4 | OPTIONAL | sdk_enabled | behavioural_positive | QUERY payload.args.pii_classification filter is OPTIONAL | arsia-state-operations | ITV-115 |
| STATE-§3.1.4-05 | 3.1.4 | OPTIONAL | sdk_enabled | behavioural_positive | QUERY payload.args.created_after filter is OPTIONAL | arsia-state-operations | ITV-115, ITV-989 |
| STATE-§3.1.4-06 | 3.1.4 | OPTIONAL | sdk_enabled | behavioural_positive | QUERY payload.args.created_before filter is OPTIONAL | arsia-state-operations | ITV-115 |
| STATE-§3.1.4-07 | 3.1.4 | OPTIONAL | sdk_enabled | behavioural_positive | QUERY payload.args.limit is OPTIONAL (default 100, maximum 1000) | arsia-state-operations | — |
| STATE-§3.1.4-08 | 3.1.4 | OPTIONAL | sdk_enabled | behavioural_positive | QUERY payload.args.offset is OPTIONAL (default 0) | arsia-state-operations | — |
| STATE-§3.1.4-09 | 3.1.4 | MUST_NOT | sdk | behavioural_negative | QUERY MUST NOT return entries the requesting agent is not authorised to access | — | ITV-224, ITV-968, ITV-969 |
| STATE-§3.1.4-10 | 3.1.4 | MUST | sdk | behavioural_positive | A QUERY is never refused because the requesting agent may read none of the entries that its filters select: the result MUST be empty, not an error | — | ITV-225, ITV-968 |
| STATE-§3.1.4-11 | 3.1.4 | MUST | sdk | behavioural_positive | Results MUST be ordered by created_at in ascending order (oldest first) and, among entries with equal created_at, by key in ascending lexicographic order of its ASCII bytes (case-sensitive, independent of locale). | arsia-state-operations | ITV-226, ITV-747, INV-275 |
| STATE-§3.1.4-12 | 3.1.4 | MAY | sdk_enabled | behavioural_positive | Implementations MAY support additional ordering options in future versions | — | — |
| STATE-§3.1.4-13 | 3.1.4 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD optimise QUERY for prefix-based key lookups | — | — |
| STATE-§3.1.4-14 | 3.1.4 | SHOULD | sdk_enabled | behavioural_positive | The key_prefix filter SHOULD be indexed as the most frequently used QUERY filter | — | — |
| STATE-§3.1.4-15 | 3.1.4 | MUST | sdk | behavioural_positive | Implementations MUST enforce the maximum limit of 1000 entries per query. | — | ITV-227 |
| STATE-§3.1.4-16 | 3.1.4 | MUST | sdk | behavioural_positive | Requests with limit exceeding 1000 MUST be clamped to 1000 — not rejected. | — | ITV-227, ITV-228 |
| STATE-§3.1.4-17 | 3.1.4 | MUST | sdk | behavioural_positive | For each request, total and entries MUST be computed over one and the same set: the entries the requesting agent is authorised to access that match the filters, as that set stands when the request is processed. | — | — |
| STATE-§3.1.4-18 | 3.1.4 | MUST | sdk | behavioural_positive | The implementation MUST order that set first and apply offset and limit afterwards. | — | — |
| STATE-§3.2.1-01 | 3.2.1 | REQUIRED | sdk | structural | SNAPSHOT payload.args.as_of field is REQUIRED (RFC 3339 timestamp) | arsia-state-operations | ITV-174 |
| STATE-§3.2.1-02 | 3.2.1 | OPTIONAL | sdk_enabled | behavioural_positive | SNAPSHOT payload.args.filter field is OPTIONAL (same filters as QUERY) | arsia-state-operations | — |
| STATE-§3.2.1-03 | 3.2.1 | MUST | sdk | behavioural_positive | SNAPSHOT MUST return entries as they existed at the as_of timestamp, including deleted entries | — | STV-05, ITV-286, ITV-287 |
| STATE-§3.2.1-04 | 3.2.1 | MUST | sdk | behavioural_positive | SNAPSHOT MUST be supported when any active compliance profile sets audit_required to true | — | STV-05 |
| STATE-§3.2.1-05 | 3.2.1 | MUST | deployment | behavioural_positive | Temporal storage MUST retain version history for each entry's effective retention period | — | — |
| STATE-§3.2.1-06 | 3.2.1 | MAY | sdk_enabled | behavioural_positive | After the retention period expires, historical versions MAY be purged from the temporal store | — | — |
| STATE-§3.2.1-07 | 3.2.1 | MUST | sdk | behavioural_positive | Non-SNAPSHOT implementations MUST return "not_implemented" with feature "temporal_storage" | arsia-message | — |
| STATE-§3.2.1-08 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | SNAPSHOT as_of MUST NOT be in the future (beyond the Core §8.3 tolerance (±300 s default, or the profile's clock_skew_seconds)) | — | ITV-229, ITV-230, ITV-991 |
| STATE-§3.2.1-09 | 3.2.1 | MUST | sdk | behavioural_positive | Requests with a future as_of MUST be rejected with error code "invalid_request". | — | ITV-229, ITV-230, ITV-991 |
| STATE-§3.2.1-10 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | SNAPSHOT as_of MUST NOT predate the oldest retained version in the temporal store | — | ITV-231, ITV-232, ITV-990 |
| STATE-§3.2.1-11 | 3.2.1 | MUST | sdk | behavioural_positive | SNAPSHOT MUST return "invalid_request" with snapshot_unavailable when as_of predates history | — | ITV-231, ITV-232, ITV-990 |
| STATE-§3.2.1-12 | 3.2.1 | MUST_NOT | sdk | behavioural_negative | arsiaprotocol.state.snapshot MUST NOT be included in wildcard capability grants | — | STV-05 |
| STATE-§3.2.1-13 | 3.2.1 | SHOULD | sdk_enabled | behavioural_positive | SNAPSHOT operations SHOULD generate audit events when audit_required is true. | — | — |
| STATE-§3.2.2-01 | 3.2.2 | MUST | sdk | procedural | PURGE MUST remove the entry value and its version history, revoke any active grants, and generate an audit record | arsia-state-operations | STV-04, ITV-175 |
| STATE-§3.2.2-02 | 3.2.2 | MUST_NOT | sdk | behavioural_negative | PURGE audit event MUST NOT contain the purged entry value | arsia-audit-record | ITV-233, ITV-237 |
| STATE-§3.2.2-03 | 3.2.2 | MUST | sdk | behavioural_positive | After PURGE, SNAPSHOT queries for the key MUST return null for the value at any time | — | ITV-234 |
| STATE-§3.2.2-04 | 3.2.2 | SHOULD | deployment | behavioural_positive | Replicas SHOULD complete the purge within 24 hours. | — | — |
| STATE-§3.2.2-05 | 3.2.2 | SHOULD | deployment | behavioural_positive | Full purge propagation, including backup media rotation, SHOULD complete within 30 days | — | — |
| STATE-§3.2.2-06 | 3.2.2 | MUST | sdk | behavioural_positive | Active grants on purged entries MUST be automatically revoked during the PURGE operation | — | ITV-235, ITV-985, ITV-986, ITV-988 |
| STATE-§3.2.2-07 | 3.2.2 | MUST | sdk | behavioural_positive | Grant revocation audit events MUST be generated for each revoked grant. | arsia-audit-record | ITV-236, ITV-985, ITV-986, ITV-988 |
| STATE-§3.2.2-08 | 3.2.2 | MUST | sdk | procedural | PURGE MUST always generate an audit event, regardless of audit_required setting | arsia-audit-record | STV-04, ITV-103, ITV-233, ITV-529, ITV-683, ITV-684, ITV-686, ITV-687 |
| STATE-§3.2.2-09 | 3.2.2 | OPTIONAL | sdk_enabled | behavioural_positive | PURGE audit event reason field is OPTIONAL (e.g., "gdpr_erasure", "data_subject_request") | arsia-audit-record | STV-04 |
| STATE-§3.2.2-10 | 3.2.2 | MUST_NOT | sdk | behavioural_negative | PURGE audit event MUST NOT contain the purged value (erasure would be defeated) | arsia-audit-record | ITV-237 |
| STATE-§3.2.2-11 | 3.2.2 | MUST_NOT | sdk | behavioural_negative | arsiaprotocol.state.purge MUST NOT be included in wildcard capability grants | — | ITV-238, ITV-285 |
| STATE-§3.2.2-12 | 3.2.2 | MUST | sdk | behavioural_positive | arsiaprotocol.state.purge MUST be explicitly granted in the access token scope | — | STV-04, ITV-238, ITV-284 |
| STATE-§3.2.2-13 | 3.2.2 | MUST | sdk | behavioural_positive | Repeated PURGE with no later write MUST return success with the original purged_at timestamp | arsia-state-operations | ITV-239, ITV-680, ITV-966 |
| STATE-§3.2.2-14 | 3.2.2 | MUST_NOT | sdk | behavioural_negative | A repeated PURGE with no later write MUST NOT generate a second audit event. | — | ITV-239, ITV-680, ITV-966 |
| STATE-§3.2.2-15 | 3.2.2 | MUST | sdk | behavioural_positive | A PURGE after a later write MUST execute the procedure and generate a new audit event | arsia-audit-record | ITV-680 |
| STATE-§3.2.2-16 | 3.2.2 | MUST | sdk | procedural | The implementation MUST determine from stored state the generations whose values PURGE removes and entry_retained_until (latest instant), with or without a live entry | — | ITV-683, ITV-686, ITV-687 |
| STATE-§3.2.2-17 | 3.2.2 | MUST_NOT | sdk | behavioural_negative | Within-retention status and retention instants MUST NOT be taken from the PURGE request | arsia-state-operations | INV-99 |
| STATE-§3.2.2-18 | 3.2.2 | MUST | sdk | behavioural_positive | A PURGE within retention MUST carry retention_override (reason, determination_ref) | arsia-state-operations | ITV-682, INV-95, INV-96 |
| STATE-§3.2.2-19 | 3.2.2 | MUST | sdk | behavioural_negative | Without retention_override, a PURGE within retention MUST be rejected with invalid_request and {within_retention, entry_retained_until}, removing nothing | arsia-message | ITV-685, INV-97, INV-98, ITV-987, ITV-988 |
| STATE-§3.2.2-20 | 3.2.2 | MUST | sdk | behavioural_positive | The state_purge audit event MUST record within_retention, entry_retained_until and, when carried, retention_override | arsia-audit-record | ITV-683, ITV-684, INV-92, INV-93, INV-94, INV-100 |
| STATE-§3.2.2-21 | 3.2.2 | MUST | operational_policy | behavioural_positive | The operator MUST keep the determination referenced by determination_ref retrievable while the state_purge record is retained | — | — |
| STATE-§3.3.1-01 | 3.3.1 | REQUIRED | sdk | structural | GRANT payload.args.key_pattern field is REQUIRED | arsia-state-operations | ITV-51 |
| STATE-§3.3.1-02 | 3.3.1 | REQUIRED | sdk | structural | GRANT payload.args.grantee_agent_id field is REQUIRED | arsia-state-operations | ITV-51 |
| STATE-§3.3.1-03 | 3.3.1 | REQUIRED | sdk | structural | GRANT payload.args.access_level field is REQUIRED ("read" or "read_write") | arsia-state-operations | ITV-51, ITV-52, ITV-113 |
| STATE-§3.3.1-04 | 3.3.1 | OPTIONAL | sdk_enabled | behavioural_positive | GRANT payload.args.valid_until field is OPTIONAL (RFC 3339 expiry or null) | arsia-state-operations | ITV-114 |
| STATE-§3.3.1-05 | 3.3.1 | MUST | sdk | behavioural_positive | The pattern MUST start with the granting agent's agent-id prefix. | — | ITV-945, ITV-946, ITV-947 |
| STATE-§3.3.1-06 | 3.3.1 | MUST_NOT | sdk | behavioural_negative | An agent MUST NOT grant access to keys it does not own. | — | ITV-241, ITV-947 |
| STATE-§3.3.1-07 | 3.3.1 | MUST | sdk | behavioural_positive | GRANT MUST be rejected when the key pattern prefix does not match the request's from field | — | ITV-241, ITV-242, ITV-947 |
| STATE-§3.3.1-08 | 3.3.1 | MUST | sdk | behavioural_positive | State operations on non-owned entries MUST verify an active, matching, unexpired grant exists | — | ITV-243, ITV-953, ITV-955, ITV-956 |
| STATE-§3.3.1-09 | 3.3.1 | MUST | sdk | procedural | GRANT MUST generate a "state_grant" audit event when audit_required is true | arsia-audit-record | ITV-98, ITV-244, ITV-530 |
| STATE-§3.3.1-10 | 3.3.1 | MUST | sdk | structural | The scope of a pattern, read as a key is read, MUST be agent or shared | arsia-state-operations | ITV-939, ITV-945, INV-522, INV-527 |
| STATE-§3.3.1-11 | 3.3.1 | MUST | sdk | behavioural_negative | A GRANT whose pattern is not one that §3.3.1 admits MUST be rejected with invalid_request, whoever sends it | arsia-state-operations | ITV-240, INV-522, INV-523, INV-524, INV-527, INV-530, INV-531 |
| STATE-§3.3.1-12 | 3.3.1 | MUST | sdk | behavioural_negative | A GRANT whose pattern is admitted and whose owner is not the agent identified in the from field MUST be rejected with forbidden | — | ITV-947, ITV-975 |
| STATE-§3.3.2-01 | 3.3.2 | MUST | sdk | behavioural_positive | In-flight operations arriving after a REVOKE MUST be rejected when the revoked grant was the only one that gave the grantee the right: a GET or a SET with forbidden, while a QUERY or a SNAPSHOT no longer returns the entries that only that grant let the agent read; another grant in force still gives its right | — | ITV-245, ITV-956, ITV-970 |
| STATE-§3.3.2-02 | 3.3.2 | MUST | sdk | behavioural_positive | REVOKE of a non-existent or already-revoked grant MUST return success (idempotent) | arsia-state-operations | ITV-106, ITV-246 |
| STATE-§3.3.2-03 | 3.3.2 | MUST_NOT | sdk | behavioural_negative | Repeated REVOKE on the same grant MUST NOT generate a second audit event | — | ITV-246 |
| STATE-§3.3.2-04 | 3.3.2 | MUST_NOT | sdk_enabled | behavioural_negative | An agent other than the grantor agent MUST NOT revoke a grant | — | ITV-247 |
| STATE-§3.3.2-05 | 3.3.2 | MUST | sdk | behavioural_positive | REVOKE request's from field MUST match the original grantor of the grant | — | ITV-247, ITV-248 |
| STATE-§3.3.2-06 | 3.3.2 | MUST | sdk | behavioural_positive | REVOKE by a non-grantor MUST return error code "forbidden" | arsia-message | ITV-248, ITV-976 |
| STATE-§3.3.2-07 | 3.3.2 | MUST | sdk | procedural | REVOKE MUST generate a "state_revoke" audit event when audit_required is true | arsia-audit-record | ITV-104, ITV-249, ITV-531 |
| STATE-§3.3.2-08 | 3.3.2 | REQUIRED | sdk | structural | REVOKE payload.args.grant_id field is REQUIRED | arsia-state-operations | ITV-107 |
| STATE-§3.5-01 | 3.5 | MUST | sdk | behavioural_positive | An implementation MUST decide a state operation in the order of §3.5 — the message, then the token and the capabilities, then the right over the key, then the entry — and the first step that refuses determines the answer | — | ITV-974, INV-533, INV-534 |
| STATE-§3.5-02 | 3.5 | MUST | sdk | structural | The key of a state operation MUST be a key (§2.1.1) and the scope of a SET MUST be the scope read from its key: a message that fails is answered with invalid_request, from the message alone | arsia-state-operations | INV-533, INV-534 |
| STATE-§3.5-03 | 3.5 | MUST | sdk | behavioural_negative | An agent that has no right over the key for the operation MUST be answered with forbidden | — | ITV-951, ITV-952, ITV-961, ITV-962, ITV-967, ITV-978, ITV-979, ITV-981, ITV-982, INV-532 |
| STATE-§3.5-04 | 3.5 | MUST_NOT | sdk | behavioural_negative | An implementation MUST NOT give an answer or a diagnostic that depends on what is stored under the key before the requesting agent has the right that the diagnostic presupposes | — | ITV-959 |
| STATE-§3.5-05 | 3.5 | MUST | sdk | behavioural_positive | An implementation MUST judge each grant on its own: the revocation or the expiry of one grant leaves the rights that another gives | — | ITV-955, ITV-956, ITV-977 |
| STATE-§3.5-06 | 3.5 | MUST_NOT | sdk | behavioural_negative | A grant MUST NOT be taken to give a right over a session key or a global key, nor the right to create an entry, to create one again after a deletion, to delete or to purge | — | ITV-958, ITV-959, ITV-963, ITV-973 |
| STATE-§3.5-07 | 3.5 | MUST | sdk | behavioural_positive | An update under a grant MUST leave the entry with its owner | — | ITV-957 |
| STATE-§3.5-08 | 3.5 | MUST | sdk | behavioural_positive | The implementation MUST establish the other agent of a session from the exchange itself and MUST NOT take it from the text of the key or from a grant | — | ITV-971, ITV-972, ITV-973, ITV-983, ITV-984 |
| STATE-§3.5-09 | 3.5 | MUST_NOT | sdk | behavioural_negative | For the same request, the same grants and the same session, a forbidden error for the lack of a right MUST NOT depend, in any of its members, on whether an entry exists under the key or on anything that is stored of it | — | ITV-951, ITV-952, ITV-962, ITV-967 |
| STATE-§3.5-10 | 3.5 | MUST | sdk | behavioural_negative | A SET of a read_write grantee for a covered key that has no live entry MUST be answered with forbidden, also when it states preconditions, and MUST NOT create an entry | — | ITV-958, ITV-959 |
| STATE-§3.5-11 | 3.5 | MUST_NOT | sdk | behavioural_negative | null MUST NOT be returned to an agent that may not read the key | — | ITV-950, ITV-952, ITV-954 |
| STATE-§3.5-12 | 3.5 | MUST | sdk | behavioural_positive | A DELETE by the owner of a key that has no live entry MUST succeed, and the implementation MUST NOT create an entry or a generation, alter a version or generate a state_delete event | — | ITV-964 |
| STATE-§3.5-13 | 3.5 | MUST | sdk | behavioural_negative | A PURGE by the owner of a key under which no generation is held and that repeats no purge MUST be answered with not_found, and no generation or state_purge event is made up for it | — | ITV-965, ITV-966 |
| STATE-§3.5-14 | 3.5 | MUST_NOT | sdk | behavioural_positive | A QUERY MUST NOT be refused for the lack of a right over an entry: the entries that the requesting agent may not read MUST be left out before the result is counted, ordered and paged | — | ITV-968, ITV-969 |
| STATE-§3.5-15 | 3.5 | MUST | sdk | behavioural_positive | A SNAPSHOT MUST NOT be refused for the lack of a right over an entry, MUST return only the versions of as_of of the entries that the agent may read at the instant of the request, and MUST compute its hash over the entries returned | — | ITV-970, ITV-983, ITV-984 |
| STATE-§4.1-01 | 4.1 | MUST | sdk | behavioural_positive | Retention policy governs how long state entries MUST be kept before physical removal | — | — |
| STATE-§4.1.1-01 | 4.1.1 | MUST_NOT | sdk | behavioural_negative | Entries MUST NOT be physically deleted before the profile retention minimum expires, except via PURGE with a recorded retention override (§3.2.2) | — | ITV-250 |
| STATE-§4.1.1-02 | 4.1.1 | MUST_NOT | sdk | behavioural_negative | Entry-level retention MUST NOT reduce retention below the profile retention minimum | — | ITV-251 |
| STATE-§4.1.2-01 | 4.1.2 | RECOMMENDED | sdk_enabled | behavioural_positive | GDPR-STANDARD profile RECOMMENDED default retention is 90 days when no expires_at is set | — | — |
| STATE-§4.1.2-02 | 4.1.2 | MUST_NOT | sdk | behavioural_negative | EU-AI-ACT-HIGH-RISK entries MUST NOT be physically removed before created_at + P6M (six calendar months) | arsia-compliance-field | — |
| STATE-§4.1.2-03 | 4.1.2 | MUST_NOT | sdk | behavioural_negative | MIFID-II entries MUST NOT be physically removed before 1827 days from creation (profile floor) | arsia-compliance-field | — |
| STATE-§4.1.2-04 | 4.1.2 | MUST_NOT | sdk | behavioural_negative | PAC-AGRICULTURE entries MUST NOT be physically removed before 1096 days (3 years) from creation | arsia-compliance-field | ITV-252 |
| STATE-§4.1.2-05 | 4.1.2 | MUST_NOT | sdk | behavioural_negative | DSA-VLOP entries MUST NOT be physically removed before created_at + P1096D | arsia-compliance-field | — |
| STATE-§4.1.2-06 | 4.1.2 | MUST_NOT | sdk | behavioural_negative | DORA entries MUST NOT be physically removed before 1827 days from creation (conservative policy floor) | arsia-compliance-field | — |
| STATE-§4.1.3-01 | 4.1.3 | MAY | sdk_enabled | behavioural_positive | Post-retention entries MAY be handled by archival (cold storage) or permanent deletion | — | — |
| STATE-§4.1.3-02 | 4.1.3 | MUST | deployment | behavioural_positive | Archived entries MUST remain SNAPSHOT-accessible for 12 months after archival | — | — |
| STATE-§4.1.3-03 | 4.1.3 | MAY | sdk_enabled | behavioural_positive | After the 12-month archival period, the entry MAY be permanently deleted. | — | — |
| STATE-§4.1.3-04 | 4.1.3 | MUST | operational_policy | behavioural_positive | Implementations MUST document their post-retention behaviour in operational documentation | — | — |
| STATE-§4.1.3-05 | 4.1.3 | SHOULD | sdk_enabled | behavioural_positive | Regulated deployments SHOULD prefer archival over immediate deletion for regulatory safety | — | — |
| STATE-§4.1.4-01 | 4.1.4 | MUST | sdk | behavioural_positive | Logically deleted entries MUST remain in the temporal store until retention expires | — | ITV-253 |
| STATE-§4.1.4-02 | 4.1.4 | MAY | sdk_enabled | behavioural_positive | After the retention period expires, the entry MAY be physically removed. | — | — |
| STATE-§4.2.1-01 | 4.2.1 | MUST | deployment | behavioural_positive | Entry storage backend MUST physically reside within the declared data residency zone | — | — |
| STATE-§4.2.1-02 | 4.2.1 | MUST_NOT | deployment | behavioural_negative | Cross-zone replication MUST NOT occur; all replicas MUST be within the declared residency zone | — | — |
| STATE-§4.2.1-03 | 4.2.1 | MUST | deployment | behavioural_positive | Data MUST be processed (read, transformed, aggregated) within the declared residency zone | — | — |
| STATE-§4.2.1-04 | 4.2.1 | MUST | deployment | behavioural_positive | Backup copies of the data MUST be stored within the declared zone. | — | — |
| STATE-§4.2.1-05 | 4.2.1 | MUST | deployment | behavioural_positive | Backup media leaving the residency zone MUST be encrypted | — | — |
| STATE-§4.2.1-06 | 4.2.1 | MUST | deployment | behavioural_positive | Encryption keys for offsite backup media MUST be managed within the residency zone | — | — |
| STATE-§4.2.2-01 | 4.2.2 | MUST | deployment | behavioural_positive | Implementations MUST provide a mechanism to verify data residency enforcement | — | — |
| STATE-§4.2.2-02 | 4.2.2 | RECOMMENDED | sdk_enabled | behavioural_positive | Self-declaration of storage regions in IdentityRecord is RECOMMENDED as minimum verification | — | — |
| STATE-§4.2.2-03 | 4.2.2 | RECOMMENDED | sdk_enabled | behavioural_positive | SOC 2 Type II attestation is RECOMMENDED for GDPR personal data or MiFID II financial data | — | — |
| STATE-§4.2.3-01 | 4.2.3 | MUST | sdk | behavioural_positive | SET MUST be rejected with "invalid_request" when the implementation lacks storage in the declared zone | — | ITV-254 |
| STATE-§4.2.3-02 | 4.2.3 | MUST_NOT | sdk | behavioural_negative | Implementations MUST NOT silently store data in the wrong zone. | — | ITV-255 |
| STATE-§4.3.1-01 | 4.3.1 | RECOMMENDED | sdk_enabled | behavioural_positive | The RECOMMENDED inactivity threshold is equal to the effective retention period. | — | — |
| STATE-§4.3.1-02 | 4.3.1 | MAY | sdk_enabled | behavioural_positive | Implementations MAY archive entries proactively based on storage capacity or cost constraints | — | — |
| STATE-§4.3.2-01 | 4.3.2 | MUST | deployment | behavioural_positive | Archived entries MUST remain SNAPSHOT-accessible for regulatory inspection for 12 months | — | ITV-256 |
| STATE-§4.3.2-02 | 4.3.2 | MUST | deployment | behavioural_positive | SNAPSHOT queries covering an archived entry's time range MUST return that entry | — | ITV-256 |
| STATE-§4.3.2-03 | 4.3.2 | MAY | sdk_enabled | behavioural_positive | Implementations MAY increase response latency for archived entries (cold storage) | — | — |
| STATE-§4.3.2-04 | 4.3.2 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD document expected latency for archived entry access | — | — |
| STATE-§4.3.2-05 | 4.3.2 | MAY | sdk_enabled | behavioural_positive | After the 12-month archival period, the entry MAY be permanently deleted. | — | — |
| STATE-§4.3.3-01 | 4.3.3 | MUST | deployment | behavioural_positive | The entry's value MUST be removed from both primary and archival storage. | — | — |
| STATE-§4.3.3-02 | 4.3.3 | MUST | deployment | behavioural_positive | The archival record (if any) MUST be purged along with the primary record. | — | — |
| STATE-§5.1-01 | 5.1 | MUST | operational_policy | behavioural_positive | The operator MUST maintain the Art. 30 register; ARSIA does not generate it automatically | — | — |
| STATE-§5.1-02 | 5.1 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD provide tooling (reports, exports, APIs) to facilitate Art. 30 compliance | — | — |
| STATE-§5.2-01 | 5.2 | MUST | sdk | behavioural_positive | compliance.legal_basis MUST be set to a GDPR Art. 6(1) value for SET operations on personal entries | arsia-compliance-field | — |
| STATE-§5.2-02 | 5.2 | MUST | sdk | behavioural_positive | SET for personal entries MUST be rejected when compliance.legal_basis is missing from the envelope | — | ITV-257 |
| STATE-§5.2-03 | 5.2 | MUST | sdk | behavioural_positive | The rejection error MUST use code "invalid_request" with details including missing_legal_basis | arsia-message | ITV-730, INV-234 |
| STATE-§5.2-04 | 5.2 | SHOULD | sdk_enabled | behavioural_positive | Pseudonymised entries SHOULD include a legal_basis but are not required to | — | — |
| STATE-§5.2-05 | 5.2 | MUST | operational_policy | behavioural_positive | When the legal basis changes, the operator MUST delete the entry or update it with a new SET carrying the new basis | — | — |
| STATE-§5.2-06 | 5.2 | MUST | sdk | behavioural_positive | When the missing_legal_basis details carry pii_classification, it MUST be the pii_classification of the entry the SET declares | arsia-message | ITV-730 |
| STATE-§5.3.1-01 | 5.3.1 | MAY | operational_policy | behavioural_positive | Operators MAY decline an Art. 17 erasure request when an Art. 17(3) exception applies | — | — |
| STATE-§5.3.1-02 | 5.3.1 | MUST | operational_policy | behavioural_positive | Operators declining erasure MUST inform the data subject of the grounds for refusal | — | — |
| STATE-§5.3.1-03 | 5.3.1 | SHOULD | deployment | behavioural_positive | Purge propagation to backup media SHOULD complete within 30 days | — | — |
| STATE-§5.3.1-04 | 5.3.1 | RECOMMENDED | deployment | behavioural_positive | A 30-day purge propagation timeline to backup media is RECOMMENDED | — | — |
| STATE-§5.3.1-05 | 5.3.1 | MUST | operational_policy | behavioural_positive | Operators MUST document the expected backup propagation timeline and communicate it on request | — | — |
| STATE-§5.3.2-01 | 5.3.2 | MUST | operational_policy | behavioural_positive | The operator MUST make the legal determination when GDPR erasure conflicts with regulatory retention | — | — |
| STATE-§5.4-01 | 5.4 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD enforce configurable per-agent limits on entry count and storage size | — | ITV-258 |
| STATE-§5.4-02 | 5.4 | RECOMMENDED | operational_policy | behavioural_positive | RECOMMENDED per-agent limits: 10,000 entries, 100 MiB storage, 1,000 personal data entries | — | — |
| STATE-§5.4-03 | 5.4 | SHOULD | operational_policy | behavioural_positive | Per-agent storage limits SHOULD be configurable by the platform operator | — | — |
| STATE-§5.4-04 | 5.4 | SHOULD | operational_policy | behavioural_positive | Implementations SHOULD apply per-agent limits as safeguards against unbounded data accumulation | — | — |
| STATE-§5.4-05 | 5.4 | MUST | sdk | behavioural_positive | Session-scoped entries MUST expire when the session ends | — | ITV-259 |
| STATE-§5.4-06 | 5.4 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD apply a default expiry to entries without explicit expires_at or retention | — | ITV-261 |
| STATE-§5.4-07 | 5.4 | MUST | sdk | behavioural_positive | Session scope default expiry is the session duration (MUST) | — | ITV-260 |
| STATE-§5.4-08 | 5.4 | RECOMMENDED | operational_policy | behavioural_positive | Agent scope default expiry of 90 days is RECOMMENDED | — | ITV-261 |
| STATE-§5.4-09 | 5.4 | RECOMMENDED | operational_policy | behavioural_positive | Shared scope default expiry of 90 days is RECOMMENDED | — | — |
| STATE-§5.4-10 | 5.4 | MUST | sdk | behavioural_positive | Agents needing longer retention MUST explicitly set expires_at or retention | — | — |
| STATE-§5.4-11 | 5.4 | SHOULD | operational_policy | behavioural_positive | Implementations SHOULD issue warnings when an agent approaches its storage limits | — | — |
| STATE-§5.4-12 | 5.4 | SHOULD | operational_policy | behavioural_positive | Storage limit warnings SHOULD be issued at 80% of any configured limit | — | — |
| STATE-§5.5-01 | 5.5 | MAY | operational_policy | behavioural_positive | Operators MAY transform exported entries into other formats (CSV, XML, etc.) for portability requests | — | — |
| STATE-§5.6-01 | 5.6 | MUST | sdk | behavioural_negative | "sensitive" entries MUST declare an Art. 9(2) legal basis; Art. 6(1) grounds rejected (Core §4.3.8, Rule 8) | arsia-compliance-field, arsia-message | ITV-555, INV-20 |
| STATE-§5.6-02 | 5.6 | SHOULD | operational_policy | behavioural_positive | Art. 30 records SHOULD include pii_special_categories values in "categories of personal data" | — | — |
| STATE-§5.7-01 | 5.7 | MUST | sdk | behavioural_positive | Breach notification payload type is arsiaprotocol.compliance/breach-notification with intent "event" | arsia-breach-notification, arsia-message | ITV-556, ITV-557 |
| STATE-§5.7-02 | 5.7 | MUST | sdk | schema_positive | REQUIRED fields: notification_target, breach_id, nature_of_breach, awareness_timestamp, dpo_contact, likely_consequences, measures_taken (GDPR Art. 33(3)(a)-(d), Art. 34(2)) | arsia-breach-notification | ITV-713, ITV-714, ITV-715, ITV-716, INV-178, INV-179, INV-180, INV-181, INV-182, INV-183, INV-184, INV-185, INV-186, INV-187, INV-188, INV-189, INV-190, INV-191, INV-192, INV-193, INV-194, INV-195, INV-196, INV-197, INV-198, INV-199, INV-200, INV-201, INV-202, INV-203, INV-204, INV-205, INV-206 |
| STATE-§5.7-03 | 5.7 | SHOULD | sdk_enabled | behavioural_positive | supervisory_authority notifications SHOULD include categories_of_data, categories_of_data_subjects, approximate_data_subject_count, approximate_record_count | arsia-breach-notification | ITV-556 |
| STATE-§5.7-04 | 5.7 | SHOULD | sdk_enabled | behavioural_positive | data_subject notifications SHOULD include remediation_advice | arsia-breach-notification | ITV-557 |
| STATE-§5.7-05 | 5.7 | MUST | sdk | behavioural_positive | breach_id enables correlation of multiple notifications about the same breach per Art. 33(4) | arsia-breach-notification | ITV-556, ITV-557 |
| STATE-§6.1-01 | 6.1 | RECOMMENDED | sdk_enabled | behavioural_positive | GDPR-STANDARD profile: retention of 90 days is RECOMMENDED as platform default | — | — |
| STATE-§6.1-02 | 6.1 | MUST | sdk | behavioural_positive | GDPR-STANDARD with pii_involved true: legal_basis MUST be set in the compliance envelope | arsia-compliance-field | — |
| STATE-§6.1-03 | 6.1 | SHOULD | operational_policy | behavioural_positive | Operators SHOULD maintain GDPR Art. 30 records for all interactions involving personal data | — | — |
| STATE-§6.1-04 | 6.1 | MUST | sdk | behavioural_positive | GDPR-STANDARD with pii_involved true: audit_required is always effectively true (Core §4.3.8, Rule 7) | arsia-compliance-field | ITV-553, ITV-554 |
| STATE-§6.2-01 | 6.2 | RECOMMENDED | sdk_enabled | behavioural_positive | EU-AI-ACT-HIGH-RISK: data_residency "EU" is RECOMMENDED for EU-based operators | — | — |
| STATE-§6.2-02 | 6.2 | MUST | sdk | behavioural_positive | EU-AI-ACT-HIGH-RISK: every response MUST include payload.explanation with reasoning, confidence, and inputs_used; Actions §5.1 states which response that is when an action is acknowledged before it ends | arsia-compliance-field | — |
| STATE-§6.2-03 | 6.2 | MUST_NOT | sdk | behavioural_negative | EU-AI-ACT-HIGH-RISK: when the effective oversight set includes required_before_execution, the action MUST NOT execute until human approval via the pending_approval flow | arsia-compliance-field, arsia-message | ITV-421, ITV-609 |
| STATE-§6.2-05 | 6.2 | SHOULD | sdk_enabled | behavioural_positive | A receiving agent that receives EU-AI-ACT-HIGH-RISK from an agent not classified as high-risk SHOULD log a compliance warning | — | — |
| STATE-§6.3-01 | 6.3 | MUST | external | behavioural_positive | MIFID-II: major ICT-related incidents MUST be reported to competent authorities | — | — |
| STATE-§6.3-02 | 6.3 | MUST | sdk | procedural | MIFID-II: all AssetTransferRequest messages MUST generate MiFID II audit records | arsia-compliance-field, arsia-mifid-audit-record | ITV-39, ITV-814 |
| STATE-§6.3-03 | 6.3 | MUST | sdk | procedural | MIFID-II: asset transfer audit records MUST contain the members that Assets §6.1.1 requires for their stage | arsia-compliance-field, arsia-audit-record | ITV-96, INV-400 |
| STATE-§6.4-01 | 6.4 | MUST | sdk | behavioural_positive | PAC-AGRICULTURE profile name MUST be accepted without error (active profile) | arsia-compliance-profiles | ITV-262 |
| STATE-§6.4-02 | 6.4 | MUST | sdk | behavioural_negative | PAC-AGRICULTURE: retention MUST NOT be less than 1096 (3-year CAP minimum) | arsia-compliance-field | — |
| STATE-§6.5-01 | 6.5 | MUST | sdk | behavioural_positive | EU-AI-ACT-LIMITED-RISK profile name MUST be accepted without error (active profile) | arsia-compliance-profiles | ITV-558 |
| STATE-§6.5-02 | 6.5 | MUST | sdk | behavioural_positive | EU-AI-ACT-LIMITED-RISK: transparency obligations per Art. 50 MUST be enforced | arsia-compliance-profiles | — |
| STATE-§6.6-01 | 6.6 | MUST | sdk | behavioural_positive | DSA-VLOP profile name MUST be accepted without error (active profile) | arsia-compliance-profiles | ITV-559 |
| STATE-§6.6-02 | 6.6 | MUST | sdk | behavioural_negative | DSA-VLOP: retention MUST NOT be less than 730 (2-year DSA minimum) | arsia-compliance-field | — |
| STATE-§6.7-01 | 6.7 | MUST | sdk | behavioural_positive | DORA profile name MUST be accepted without error (active profile) | arsia-compliance-profiles | ITV-560 |
| STATE-§6.7-02 | 6.7 | MUST | sdk | behavioural_negative | DORA: retention MUST NOT be less than 1827 days (profile conservative policy, not a DORA period) | arsia-compliance-field | — |
| STATE-§7.1-01 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord fields are REQUIRED unless explicitly marked OPTIONAL | arsia-audit-record | — |
| STATE-§7.1-02 | 7.1 | OPTIONAL | sdk | structural | Some ArsiaAuditRecord fields are marked OPTIONAL per individual field definitions | arsia-audit-record | — |
| STATE-§7.1-03 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.record_id field is REQUIRED (string, UUID v4) | arsia-audit-record | — |
| STATE-§7.1-04 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.event_type field is REQUIRED (enum of 23 protocol event types) | arsia-audit-record | ITV-17, ITV-88, ITV-89, ITV-90, ITV-91, ITV-93, ITV-94, ITV-96, ITV-99, ITV-100, ITV-101, ITV-102, ITV-632, ITV-633, ITV-634, ITV-636, ITV-698 |
| STATE-§7.1-05 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.from_agent field is REQUIRED (string, agent-id of sender) | arsia-audit-record | — |
| STATE-§7.1-06 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.message_id field is REQUIRED (links audit record to originating message) | arsia-audit-record | — |
| STATE-§7.1-07 | 7.1 | OPTIONAL | sdk | structural | ArsiaAuditRecord.human_oversight_status field is OPTIONAL (enum: not_required, pending, approved, denied, expired) | arsia-audit-record | ITV-16, ITV-17, ITV-89, STV-07 |
| STATE-§7.1-08 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.approver_id, the agent that issued the decision, is REQUIRED when human_oversight_status is approved or denied and on every approval_decision record; it is absent on any other asset_transfer record | arsia-audit-record | ITV-16, ITV-89, ITV-123, INV-389, INV-390, STV-07 |
| STATE-§7.1-09 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.processed_at field is REQUIRED (RFC 3339, millisecond precision, UTC) | arsia-audit-record | — |
| STATE-§7.1-10 | 7.1 | MUST | sdk | behavioural_positive | ArsiaAuditRecord.retained_until defines the date until which the record MUST be retained | arsia-audit-record | STV-06 |
| STATE-§7.1-11 | 7.1 | MAY | sdk_enabled | behavioural_positive | After retained_until, the audit record MAY be archived or deleted per archival rules | — | — |
| STATE-§7.1-12 | 7.1 | OPTIONAL | sdk | structural | ArsiaAuditRecord.data_residency field is OPTIONAL (geographic storage zone) | arsia-audit-record | — |
| STATE-§7.1-13 | 7.1 | MUST | sdk | behavioural_positive | Audit record data_residency MUST match the originating message's compliance.data_residency | arsia-audit-record | — |
| STATE-§7.1-14 | 7.1 | MUST | deployment | behavioural_positive | Audit records with data residency constraints MUST be stored within the declared zone | arsia-audit-record | STV-06 |
| STATE-§7.1-15 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.to_agent field is REQUIRED (string, agent-id of recipient) | arsia-audit-record | — |
| STATE-§7.1-16 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.intent field is REQUIRED (intent from the originating message) | arsia-audit-record | — |
| STATE-§7.1-17 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.payload_type field is REQUIRED (payload.type from the originating message) | arsia-audit-record | — |
| STATE-§7.1-18 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.payload_hash field is REQUIRED (SHA-256 of the canonicalised payload, or of the JWE Compact Serialization string when the message was encrypted) | arsia-audit-record | — |
| STATE-§7.1-19 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.compliance_profile_declared (profile as declared, null, or "none") and compliance_profile_resolved (profile actually applied, or "none") fields are REQUIRED | arsia-audit-record | — |
| STATE-§7.1-20 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.operator_id field is REQUIRED (owner_id from the agent's IdentityRecord) | arsia-audit-record | — |
| STATE-§7.1-21 | 7.1 | OPTIONAL | sdk | structural | ArsiaAuditRecord.plaintext_hash field is OPTIONAL in the schema; present only when the originating message has security.encrypted=true | arsia-audit-record | ITV-525, ITV-526 |
| STATE-§7.1-22 | 7.1 | REQUIRED | sdk | structural | ArsiaAuditRecord.declared_retention is REQUIRED (nullable; null when omitted, including a rejected declaration) | arsia-audit-record | INV-53, ITV-622 |
| STATE-§7.1-23 | 7.1 | MUST_NOT | sdk | behavioural_positive | On a record carrying obligation_resolution, the retention fields MUST NOT diverge from those derived from its retention member (rejection records: evidence retained under the profile minimum) | arsia-audit-record | ITV-97, ITV-600, ITV-622 |
| STATE-§7.1-24 | 7.1 | REQUIRED | sdk | structural | obligation_resolution is REQUIRED on covered records (intent request; event_type request, state_set, state_delete, state_purge, state_grant, state_revoke, asset_transfer, rollback) and on compliance rejection records | arsia-audit-record | ITV-601, ITV-600, INV-54, INV-56 |
| STATE-§7.1-25 | 7.1 | MUST | sdk | structural | A record with rejection_cause compliance MUST have event_type error, a rejected obligation_resolution with non-empty conflicts, and correlation_id set to the rejected message's id | arsia-audit-record | ITV-600, INV-57, INV-58, INV-59, INV-60 |
| STATE-§7.1-26 | 7.1 | MUST | sdk | behavioural_negative | Every rejection produced by compliance validation MUST produce a rejection_cause compliance record, whatever audit_required the rejected message declares | arsia-audit-record | ITV-603, ITV-622, INV-62 |
| STATE-§7.1-27 | 7.1 | MUST | sdk | structural | review_pending, review_overdue, review_escalation and review_decision records MUST carry their extension fields (State §7.1 table) | arsia-audit-record | ITV-632, ITV-633, ITV-634, ITV-635, ITV-636, ITV-637, INV-72, INV-73, INV-74, INV-75 |
| STATE-§7.1-28 | 7.1 | MUST | sdk | structural | A decision_rejected record carries correlation_id and root_request_id as received and rejection_code; rejection_code appears only on decision_rejected records | arsia-audit-record | ITV-698, INV-143, INV-144 |
| STATE-§7.1-29 | 7.1 | MUST | sdk | structural | verified_kid and jwks_fetched_at are present together; verified_kid only for a successful verification; jwks_fetched_at is the instant of the fetch that supplied the key | arsia-audit-record | ITV-697, INV-141, INV-142 |
| STATE-§7.1-30 | 7.1 | REQUIRED | sdk | structural | payment_reference is REQUIRED on every asset_transfer record: the reference of the transfer the record belongs to (a plain transfer's own, the escrow transfer's, the original's on a reversal) | arsia-audit-record | ITV-96, INV-213, ITV-813 |
| STATE-§7.1-31 | 7.1 | REQUIRED | sdk | structural | A reversal record (event_type asset_transfer and payload_type arsiaprotocol.assets/transfer-reversal) requires payment_reference and original_audit_id; the payload type alone does not (an error record of a reversal request carries neither) | arsia-audit-record | ITV-725, ITV-728, INV-214, INV-215 |
| STATE-§7.1-32 | 7.1 | REQUIRED | sdk | structural | ict_incident records require incident_type, affected_service, started_at, estimated_impact, severity and original_payment_reference with the incident payload's types, enums, formats and limits; resolved_at is OPTIONAL (absent, null or a timestamp) | arsia-audit-record | ITV-102, ITV-726, ITV-727, INV-216, INV-217, INV-218, INV-219, INV-220, INV-221, INV-222, INV-223, INV-224, INV-225 |
| STATE-§7.1-33 | 7.1 | REQUIRED | sdk | structural | An approval_expired record carries timestamp, the ts of the pending_approval it documents (State §7.1 table; Actions §3.5) | arsia-audit-record | ITV-94, ITV-584, INV-248 |
| STATE-§7.1-34 | 7.1 | REQUIRED | sdk | structural | An asset_transfer record whose applied profile is MIFID-II requires amount, currency_or_unit, asset_type, payer_agent, payee_agent and human_oversight_status (State §7.1 table; Assets §6.1.1) | arsia-audit-record | ITV-88, ITV-96, ITV-725, INV-400 |
| STATE-§7.1-35 | 7.1 | MAY | sdk | structural | Any asset_transfer record MAY carry the financial members of Assets §6.1.1, under its rules of absence; no other record carries them | arsia-audit-record | ITV-812, ITV-813, INV-401, INV-402, INV-403, INV-404 |
| STATE-§7.1-36 | 7.1 | MUST_NOT | sdk | behavioural_negative | The agent MUST NOT change an asset_transfer record that it wrote before its migration to the members of Assets §6.1.1, add a member to it or replace its chain value | arsia-audit-record, arsia-audit-query-response | ITV-840, ITV-841, INV-424 |
| STATE-§7.1-37 | 7.1 | MUST_NOT | sdk | behavioural_negative | That a record was written before the migration MUST NOT be concluded from its members: it follows from its position in the chain or, without chain fields, from the list fixed at the migration | — | ITV-842, ITV-847, INV-426, INV-427 |
| STATE-§7.1-38 | 7.1 | MUST | sdk | behavioural_positive | At its migration the agent MUST fix the migration position of each chain, and the list of the record_ids of its asset_transfer records without chain fields, which do not change afterwards | — | ITV-846, ITV-847, INV-428 |
| STATE-§7.1-39 | 7.1 | MUST | operational_policy | procedural | The operator's audit policy MUST state the migration positions, with the chains of the log | — | — |
| STATE-§7.1-40 | 7.1 | MUST | sdk | structural | The agent MUST verify every asset_transfer record that it writes with the schema of the record and, where Assets §6.1 applies by any of its three conditions, with the MiFID schema; the form of a former record is an exception for reading alone, from which a record that is written never benefits, also when the two forms have the same members | arsia-audit-record, arsia-mifid-audit-record | INV-422, INV-423, INV-430, ITV-813 |
| STATE-§7.1-41 | 7.1 | REQUIRED | sdk | structural | plaintext_hash is REQUIRED of the asset_transfer records of an encrypted AssetTransferRequest or AssetTransferReversal, from the adoption of Assets §6.1.5 and with the exception that it states for a message accepted earlier; a record does not state whether its message was encrypted, so the schema verifies the form of the member and the rule is verified with the message | arsia-audit-record | ITV-874, ITV-875, INV-443 |
| STATE-§7.1-42 | 7.1 | REQUIRED | sdk | structural | plaintext_hash is REQUIRED, on the terms of Assets §6.1.5, of the records of an encrypted message in which an executing agent gives an explanation — the pending_approval and response records and the approval_expired record of such a pending_approval — for the agents that implement Actions §5.3; where neither requirement applies the member stays OPTIONAL in the record of an encrypted message, and is never present in another | arsia-audit-record | ITV-890, ITV-893, INV-453 |
| STATE-§7.1-43 | 7.1 | MUST | sdk | behavioural_positive | A record that the agent writes for a request after it resolved it holds the resolution with which the request was accepted, for its own retention anchor, and the request is not evaluated again; that record MUST be retained until each retention floor of the resolution counted from its own anchor, its declared_retention and its effective_retention unchanged, while a new request with the same declaration is still subject to Rule 4 | arsia-audit-record | ITV-901, INV-472, ITV-902, ITV-903 |
| STATE-§7.2-01 | 7.2 | MUST | deployment | behavioural_positive | Audit records MUST be append-only. | — | STV-07 |
| STATE-§7.2-02 | 7.2 | MUST_NOT | deployment | behavioural_negative | Once an ArsiaAuditRecord is written, it MUST NOT be modified. | — | — |
| STATE-§7.2-03 | 7.2 | MUST | sdk | procedural | New audit records MUST be created for status changes; existing records MUST NOT be updated | — | STV-07 |
| STATE-§7.2-04 | 7.2 | MUST_NOT | deployment | behavioural_negative | Audit records MUST NOT be deleted before retained_until | — | — |
| STATE-§7.2-05 | 7.2 | MUST_NOT | deployment | behavioural_negative | No mechanism (API, admin tool, or database operation) may delete audit records within retention | — | — |
| STATE-§7.2-06 | 7.2 | MUST | deployment | behavioural_positive | Implementations MUST use an append-only storage mechanism for audit records. | — | — |
| STATE-§7.2-07 | 7.2 | MUST | deployment | behavioural_positive | Audit store MUST enforce INSERT-only semantics with durable persistence; application roles MUST NOT UPDATE or DELETE audit records | — | — |
| STATE-§7.2-08 | 7.2 | MUST | sdk | behavioural_positive | At Compliance and Full conformance every audit record MUST carry hash_chain, chain_id, chain_seq and chain_format and MUST be chained as defined in §7.2 | arsia-audit-record | ITV-95, ITV-592, ITV-593, ITV-594, ITV-595, ITV-596 |
| STATE-§7.2-09 | 7.2 | RECOMMENDED | sdk_enabled | behavioural_positive | At Core conformance, chaining audit records is RECOMMENDED | arsia-audit-record | — |
| STATE-§7.2-10 | 7.2 | MUST | sdk | procedural | Chain value MUST be the lowercase hex SHA-256 of RFC 8785({previous_chain_value, record}) where record is the complete record without hash_chain; no other member excluded | arsia-audit-record | ITV-95, ITV-592, ITV-593, ITV-594, ITV-595, ITV-596 |
| STATE-§7.2-11 | 7.2 | MUST | sdk | structural | The first entry of a chain has chain_seq 1 and is computed with previous_chain_value null (part of the chaining MUST) | arsia-audit-record, arsia-audit-chain-tombstone | ITV-95, ITV-592 |
| STATE-§7.2-12 | 7.2 | MUST | operational_policy | behavioural_positive | Operators MUST document in Art. 30 register if audit payload_hash could be linked to personal data | — | — |
| STATE-§7.2-13 | 7.2 | MAY | deployment | informational | An audit log MAY consist of several chains; each record belongs to exactly one chain, identified by chain_id | arsia-audit-record | — |
| STATE-§7.2-14 | 7.2 | MUST | operational_policy | procedural | The operator's audit policy MUST document the chains of the log | — | — |
| STATE-§7.2-15 | 7.2 | MUST | sdk | structural | Chain entries MUST be ordered by chain_seq alone, consecutive from 1, with no gaps or duplicates (part of the chaining MUST) | arsia-audit-record, arsia-audit-chain-tombstone | ITV-592, ITV-593, ITV-594, ITV-595, ITV-596 |
| STATE-§7.2-16 | 7.2 | MUST | deployment | behavioural_positive | Permanent deletion under §7.3 MUST be performed only through an operator-controlled maintenance path separate from application roles | — | — |
| STATE-§7.2-17 | 7.2 | MUST | deployment | behavioural_positive | The maintenance path MUST write the tombstone for a deleted chained record: exactly chain_id, chain_seq, chain_format, hash_chain and previous_chain_value, no field of the deleted record | arsia-audit-chain-tombstone | ITV-595, INV-52 |
| STATE-§7.2-18 | 7.2 | MUST | sdk | behavioural_negative | A verifier holding an independent head MUST reject the chain on missing or duplicate positions, foreign chain_id (compared by value) or format, recomputed value mismatch, tombstone previous-value mismatch, or head mismatch | arsia-audit-record, arsia-audit-chain-tombstone | ITV-597, ITV-598, ITV-599 |
| STATE-§7.2-19 | 7.2 | MUST_NOT | operational_policy | behavioural_negative | Implementations MUST NOT claim stronger tamper-evidence properties than those stated in §7.2 | — | — |
| STATE-§7.2-20 | 7.2 | MUST | operational_policy | procedural | When external anchoring is deployed, its scope and cadence MUST be documented in the operator's audit policy | — | — |
| STATE-§7.2-21 | 7.2 | MUST | sdk | structural | The four chain fields (hash_chain, chain_id, chain_seq, chain_format) MUST be present together or not at all | arsia-audit-record | INV-51, ITV-95, ITV-592, ITV-593, ITV-594, ITV-596 |
| STATE-§7.2-22 | 7.2 | MUST | deployment | behavioural_positive | A tombstone MUST persist for as long as its chain exists | arsia-audit-chain-tombstone | ITV-595 |
| STATE-§7.3-01 | 7.3 | RECOMMENDED | sdk_enabled | behavioural_positive | Minimum audit record retention varies by profile (RECOMMENDED: 90 days for GDPR-STANDARD) | arsia-compliance-field | — |
| STATE-§7.3-02 | 7.3 | MAY | sdk_enabled | behavioural_positive | Audit records past retained_until MAY be moved to cold storage (archive) | — | — |
| STATE-§7.3-03 | 7.3 | MUST | deployment | behavioural_positive | Archived audit records MUST remain available for regulatory inspection for 12 months | — | — |
| STATE-§7.3-04 | 7.3 | MAY | sdk_enabled | behavioural_positive | Audit records MAY be permanently deleted after 12 months in archive | — | — |
| STATE-§7.3-05 | 7.3 | SHOULD | operational_policy | behavioural_positive | Deletion of archived audit records SHOULD be documented in the operator's data retention policy | — | — |
| STATE-§7.3-06 | 7.3 | MAY | operational_policy | behavioural_positive | Operators MAY extend audit retention beyond profile minimum via per-message or platform-wide policy | — | — |
| STATE-§7.3-07 | 7.3 | MUST | deployment | behavioural_positive | Permanent deletion of a chained record MUST leave a tombstone at its chain position, written by the §7.2 maintenance path | arsia-audit-chain-tombstone | ITV-595 |
| STATE-§7.4-01 | 7.4 | MUST | deployment | interoperability | Compliance-level implementations MUST serve audit trail at GET /.well-known/arsia/audit, incl. chain retrieval by chain_id (§7.2) | arsia-audit-query-response | ITV-55, ITV-56 |
| STATE-§7.4-02 | 7.4 | MUST | deployment | interoperability | Audit trail endpoint MUST require arsiaprotocol.audit.read or, for the records of asset transfers only, arsiaprotocol.assets.audit.read | — | ITV-782, ITV-783, INV-357, INV-359 |
| STATE-§7.4-03 | 7.4 | MUST | sdk | behavioural_positive | The receiving agent MUST verify that the token of the requesting agent grants one of the two audit capabilities, under Core §6.7 | — | ITV-782, ITV-783, ITV-784, INV-357, INV-359 |
| STATE-§7.4-04 | 7.4 | SHOULD | sdk_enabled | behavioural_positive | Access tokens with one of the two audit capabilities SHOULD have a short lifetime | — | — |
| STATE-§7.4-05 | 7.4 | RECOMMENDED | sdk_enabled | behavioural_positive | A maximum lifetime of 300 seconds for tokens with one of the two audit capabilities is RECOMMENDED | — | — |
| STATE-§7.4-06 | 7.4 | MUST | sdk | behavioural_positive | The receiving agent MUST enforce the record-level restrictions that policy sets for the requesting agent: time range, compliance profile, event types, agent-ids or payment references | — | INV-356, ITV-831, ITV-828, INV-384 |
| STATE-§7.4-07 | 7.4 | MUST | deployment | behavioural_positive | Tombstones are returned only by queries with chain_id: in a response containing a tombstone every entry MUST carry chain_id and chain_seq, and next_cursor, when present, MUST be a chain_seq, which the schema enforces; its correspondence with the query parameters is a runtime obligation | arsia-audit-query-response | ITV-739, ITV-740, INV-235, INV-236 |
| STATE-§7.4-08 | 7.4 | MUST | sdk | behavioural_negative | The receiving agent MUST determine the records that the request is authorised to read before it applies the filters, the count and the pagination, and records, total, has_more, next_cursor, migration_record_ids and former_records MUST depend on those records alone | — | ITV-783, ITV-793, INV-356, INV-380, ITV-831, ITV-845 |
| STATE-§7.4-09 | 7.4 | MUST | sdk | behavioural_negative | The receiving agent MUST refuse a query with chain_id with HTTP 403 unless the request is authorised to read every entry of the chain, tombstones included, whatever the page requested | — | ITV-782, INV-355, INV-356, ITV-805, INV-383, INV-384 |
| STATE-§7.4-10 | 7.4 | MUST_NOT | sdk | behavioural_negative | The receiving agent MUST NOT leave out of a chain the entries that the request may not read; a chain that it may read whole is returned in pages | — | INV-355, INV-356, ITV-805, INV-383 |
| STATE-§7.4-11 | 7.4 | MUST | sdk | behavioural_positive | An agent that serves the audit endpoint MUST support every parameter of the table; a record is returned only when it satisfies every filter; instants are compared with every digit of their fraction and with a leap second between the second 59 and midnight | — | ITV-783, ITV-792, ITV-798, ITV-830 |
| STATE-§7.4-12 | 7.4 | MUST | sdk | behavioural_positive | The agent MUST read the query in this order: the grammar of RFC 3986 without a literal +, separation at & and at the first =, one percent-decoding to valid UTF-8, names compared after it and with case | — | ITV-799, INV-372, INV-376, INV-377 |
| STATE-§7.4-13 | 7.4 | MUST | sdk | behavioural_negative | The agent MUST refuse with HTTP 400 a query with an unknown, repeated or empty parameter, a value out of the type and domain of its parameter, an after later than before, or parameters that cannot go together | — | INV-371, INV-372, INV-373, INV-374, INV-375, INV-378, INV-379, INV-381, INV-382, INV-385, INV-411 |
| STATE-§7.4-14 | 7.4 | MUST_NOT | sdk | behavioural_negative | The agent MUST NOT ignore, correct or complete a part of a query that is not valid; the reduction of limit is the only adjustment | — | INV-371, INV-372, INV-373, INV-374, INV-375, INV-378, INV-379 |
| STATE-§7.4-15 | 7.4 | MUST | sdk | behavioural_positive | A limit above 1000, however large, MUST be reduced to 1000 | — | ITV-800 |
| STATE-§7.4-16 | 7.4 | REQUIRED | sdk | behavioural_positive | next_cursor is REQUIRED while has_more is true, and the page then has at least one entry | arsia-audit-query-response | ITV-55, ITV-782, ITV-801, ITV-805, INV-412, INV-413 |
| STATE-§7.4-17 | 7.4 | MUST | sdk | behavioural_positive | The agent MUST use, in every page, the total order of processed_at and then of the value of the UUID in record_id, whatever its case | — | ITV-801 |
| STATE-§7.4-18 | 7.4 | MUST | sdk | behavioural_negative | The agent MUST refuse with HTTP 400 an after_record_id that identifies no record that the request is authorised to read; the record need not satisfy the filters | — | ITV-802, INV-380 |
| STATE-§7.4-19 | 7.4 | MUST | sdk | behavioural_negative | The answer to a cursor MUST be the same — status, header fields and body — whether its record never existed, was deleted or is not accessible to the request | — | INV-380 |
| STATE-§7.4-20 | 7.4 | MUST | sdk | behavioural_negative | A request without unrestricted general access MUST receive, for a chain that does not exist, the 403 of a chain that it may not read whole, without a value that depends on the chain; with unrestricted general access the answer is 200 with no entries and total 0 | — | ITV-804, INV-383, INV-384 |
| STATE-§7.4-21 | 7.4 | MUST | sdk | behavioural_positive | The parties of a transfer are filtered by payer_agent and payee_agent, exact, and by a prefix compared by segments and with case; exact and prefix filters of one party are combined (an agent that serves the endpoint MUST support every parameter) | — | ITV-823, ITV-824, INV-408 |
| STATE-§7.4-22 | 7.4 | MUST | sdk | behavioural_positive | The limits of amount are inclusive, are compared as exact decimals with the requested amount, and are refused without currency_or_unit, outside the grammar of Assets §3.1.1 or in the wrong order (a query that is not valid MUST be refused with 400) | — | ITV-827, INV-405, INV-406, INV-407 |
| STATE-§7.4-23 | 7.4 | MUST | sdk | behavioural_positive | transfer_status selects historical records by their stage, and the limits of initiation are exclusive instants of initiated_at (an agent that serves the endpoint MUST support every parameter) | — | ITV-825, ITV-826, INV-407, INV-408 |
| STATE-§7.4-24 | 7.4 | MUST_NOT | sdk | behavioural_negative | The agent MUST NOT serve a record without some of its members, or with other values, in order to withhold them; what an agent may not read is withheld by restricting the records | — | ITV-828 |
| STATE-§7.4-25 | 7.4 | MUST | sdk | behavioural_positive | The agent MUST serve the records written before the migration like any other, as they were written | arsia-audit-query-response | ITV-840, ITV-841, ITV-842, ITV-846 |
| STATE-§7.4-26 | 7.4 | REQUIRED | sdk | behavioural_positive | migration_chain_seq, the migration position of the chain, is REQUIRED in every page of a query for a chain that has a former record, and absent otherwise; a tombstone is not a record, and the position stays that of an entry, also of one deleted afterwards | arsia-audit-query-response | ITV-841, ITV-845, ITV-846, INV-421, INV-425, INV-431, INV-436, INV-437, ITV-852 |
| STATE-§7.4-27 | 7.4 | REQUIRED | sdk | behavioural_positive | migration_record_ids, with the record_id of each former record of the page, once, is REQUIRED in the response to any other query when the page has one, and absent otherwise | arsia-audit-query-response | ITV-840, ITV-842, ITV-847, INV-421, INV-425, INV-432, INV-433, INV-435 |
| STATE-§7.4-28 | 7.4 | MUST_NOT | sdk | behavioural_negative | A client MUST NOT take a record for a former one because of its members | arsia-audit-query-response | INV-421, INV-426, INV-427, INV-430 |
| STATE-§7.4-29 | 7.4 | SHOULD | sdk | behavioural_positive | A client SHOULD verify what a response states about the origin: in a chain retrieved whole, that migration_chain_seq is the same in every page, is the position of an entry, a tombstone included, and not greater than total, that the chain has an asset_transfer record up to it, that none up to it has an added member and that every later one meets the present contract; in another answer, that migration_record_ids names only asset_transfer records of the page, each once as UUIDs, and that every other one meets the present contract; in every page, that each member belongs to its kind of query and has its type | arsia-audit-query-response | ITV-848, INV-426, INV-428, INV-429, INV-431, INV-432, INV-433, INV-434, INV-435, INV-436, INV-437, ITV-852 |
| STATE-§7.4-30 | 7.4 | MUST_NOT | sdk | behavioural_negative | The agent MUST NOT leave out, without saying so, a former record that a filter cannot evaluate: former_records is the number of the authorised ones, of transfers to which Assets §6.1 applies — counted, conservatively, when that can no longer be determined — that lack a member of their stage that a filter names, that the filters naming those members could select together with values of the present contract admitted for their stage, and that satisfy every other filter; each once, over the whole query, apart from records, total and has_more, and absent when there is none, also in the response to a query with chain_id | arsia-audit-query-response | ITV-842, ITV-843, ITV-844, ITV-845, ITV-847, ITV-850, ITV-851, INV-434, ITV-853, ITV-854 |
| STATE-§8.1-01 | 8.1 | MUST_NOT | sdk | behavioural_negative | Custom state operations MUST NOT use the reserved arsiaprotocol.state/ payload type prefix | arsia-state-operations, arsia-message | ITV-265, ITV-266 |
| STATE-§8.1-02 | 8.1 | MUST | sdk | behavioural_positive | State extensions MUST use a non-reserved prefix (e.g., com.example.state/custom-operation) | arsia-state-operations, arsia-message | ITV-265, ITV-266 |
| STATE-§8.2.1-01 | 8.2.1 | MUST | sdk | behavioural_positive | arsiaprotocol.state.purge and .snapshot MUST be explicitly granted; wildcards do not include them (non-delegable per Actions §1.2 condition 3) | — | ITV-267, INV-23, INV-24 |
| STATE-§8.2.1-02 | 8.2.1 | MUST | external | behavioural_positive | Elevated capability restriction MUST be enforced by both Authorization Servers and state implementations | — | — |
| STATE-§8.2.2-01 | 8.2.2 | MUST | sdk | behavioural_positive | State implementations MUST enforce capabilities per ARSIA-Core.md §6.4. | — | ITV-268 |
| STATE-§8.3-01 | 8.3 | MUST | sdk | procedural | All state operations MUST generate audit events when the envelope's compliance.audit_required is true; an operation that changes nothing has no event of a change | — | ITV-269, ITV-964, ITV-965 |
| STATE-§8.3-02 | 8.3 | MUST | sdk | behavioural_positive | An entry of a scope other than session that has no zone of its own MUST inherit the message's filled data residency value (profile default included) when payload.args does not set data_residency; a SET without it does not change an entry's own zone | — | ITV-536 |
| STATE-§8.3-03 | 8.3 | MUST | sdk | behavioural_positive | A payload.args.data_residency present in a SET MUST lie within the residency restriction composed for the message (Core §4.3.10.5): normalized, it MUST be a subset of it; precedence selects an equal or narrower zone | — | ITV-537, ITV-717, ITV-718 |
| STATE-§8.3-04 | 8.3 | MUST | sdk | behavioural_positive | When the SET creates the entry, the entry MUST inherit the retention value that applies: payload.args.retention or, when absent, the envelope's compliance.retention | — | ITV-538 |
| STATE-§8.3-05 | 8.3 | MUST | sdk | behavioural_positive | payload.args.retention takes precedence over compliance.retention; at creation the applying value is resolved against the profile retention_minimum, an explicit value below it MUST be rejected (Core §4.3.8 Rule 4), and the result is preserved for the generation | — | ITV-539 |
| STATE-§8.3-06 | 8.3 | MUST | sdk | behavioural_positive | legal_basis MUST be checked when pii_classification is 'personal' or 'sensitive' | — | ITV-540, ITV-555 |
| STATE-§8.3-07 | 8.3 | MUST_NOT | sdk | behavioural_negative | legal_basis MUST NOT be stored on the StateEntry itself | arsia-state-entry | — |
| STATE-§8.3-08 | 8.3 | MUST | sdk | behavioural_positive | legal_basis MUST be recorded in the audit event | arsia-audit-record | ITV-542 |
| STATE-§8.3-09 | 8.3 | MUST | sdk | behavioural_positive | Profile defaults MUST be applied for compliance fields not explicitly set | — | ITV-541 |
| STATE-§8.3-10 | 8.3 | MUST | sdk | behavioural_negative | A payload.args.data_residency that is not a subset of the composed restriction MUST be rejected with invalid_request and the diagnostic obligation_conflict on the residency axis; neither value is applied | — | INV-207, INV-208, INV-209 |
| STATE-§8.4-01 | 8.4 | MUST | sdk | behavioural_positive | Conflict errors on a live entry MUST include current_generation, current_version, the stated preconditions, updated_at and updated_by | arsia-message | ITV-82, ITV-87, ITV-151, INV-86, INV-89 |
| STATE-§8.4-02 | 8.4 | MUST | sdk | behavioural_positive | Absent-entry conflict details MUST consist of entry_live false and the stated preconditions | arsia-message | ITV-679, INV-87, INV-90, INV-91 |
| STATE-§8.4-03 | 8.4 | MUST_NOT | sdk | behavioural_negative | Absent-entry conflict details MUST NOT include current_generation, current_version, updated_at or updated_by | arsia-message | INV-87 |
| STATE-§8.4-04 | 8.4 | MUST | sdk | behavioural_positive | PURGE retention error details MUST consist of within_retention (true) and entry_retained_until | arsia-message | ITV-685, INV-97, INV-98 |
| STATE-§8.4-05 | 8.4 | MUST | sdk | behavioural_positive | Fixed retention error details MUST consist of retention_fixed (true), entry_retained_until (or null) and required_retained_until | arsia-message | ITV-720, ITV-721, ITV-722 |
| STATE-§8.4-06 | 8.4 | MAY | sdk | structural | The absent-entry conflict, PURGE retention and fixed-retention details MAY additionally carry localized_description; their other members remain those specified | arsia-message | ITV-736, ITV-737, ITV-738 |
| STATE-§9-01 | 9 | MUST | sdk_enabled | behavioural_positive | Conformant implementations MUST pass all conformance tests at their applicable level | — | — |
| STATE-§9-02 | 9 | MUST_NOT | sdk | behavioural_negative | PURGE audit event MUST NOT include the purged entry value (STATE-03 test) | arsia-audit-record | ITV-270 |
| STATE-§9-03 | 9 | MUST_NOT | sdk | behavioural_negative | Implementation MUST NOT physically remove entries before the retention period elapses (STATE-05 test) | arsia-state-entry | ITV-271 |
| STATE-§10.1-01 | 10.1 | MUST | deployment | interoperability | State operation messages MUST be transmitted over TLS 1.3 or later | — | — |
| STATE-§10.1-02 | 10.1 | MUST | sdk | interoperability | State operation messages MUST be signed per ARSIA-Core §5.1 | arsia-message | — |
| STATE-§10.1-03 | 10.1 | MUST | sdk | interoperability | State operation messages MUST carry a valid access token with the required capabilities | arsia-message | ITV-272 |
| STATE-§10.1-04 | 10.1 | SHOULD | sdk_enabled | behavioural_positive | Agents SHOULD request only the capabilities they need (least privilege) | — | — |
| STATE-§10.1-05 | 10.1 | SHOULD | sdk_enabled | behavioural_positive | Read-only agents SHOULD request arsiaprotocol.state.read only (reserved-namespace wildcards satisfy nothing, ARSIA-Actions.md §1.2) | — | — |
| STATE-§10.1-06 | 10.1 | SHOULD_NOT | sdk_enabled | behavioural_positive | Agents that never purge SHOULD NOT be granted arsiaprotocol.state.purge | — | — |
| STATE-§10.2-01 | 10.2 | MUST | sdk | behavioural_positive | Implementations MUST validate keys against the pattern and the reading of §2.1.1 before processing any operation | arsia-state-entry, arsia-state-operations | INV-519 |
| STATE-§10.2-02 | 10.2 | MUST_NOT | sdk | behavioural_negative | Implementations MUST NOT interpret or execute state value contents | — | — |
| STATE-§10.2-03 | 10.2 | MUST | sdk | behavioural_positive | State values MUST be treated as data, not as code or commands | — | — |
| STATE-§10.2-04 | 10.2 | MUST | sdk_enabled | behavioural_positive | Agents MUST validate and sanitise consumed state values before use in injection-prone contexts | — | — |
| STATE-§10.2-05 | 10.2 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD enforce rate limits on state operations per agent discovery metadata | — | — |
| STATE-§10.2-06 | 10.2 | SHOULD_NOT | sdk_enabled | behavioural_positive | Agents SHOULD NOT be able to discover the existence of entries they cannot access | — | ITV-951, ITV-952 |
| STATE-§10.2-07 | 10.2 | MUST | sdk | behavioural_positive | A QUERY and a SNAPSHOT MUST leave out the entries that the agent may not read and MUST NOT report an error for them | — | ITV-273, ITV-968, ITV-970 |
| STATE-§10.2-08 | 10.2 | MUST | sdk | behavioural_positive | An implementation whose backend maps keys to paths, object names or another hierarchical namespace MUST treat every segment of a key as data | arsia-state-operations | ITV-745 |
| STATE-§10.2-09 | 10.2 | MUST | sdk | behavioural_positive | Such an implementation MUST keep each operation confined to the storage space authorised for that operation, whatever the key contains | — | ITV-745 |
| STATE-§10.2-10 | 10.2 | MUST | sdk | behavioural_positive | Such an implementation MUST preserve the identity of keys: different keys map to different stored objects | — | — |
| STATE-§10.2-11 | 10.2 | MUST | sdk | behavioural_negative | A GET, a SET, a DELETE and a PURGE of an agent without a right over the key MUST be answered with forbidden, and that answer MUST be the same whether or not an entry exists under the key | — | ITV-951, ITV-952, ITV-961, ITV-962, ITV-967 |
| STATE-§10.3-01 | 10.3 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD use constant-time key comparison when lookups may reveal other agents' entries | — | — |
| STATE-§10.3-02 | 10.3 | SHOULD_NOT | sdk_enabled | behavioural_positive | Agents SHOULD NOT be able to infer the storage usage of other agents | — | — |
| STATE-§10.3-03 | 10.3 | MUST | sdk | behavioural_positive | QUERY result counts MUST only reflect entries accessible to the requesting agent | — | ITV-274 |
| STATE-§10.4-00 | 10.4 | MUST | deployment | behavioural_positive | Implementations MUST encrypt values at rest when pii_classification is "sensitive"; all "personal" obligations apply plus authenticated encryption (per §2.1.10) | — | — |
| STATE-§10.4-01 | 10.4 | MUST | deployment | behavioural_positive | Implementations MUST encrypt values at rest when pii_classification is "personal" | — | — |
| STATE-§10.4-02 | 10.4 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD encrypt values at rest when pii_classification is "pseudonymised" | — | — |
| STATE-§10.4-03 | 10.4 | RECOMMENDED | deployment | behavioural_positive | Encryption at rest for pii_classification "none" is RECOMMENDED but not required | — | — |
| STATE-§10.4-04 | 10.4 | MUST | deployment | behavioural_positive | At-rest encryption keys MUST follow ARSIA-Identity §2.1 key management (no plaintext in production) | — | — |
| STATE-§10.4-05 | 10.4 | RECOMMENDED | deployment | behavioural_positive | HSM or cloud KMS for at-rest encryption key storage is RECOMMENDED | — | — |
| STATE-§10.4-06 | 10.4 | SHOULD | sdk_enabled | behavioural_positive | Implementations SHOULD encrypt the key field when it may contain PII-derived identifiers | — | — |
| STATE-§11.1-01 | 11.1 | MAY | sdk_enabled | behavioural_positive | Implementations MAY use multiple storage backends for different scopes (e.g., Redis + PostgreSQL) | — | — |
| STATE-§11.2-01 | 11.2 | RECOMMENDED | sdk_enabled | behavioural_positive | PostgreSQL temporal tables (SQL:2011) are the RECOMMENDED approach for temporal storage | — | — |
| STATE-§11.3-01 | 11.3 | MUST | sdk_enabled | behavioural_positive | The StateEntry key field MUST be indexed for efficient GET operations | — | — |
| STATE-§11.3-02 | 11.3 | MAY | sdk_enabled | behavioural_positive | Implementations MAY support cursor-based pagination as a non-standard QUERY extension | — | — |
| STATE-§11.3-03 | 11.3 | MAY | sdk_enabled | behavioural_positive | Implementations MAY cache frequently-read entries (especially global-scoped) in memory | — | — |
| STATE-§11.3-04 | 11.3 | MUST | sdk_enabled | behavioural_positive | Cache invalidation MUST respect version semantics | — | ITV-276 |
| STATE-§11.3-05 | 11.3 | MUST | sdk_enabled | behavioural_positive | Cached entries MUST be invalidated when a SET operation updates the entry | — | ITV-275 |
| STATE-§11.3-06 | 11.3 | RECOMMENDED | sdk_enabled | behavioural_positive | TTL-based cache with 60-second refresh for infrequently-changing global entries is RECOMMENDED | — | — |
| STATE-§11.3-07 | 11.3 | MAY | sdk_enabled | behavioural_positive | Batch state operations MAY be defined as extensions under a custom payload type prefix | — | — |
| STATE-§11.3-08 | 11.3 | MUST | sdk_enabled | procedural | Batch operations MUST generate individual audit events per affected entry (no aggregation) | — | ITV-277 |
| STATE-§11.4-01 | 11.4 | REQUIRED | sdk | behavioural_positive | The hash chain is REQUIRED at Compliance and Full conformance and RECOMMENDED at Core (restates §7.2) | arsia-audit-record | ITV-95, ITV-592, ITV-593, ITV-594, ITV-595, ITV-596 |

## Coverage Gaps

Generated: 2026-07-22

### Summary

| Metric | Count |
|--------|------:|
| Total requirements | 515 |
| Schema ≠ — | 205 |
| Vector ≠ — | 313 |
| Both ≠ — | 157 |
| Both = — (gaps) | 154 |

### Per-section breakdown

| § | Total | Schema ≠ — | Vector ≠ — | Both ≠ — | Both = — |
|---|-------|-----------|-----------|---------|---------|
| 1 | 38 | 7 | 17 | 4 | 18 |
| 2 | 92 | 34 | 54 | 24 | 28 |
| 3 | 132 | 59 | 113 | 54 | 14 |
| 4 | 36 | 5 | 8 | 1 | 24 |
| 5 | 34 | 9 | 14 | 8 | 19 |
| 6 | 19 | 14 | 8 | 8 | 5 |
| 7 | 102 | 60 | 66 | 43 | 19 |
| 8 | 21 | 10 | 19 | 9 | 1 |
| 9 | 3 | 2 | 2 | 2 | 1 |
| 10 | 27 | 4 | 8 | 3 | 18 |
| 11 | 11 | 1 | 4 | 1 | 7 |

## Draft-02 Delta (normative changes traced)

| Change | Anchor | Schema | Vectors |
|---|---|---|---|
| value semantics (I-JSON); lexical fidelity dropped; 2^53 rule | §2.1.2 | — | ITV-577/578 |
| entry retention override = duration; reject below floor | §2.1.8 | state-entry (Phase-5 note) | STATE-12/13 |
| profile tables: retention_minimum durations + basis + clock_skew | §6.1-6.7 | catalog + profiles schema | consistency check |
| DSA-VLOP P1096D | §6.6 | catalog | consistency check |
| audit record: declared/resolved profile, retention fields, counterparty_owner_id | §7.1 | audit-record | 45 migrated |
| per-event-type extension fields documented in prose | §7.1 | audit-record | — |
| tamper-evidence scope statement (detected vs not) | §7.2 | — | — |
| GDPR language qualified | §7.2 | — | — |
| session-scope audit precedence (audit_required wins) | §1.1, §8.3 r4 | — | integration |
| shared vs agent+GRANT guidance; scope table fixed | §1.5 | — | — |
| reserved prefix examples arsiaprotocol.meta/ | §2.2 | — | — |
| §2.1.10 item 2: SHOULD-set + MUST-warn | §2.1.10 | state-entry | — |
| §10.4 rewritten; AEAD defined; legal_basis personal+sensitive | §10.4, §5.2 | — | — |
| entry generation; preconditions across recreation (expected_generation, entry_live); PURGE repetition by generation; conflict details aligned | §2.1.14, §2.4, §3.1.2, §3.2.2, §8.4 | state-entry, state-operations, audit-record, message | ITV-676..681, INV-81..91 |
| PURGE within retention needs a recorded retention_override, evaluated from stored state over every generation; state_purge records within_retention / entry_retained_until; erasure-vs-retention guidance no longer adjudicates; MIFID-II floor re-grounded as profile_floor | §3.2.2, §4.1.1, §4.1.2, §5.3.2, §6.3, §7.1, §8.4 | common, state-operations, audit-record, message, catalog | ITV-682..687, INV-92..100 |
| decision_rejected event type with rejection_code; verified_kid ↔ jwks_fetched_at present together (the jwks_fetched_at exception row replaced) | §7.1 | audit-record | ITV-697, ITV-698, INV-141..144 |
| access to the audit trail: two capabilities, the authorised records before the filters, the count and the pages, and whole chains only | §7.4 | — | ITV-782, ITV-783, ITV-792, ITV-793, INV-355..358 |
| audit queries: reading, valid values, refusals, order, cursors and consistency between pages | §7.4, §7.2 | audit-query-response | ITV-798..805, ITV-830..832, INV-371..385, INV-411..413 |
| financial members of asset_transfer records, retained_until of a MiFID II audit record, and the financial filters | §7.1, §7.4 | audit-record, audit-query-response | ITV-88..92, ITV-96, ITV-586, ITV-725, ITV-806..829, ITV-833..839, INV-386..410, INV-414..419 |
| asset_transfer records written before the migration to the members of Assets §6.1.1: kept as they were written, told by their origin, read with it and never written again; former_records | §7.1, §7.4 | audit-record, audit-query-response | ITV-840..848, ITV-850..854, INV-421..437 |
| plaintext_hash REQUIRED of the asset_transfer records of an encrypted request or reversal, from the adoption of Assets §6.1.5 and with its exception, and what matching values show; the adoption apart from the migration; the payloads of that section not returned by the audit endpoint nor granted by its capabilities | §7.1, §7.4 | audit-record (description) | ITV-874, ITV-875, INV-443 |
| plaintext_hash REQUIRED also of the records of an encrypted message in which an executing agent gives an explanation, for the agents that implement Actions §5.3; the payloads of that section not returned by the audit endpoint nor granted by its capabilities; which response a profile requires an explanation of when an action is acknowledged before it ends | §6.2, §6.5, §7.1, §7.4 | audit-record (description) | ITV-890, ITV-893, INV-453 |
| a record written for a request after it was resolved: the resolution of the acceptance for its own anchor, not evaluated again, retained until each floor counted from that anchor | §7.1 | — | ITV-901..903, INV-472 |
| a DELETE by an agent that is not the owner, with the capability that the operation requires, is refused with forbidden and details that require no member | §3.1.3 | — | ITV-929, ITV-933, INV-518 |
| a state key has one reading — the scope is the second segment when it is a scope word, the third after a resource segment otherwise; the owner compared whole; the four scope words no resource segment of a state owner; the scope of a SET and the reserved prefix read at their position; the pattern of a grant read as a key, of the scope agent or shared, a whole key of 512 characters or a prefix of 513 with its asterisk, refused with invalid_request when it is not admitted and with forbidden when its owner is another agent; the state held under an earlier reading | §2.1.1, §2.1.4, §2.2, §3.1.2, §3.3.1, §10.2 | state-entry, state-operations | ITV-172, ITV-173, ITV-175, ITV-240, ITV-244, ITV-540, ITV-541, ITV-934..948, INV-519..531 |
| the authorization of state operations, stated once: the order of the decisions, the message before the token and the right before the entry; the right over a key by scope and by operation; a refusal for the lack of a right that does not depend on what is stored; grants judged one by one, the update of a read_write grantee that keeps the owner and creates nothing; the session, generation by generation; null only to a reader; the DELETE and the PURGE of nothing; the grants that a PURGE revokes; QUERY and SNAPSHOT that leave an entry out and are not refused for the lack of a right over it | §3.5, §1.3, §2.1.1, §2.1.3, §3.1.1, §3.1.2, §3.1.3, §3.1.4, §3.2.1, §3.2.2, §3.3.1, §3.3.2, §8.3, §8.4, §10.2 | state-operations | ITV-949..991, INV-532..534 |
| the residency of personal data, recommended and not required: the condition of the arguments of a SET removed from the schema; the compliance warning for a version written without a geographic constraint, at each write and for no refusal or repetition; a SET not rejected for the absence of a residency; the zone of the entry itself, which is kept, and the inherited one, which is that of each message; session-scoped entries outside the item; STATE-23 | §2.1.10, §9 | state-operations, state-entry | ITV-202, ITV-992..1013, INV-535..536 |
