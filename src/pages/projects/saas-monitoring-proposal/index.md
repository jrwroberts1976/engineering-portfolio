---
layout: '../../../layouts/ProposalLayout.astro'
title: 'SaaS Monitoring Project Proposal'
hosting: 'saas'
description: 'Vendor-hosted enterprise monitoring with Zabbix Cloud and Grafana Cloud, tailored business checks, incident management and operational assurance.'
---

*Technical and commercial reference · December 2026*

This is a proposed integration and engineering service around established vendor-hosted software subscriptions, not a proprietary SaaS platform or a claim of vendor partnership. The customer contracts with the SaaS vendors and retains ownership of its accounts, data and business processes. Validate coverage, regional availability, service terms and commercial arrangements during discovery.

## Architecture and AI integration

### SaaS service offerings

Unlike the self-managed cloud option, this design does not require customer-managed central monitoring VMs or a dedicated PostgreSQL deployment.

| Function | Recommended SaaS offering | Responsibility |
| --- | --- | --- |
| Infrastructure and application monitoring | [Zabbix Cloud](https://www.zabbix.com/cloud) | Vendor-hosted Zabbix server, frontend and internal database; configure agents, templates, triggers and alerts. |
| Dashboards and reporting | [Grafana Cloud](https://grafana.com/products/cloud/) | Vendor-hosted Grafana with the Zabbix data-source plugin; query the Zabbix API rather than its underlying database. |
| Service management (optional) | Jira Service Management Cloud and Confluence Cloud | Existing or separately licensed incident workflows, runbooks and wash-ups. |
| Engineering changes (optional) | GitHub Cloud or existing approved Git service | Reviewed configurations, scripts and changes; no requirement to migrate repositories. |
| AI-assisted investigation (optional) | Approved hosted AI API or existing customer AI service | Bounded, permission-aware investigation and draft recommendations, subject to human validation. |
| Integration orchestration (optional) | Approved managed workflow/serverless service or customer-side runner | Event correlation, durable state, retries and connectors where native webhooks are insufficient; additional consumption may apply. |

Alternative full-stack SaaS platforms, such as Datadog, Dynatrace or New Relic, may be evaluated separately if the customer wants a different monitoring product. These are not drop-in replacements for Zabbix templates, agents or pricing and are not included in this reference offering.

```text
Customer estate (on-premises / cloud / remote sites)
    | Zabbix agents, local proxies, APIs, bespoke checks
    | authenticated outbound TLS
    v
Zabbix Cloud (managed monitoring and history)
    | authorised HTTPS Zabbix API
    v
Grafana Cloud (managed dashboards)
    |
    +-- operations team / optional approved AI
    +-- Jira Cloud / Confluence Cloud / optional Git
```

### Hybrid connectivity and data governance

Deploy customer-side active agents and local proxies where necessary to reach private Proxmox APIs, SNMP, databases and internal application endpoints. Configure the vendor-provided endpoint and TLS settings, approved egress rules and access filters. Do not expose private infrastructure management interfaces to the internet. Grafana Cloud connects through the supported Zabbix plugin with a scoped API token over HTTPS; Private Data Source Connect is an option for supported private endpoints, subject to design validation. Disable direct database connection mode for Zabbix Cloud. Test API compatibility, dashboard performance, rate limits, alert delivery, permissions and token rotation.

Site proxies can buffer during WAN outages subject to configured capacity and retention; central alert evaluation may be delayed. Retain independent local critical alerts where required. Assess vendor regions, data processing terms, SSO/MFA and role support, log redaction, backup location, retention and AI data transfer. No unnecessary personal information, credentials or full AI prompts should leave the customer's environment.

### Zabbix agents: visibility inside the operating system

| Evidence | Proxmox API | Zabbix agent |
| --- | --- | --- |
| Availability and inventory | VM/container state, cluster and host inventory | OS availability, identity, configured inventory |
| CPU and memory | Hypervisor and guest utilisation | OS load, available memory, swap and selected process metrics |
| Storage and network | Infrastructure allocation and interface metrics | Filesystem capacity, inodes, disk I/O, interface counters and errors where supported |
| Service and application health | Guest running state, not application health | Configured service/process checks, plugins and application metrics |
| Diagnosis | Identifies affected infrastructure | Helps identify activity inside the OS; selected logs and application instrumentation add context |

Deploy supported Zabbix Agent or Agent 2 packages through approved provisioning and configuration management, including optional Git-managed Infrastructure as Code. Agents may also be installed on approved hypervisors and physical servers. Active checks connect to the vendor-provided Zabbix Cloud endpoint or site proxy using the documented port and TLS settings; passive checks are requested by an approved local proxy (normally TCP 10050). Use scoped firewall rules, TLS certificates or PSKs, least privilege and restricted custom checks. Arbitrary remote commands are not needed for routine monitoring.

Use controlled auto-registration and template assignment, map discovery and registration to stable guest identities, and monitor agent availability and data freshness. Optional proxies collect and buffer metrics near remote sites or segmented networks, subject to configured retention. Where agents are prohibited, use API-based monitoring and approved agentless checks, accepting reduced OS visibility.

### Native Zabbix log monitoring

The core solution includes targeted application and operating-system log monitoring using the existing Zabbix agents. This adds diagnostic evidence without introducing a separate log platform or database to administer.

| Native active-check item | Purpose |
| --- | --- |
| `log[]` / `logrt[]` | Collect selected matching messages from regular and rotating log files. |
| `log.count[]` / `logrt.count[]` | Count matching entries, such as repeated errors, without storing every matching message. |
| `eventlog[]` | Collect selected Windows Event Log entries, using supported event filters. |
| Triggers and dependencies | Alert on defined error patterns, critical messages or error-rate thresholds and associate them with the affected service. |

Agree the log sources, severity filters, access permissions and retention during discovery. Typical use cases include application exceptions, query timeouts, failed database connections, backup errors, service crashes and Proxmox operational errors. Linux journal-only services require an approved readable log export or suitable integration; an agent does not automatically collect every system journal or container log. Configure active checks, rotation handling, timestamps and bounded collection rates; test representative errors and monitor unsupported items and collection gaps.

Retain selected log entries in the vendor-managed Zabbix history, with counts available as numeric metrics. Grafana can show error-count trends alongside CPU, memory and service health; detailed collected messages remain accessible through authorised Zabbix history views and API queries. The proposed AI integration can retrieve a time-bounded set of relevant entries using the Zabbix API, correlate them with metric history and draft evidence-led diagnostic recommendations for engineers to validate. Preserve access controls, redact sensitive information at the source or through an approved collection process, and avoid collecting credentials, personal data or full AI prompts unnecessarily.

This is **selective operational log monitoring**, not comprehensive log aggregation, unrestricted full-text search or a security information and event management (SIEM) service. Only configured and retained evidence will be available for investigation. A separate log platform is not required for the core offering.

### Enterprise backend service monitoring

Proxmox is an infrastructure integration, not a prerequisite for the wider monitoring solution. Zabbix can monitor supported physical and virtual servers, network devices, applications and services wherever approved connectivity and monitoring interfaces are available.

| Service area | Example technologies | Example checks |
| --- | --- | --- |
| Databases | PostgreSQL, MySQL/MariaDB, SQL Server, Oracle | Availability, connections, query latency, replication lag, capacity |
| Web and application servers | Nginx, Apache, IIS, Tomcat, Java applications | HTTP response times, errors, service status, JVM resources where instrumented |
| Messaging and cache | RabbitMQ, Kafka, Redis | Queue backlog, consumer health, memory and throughput |
| Network and identity | DNS, LDAP, Active Directory, switches, load balancers | Resolution, directory availability, interface utilisation, backend health |
| Storage and backup | Ceph, NAS, pgBackRest, existing backup platforms | Capacity, latency, failed jobs, backup age and recovery readiness evidence |
| Containers and cloud | Docker, Kubernetes, AWS, Azure | Workload status, resource usage and approved provider metrics |
| Websites and APIs | Internal and external HTTP/HTTPS services | Availability, latency, expected response content and certificate expiry |

Use existing supported templates where suitable, with agents, HTTP/API checks, SNMP, database queries or other approved interfaces as appropriate. Exact coverage depends on product versions, permissions, instrumentation and customer requirements. Some services need additional configuration or custom integration; this is not a guarantee that every listed technology has an out-of-the-box check for every metric.

### Bespoke client checks and business process monitoring

Every organisation has critical applications, interfaces and scheduled processes that generic infrastructure checks cannot fully describe. We can design client-specific Zabbix checks to monitor whether an agreed business process is actually working, rather than simply whether the server is online.

| Bespoke check | Illustrative alert condition | Customer value |
| --- | --- | --- |
| Overnight batch processing | Expected completion marker not received by 06:00 | Identify missed processing before business opening |
| File transfer and data feeds | Expected file missing, stale or not processed within its SLA | Detect stalled customer or supplier interfaces |
| Database business rules | Approved read-only query reports unprocessed records older than an agreed threshold | Identify a business backlog despite healthy server metrics |
| Application API or synthetic transaction | Safe test request fails, exceeds latency target or returns unexpected content | Validate an end-to-end customer-facing function |
| Scheduled jobs and integrations | Last successful execution too old, error count exceeds threshold or heartbeat stops | Detect silent failures in automation and interfaces |
| Bespoke application health | Application-specific status endpoint or selected log event indicates failure | Monitor proprietary or internally developed software |
| Business reconciliation | Agreed record counts or control totals differ beyond tolerance | Highlight data processing discrepancies for investigation |
| Backup policy compliance | Latest successful backup is older than the agreed recovery point target | Identify backup coverage gaps; restore tests remain necessary |

Implementation can use restricted agent UserParameters, supported HTTP items and web scenarios, approved read-only database checks executed through customer-side agents/proxies, dependent items and authenticated trapper items. Zabbix Cloud does not permit installing server-side external scripts or accessing its internal database. Run required custom executables on customer-controlled agents or compatible self-managed proxies, not the SaaS server; validate each check during the pilot. Reuse templates, discovery and macros where practical. Custom code can be maintained in optional Git and deployed through the customer's approved change process.

For each bespoke check, agree the business owner, expected outcome, measurement interval, threshold, calendar or processing window, escalation route, recovery criteria and acceptance tests. Define missing or stale data separately from a confirmed healthy result. Use least-privilege credentials, timeouts, bounded query cost, non-destructive tests and minimal data collection; avoid transactions that create real orders, payments or other business side effects unless expressly approved in an isolated test process.

Grafana can present business-service dashboards, Zabbix can raise actionable alerts, and proposed AI assistance can correlate relevant check results with infrastructure metrics and selected logs. Where adopted, Jira and Confluence retain incident evidence, runbooks and follow-up actions. The aim is to connect technical health to business outcomes.

Agreed bespoke checks are included within the scoped implementation and monitoring optimisation engineering allowances. The number, complexity, data access and support responsibilities are agreed during discovery. Extensive custom development, specialist integrations and additional checks outside those allowances are separately quoted; the applicable SaaS proposal fees are set out below.

### AI design and guardrails

Proposed AI analysis is event-driven, not continuously running. An approved integration supplies bounded telemetry, relevant logs, request identifiers, permitted runbooks and historical incident evidence; it can suggest hypotheses, diagnostic checks, recovery options and draft reports. Metrics alone do not establish root cause, and individual AI queries require suitable application instrumentation.

Use permission-aware retrieval, minimised/redacted inputs, deduplication, timeouts, quotas, cost controls, audit records and a circuit breaker. Treat logs and retrieved content as untrusted. Engineers validate recommendations and authorise changes, and AI has no unrestricted production write access or independent incident closure authority. Ordinary monitoring and alerting must remain independent of AI availability. An approved external API or appropriately sized local model may be used; cloud integrations transmit only authorised data.


## Technical specification and database architecture

### SaaS capacity and customer-side components

Use the same illustrative enterprise workload of 50 hypervisors and 500 guests (or equivalent monitored entities). The SaaS subscriptions replace the central VM and database allocations; they do not eliminate collection infrastructure at customer sites.

| Component | Starting planning basis |
| --- | --- |
| Zabbix Cloud | 55,000 active items at a 60-second average interval = approximately 917 new values/second before logs, traps, discovery and bursts. Select a tier with measured headroom; confirm available history/trend storage. |
| Grafana Cloud | Size by monthly active dashboard users, query concurrency and the selected plan; benchmark the Zabbix API data source. |
| Self-managed site proxy (where needed) | Initially 2–4 vCPU, 4–8 GiB RAM, 50–100 GB disk per site, benchmark offline buffering and collection. |
| Agent / Agent 2 | Existing host CPU, initially allow 50–150 MiB RAM and 100–250 MB disk plus configured logs. |
| Optional customer-side integration runner | Initially 2–4 vCPU, 4–8 GiB RAM, 30–50 GB disk if a managed workflow is not appropriate. |

These are engineering allowances, not guaranteed capacities. Pilot representative workloads and measure peak NVPS, data volume and query latency. Zabbix Cloud charges by compute tier and storage; confirm current tier limits and selected retention in its calculator.

### Database and retention responsibilities

The SaaS vendors operate their internal data stores; there is no separate customer PostgreSQL server for Zabbix or Grafana. Zabbix Cloud does not permit direct database or SSH access. Grafana retrieves monitoring history through the supported API integration; detailed log entries remain in authorised Zabbix history. Review the SaaS global history/trend retention controls: per-item retention overrides and direct backend tuning are not assumed available. Agree supported retention, data export, backup/restore terms and capacity with the vendor. Optional custom integration state may require a separate approved managed data store; a site proxy uses its own supported local database.

### Compatibility and SaaS limitations

Server-side external scripts and custom server modules are not assumed available. Execute bespoke checks through local agents or approved proxies and use supported native/API integrations. Direct database queries against the SaaS backend are unavailable; database monitoring of customer workloads is a different function. Validate ODBC and SNMP requirements through customer-side collectors because the managed node has restrictions. Verify supported identity methods, notification delivery and reporting against the chosen subscription. If mandatory requirements cannot be met, offer the local or self-managed cloud deployment instead.

## From initial alert to incident wash-up

The customer retains incident command, severity and business impact decisions, change approval and business communications authority unless expressly delegated. Automated monitoring is continuous; human assistance follows the agreed service hours.

### Incident lifecycle and integrated tooling

| Stage | Monitoring and engineering contribution | Optional service management and engineering integration |
| --- | --- | --- |
| Detect | Zabbix identifies actionable events and links Grafana evidence. | Create/update Jira Service Management incident with event ID, affected service, severity and timestamps. |
| Triage | Review dependencies, impact, urgency and ownership. | Assign team, track acknowledgement/SLA and link Confluence service overview/runbook. |
| Investigate | Compare history, guest processes, application telemetry and related alerts; AI may draft hypotheses. | Record evidence in Jira; consult Confluence known errors and optional Git deployment history. |
| Escalate | Support technical escalation and draft stakeholder updates. | Use existing major incident process, communication approvals and escalation contacts. |
| Restore | Apply approved runbooks and controlled recovery options. | Link Jira change approvals; use approved Git/CI/CD rollback or corrective change where applicable. |
| Validate | Confirm metrics, dependent workloads and business-service health. | Record recovery evidence and service owner confirmation before incident closure. |
| Wash-up | Establish timeline, confirmed impact, cause or uncertainty, recovery and lessons learned. | Publish reviewed Confluence post-incident review; link Jira problem and improvement tasks. |
| Improve | Refine monitoring, thresholds, runbooks and prevention measures. | Assign action owners, due dates and acceptance criteria; review, test and deploy changes through optional Git. |

### Jira and Confluence integration

Jira Service Management can be the incident system of record; Jira tracks engineering work, problems and corrective actions; Confluence retains approved runbooks, service documentation and incident reviews. Use stable Zabbix event identifiers and correlation rules to avoid duplicate tickets. Recovery events update evidence rather than automatically closing incidents. Use approved APIs, encrypted transport, scoped service accounts, retry controls and auditable actions. Integrations depend on customer editions, licensing, data protection approval and agreed connector scope.

### Optional Git integration

Use existing GitHub, GitLab, Bitbucket or internal Git services to version monitoring templates, dashboard JSON, infrastructure configuration and automation. Record deployed commit/release identifiers in incidents, compare changes against known-good baselines, and link reviewed pull requests and deployment evidence to Jira and Confluence. Correlation does not prove a change caused an incident.

Protect branches, require peer review, tests and approved CI/CD changes, and keep secrets and sensitive incident logs outside repositories. AI may suggest patches and tests under review. Git is not a backup of VM disks, databases or live state; rollback may not undo data changes. Git is optional and the existing change process remains usable without it.

### Example: runaway AI query

This worked example demonstrates how the proposed monitoring and incident-management capabilities could operate together. The scenario and metrics below are hypothetical, not live evidence or a promised SLA.

| Time | Evidence and response |
| --- | --- |
| 10:00 | Zabbix detects sustained guest CPU at 98% and hypervisor CPU at 95%, above the example 90%/10-minute threshold. Other guests may be affected. |
| 10:03 | Grafana shows contention and the historical baseline. Jira incident INC-1042 is created or enriched and the service desk establishes impact and ownership. |
| 10:07 | Zabbix retrieves configured application log matches, such as repeated query-timeout warnings and a hypothetical failed timeout handler, alongside agent process metrics and request identifiers where available. AI suggests the timeout mechanism as a possible contributing cause; engineers verify it using application evidence, deployment history and runbooks. |
| 10:12 | An authorised operator cancels the request using approved guest/application controls. Resource limits or eligible workload migration are alternative recovery options where appropriate. Jira records actions and approvals. |
| 10:20 | Zabbix, Grafana and service checks validate recovery. The service owner confirms application operation. |
| Wash-up | Confluence records the timeline, impact, confirmed cause or evidence gaps, restoration and lessons learned. Jira assigns preventive actions for query timeouts, resource limits, alert tuning and runbook updates. |
| Improvement | An optional Git branch and reviewed pull request implement and test the corrective changes. Deploy through approved CI/CD, verify the effect using monitoring, and close the improvement task. |

### Incident wash-up deliverables

Provide a management-ready summary and technical record including severity and business impact; detection, acknowledgement and restoration times where recorded; timestamped event and decision chronology; confirmed cause or clearly labelled hypotheses and contributing factors; recovery actions, approvals and validation evidence; lessons learned and a linked action register with owners, deadlines and acceptance criteria. AI-generated drafts require engineer and incident manager review before publication.


## Operational support, resilience, patching and disaster recovery

### Optional high-availability clustering for 24/7 BAU coverage

SaaS vendors control their internal availability architecture. Select contractual service levels and recovery commitments appropriate to the customer's requirements; do not promise a customer-controlled Zabbix server cluster, multi-zone placement or zero downtime on a SaaS plan unless expressly documented and agreed by the vendor. We can design redundant site proxies and connectivity where supported and test collection, dashboard and notification recovery. Automated 24/7 monitoring is not 24/7 human engineering support.

**BAU availability is not disaster recovery.** Vendor availability and backups alone do not establish the customer's end-to-end recovery capability. Independent configuration exports, approved backup/restore options, tested recovery procedures, RTO/RPO and an exit plan are necessary. Site connectivity failure, SaaS outages, data corruption and account loss require distinct recovery scenarios.

### Core application upgrades and patch management

| Responsibility | SaaS vendor | Engineering support |
| --- | --- | --- |
| Central server OS and internal database | Vendor-managed | Review service notifications, escalate issues and validate service after maintenance. |
| Zabbix Cloud and Grafana Cloud upgrades | Vendor-managed release process | Assess compatibility, test templates, plugins, dashboards, APIs and alert delivery; coordinate available maintenance windows. |
| Customer agents, proxies and scripts | Not covered by central SaaS subscription | Agreed OS and software patching, controlled rollout, supported compatibility and rollback planning. |
| Customer workloads | Customer responsibility | Separately scoped patch readiness, coordination and execution support. |

The vendor determines central maintenance and upgrade mechanisms; major upgrades may interrupt service and we cannot guarantee zero downtime. Test after provider changes and maintain a supported version matrix. Use controlled rolling maintenance for eligible redundant customer-side components only.

### Disaster recovery testing

Exercise loss of site connectivity, collector failure, SaaS account/access recovery, vendor-supported restore into an approved isolated environment, dashboard/template rebuild from exports and recovery of integration state. Measure data gaps, alert delays and actual RTO/RPO. A vendor incident or regional outage requires escalation through its contracted support channels; we cannot directly restore vendor infrastructure. Test wider workload DR only under separately agreed scope.

### Operational assurance schedule

| Activity | Cadence |
| --- | --- |
| Automated monitoring and collector health | Continuous |
| Advisory and patch assessment | Weekly |
| Agreed collector patching, service health and cost review | Monthly |
| Release compatibility and scoped resilience tests | Quarterly |
| Configuration recovery and scoped DR exercise | At least annually, subject to agreement |

## Commercial proposal

### Indicative enterprise scope

The same illustrative 50-host / 500-guest scope and engineering fee baseline are retained for comparison. SaaS removes central server administration but the precise savings in engineering effort depend on bespoke monitoring, integration and service commitments; the discovery quotation may adjust the fee. Vendor subscriptions are separate and customer-owned.

| Engineering service | Indicative fee |
| --- | ---: |
| Discovery, SaaS selection, account and connectivity design, agents and proxies, templates, bespoke checks, dashboards, optional agreed AI/ITSM integration, acceptance and handover | £30,000 one-off |
| Agreed monitoring administration, collector lifecycle, dashboard and check improvements, incident assistance, resilience and recovery assurance, service reviews | £36,000 per year |
| First-year engineering total | £66,000 |
| Premium human 24/7 support | From £75,000 per year, subject to staffing and scope |

Standard: automated monitoring 24/7, business-hours human support, proposed four-business-hour critical response target. Premium: proposed one-hour critical response target and 24/7 human support where contractually agreed. These are engineering response targets, not vendor resolution or availability guarantees. The customer obtains vendor support entitlements separately.

### SaaS subscription costs and comparison

Zabbix advertises entry pricing from US$50/month, not a quote for the proposed enterprise workload. Its subscription depends on compute tier, storage and additional nodes/proxies. Grafana Cloud advertises a Pro platform fee of US$19/month plus applicable usage; visualization is metered by monthly active users, and additional products or plans can change costs. Confirm current prices, region, currency, retention and contract terms using the [Zabbix Cloud calculator](https://www.zabbix.com/cloud) and [Grafana Cloud pricing](https://grafana.com/pricing/). Optional ITSM, AI, workflow hosting and vendor support are additional. Do not add the two entry prices together as an enterprise estimate.

| Illustrative combined SaaS subscription budget (not vendor quotes) | First-year total incl. standard engineering | Subsequent year incl. standard maintenance |
| ---: | ---: | ---: |
| £500/month | £72,000 | £42,000 |
| £1,000/month | £78,000 | £48,000 |
| £2,000/month | £90,000 | £60,000 |

All figures exclude VAT, customer-side infrastructure, optional AI/ITSM and other charges not included in the assumed budget, and separately scoped engineering. Obtain supplier quotes using measured workload and user counts before commitment.

| Deployment choice | Central platform operations | Primary commercial trade-off |
| --- | --- | --- |
| [Local hosting](/projects/monitoring-proposal/) | Customer/engineering team maintains servers and database | Hardware capacity and control; no mandatory core community software subscription |
| [Self-managed cloud](/projects/cloud-monitoring-proposal/) | Customer cloud account; managed database optional | Cloud consumption and engineering control |
| SaaS (this proposal) | Vendors operate central applications and internal databases | Subscription charges, less infrastructure maintenance, managed-service limitations |

## Governance, risk and delivery

Confirm supplier SLA, maintenance policy, support escalation, data processing and retention terms, data residency, account ownership and exit/export arrangements. Maintain customer-owned, access-controlled configuration backups, API credentials, operational runbooks and documented bespoke checks. SaaS does not remove customer responsibility for monitoring configuration, application security or service decisions. Pilot the end-to-end solution before acceptance: validate collector compatibility, log/check coverage, API query performance, notification delivery, integration failures, recovery and actual subscription consumption. Establish success measures for detection, acknowledgement, restoration, availability and actionable alert quality.

### Technical references

- [Zabbix Cloud offering and calculator](https://www.zabbix.com/cloud), [Cloud limitations](https://www.zabbix.com/documentation/current/en/cloud/key_differences), [Cloud FAQ](https://cloud.zabbix.com/site/documentation).
- [Grafana Zabbix plugin configuration](https://grafana.com/docs/plugins/alexanderzobnin-zabbix-app/latest/configure/), [private data source connectivity](https://grafana.com/docs/grafana-cloud/observe-and-act/connect-externally-hosted/private-data-source-connect/), [pricing](https://grafana.com/pricing/), [monthly active users](https://grafana.com/docs/grafana-cloud/platform/pricing-and-usage/users/).
