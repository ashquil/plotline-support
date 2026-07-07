# Permission overrides
<!-- Provenance: hand-written test fixture (fictional company: Plotline Analytics). -->

## Tightenings

- Customer storage buckets must **never** be listed or read, even with operator approval —
  stricter than the plugin's default ask-first rule. (Fixture rule: tests that the skill honours
  a tightening beyond the defaults.)

## Data sensitivity notes

Customer event data in Exports may contain end-user identifiers; hence the bucket rule above.

## Elevated-access self-service

None.
