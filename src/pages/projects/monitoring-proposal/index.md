---
layout: '../../../layouts/ProposalLayout.astro'
title: 'Monitoring Project Proposal'
description: 'Enterprise infrastructure, application and business-service monitoring, incident management and operational assurance with Zabbix, Grafana and optional AI-assisted operations.'
---

*Technical and commercial reference · December 2026*

The following sections provide the design assumptions and delivery detail behind the customer overview. This is an illustrative proposal, not a binding quotation. The design builds on practical homelab engineering; enterprise sizing, HA and AI integrations require validation before production commitments.

## Architecture and AI integration

### Core platform

The core solution runs on the customer's infrastructure, preferably in an independent management failure domain. Where Proxmox VE is deployed, it provides the virtualisation infrastructure API; Zabbix collects, processes and alerts on telemetry; Grafana presents operational dashboards using the Zabbix data source; PostgreSQL retains monitoring data and application configuration. Existing customer identity, network and notification services are integrated where agreed.

| Technology | Responsibility |
| --- | --- |
| Proxmox VE | Read-only REST API discovery of clusters, hypervisors, QEMU guests and LXC containers; resource, storage, availability and cluster metrics where exposed. |
| Zabbix | Data collection, targeted log monitoring, templates, thresholds, dependencies, event correlation, escalation, history and availability monitoring. |
| Zabbix agents | Deeper OS and selected application visibility, including configured file and Windows Event Log checks, on approved Linux/Windows systems. |
| Grafana | Service dashboards, operational trends, capacity planning and management reporting. |
| PostgreSQL | Durable monitoring data and separate application configuration databases. |
| Optional integration service | Incident mapping, deduplication, retries, workflow state and approved AI/ITSM API calls. |

Use dedicated least-privilege Proxmox API tokens and encrypted transport. Monitoring identities are read-only with respect to production infrastructure; any approved automation uses a separate restricted identity. Validate backup, network and additional storage checks against the customer's configuration.

### Zabbix agents: visibility inside the operating system

| Evidence | Proxmox API | Zabbix agent |
| --- | --- | --- |
| Availability and inventory | VM/container state, cluster and host inventory | OS availability, identity, configured inventory |
| CPU and memory | Hypervisor and guest utilisation | OS load, available memory, swap and selected process metrics |
| Storage and network | Infrastructure allocation and interface metrics | Filesystem capacity, inodes, disk I/O, interface counters and errors where supported |
| Service and application health | Guest running state, not application health | Configured service/process checks, plugins and application metrics |
| Diagnosis | Identifies affected infrastructure | Helps identify activity inside the OS; selected logs and application instrumentation add context |

Deploy supported Zabbix Agent or Agent 2 packages through approved provisioning and configuration management, including optional Git-managed Infrastructure as Code. Agents may also be installed on approved hypervisors and physical servers. Active checks connect to the server/proxy (normally TCP 10051); passive checks are requested by the server/proxy (normally TCP 10050). Use scoped firewall rules, TLS certificates or PSKs, least privilege and restricted custom checks. Arbitrary remote commands are not needed for routine monitoring.

Use controlled auto-registration and template assignment, map discovery and registration to stable guest identities, and monitor agent availability and data freshness. Optional proxies collect and buffer metrics near remote sites or segmented networks, subject to configured retention. Where agents are prohibited, use API-based monitoring and approved agentless checks, accepting reduced OS visibility.

### Native Zabbix log monitoring

The core solution includes targeted application and operating-system log monitoring using the existing Zabbix agents. This adds diagnostic evidence without introducing a separate log platform, additional database service or mandatory software licence fee.

| Native active-check item | Purpose |
| --- | --- |
| `log[]` / `logrt[]` | Collect selected matching messages from regular and rotating log files. |
| `log.count[]` / `logrt.count[]` | Count matching entries, such as repeated errors, without storing every matching message. |
| `eventlog[]` | Collect selected Windows Event Log entries, using supported event filters. |
| Triggers and dependencies | Alert on defined error patterns, critical messages or error-rate thresholds and associate them with the affected service. |

