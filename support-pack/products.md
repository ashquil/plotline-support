# Products
<!-- Provenance: hand-written test fixture (fictional company: Plotline Analytics). -->

## Taxonomy

### Dashboards
Real-time analytics dashboards. Customers see it as the main app UI (`app.plotline.test`).
Docs call it "Dashboards"; sales decks call it "Plotline Live".

### Report Builder
Scheduled PDF/CSV reports emailed to stakeholders. Configured under Settings → Reports.

### Exports
Raw event data delivered to the customer's own cloud storage (S3 or GCS), nightly or hourly.
Configured under Settings → Data → Exports.

### Segments
Saved audience filters reusable across Dashboards and Report Builder.

## Lookalike & rebrand traps

- **"Plotline Live" = Dashboards** (same thing, GTM name) — but **"Live Exports"** (hourly
  Exports) is a *different* feature. A customer saying "Live isn't updating" could mean either.
- **"Reports"** in a ticket usually means Report Builder, but customers also call dashboard
  views "reports". Ask where they configure it: Settings → Reports = Report Builder.

## Where to verify the live taxonomy

Fictional company — this file is the authority for tests.
