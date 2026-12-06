# Dynatrace Overview

## What is Dynatrace?

Dynatrace is a Software Intelligence / Observability platform that provides
Application Performance Monitoring (APM), Infrastructure Monitoring, Digital
Experience Monitoring (DEM), and AIOps (via its "Davis" AI engine) in a single
product. It auto-discovers and auto-instruments applications, hosts,
containers, and cloud services (via OneAgent), then correlates traces,
metrics, logs, and topology to automatically pinpoint root causes of
incidents rather than requiring engineers to manually correlate dashboards.

Core capabilities relevant to DevOps/CI-CD workflows:
- **OneAgent**: single agent auto-instruments hosts/processes/containers for
  traces, metrics, and logs.
- **Smartscape topology**: automatic dependency mapping across
  services/hosts/processes/cloud infra.
- **Davis AI**: automated root-cause analysis and anomaly detection (no manual
  thresholding required). Uses a deterministic causal AI engine over the
  Smartscape topology graph (not just statistical correlation) to pinpoint the
  single root-cause entity behind a problem, and factors in custom events
  (e.g., deployments) as likely triggers.
- **Events API**: lets external systems (e.g., CI/CD pipelines) push custom
  events (deployments, config changes, custom annotations) that Davis AI
  correlates with detected problems.
- **DQL (Dynatrace Query Language)**: query logs/metrics/events/traces.
- **Dashboards & Notebooks**: visualization layer for metrics/logs/DQL results.


## Comparable / Competing Products

- **Datadog** – Unified metrics/logs/traces/RUM platform with a large
  integration marketplace; more manual dashboarding/alerting vs. Dynatrace's
  auto-baselining.
- **New Relic** – APM/observability platform with usage-based (data ingest)
  pricing and a broad agent ecosystem.
- **Splunk Observability Cloud (SignalFx)** – Strong in high-cardinality
  real-time metrics and tight integration with Splunk's log platform.
- **Grafana Cloud (Grafana + Prometheus/Loki/Tempo)** – OSS-first stack
  (metrics/logs/traces) you assemble and host/manage yourself or via Grafana
  Labs' managed offering; most flexible/cheapest but least "automatic."
- **Elastic Observability (ELK-based)** – Built on Elasticsearch; strong for
  log-centric observability, APM add-on.
- **AWS CloudWatch / Azure Monitor / GCP Cloud Monitoring** – Native
  cloud-provider monitoring; cheapest if you're single-cloud, but weaker
  cross-stack correlation and AI-driven RCA than Dynatrace.
- **AppDynamics (Cisco)** – Similar APM-first positioning to Dynatrace,
  strong business-transaction tracing.

## Dynatrace Events API v2 

Ingest a custom event (e.g., to mark a deployment) via the Events API v2:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Required environment/config
DT_URL="https://<your-environment-id>.live.dynatrace.com"   # or Managed cluster URL
DT_TOKEN="dt0c01.XXXXXXXXXXXXXXXXXXXXXXXX"                   # token with events.ingest scope

curl -s -X POST "${DT_URL%/}/api/v2/events/ingest" \
  -H "Authorization: Api-Token ${DT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "eventType": "CUSTOM_DEPLOYMENT",
    "title": "my-service-deployment",
    "properties": {
      "repo_name": "my-repo",
      "env": "prod",
      "version": "1.2.3",
      "triggered_by": "github-actions"
    },
    "entitySelector": "type(HOST),entityName(my-host-name)"
  }'
```

Notes:
- `eventType` can be `CUSTOM_DEPLOYMENT`, `CUSTOM_ANNOTATION`,
  `CUSTOM_CONFIGURATION`, `CUSTOM_INFO`, etc. — pick based on how you want
  Davis AI to treat/weight the event.
- `properties` keys must not contain hyphens for later DQL querying.
- `entitySelector` is optional; omit it to post an environment-wide event, or
  target it to specific hosts/services/process groups.
- Response contains `eventIngestResults[].status` — check for `"OK"` to
  confirm ingestion succeeded (same check the Python script performs).

## Creating a Dashboard

### Option A: Dynatrace UI (click-path)

1. In the Dynatrace web UI, go to **Dashboards** in the left nav.
2. Click **Create dashboard** → give it a name (e.g.,
   `digitalcore-devops-cicd`).
3. Click **Add tile** and choose a tile type:
   - **DQL tile** for querying events/logs/metrics directly (e.g.,
     `fetch dt.events.custom | filter eventType == "CUSTOM_DEPLOYMENT"`).
   - **Metric chart** tile for host/service/process metrics.
   - **Markdown** tile for static notes/links.
4. Configure the tile's query/metric, time range, and visualization
   (timeseries, single value, table, etc.).
5. Arrange tiles via drag-and-drop, resize as needed.
6. Click **Save**. Use **Share** to control access (private, specific
   users/groups, or environment-wide).
7. Optionally set the dashboard as the default landing page for a team.

### Option B: Dashboards-as-code

Dashboards are JSON documents that can be managed in version control and
deployed via API, so they are reproducible and reviewable like any other
infra config.

1. Build/export the JSON definition:
   - Create the dashboard once in the UI, then export it:
     **Dashboard settings (⋮) → Export to JSON**.
   - Or hand-author a JSON document matching the dashboard schema (tiles,
     layout, queries).
2. Store it in the repo (e.g., `docs/dashboards/cicd-dashboard.json`).
3. Deploy/update it via the Dynatrace Config API (classic) or the newer
   Dashboards API, generically:

```bash
curl -s -X POST "${DT_URL%/}/api/config/v1/dashboards" \
  -H "Authorization: Api-Token ${DT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d @docs/dashboards/cicd-dashboard.json
```

   Use `PUT /api/config/v1/dashboards/{id}` to update an existing dashboard
   instead of creating a duplicate.
4. For a more declarative/repeatable pipeline, consider the
   [Dynatrace Terraform provider](https://registry.terraform.io/providers/dynatrace-oss/dynatrace/latest/docs)
   (`dynatrace_dashboard` resource) so dashboard changes go through the same
   PR/review process as other Terraform-managed config in this repo (see
   [terraform/databricks](../terraform/databricks)).
5. Recommended: keep one JSON/Terraform file per dashboard under version
   control, and update it via PR whenever the CI/CD metrics schema in
   [scripts/metrics](../scripts/metrics) changes, so dashboard queries don't
   silently break.
