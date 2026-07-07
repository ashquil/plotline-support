# Infrastructure conventions
<!-- Provenance: hand-written for the live demo environment (fictional: Plotline Analytics). -->

## Naming conventions

Services are `svc-<name>`; deployed name drops the prefix (`svc-exporter` → `exporter`).
Shared code lives in `plotline-common` (Python).

## Where things run and log

Demo environment has no live cloud project — log excerpts come from the operator or the ticket.
In the fiction: services run in GCP project `plotline-prod`; exporter runs as cron
(nightly 03:00 UTC, hourly at :10).

## Ownership

Single platform team owns all services; CODEOWNERS at each repo root (`@ashquil` stands in for
the team in the demo). Config changes go through `config-repo` PRs and deploy on merge (~5 min).

## Environments

Staging mirrors prod except **Exports, which has no staging equivalent** — exporter mutations
need the extra-care path.

## Entities

The generated catalog (support-pack/catalog/, `catalog search|details|refs|errors`) is the
entity authority. Corrections:
- `config-repo` is customer configuration data, not a service (kind: config is correct).
