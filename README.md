# Data Model Blueprint

A portable [Agent Skill](https://agentskills.io/) for designing and reviewing domain models, storage schemas, and changes that must preserve existing data and contracts. It starts with who owns each fact and finishes with how to verify the rules and roll out changes safely. No scripts, packages, or database dependencies.

## Install and use

Copy the `data-model-blueprint` directory into a skills location supported by your agent. Keep the directory name and `SKILL.md` unchanged. If your agent doesn't discover skills automatically, attach [SKILL.md](SKILL.md) or ask the agent to read it before tackling the modeling task.

Provide the business rules and, if available, the current schema, migrations, public contracts, and representative query shapes. Use synthetic examples instead of production records. Say whether you want a design, a review, or implementation; the skill does not require access to a live database.

## Example prompts

- **Design:** “Model reservations and waitlists for a coworking space. Members can cancel; concurrent bookings can't take the same desk and time slot. Show where that rule is enforced and how to test it.”
- **Review:** “Review our organization membership schema. One person can have multiple past memberships but only one active membership per organization. Check tenant boundaries and the paginated member list.”
- **Evolve:** “Split `full_name` into structured fields while older clients still read and write `full_name`. Some existing names can't be split reliably. Give me the compatibility matrix, backfill plan, and criteria for retiring the old field.”
- **Retention:** “Billing records must survive account closure, but profile data must be removed. Map which facts are retained, what gets erased from projections and exports, and what happens on backup restore.”

Expect an evidence-backed blueprint or a focused review: ownership and write paths, entities and value objects, relationships and invariants, query and retention decisions, contract mappings, migration phases, and verification. Unknown policies and untested assumptions should be called out, not guessed.

## Blueprint collection

See the [Blueprint Skills catalog](https://github.com/happycloudwtf/codebase-blueprint/blob/main/BLUEPRINTS.md). Product Structure defines families and capabilities; this skill focuses on data ownership, enforcement, and storage evolution. API Contract owns the consumer-visible representation.

## Design references

- [Evolutionary Database Design](https://martinfowler.com/articles/evodb.html) — version migrations with the code and verify both schema and data. Adapt overlapping old and new access paths to the actual deployment and rollback window.
- [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html) — expand, migrate, and contract only after consumers have moved. The skill adds explicit reconciliation and cutover checks rather than assuming every change needs all phases.

## License

[MIT](LICENSE)
