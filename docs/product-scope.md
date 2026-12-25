# Product Scope

## Capability domain

EntitySignalMesh concerns reusable entity and interaction primitives for people, organizations, accounts, and assets, including identifier normalization, entity resolution, reversible merges/splits, normalized activity, and privacy-aware relationship timelines.

## Capability areas under consideration

These are capability categories, not claims of implemented functionality:

- **Entity references:** represent people, organizations, accounts, and assets referenced by consuming systems.
- **Identifier normalization:** reconcile source-specific identifiers and attributes while retaining provenance.
- **Entity resolution:** identify candidate matches and expose the evidence and ambiguity behind them.
- **Reversible merges and splits:** preserve history and support correction when previously linked records must be separated.
- **Interaction normalization:** represent calls, messages, meetings, transactions, service events, and other activities in a consistent consumer-neutral form where applicable.
- **Relationship context:** connect entities and interactions into timelines or relationship views.
- **Privacy-aware access:** support consumer-controlled authorization and purpose boundaries for sensitive attributes and interaction records.

## Ownership boundaries

The capability should provide reusable primitives and contracts. Consuming products remain responsible for:

- Domain-specific entity semantics and business ownership.
- Customer scoring, lead qualification, churn risk, sales prioritization, and similar domain-specific models.
- User identity, authentication, and authorization policy.
- Business workflows, approvals, and operational decisions.
- System-of-record selection and conflict-resolution policy.

The capability must not become a CRM or a customer-specific scoring product.

## Exclusions and non-goals

The current concept does not establish:

- A graph database engine or a required graph storage architecture.
- A universal master-data-management platform.
- A customer data platform or marketing activation system.
- A particular matching algorithm, model, provider, threshold, or confidence calibration.
- A specific API, package, SDK, service, runtime, storage layer, or deployment model.
- Automatic irreversible merging of source records.
- Cross-consumer data sharing or a shared customer database.

## Distribution and ownership questions

The canonical owner, concrete consumer count, stable versioned contract, dependency policy, supported runtimes, compatibility policy, and conformance fixtures are not established. A shared package or adapter should be considered only after at least two real consumers and their maintainers confirm common needs. A separate service requires independent operational and versioning evidence; none is established here.

## Evidence and validation boundary

Entity resolution must be evaluated against reviewed ground truth and explicit error costs. False merges, missed matches, stale identifiers, and incorrect interaction associations can have different consequences. Evaluation should measure reversibility, provenance, privacy boundaries, and consumer conformance in addition to matching quality.

This document records capability scope only. It does not select architecture, implementation, algorithms, models, providers, integrations, storage, deployment, distribution, or release decisions.