Agree the log sources, severity filters, access permissions and retention during discovery. Typical use cases include application exceptions, query timeouts, failed database connections, backup errors, service crashes and Proxmox operational errors. Linux journal-only services require an approved readable log export or suitable integration; an agent does not automatically collect every system journal or container log. Configure active checks, rotation handling, timestamps and bounded collection rates; test representative errors and monitor unsupported items and collection gaps.

Store selected log entries in the existing Zabbix PostgreSQL history, with counts available as numeric metrics. Grafana can show error-count trends alongside CPU, memory and service health; detailed collected messages remain accessible through authorised Zabbix history views and API queries. The proposed AI integration can retrieve a time-bounded set of relevant entries using the Zabbix API, correlate them with metric history and draft evidence-led diagnostic recommendations for engineers to validate. Preserve access controls, redact sensitive information at the source or through an approved collection process, and avoid collecting credentials, personal data or full AI prompts unnecessarily.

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

Implementation can use Zabbix agent UserParameters with restricted scripts, native HTTP agent items and web scenarios, approved read-only database queries, dependent items with JSON preprocessing, or trapper items for applications that publish their own health metrics. Reuse templates, discovery and macros where practical. Custom code can be maintained in optional Git and deployed through the customer's approved change process.

For each bespoke check, agree the business owner, expected outcome, measurement interval, threshold, calendar or processing window, escalation route, recovery criteria and acceptance tests. Define missing or stale data separately from a confirmed healthy result. Use least-privilege credentials, timeouts, bounded query cost, non-destructive tests and minimal data collection; avoid transactions that create real orders, payments or other business side effects unless expressly approved in an isolated test process.

Grafana can present business-service dashboards, Zabbix can raise actionable alerts, and proposed AI assistance can correlate relevant check results with infrastructure metrics and selected logs. Where adopted, Jira and Confluence retain incident evidence, runbooks and follow-up actions. The aim is to connect technical health to business outcomes.

Agreed bespoke checks are included within the scoped implementation and monitoring optimisation engineering allowances. The number, complexity, data access and support responsibilities are agreed during discovery. Extensive custom development, specialist integrations and additional checks outside those allowances are separately quoted; the illustrative commercial totals are unchanged.

### AI design and guardrails

Proposed AI analysis is event-driven, not continuously running. An approved integration supplies bounded telemetry, relevant logs, request identifiers, permitted runbooks and historical incident evidence; it can suggest hypotheses, diagnostic checks, recovery options and draft reports. Metrics alone do not establish root cause, and individual AI queries require suitable application instrumentation.

Use permission-aware retrieval, minimised/redacted inputs, deduplication, timeouts, quotas, cost controls, audit records and a circuit breaker. Treat logs and retrieved content as untrusted. Engineers validate recommendations and authorise changes, and AI has no unrestricted production write access or independent incident closure authority. Ordinary monitoring and alerting must remain independent of AI availability. An approved external API or appropriately sized local model may be used; cloud integrations transmit only authorised data.

## Technical specification and database architecture

### Component sizing

Initial engineering allowances for up to 50 hypervisors and 500 guests, not vendor minimums or guaranteed capacity. Benchmark active item count, collection frequency, dashboard concurrency, log volume, retention, storage latency and growth before acceptance.

