# Product Discovery and Validation

## Discovery objective

Determine whether multiple real consuming products need a common entity-resolution and interaction-normalization contract, what must be shared, and whether a package or extension is sufficient without creating a separate identity service or duplicating existing MDM/CDP capabilities.

## Candidate consumers and workflows

Potential consumers include applications that reconcile people, organizations, accounts, or assets across source systems and need consistent interaction timelines. These are hypotheses; no adopter or maintainer commitment is established.

Representative workflows to investigate:

- Resolve references to the same person or organization across multiple source systems.
- Identify duplicate or conflicting account and asset references.
- Review why two records were linked and which evidence supports the match.
- Correct an incorrect merge through a reversible split.
- Normalize interactions and associate them with relevant entities.
- Present a relationship timeline while respecting consumer-specific privacy and access rules.

## Consumer and ownership questions

- Which at least two concrete consumers share the same entity and interaction requirements?
- Which maintainers can confirm the common contract and accept compatibility obligations?
- Which entity types and interaction forms are truly reusable?
- Which attributes and relationships must remain consumer-owned?
- Is an existing MDM, CDP, or identity-resolution capability sufficient to extend?
- What is the smallest suitable distribution form and who owns its maintenance?

## Resolution and data questions

- Which source identifiers are stable, and which are reused or reassigned?
- What evidence is sufficient to propose a match?
- How are conflicting attributes, stale records, and partial matches handled?
- Which merge operations require human review?
- How are reversibility and audit history represented?
- How should deleted, corrected, or withdrawn source records affect relationships?

## Privacy and trust questions

- Which attributes and interactions are sensitive in each consumer domain?
- Who controls access and purpose limitation for relationship timelines?
- Can the capability operate without centralizing consumer datasets?
- What retention, deletion, redaction, and audit requirements apply?
- How are cross-tenant links prevented and verified?

## Validation dimensions

1. **Match quality:** evaluate false merges and missed matches against reviewed ground truth.
2. **Evidence quality:** reviewers can inspect the basis for a proposed link.
3. **Reversibility:** incorrect merges and splits can be corrected without losing history.
4. **Interaction integrity:** normalized activity remains linked to the correct source and entities.
5. **Privacy boundaries:** access respects consumer authorization, purpose, and tenant boundaries.
6. **Consumer conformance:** multiple consumers can use the same contract without importing each other's domain logic.
7. **Operational usefulness:** the shared primitives reduce duplicate effort rather than adding an unnecessary service boundary.
8. **Governance:** ownership, compatibility, dependency, retention, and security obligations are explicit.

No numeric acceptance threshold is set here. Thresholds require representative source data, agreed ground truth, and consumer-specific error-cost review.

## Open questions

- Which real consumers and maintainers will validate a common contract?
- Which entity types and interaction forms should be in the first shared boundary?
- What existing capabilities can be extended instead of duplicated?
- Which resolution decisions require human review?
- What provenance is needed to audit and reverse a relationship?
- What privacy and tenant constraints must be satisfied?
- What evidence justifies a shared package rather than consumer-local code?

This document records discovery questions and validation dimensions only. It does not authorize a standalone service or define an implementation order, architecture decision, or release commitment.
