# Competitive Landscape

## Purpose and limits

This is a directional overview of adjacent identity-resolution, master-data, and graph-technology products. It is not an exhaustive feature audit, vendor ranking, benchmark, procurement recommendation, or claim of superiority. Product capabilities and packaging may change; use current first-party documentation for any later comparison.

## Adjacent products

| Product | Public category and overlap | EntitySignalMesh distinction to investigate | First-party reference |
|---|---|---|---|
| Twilio Segment Unify | Identity resolution and cross-channel customer-profile stitching. | Whether generic entity types and reversible merge/split behavior are needed beyond customer-profile identity stitching. | [Segment Unify identity resolution](https://www.twilio.com/docs/segment/unify/identity-resolution) |
| Reltio | Master data management and entity resolution. | Whether the required scope is a lightweight reusable primitive contract or a broader enterprise MDM capability. | [Reltio](https://www.reltio.com/) |
| Neo4j | Graph database and relationship modeling technology. | Keep entity and interaction semantics distinct from the underlying database or graph-storage engine. | [Neo4j](https://neo4j.com/) |

## Positioning questions

The possible distinction is the consumer-neutral contract and reversible provenance model, not an assumed advantage in matching quality:

- Which entity types and interaction forms are genuinely common across multiple consumers?
- What resolution evidence and merge/split history must be retained?
- Do consumers need shared primitives, or are their identity policies too domain-specific?
- Which requirements are already met by existing MDM, CDP, or database capabilities?
- Can the common capability remain useful without taking ownership of domain-specific scoring and decisions?

## Research follow-up

Compare representative consumer workflows, source formats, identifier quality, false-match costs, privacy obligations, and compatibility requirements. No competitor weakness, feature parity, market gap, or technical advantage is established by this directional review.