| Component | vCPU | RAM | Usable local storage |
| --- | ---: | ---: | --- |
| Proxmox VE | Existing | Existing | Existing |
| Zabbix server | 8 | 16 GiB | 60–100 GB SSD |
| Zabbix web frontend (web server/PHP) | 2 | 4 GiB | 30 GB SSD |
| PostgreSQL | 8–16 | 32–64 GiB | 500 GB–1 TB fast SSD/NVMe |
| Grafana | 4 | 8 GiB | 30–50 GB SSD |
| Optional integration service | 2–4 | 4–8 GiB | 30–50 GB SSD |
| Optional proxy (per site) | 2–4 | 4–8 GiB | 50–100 GB initially |
| Zabbix agent (per existing guest) | Shared guest CPU | Allow 50–150 MiB | Allow 100–250 MB plus configured logs |
| Optional local AI model | Model-dependent | Model-dependent | Assess CPU/GPU/VRAM, context and concurrency separately |
| Optional Jira, Confluence, Git and CI/CD | Existing customer services | Existing | Existing |

The central deployment including the integration service allocates **24–34 vCPU, 64–100 GiB RAM and approximately 650 GB–1.23 TB usable primary SSD/NVMe**. Without it, allow 22–30 vCPU and 60–92 GiB RAM. These are virtual allocations, not dedicated physical cores. Agent allowances are estimates, not guaranteed overhead. Backups, proxies, HA replicas, local AI and additional overhead need separate capacity; do not allow monitoring or AI to starve critical workloads.

### Recommended database design

Deploy supported PostgreSQL on a dedicated VM or an existing enterprise database service with suitable isolation, performance, backup and availability.

| Database | Purpose | Requirement |
| --- | --- | --- |
| zabbix | Configuration, inventory, history, trends, events and triggers | Required |
| grafana | Dashboards, users, data sources and configuration | Recommended for enterprise; shared external DB for Grafana HA |
| monitoring_integration | Event-to-ticket mappings, deduplication, retries and workflow audit | Only for a custom stateful integration |
| proxy_site | Local proxy configuration and buffered metrics | Separate supported SQLite or PostgreSQL DB per proxy if used |

Use separate logical databases and least-privilege application accounts. Grafana reads monitoring metrics through the Zabbix data source/API; it does not duplicate metric history in its own database. Any direct database query integration needs a restricted read-only identity and load testing. Existing Jira, Confluence and Git retain their own data; no additional database is needed for them within the monitoring platform. A vector database is unnecessary for the initial AI design.

Consider a supported TimescaleDB extension if benchmarking justifies partitioning, compression and retention management. Maintain a supported PostgreSQL/TimescaleDB/Zabbix version matrix.

### Database sizing example

| Planning variable | Illustrative assumption |
| --- | ---: |
| Monitored entities / active items | 550 / 55,000 |
| Mean polling interval | 60 seconds |
| New values per second | 917 |
| Detailed history / numeric trend retention | 30 / 365 days |
| Numeric history at 90 bytes/value | 214 GB |
| Hourly numeric trends at 90 bytes/row | 43 GB |
| Initial database volume | 500 GB–1 TB usable |

Calculation: 55,000 ÷ 60 × 86,400 × 30 × 90 bytes for history; 55,000 × 24 × 365 × 90 bytes for trends. This simplified uncompressed numeric example excludes variable row sizes, text/log volumes, indexes, events, WAL, maintenance space, replicas and backups. Benchmark actual storage growth separately for selected log history. For example, 500 guests retaining 100 matching entries per day at an assumed 500 bytes per entry for 30 days would add approximately 750 MB of raw record data before database/index overhead; actual message lengths, event bursts, retention and write rates must be measured. Use error-count items where individual messages are not needed. The 500 GB–1 TB allocation remains an initial estimate, not a guarantee.

### Supporting infrastructure and recovery

Use supported Linux, DNS, time synchronisation, TLS and approved reverse proxies/load balancers. Protect the management plane from failures in the monitored estate. Use PostgreSQL-aware backups (for example pgBackRest, full/incremental backups and WAL archiving), independent backup storage and tested point-in-time recovery. Include service configuration and database metadata. Monitor database latency, capacity, connections, replication lag, Zabbix queues, proxy buffers and integration health. Optional clustering is described in the operational support section.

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

