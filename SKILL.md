---
name: data-model-blueprint
description: >-
  Design, review, or evolve domain and data models. Use for entities, value objects, ERDs, schemas, keys, relationships, invariants, normalization, query indexes, lifecycle, privacy and retention, fixtures, and migrations. Also use when ownership is unclear, old and new clients must coexist, or database, application, API, and event schemas must change together.
license: MIT
---

# Data Model Blueprint

Start with who owns each fact and what must remain true, then choose how to store and expose it. Scale the output to the change: a focused review can be a short delta; a new model or breaking change needs the full blueprint. Do not select a storage engine solely to fit the examples below.

## 1. Establish facts and authority

- Inspect the available domain code, deployed schema or schema history, migrations, contracts, producers and consumers, queries, jobs, fixtures, and tests. Cite evidence by path or source; distinguish intended behavior from what is verified in production. For a greenfield design, derive candidate rules from concrete operations and counterexamples.
- Identify the owner and canonical write path for each important fact, not just for each table. Separate authoritative records, historical snapshots, and derived copies. For replicated or imported facts, record provenance, stable external identity, propagation lag, conflict resolution, and how to reconcile or rebuild copies. Name the tie-breaker if multiple systems accept writes.
- Establish read and write patterns, tenancy, consistency and availability needs, expected volume and skew, data already shipped, and versions that will coexist. Ask about unknowns that change identity, retention, or rollout safety; otherwise state assumptions and proceed conditionally. Do not infer business policy from a field name.

## 2. Model identity, relationships, and lifecycle

- Give entities stable identity independent of mutable attributes; distinguish internal keys, business uniqueness, and external IDs scoped by issuer or tenant. Specify merge or deduplication semantics where relevant. Model values such as money or date ranges by their contents and domain equality; define units, precision, range boundaries, time zone, or canonicalization where meaningful.
- For each relationship, state cardinality and optionality at both ends, ownership, and behavior on reassignment and deletion. Use an association entity when a relationship has its own attributes, history, or identity. Enforce tenant scope on relationships as well as on reads and writes. Treat cascading deletion as a domain decision, not a convenience.
- For each stored field, define meaning, type, requiredness, defaults and where they apply, and whether absent, null, empty, zero, or unknown are distinct. Separate event time, effective time, and recording time when their meanings differ.
- Model allowed state transitions with actor, guard, effects, and retry behavior. Specify what can be edited, audited, archived, restored, or permanently deleted. Do not conflate audit history, temporal business history, and soft deletion; each serves a different purpose.

## 3. Assign enforcement for every invariant

Write each rule as a testable sentence. Record its scope (row, aggregate, tenant, or cross-system), the enforcement point, the failure behavior, and a test. Prefer storage constraints for rules the store can actually enforce across all writers. Keep authorization, workflow, and domain semantics at the appropriate application boundary. Treat preflight checks as feedback, not enforcement under concurrency.

For multi-record changes, define the atomic boundary and how concurrent writers are serialized or rejected. For cross-system rules without an atomic boundary, state what can be temporarily inconsistent, the recovery or compensation path, and who monitors it. Define deduplication keys, retry windows, and replay behavior when operations or events are repeatable.

## 4. Choose storage shape and access paths

- For relational designs, normalize by default: give mutable facts one authoritative home and separate independent lifecycles and repeating groups. Embed in document or key-value stores when bounded size, ownership, and atomic updates align. For any deliberate duplication, state the query benefit, refresh mechanism, stale-read tolerance, and repair path. An immutable historical snapshot is a separate fact, not a stale copy of current state.
- Start indexes from named queries: predicates, tenant scope, joins, ordering, pagination and tie-breakers. Distinguish uniqueness constraints from performance indexes; check existing coverage, selectivity and skew, write cost, and engine-specific behavior (including null handling and index build locks). Verify plans and latency against representative data when possible; label unmeasured assumptions. For non-relational stores, also check partition keys, access locality, and hotspots.

## 5. Design privacy and retention into the model

Classify sensitive fields and keep only data needed for an identified purpose. Specify who may read or mutate it, redaction and encryption needs, retention triggers and durations, deletion or anonymization, restore behavior, and exceptions such as holds. Trace the data through derived stores, events, logs, exports, replicas, and backups. If immediate backup erasure is not practical, specify expiry and how restores reapply deletions before serving. Treat unknown requirements as decisions for the data owner, not guarantees. Use synthetic data for seeds and tests; do not copy production personal data or secrets.

## 6. Evolve storage and contracts together

