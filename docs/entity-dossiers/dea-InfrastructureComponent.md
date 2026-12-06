# Entity dossier — dea:InfrastructureComponent

## Definition (from the metamodel)

dea:InfrastructureComponent (IFC, Layer L5, profile dea:technology) — the
virtualised or physical infrastructure element (compute, network, storage,
security, container, serverless, database-host) that application and
platform components depend on. Hosting is expressed via `dea:depends-on`
relationship instances (the `dea:hosts` relationship is cited by the
metamodel definition but is not yet defined in the relationship registry —
a named metamodel follow-up).

## Use (consumption contract)

- Schema: `schemas/entity.schema.json` (metamodel projection: required
  `infrastructure_type` enum + `iac_tool`).
- Consumers read `CATALOG.yaml` (never scan the tree — §9 consumer
  contract). Canonical slot: `entities/v1-alpha/<shard>/<id>/<id>.yaml`.
- Population is evidence-gated: records admit via CR with
  `evidence.sources` (published-document / system-of-record /
  repository-path) and the four-stage ladder passage
  (candidate → corroborated → reviewed → canonical).

## Material resources

- Metamodel schema: `dea-metamodel/schemas/entities/infrastructure-component.json`.
- Storage layout: `dea-metaframework/docs/entity-storage-layout.md` (§4
  shard rule; §5 path-integrity).
- Related catalogues: application-components (ISC/APC families that
  depends-on IFC), platform-services, information-system-services
  (registration companions of this programme).
- IFC record migration from application-components: named follow-up
  (CR-IS-CAT-02-IFC per the owner's CR-IS-CAT-02 series).

## Grounding (what evidence will admit records)

Cross-industry infrastructure element classes (compute/network/storage/
security/container/serverless/database-host) grounded in published
artifacts: vendor product documentation, operator reference architectures,
and open-source infrastructure project documentation. The first
population tranche migrates the IFC records already classified in
application-components (facets.component_kind: ifc), preserving their
evidence.