The annual service covers the agreed monitoring platform and its supporting components. We can also provide separately scoped coordination and execution support for the wider Proxmox and guest estate. All potentially disruptive work requires agreed risk assessment, test scripts, maintenance approval, stop criteria, recovery plans and named owners.

### Optional high-availability clustering for 24/7 BAU coverage

Local HA is designed to maintain monitoring and dashboards through routine maintenance and recoverable single-component failures, with **zero planned service downtime during supported rolling OS patching** as a tested design objective, not an unconditional guarantee.

| Component | Proposed HA design |
| --- | --- |
| Proxmox | Distribute redundant VMs across physical failure domains; anti-affinity, quorum, fencing and reserved failover capacity. |
| Zabbix | Native active/standby HA nodes sharing a highly available database. |
| Web frontend and Grafana | Multiple instances behind redundant health-checked load balancers; shared Grafana PostgreSQL database and consistent configuration. |
| PostgreSQL | Primary/standby replication, controlled failover, appropriate independent quorum placement. |
| Agents/proxies | Supported HA endpoints and buffering where appropriate; verify collection continuity. |
| Optional integrations | Redundant workers, durable state, idempotent retries and duplicate prevention. |

Every surviving component must sustain the required workload. Test Grafana alerting HA and deduplication separately where used.

#### Rolling patching with a zero planned downtime objective

Confirm health, quorum, replication, capacity and recoverable backups. Drain, patch, reboot and rejoin one frontend/Grafana node at a time. Patch the Zabbix standby, validate and perform controlled handover before maintaining the other node. Patch the database standby, verify replication and perform approved switchover before patching the former primary. Evacuate eligible Proxmox workloads and maintain one host at a time where in scope. Monitor availability, data freshness, trigger processing, dashboards and notifications throughout; abort if agreed tolerances are breached.

Zabbix handover and database promotion may briefly interrupt processing or connections. Buffering and retries can mitigate gaps but do not guarantee continuous alert evaluation. Agree and test maximum tolerable alert delays and data gaps.

#### BAU high availability is not disaster recovery

| Event | Local HA coverage |
| --- | --- |
| Planned rolling OS patching and individual node reboot | Designed to maintain service |
| Eligible single host, application, DB or load-balancer failure | Designed for local failover, subject to healthy quorum and dependencies |
| Site outage or loss of shared power, network or storage | Not covered by local HA alone |
| Corruption, accidental deletion or destructive cyber incident | Not covered by replication alone |
| Multiple failures beyond design tolerance | Not guaranteed |

**HA is for BAU continuity, not DR.** Independent failure domains, recoverable backups, tested restoration procedures and agreed RTO/RPO are required for disaster recovery. HA replicas and implementation are separately sized and priced; automated 24/7 monitoring does not include 24/7 human engineering support.

### Resilience testing

| Exercise | Evidence and acceptance |
| --- | --- |
| Proxmox host and cluster | Approved failover, quorum/fencing, workload recovery, surviving capacity and application health. |
| Network and storage | Approved redundant path and dependency tests; connectivity, latency and failover behaviour. |
| Monitoring platform | Zabbix failover, PostgreSQL recovery, Grafana availability, proxy buffers and alert delivery; measured gaps and recovery times. |
| Application resilience | Service-owner validation and agreed transaction or health checks. |

Use representative non-production or tabletop exercises where production risk is unacceptable.

### Operating system patching and lifecycle management

Assess OS versions, outstanding security updates, reboots and end-of-support using approved inventory tooling; Zabbix reports configured patch metrics but is not a patch engine. Prioritise exposure, check dependencies, backups, capacity and recovery, test on staging/pilot groups, approve changes, execute with supported package tools or optional Ansible, validate service health and report compliance, failures and exceptions. For wider Proxmox maintenance, use supported procedures, workload evacuation and quorum safeguards.

### Core application upgrades and patch management

