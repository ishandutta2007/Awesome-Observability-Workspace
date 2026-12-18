# Awesome-Observability-Workspace

# Top Observability Workspace Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Unified Telemetry Workspaces, AI-Assisted Investigation & Self-Hosted Observability Stacks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Workspaces**. These tools give engineers and AI agents a shared, connected view of telemetry—traces, metrics, logs, and the operational context around them (ownership, on-call, runbooks, past incidents)—so investigations start from context rather than from a blank query bar.

**Examples** include Dynatrace, Datadog, Grafana Cloud, Honeycomb, New Relic, Kibana, Splunk, Notion, Linear, Backstage, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the observability-workspace layer**, though the tools solve different problems. **Grafana Cloud's Knowledge Graph** is evolving into a platform capability that connects services, infrastructure, ownership, on-call, and past incidents—available to both engineers and AI agents . **SigNoz** provides an OpenTelemetry-native APM with traces, metrics, logs, and service maps in one self-hosted interface . **Huly** is a self-hosted team workspace combining project tracking, chat, and docs—an open-source Linear + Slack + Notion alternative . **Backstage** provides a software catalog graph with entities, relations, and ownership tracking . The gap versus SaaS is **managed AI-assisted investigation and cross-signal correlation**—Honeycomb's Canvas and MCP server , New Relic's SRE Agent , and Datadog's Watchdog alerts  are commercial capabilities that open-source tools approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace](https://www.dynatrace.com/)**  
  **Full-stack observability workspace** with **Grail data lakehouse**—analyze all data without predefined schemas, indexes, or storage management . **DQL (Dynatrace Query Language)** queries across traces, logs, business events, metrics, and Davis AI insights; **Notebooks** provide collaborative, reusable analysis resources shared across teams . **Logs Insights** in Infrastructure, Kubernetes, Cloud, Security Investigator, and Database apps—log distribution dashboards, search/filter without query language, one-click before/after log context . **Workflows** automate actions on monitoring data . **Best for**: enterprises wanting a unified data lakehouse with collaborative notebooks and AI-driven insights.

- **[Datadog](https://www.datadoghq.com/)**  
  **Internal Developer Platform (IDP)** with **Overview Pages** tailored per stakeholder—developers see action items, issues, and team service info in one place; SREs and engineering managers see reliability, service health, and Scorecard performance . **Developer Overview Page widgets**: Monitors/Incidents/SLOs from Datadog; GitHub pull requests; team services and Scorecard performance; issues and errors from Incidents and Error Tracking; **Watchdog alerts** . **Personalization filters**: Team, GitHub_Org, GitHub_Username—persisted when returning to "My Workspace" . **Best for**: teams already on Datadog wanting a personalized workspace that surfaces the most relevant signals per role.

- **[Grafana Cloud](https://grafana.com/)**  
  **Full-stack observability with Knowledge Graph**—a runtime context layer bringing system components, relationships, and health insights into one connected view . **Expanded coverage**: Frontend apps (GA), Synthetic checks (public preview), more Google Cloud/AWS/Azure resources (GA), Microsoft SQL Server databases (private preview) . **Richer context**: integration with Grafana Cloud Service Center brings service catalog, teams on call, and lessons from past incidents into the graph . **Shared context for engineers and AI agents**: built on open standards; Grafana Assistant or bring your own agent through gcx . **Best for**: teams wanting a connected view of their system that serves both human investigators and AI agents.

- **[Honeycomb](https://www.honeycomb.io/)**  
  **Observability platform built for engineers and AI agents**—rich production context and fast feedback loops for high-cardinality telemetry . **Canvas**: AI-assisted copilot for automated investigations—query in natural language, explore data interactively, collaborate in a shared workspace . **Honeycomb MCP**: access observability data directly from your IDE . **Team Agents**: proactive SRE work beyond incident response . **Unified data model**: logs, metrics, traces stored once with high-value relationships retained; purpose-built columnar store delivers sub-second query times . **OpenTelemetry**: 40+ programming languages supported . **SLOs**: specify what good looks like in business language; every SLO is debuggable . **Predictable costs**: pay by event volume . **Best for**: teams wanting high-cardinality investigation with AI-assisted workflows and a shared Canvas workspace.

- **[New Relic](https://newrelic.com/)**  
  **Agentic AIOps**—SRE Agent as an always-on teammate that cuts through noise, performs deep diagnostics, and automates the path to resolution . **Intelligent Workloads**: understand context across applications, database, and infrastructure components involved in critical digital journeys . **OpenTelemetry hybrid agents**: start writing new code using open standards while maintaining backward compatibility with existing New Relic dashboards and alerts . **MCP support**: acts as a central hub for agentic ecosystem—integrate any AI agent or tool . **Pipeline Control**: no-code telemetry traffic controller to manage data spend . **Federated Logs**: query logs directly at their source (e.g., Amazon S3) without re-ingestion . **Best for**: enterprises wanting agentic AIOps with OpenTelemetry compatibility and cost-control tooling.

- **[Kibana (Elastic)](https://www.elastic.co/kibana)**  
  **Visualization and exploration workspace for Elasticsearch**—Discover, Visualize, Dashboard, Timelion, Dev Tools, Management tabs . **Log exploration and search** for operational visibility. **Best for**: Elastic-centric organizations wanting log exploration and dashboards within the Elastic ecosystem.

- **[Splunk](https://www.splunk.com/)**  
  **Observability Cloud Playground**—pre-populated, fully data-stocked demo environment available immediately after login without setup or instrumentation code . **Infrastructure navigators** (hosts, containers, Kubernetes clusters), **APM service maps** (traces and service dependencies), **curated dashboards** with pre-built visualizations and detectors . **Secure, read-only role**—sandbox for learning, not production data . **Best for**: teams wanting to explore observability capabilities before connecting their own systems.

- **[Notion](https://www.notion.com/)**  
  **All-in-one workspace**—virtual home for organizing information and collaborating. **Sidebar and editor** architecture; expandable sidebar as navigation system; pages and databases nested infinitely . **Teamspaces** for paid plans; **Shared**, **Private**, and **Favorites** sections . **Best for**: teams wanting a flexible workspace for documentation and collaboration—not an observability platform itself.

- **[Linear](https://linear.app/)**  
  **Issue tracking and project planning workspace**—workspace is the container for all issues, teams, and concepts for a company . **Teams** are primary organizational units with their own workflow, triage, and planning cadence . **Best for**: software teams wanting streamlined issue tracking with a focused workspace.

- **[Backstage](https://backstage.io/)**  
  **Software Catalog graph**—entities, kinds, relations, specs, types, and annotations model your software ecosystem . **Use cases**: ownership tracking, inventory, search, lifecycle tracking, dependency mapping, API exposure . **GitOps approach recommended**—catalog-info YAML files managed by humans; catalog as caching mechanism via REST API . **Best for**: platform teams wanting a centralized software catalog with ownership and dependency visibility.

## Open-Source GitHub Projects

- **[Grafana (open source)](https://github.com/grafana/grafana)**  
  **Open-source visualization layer** (AGPLv3) for metrics, logs, and traces—connects to Prometheus/Mimir, Loki, Tempo, and dozens of other sources . **Self-hosted stack**: assemble components you need—Prometheus/Mimir for metrics, Loki for logs, Tempo for traces . **OpenTelemetry-native**: standard instrumentation keeps you portable across compatible backends . **Best for**: teams wanting dashboards and control over where observability data runs; you deploy and maintain each component.

- **[SigNoz](https://github.com/SigNoz/signoz)**  
  **OpenTelemetry-native APM** (MIT) with traces, metrics, logs, service maps, exceptions, dashboards, and alerts in **one integrated app** instead of a stack you assemble . **Standard OTel instrumentation**: portable across compatible backends . **Self-hosted or SigNoz Cloud**: usage-based pricing—$0.30/GB for logs/traces, $0.10 per million metric samples; $49/mo minimum (promo off $199 list) includes $49 usage . **Best for**: developers wanting OTel-native APM they can run on their own infrastructure with one interface.

- **[Huly](https://github.com/hcengineering/platform)**  
  **Open-source workspace** combining project tracking, team chat, and collaborative documents—often compared to **Linear, Slack, and Notion** . **Self-hosted stack**: CockroachDB, Redpanda (Kafka API), Elasticsearch 7.17, S3-compatible storage; a dozen cooperating services . **Use cases**: issue tracking with projects/sprints/boards, team chat with channels/threads/DMs, shared documents/wikis edited in real time . **License note**: CockroachDB is distributed under the CockroachDB Software License—production use requires a license key from Cockroach Labs (free tiers exist for some organizations) . **Best for**: teams wanting a self-hosted Linear + Slack + Notion alternative with project data inside their own infrastructure.

- **[Backstage (open source)](https://github.com/backstage/backstage)**  
  **Open-source software catalog framework** (Apache 2.0) with entities, kinds, relations, specs, types, and annotations . **Catalog graph**: nodes are entities, edges are relations—ownership, dependency mapping, API exposure . **Human-governed metadata**: catalog-info YAML files managed by teams; automation only for initial generation . **Best for**: platform teams wanting a centralized, extensible software catalog with ownership and dependency visibility.

### Additional Strong Open-Source Options

- **Prometheus** — CNCF-graduated metrics collection and alerting toolkit; pairs with Grafana for dashboards and with SigNoz/Tempo for unified observability.
- **Loki** — Log aggregation from Grafana Labs; label-indexed for cost-efficient retention.
- **Tempo** — Distributed tracing backend from Grafana Labs; stores traces in object storage.
- **Jaeger** — CNCF-graduated distributed tracing platform.

**Frameworks for building custom systems**: For an **OpenTelemetry-native APM in one integrated app**, **SigNoz** provides traces, metrics, logs, service maps, and alerts . For a **modular self-hosted stack with dashboards and control over data location**, **Grafana** with Prometheus/Mimir, Loki, and Tempo lets you assemble what you need . For a **self-hosted team workspace combining project tracking, chat, and docs**, **Huly** provides a Linear + Slack + Notion alternative . For a **software catalog with ownership and dependency mapping**, **Backstage** provides the catalog graph with human-governed YAML . **No open-source project matches Grafana Cloud's Knowledge Graph** with service catalog, on-call, and past incident context available to both engineers and AI agents , or **Honeycomb's Canvas** AI-assisted investigation workspace .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Observability workspaces vs. team workspaces are distinct**: Dynatrace, Datadog, Grafana Cloud, Honeycomb, New Relic, Kibana, and Splunk are **observability workspaces**—they surface telemetry, health, and investigation context . Notion, Linear, and Backstage are **team/catalog workspaces**—they organize documentation, issues, and software ownership . Huly combines project tracking, chat, and docs—a team workspace, not an observability platform . These solve different problems and are often used side by side.
- **Grafana Cloud's Knowledge Graph is evolving**: The runtime context layer connecting services, ownership, on-call, and past incidents is being expanded—Frontend apps GA, Synthetic checks public preview, SQL Server private preview . Verify feature availability against your stack.
- **Honeycomb's Canvas and MCP server are commercial capabilities**: AI-assisted investigation and IDE access to observability data are part of Honeycomb's platform—not available in open-source alternatives .
- **Huly requires CockroachDB license key for production**: The CockroachDB release used by huly-selfhost is distributed under the CockroachDB Software License; production use requires a license key from Cockroach Labs (free tiers exist for qualifying organizations) . Telemetry cannot be disabled without one .
- **Backstage is a catalog, not a real-time observability tool**: It excels at high-level overview of components and ownership, but "may not be the ideal solution for tracking dynamic relationships between components and services in real-time" . Use annotations and custom plugins for real-time views .

---

**Made for platform engineers, SREs, and developers evaluating observability workspace and team workspace infrastructure.**  
Let's be honest about the gap between open-source observability stacks and commercial AI-assisted investigation workspaces.
