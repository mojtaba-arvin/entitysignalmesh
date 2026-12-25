# Product Overview

## Product intent

EntitySignalMesh is a working concept for reusable entity and interaction-intelligence primitives. It concerns resolving references to people, organizations, accounts, and assets; normalizing activity; managing reversible merges and splits; and presenting privacy-aware relationship timelines.

The intended value is to help consuming products maintain more consistent entity references and understand how interactions relate to those entities. The capability is a reusable primitive layer, not a CRM or a customer-specific scoring product.

## Intended consumers

Candidate consumers include applications that need to reconcile entity references across multiple sources, normalize interaction records, or present relationship context. Potential domains may include customer operations, service workflows, sales systems, asset operations, and evidence-oriented applications.

These are possible consumer categories, not confirmed adopters or validated requirements. A shared capability requires concrete consumers with maintainers who agree on a common contract.

## Capability workflow

At a conceptual level, the capability aims to:

1. Accept authorized entity references and interaction records from a consuming application.
2. Normalize identifiers and attributes while preserving source context.
3. Identify candidate matches and explain the evidence supporting a possible link.
4. Represent relationships among people, organizations, accounts, and assets.
5. Support reversible merge and split operations with traceable history.
6. Normalize interactions and associate them with relevant entities when evidence is sufficient.
7. Present relationship timelines with privacy-aware access boundaries.

This describes capability intent, not an implementation sequence or a selected technical design.

## Product principles

- **Reversible identity changes:** merges and splits must be reviewable and recoverable rather than silently destructive.
- **Evidence-based resolution:** distinguish strong matches, possible matches, and unresolved ambiguity.
- **Source provenance:** retain references to originating records and the basis for a resolution.
- **Consumer-owned meaning:** consuming products own domain-specific scoring, ownership, business rules, and decisions.
- **Privacy-aware relationships:** access to entity attributes and interaction history must respect the consumer's authorization and purpose boundaries.
- **No false certainty:** ambiguous references remain unresolved until sufficient evidence or human review is available.

## Capability boundary

The concept provides entity and interaction primitives. It does not own customer relationship management, sales processes, customer-specific value scoring, identity-provider authentication, or the database/graph engine used by a consumer.

## Claims and limitations

No match accuracy, deduplication rate, consumer adoption, production readiness, or business outcome is established by this overview. Such claims require representative multi-source data, reviewed match ground truth, explicit false-match/missed-match costs, and consumer validation.
