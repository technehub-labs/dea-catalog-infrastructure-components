# Contributing to dea-catalog-application-components

## Change control

Every change lands through a change request (CR) in `change-requests/`
carried by a pull request against `main`. CR format follows the house
pattern (metadata table, numbered sections, out-of-scope list, verifiable
acceptance criteria); every CR registers a row in `change-requests/README.md`.

## Workflow

1. Branch: `feat/CR-IFC-CAT-NN-short-title`.
2. Implement; regenerate the index when entity content changes.
3. Run the gates locally (README §Local validation). All must print `Findings: 0`.
4. Open a pull request; CI runs the same gates plus the allocation
   validator and the authorship gate.
5. Verify checks are green before merge.

## Authorship cardinal rule

Authorship is open: any contributor - human or AI agent/tool - may be
recorded in an authorship-bearing field (AUT-001 requires attribution, not
identity). Emmanuel A. Otchere is the maintainer and reviewer of all
contributions before publication (AUT-002).

## Pointer and index discipline

`metamodel-pointer.yaml` allocation changes go through the root model.
`CATALOG.yaml` is machine-generated; regenerate, never hand-edit.