- Map storage to domain types, API fields, and event payloads explicitly. Pick an authority for each contract and the direction of generation or validation. Verify nullability, absent-field behavior, defaults, enums, precision, identifiers, and serialization across boundaries. Avoid exposing a storage model as a public contract by default. Keep schemas, validators, generated clients, docs, and tests in sync with repeatable generation or CI drift checks.
- List compatibility pairs that must work: old/new readers and writers, clients and server, producers and consumers, imports, and replay of stored events. Additive does not automatically mean compatible: strict decoders may reject extra fields or enum values; changed defaults can silently alter meaning. Gate or version incompatible behavior and check actual consumer adoption before removing legacy support.
- For risky live changes, use **expand → migrate → switch → contract**. Expand with compatible shapes and, where needed, synchronize writes via an explicit canonical path. Backfill deterministically in bounded, restartable batches; account for concurrent writes, retries, unmappable records, and conflicts. Measure progress, divergence, lock time and load. Reconcile before switching reads or enforcing tighter constraints. Contract only after legacy usage and rollback needs are cleared, not merely after deploying new code.
- For each phase, specify deployment order, supported version pairs, checks, stop conditions, and recovery. Confirm engine-specific DDL locking and transactional behavior rather than promising zero downtime. A code rollback cannot recover lost data; mark irreversible steps, and define tested restore or forward repair where appropriate. Do not apply destructive changes to a live system as part of a design review.

## 7. Make seeds and tests prove the model

- Separate required reference rows from demo and test fixtures. Use stable keys and rerunnable reference seeds that do not overwrite user-owned data. Keep demos out of production, and include minimal synthetic cases for boundary states, legacy shapes, and tenant isolation.
- Test value semantics and state transitions, then verify actual storage rejects invalid records, duplicates, forbidden deletes, and cross-tenant references. Exercise concurrent writes, idempotency, and retry paths when they protect invariants. Test query plans or latency for critical access patterns when evidence is available.
- Test migration from a representative prior schema and data, including partial backfill and restart, counts and semantic reconciliation, mixed-version reads and writes, and the promised recovery path. Exercise contract serialization and replay (including missing fields and unknown enums), fixture reruns, and retention/deletion propagation when relevant. Report what actually ran separately from planned tests.

## Deliver the blueprint

Lead with the proposed change or highest-risk findings and the evidence. Include only relevant sections, but mark unverified decisions explicitly:

1. **Scope and authority:** goal, terms, fact → owner/write path, assumptions and unresolved questions.
2. **Model:** entity/value list or compact ERD; identities, relationships, fields, state transitions and deletion semantics.
3. **Rules:** invariant → scope → enforcer → failure mode → test.
4. **Operations:** query → access path → evidence; sensitivity → retention → deletion owner and path.
5. **Evolution:** contract mapping, compatibility matrix, ordered phases with verification and recovery gates.
6. **Verification:** fixtures, tests and results, trade-offs, and follow-up decisions.

### Worked decision: unique active membership

For “a person can have only one active membership per organization,” model `Membership` as an association entity if history matters. Specify that historical memberships may repeat the pair, but at most one with status `active` may exist per organization/person pair. Enforce with a conditional unique constraint where supported, or with a uniquely keyed active-membership record maintained atomically with the lifecycle transition. Before enforcing on existing data, report duplicate active pairs and obtain an approved resolution rule; do not silently discard history. Test concurrent activation so exactly one attempt succeeds, repeated historical pairs are allowed, and the same person can be active in another organization.

## Documentation and context continuity

Keep documentation current during the work, not in a final cleanup pass. When a change affects behavior, structure, contracts, data, operations, security, or user-visible behavior, update the nearest authoritative project document in the same slice and record the verification result. If no documented claim changed, do not create noise.

Use the project's existing instruction entry point for agent navigation. Prefer one shared root `AGENTS.md` when the project uses it; for Claude Code, respect the existing `CLAUDE.md` and use `@AGENTS.md` only when supported and appropriate; for OpenCode and other clients, follow their documented instruction-file discovery. Do not create duplicate instruction files merely because several clients exist.

In that entry point, maintain a short routing table with concrete links: the exact skill name and URL/path to its `SKILL.md`, the relevant project document path/section, and when to consult it. Link to the actual checked-out file for project-local skills and to a reviewed repository URL or pinned revision for external skills. Links route context; they do not imply that a client will automatically load another skill.

Before handoff or expected context compaction, update the existing issue, plan, PR, or task record with: objective and non-goals; decisions and reasons; exact changed paths; relevant skill/document links; commands and results; unresolved questions; and one concrete next action. Never put secrets, private prompts, or unverified assumptions in these records. On resume, read the project instruction entry point, then the task record and only the linked sources needed for the next action. Confirm important facts against the current files and diff; treat summaries as pointers, not authority.