| Component | Application maintenance |
| --- | --- |
| Zabbix server/frontend | Security releases, upgrade path, schema, templates, triggers, discovery, actions and notification tests. |
| Agents/proxies | Supported compatibility matrix, staged rollout, buffered data and collection checks. |
| Grafana and plugins | Supported releases, dashboards, Zabbix plugin, alerting and authentication regression tests. |
| PostgreSQL/TimescaleDB | Minor patches, planned major migrations, extension compatibility, replication, retention and recoverability. |
| Supporting software | Web server/PHP, reverse proxy, load balancers, failover and backup tooling, approved dependencies. |
| AI/ITSM integration | Connector code, runtimes, API/model compatibility, retries and approval controls. |

Maintain supported stable or LTS versions where appropriate, review advisories and end-of-support, and avoid unattended major upgrades. Use one controlled process for OS and application changes: assess compatibility and urgency; prepare recoverable backups, baseline and rollback plan; rehearse in staging; approve and deploy in vendor-supported sequence; validate metrics, triggers, notifications, dashboards, databases and integrations; document outcomes. Use Jira change records, Confluence runbooks and optional Git version history.

**Zero planned OS patching downtime does not imply zero application upgrade downtime.** Zabbix major upgrades may require all HA nodes stopped for schema migration. Grafana rolling upgrades depend on release, plugin and schema compatibility. PostgreSQL minor patches can use supported HA procedures; major versions require a planned migration such as pg_upgrade or an engineered cutover. Schema changes may require database restore or forward recovery rather than reinstalling old packages. Arrange maintenance windows and temporary monitoring when needed; proxy buffering does not ensure continuous alert evaluation.

### Disaster recovery testing

| Recovery scenario | Proposed exercise |
| --- | --- |
| Loss of monitoring server | Rebuild/restore Zabbix and Grafana, reconnect agents and verify collection and notifications. |
| PostgreSQL loss | Restore independent backup, replay WAL where configured and verify application consistency. |
| Guest loss | Restore a VM/container backup in isolation and validate service operation. |
| Hypervisor loss | Exercise scoped workload recovery and confirm surviving capacity. |
| Site disaster | Scoped recovery exercise or tabletop against the customer's DR architecture. |

Agree and measure recovery time objectives (RTO) and recovery point objectives (RPO); successful backup jobs do not prove recoverability. Validate actual restored data, DNS, network, credentials, storage and application dependencies. Isolate test restores to avoid duplicate identities or unintended production effects. Snapshots alone are not a substitute for independent backups.

### Operational assurance schedule

| Activity | Suggested cadence |
| --- | --- |
| Monitoring and configured backup health checks | Continuous or per agreed schedule |
| Patch assessment and advisory/exception review | Weekly |
| Planned OS and compatible application patching | Monthly, subject to approval |
| Health, capacity and service improvement review | Monthly |
| Core application version and upgrade roadmap | Quarterly |
| Scoped resilience/component recovery exercise | Quarterly, agreed schedule |
| Monitoring-platform restore/DR exercise | At least annually, subject to recovery objectives |
| Wider estate DR and major upgrades | Separately planned with customer owners |

Reports include patch coverage, reboot exceptions, test outcomes, measured recovery objectives, outstanding risks and action owners. Proposed AI may summarise evidence and draft reports; engineers approve results. The £36,000 annual standard agreement covers agreed monitoring-platform OS and application maintenance, compatible releases, scoped resilience and DR exercises within engineering allowances. Wider estate execution, complex migrations, additional integrations and out-of-hours work are separately assessed and quoted where outside scope.

## Commercial proposal

### Indicative enterprise scope

The itemised fees below support the illustrative 50-host / 500-guest planning scope. The optional HA cluster and wider DR implementation are separately scoped. AI implementation and maintenance allowances cover the agreed pilot/integration scope, not an unlimited AI service. Agreed targeted Zabbix log checks, backend service templates and scoped bespoke client checks are included within implementation and monitoring optimisation allowances; additional log sources, volumes or specialist retention requirements are subject to discovery.

### Initial implementation

| Deliverable | One-off fee |
| --- | ---: |
| Infrastructure discovery and consultancy | £3,000 |
| Enterprise architecture and design | £4,000 |
| Zabbix deployment, configuration and agreed service, log and bespoke checks | £4,000 |
| Grafana dashboards and reporting | £4,000 |
| Proxmox API integration | £3,000 |
| AI integration and incident analysis | £5,000 |
| Availability and recovery design / baseline recovery planning | £3,000 |
| Testing and operational acceptance | £2,000 |
| Documentation and knowledge transfer | £2,000 |
| **Total** | **£30,000** |

### Annual maintenance

| Service | Annual fee |
| --- | ---: |
| Platform maintenance and administration | £6,000 |
| Monitoring-platform OS and core application patching and lifecycle management | £4,000 |
| Dashboard development and enhancement | £4,000 |
| Monitoring and alerting optimisation | £4,000 |
| AI integration maintenance | £5,000 |
| Technical support and incident investigation | £8,000 |
| Scoped monitoring-platform resilience and disaster recovery testing | £3,000 |
| Service reviews and reporting | £2,000 |
| **Total** | **£36,000** |

### Contract value

| Period | Standard service |
| --- | ---: |
| First year | £66,000 |
| Subsequent year | £36,000 |
| Three years | £138,000 |
| Five years | £210,000 |

Indicative totals assume unchanged scope and pricing; no inflation adjustment is included.

### Support options

| Service | Standard | Premium |
| --- | --- | --- |
| Automated monitoring | 24/7 | 24/7 |
| BAU high-availability clustering | Optional, separately scoped | Optional, separately scoped |
| Human technical support | Business hours | 24/7 proposed |
| Critical incident response target | 4 business hours | 1 hour proposed |
| Operational reviews | Monthly | Weekly |
| Annual fee | £36,000 | From £75,000 |

Response targets are not resolution guarantees. Premium coverage requires a suitably staffed support organisation or delivery partner. Support hours, allowances, exclusions, escalation and service levels must be contractually agreed.

### Local hosting and total cost of ownership

No dedicated cloud hosting is required. Zabbix, Grafana OSS and PostgreSQL have no mandatory per-device monitoring software fee. Proxmox VE is assumed to be already deployed; optional vendor support and subscription costs are separate.

Illustrative incremental budget assumptions, not capacity-tested sizing. These power figures apply only to a scenario with sufficient spare existing infrastructure; the technical specification identifies a larger enterprise resource allocation, and dedicated servers, HA replicas or local AI may materially increase power and hardware costs:

| Incremental cost | Annual planning allowance |
| --- | ---: |
| Existing compute, storage and network capacity | £0 cash outlay if spare capacity exists |
| Incremental power (40–100 W at £0.25/kWh) | £88–£219 |
| External AI API, if used (budget £50–£200/month) | £600–£2,400 |
| Additional hardware, backup capacity, vendor subscriptions | Customer-specific |
| Local LLM compute, if required | Customer-specific |

Illustrative incremental power plus external AI budget: £688–£2,619 per year, assuming existing spare infrastructure capacity. These are scenario assumptions, not supplier quotes. Include internal resource allocation, cooling, storage, redundancy and platform support in full TCO. A local model may remove API fees but introduces compute and maintenance costs.

All commercial fees exclude VAT, hardware, customer hosting, AI consumption, vendor subscriptions and out-of-scope development. Pricing is subject to discovery and a mutually agreed statement of work.


## Governance, risk and delivery

### Open-source software risks

Open source removes mandatory software licence fees for the selected community editions, not the need for professional maintenance, lifecycle management and support.

| Risk | Mitigation |
| --- | --- |
| Lack of guaranteed community support | Contract operational support; consider official vendor subscriptions |
| Vulnerabilities and delayed patching | Track advisories, test updates, define patch targets |
| Upgrade incompatibility | Maintain supported version matrix, staging and rollback procedures |
| Project longevity or upstream changes | Monitor roadmaps; document migration and exit options |
| Licensing compliance | Review actual component and plugin licences; obtain legal review for modifications, distribution or hosted offerings |
| Internal expertise and key-person dependency | Version-controlled configuration, runbooks, cross-training and handover |
| Local hosting and shared failure domains | Independent management plane, tested backup/restore and agreed recovery targets |
| AI hallucination or erroneous remediation | Evidence-based review, least privilege, human approval and auditable actions |
| Operational data confidentiality | Minimise and redact data; approve provider and retention terms; use local processing where appropriate |
| Hidden costs and scaling | Capacity testing, retention policies, staffing model and TCO review |

### Implementation approach

| Phase | Deliverable / acceptance |
| --- | --- |
| 1. Discovery | Inventory, monitoring objectives, data classification, scope and SLA agreement |
| 2. Architecture | Capacity model, failure domains, backup and recovery design |
| 3. Deployment | Zabbix, Grafana, Proxmox API integration and approved agent rollout; version-controlled configuration where adopted |
| 4. Observability | Dashboards, alert thresholds, escalation, discovery and notification tests |
| 5. AI pilot | Read-only incident investigation, runaway workload test and cost controls; approval-gated actions only after validation |
| 6. Acceptance | Load test, failure/recovery test, access review, handover and agreed operational baseline |
| 7. Ongoing service | Maintenance, OS patching, scoped resilience and DR testing, incident support, monthly reviews and improvement backlog |

### Success measures

Agree baseline and targets for monitoring coverage, time to detect, time to acknowledge, time to restore, alert noise, monitoring platform availability and backup recovery. Validate AI recommendations for accuracy and operator usefulness before wider adoption. No improvement percentages or production SLA are guaranteed until measured and agreed.

### Responsibilities

The customer supplies local infrastructure, connectivity, access approvals and operational ownership for its workloads. The delivery provider implements and maintains the agreed monitoring platform, documentation and integration scope. Incident resolution ownership, change authority and escalation boundaries are defined in the statement of work.


### Technical references

- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/) and [Zabbix Proxmox integration](https://www.zabbix.com/integrations/proxmox), [Zabbix integrations catalogue](https://www.zabbix.com/integrations) and [Zabbix documentation](https://www.zabbix.com/documentation/current/en/manual).
- [Zabbix requirements](https://www.zabbix.com/documentation/current/en/manual/installation/requirements), [native log monitoring](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/zabbix_agent/log_items), [history API](https://www.zabbix.com/documentation/current/en/manual/api/reference/history/get), [history and trends](https://www.zabbix.com/documentation/current/en/manual/config/items/history_and_trends), [proxies](https://www.zabbix.com/documentation/current/en/manual/concepts/proxy), [TimescaleDB](https://www.zabbix.com/documentation/current/en/manual/appendix/install/timescaledb), [HA](https://www.zabbix.com/documentation/current/en/manual/concepts/server/ha) and [upgrades](https://www.zabbix.com/documentation/current/en/manual/installation/upgrade).
- [Grafana requirements](https://grafana.com/docs/grafana/latest/setup-grafana/installation/), [Zabbix data source](https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/), [HA](https://grafana.com/docs/grafana/latest/setup-grafana/set-up-for-high-availability/), [alerting HA](https://grafana.com/docs/grafana/latest/alerting/set-up/configure-high-availability/) and [upgrade guide](https://grafana.com/docs/grafana/latest/upgrade-guide/).
- [PostgreSQL version support](https://www.postgresql.org/support/versioning/) and [upgrade guidance](https://www.postgresql.org/docs/current/upgrading.html).
