---
layout: '../../../layouts/ProposalLayout.astro'
title: 'Monitoring Project Proposal'
description: 'Enterprise Proxmox monitoring and alerting with Zabbix, Grafana and proposed AI-assisted operations.'
---

**Enterprise proposal | Proxmox · Zabbix · Grafana · AI-assisted operations**

*Illustrative enterprise proposal · December 2026*

## Executive summary

A locally hosted, integrated monitoring and alerting platform for enterprises operating Proxmox Virtual Environment (VE). The solution combines Zabbix for data collection and alerting with Grafana for operational dashboards and reporting, extending these established technologies with proposed AI-assisted incident investigation.

The business objective is to reduce operational overhead, improve infrastructure availability and accelerate incident resolution without introducing mandatory per-host or per-guest monitoring software licensing fees.

| First-year investment | Annual maintenance | Three-year contract |
| ---: | ---: | ---: |
| £66,000 | £36,000 | £138,000 |

## What the platform delivers

- Centralised monitoring of Proxmox hypervisors, clusters, virtual machines and LXC containers, with optional Zabbix agents for deeper operating-system and application visibility.
- Operational dashboards for engineering teams, service owners and management.
- Automatic discovery and configurable thresholds, dependencies and alert escalation.
- Historical performance reporting, capacity planning and service availability reporting.
- Proposed AI-assisted incident correlation, investigation and recommendations, with controlled remediation.

## Why this approach?

The value is in the integration, engineering, operational design and ongoing service rather than reselling the underlying open-source software. A working homelab monitoring environment provides the starting point for the proposition; enterprise performance, availability and AI workflows require separate validation before production commitments.

## Explore the proposal

- [Architecture and AI incident example](#architecture-and-ai-integration)
- [Zabbix agents and guest monitoring](#zabbix-agents-visibility-inside-the-operating-system)
- [From initial alert to incident wash-up](#from-initial-alert-to-incident-wash-up)
- [Jira and Confluence integration](#jira-and-confluence-integration)
- [Optional Git integration](#optional-git-integration)
- [Commercial proposal and hosting costs](#commercial-proposal)
- [Governance, risk and delivery](#governance-risk-and-delivery)

> **Proposal status:** Illustrative scope and budget, not a binding quotation. The AI-assisted features and enterprise resilience design are proposed capabilities rather than claims of completed production deployment.

## Architecture and AI integration

### Locally hosted architecture

Zabbix and Grafana run within the customer's network, using dedicated VMs or an independent management host. PostgreSQL provides the Zabbix data store. An independent failure domain is recommended so monitoring remains available during a monitored cluster outage; notification delivery also depends on network connectivity.

 ```text
Proxmox clusters / hypervisors / guests
            | REST API + guest agents
            v
         Zabbix ---- PostgreSQL
          |   |
          |   +---- AI incident analysis (proposed)
          v                    |
       Grafana                 v
          +----------> Operations team
                               |
                      Approved action only
                               v
                    Guest or Proxmox automation
```

### Proxmox integration

Use dedicated least-privilege API tokens, encrypted transport and Zabbix's Proxmox HTTP integration to discover and monitor clusters, hypervisors, QEMU virtual machines and LXC guests. Configure monitoring scope and discovery intervals to suit the estate. Collect CPU, memory, storage, availability and cluster information; validate network, backup and additional storage checks against the customer's configuration. Deploy guest agents where OS, process or application telemetry is needed. Integrate Grafana through a compatible Zabbix data source.

Keep monitoring credentials read-only. A separate restricted automation identity would be required for approved write actions.

### Zabbix agents: visibility inside the operating system

The Proxmox REST API provides visibility of the virtualisation platform and its allocated workloads, but it does not independently explain what is happening inside a guest operating system. Installing Zabbix Agent or Zabbix Agent 2 on supported Linux and Windows guests, and optionally on approved Proxmox hypervisors and physical servers, extends monitoring into the operating system and selected applications.

| Monitoring area | Proxmox API | Zabbix agent |
| --- | --- | --- |
| Virtualisation and inventory | Cluster, hypervisor, VM and LXC discovery and status | Guest OS identity and configured host inventory |
| CPU and memory | Host and guest resource utilisation from the hypervisor | OS-level utilisation, load, available memory and swap; selected process metrics |
| Storage | Proxmox storage and allocation information | Guest filesystem space, inode usage and supported disk I/O metrics |
| Networking | Infrastructure and guest interface metrics where exposed | OS network interface counters, errors and connectivity checks where configured |
| Applications and services | Guest running state, not application health | Service availability, selected process monitoring, application metrics and supported plugins |
| Incident investigation | Which hypervisor or guest is affected | Evidence of what is consuming resources inside the operating system |

The combination distinguishes between a virtual machine that is powered on and a business application that is actually functioning correctly. Application health checks and transaction monitoring can provide additional assurance where required.

#### Deployment and operation

- Use supported agent versions and operating system templates, with customer-approved packages and configuration.
- Deploy through existing server provisioning or configuration management processes; optional Git-based Infrastructure as Code can maintain agent configuration, monitoring templates and rollout history.
- Use active checks where appropriate: the agent initiates communication to the Zabbix server or a local Zabbix proxy, normally on TCP 10051. Passive checks, where required, allow the server or proxy to request metrics from the agent, normally on TCP 10050. Firewall rules should permit only the agreed communication paths.
- Use certificate- or pre-shared-key-based TLS as appropriate, dedicated monitoring identities, restricted agent permissions and controlled custom checks. Arbitrary remote command execution is not required for routine monitoring.
- Use Zabbix host registration and template assignment policies to enrol approved new guests consistently. Proxmox API discovery and agent registration must be mapped to a stable guest identity so that duplicate monitoring records are avoided or deliberately linked.
- For large or distributed environments, optional Zabbix proxies can collect and buffer monitoring data close to workloads and forward it to the central platform, subject to configured retention and connectivity.
- Monitor agent availability, data freshness and collection failures, and distinguish missing telemetry from a confirmed healthy service. Agree polling intervals, retention and rollout size through capacity testing.

Where agent installation is not permitted, the platform can retain API-based infrastructure monitoring and agreed agentless checks, with reduced operating-system and process-level visibility.

#### Example: identifying a runaway AI workload

The Proxmox API identifies the affected VM and physical host contention. The Zabbix agent inside the VM can provide configured process CPU utilisation, memory consumption, service status and selected log evidence. Where application instrumentation is available, request identifiers, query duration, queue depth and timeout metrics can help establish whether an AI request is responsible. A generic agent does not automatically identify individual AI queries without suitable application telemetry.

Zabbix correlates the available evidence; Grafana presents guest and host metrics together. The proposed AI integration can summarise those observations, compare them with approved Confluence runbooks and historical incidents, and draft a Jira incident update with recommended diagnostic steps. An engineer validates the findings and authorises any corrective action. The agent and application health checks then help demonstrate recovery, with relevant evidence linked to the incident and its wash-up.

**Business value:** the agent layer provides the operating-system and application evidence needed to turn an infrastructure alert into a more actionable incident, with better diagnostic context and measurable recovery.

### Example: runaway AI query

A locally hosted AI application in a Proxmox guest receives a query that fails to terminate, consuming sustained CPU resources. Competing guests may suffer if the physical host becomes saturated.

| Illustrative observation | Reading |
| --- | ---: |
| AI processing guest CPU utilisation | 98% |
| Hypervisor CPU utilisation | 95% |
| Sustained threshold | Above 90% for 10 minutes |
| Impact | Potential degradation of other guests |

These figures are hypothetical, not measured customer data.

1. **Detect:** Zabbix identifies sustained guest and host CPU saturation, and correlates related alerts using dependencies and event context.
2. **Visualise:** Grafana highlights the affected guest, host contention, historical baseline and impact on other services.
3. **Investigate:** A proposed AI integration receives a bounded evidence bundle including metrics, relevant guest process telemetry and available application logs or request identifiers. It suggests a likely runaway query, identifies uncertainty and recommends checks. CPU metrics alone cannot establish the cause.
4. **Remediate:** An authorised operator can cancel the request or terminate the offending process using guest-level controls, adjust Proxmox resource limits, or migrate eligible workloads where capacity permits. A proposed workflow may execute pre-approved actions through separate restricted credentials.
5. **Validate:** Zabbix checks that utilisation and service performance return to acceptable levels.
6. **Report:** AI drafts an incident summary, evidence, corrective action and prevention recommendations, reviewed by the operations team.

### AI design and guardrails

Event-driven analysis rather than continuous AI processing limits usage and cost. Use deduplication, quotas, timeouts, bounded input and output, and a circuit breaker. An existing local LLM can be used if suitable; an external API is optional and requires data protection approval. Treat telemetry and logs as untrusted input; do not give an AI service direct unrestricted write access. Keep ordinary monitoring and alerting independent of AI availability.

### Further reading

- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/)
- [Zabbix Proxmox integration](https://www.zabbix.com/integrations/proxmox)
- [Grafana Zabbix data source](https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/)

## From initial alert to incident wash-up

The proposed service supports the entire incident lifecycle, not just the generation of an alert. By bringing together Zabbix event data, Grafana visualisations, Proxmox infrastructure telemetry and proposed AI-assisted analysis, we can help the customer's service desk, technical teams and incident managers move from detection to restoration and continuous improvement.

### Incident lifecycle: how we can help

| Stage | How we can help | Outcome |
| --- | --- | --- |
| 1. Detection and notification | Configure Zabbix triggers, severity, dependencies and escalation routes. Include the affected host or guest, threshold, event time and dashboard link in the notification. | An actionable initial alert with less unnecessary noise. |
| 2. Triage and incident creation | Help establish impact, urgency, affected services and ownership using infrastructure relationships and Grafana evidence. Where an approved ITSM integration exists, create or enrich a ticket with the relevant event ID and metrics. | A prioritised incident assigned to the appropriate team. |
| 3. Investigation and diagnosis | Provide historical baselines, host and guest metrics, related alerts and available application or process evidence. Proposed AI analysis can summarise evidence, suggest hypotheses and identify missing information. | Faster, evidence-led investigation with a clearer view of potential root causes. |
| 4. Escalation and communication | Support technical escalation and supply timestamped evidence for the incident manager. Proposed AI can draft stakeholder updates covering impact, actions, outstanding risks and the next update. | Consistent communication and a shared operational picture. |
| 5. Mitigation and service restoration | Recommend tested runbooks and help assess recovery options, such as cancelling a runaway query or applying resource limits. Approved operators retain change authority; automation must be separately authorised and validated. | Controlled restoration with an auditable record of actions. |
| 6. Recovery validation | Compare post-recovery metrics against baselines; confirm alerts have cleared, dependent guests are healthy and application or business service checks have passed. | Evidence of recovery rather than relying solely on a cleared alert. |
| 7. Incident wash-up and problem management | Assemble a timeline of events, decisions, actions and recovery evidence. Proposed AI can draft a blameless post-incident review for human validation. Help identify contributing factors, monitoring gaps and improvement actions. | A reusable incident record and accountable improvement plan. |
| 8. Continuous improvement | Review alert quality, thresholds, dashboards, runbooks and recurring incidents. Track agreed actions with named owners, due dates and validation criteria through the customer's existing governance process. | Reduced repeat incidents and demonstrable operational improvement. |

### Practical example: a runaway AI query

The following timeline is illustrative, not a measured incident or a promised response SLA.

| Time | Event and service contribution |
| --- | --- |
| 10:00 | Zabbix detects sustained CPU saturation on a Proxmox guest and contention on its hypervisor. |
| 10:03 | The operations team receives an enriched alert and opens or updates the incident. Grafana shows affected workloads and the performance baseline. |
| 10:07 | Proposed AI-assisted investigation correlates process metrics and application logs, identifying a suspected runaway query for an engineer to validate. |
| 10:12 | An authorised operator cancels the offending request using the agreed recovery procedure. |
| 10:20 | Zabbix and Grafana confirm resource utilisation has normalised; service owners validate application recovery. |
| Post-incident | The incident manager reviews the timeline and approves the wash-up, including actions to introduce query timeouts, resource limits, runbook improvements and additional application monitoring where appropriate. |

### Incident wash-up deliverables

We can support the customer with a structured incident review containing:

- Executive summary, incident severity and confirmed business impact.
- Timestamped event and decision chronology, with references to Zabbix events, Grafana evidence and relevant Proxmox or guest telemetry.
- Detection, acknowledgement and restoration times, where recorded.
- Confirmed root cause or explicitly labelled hypotheses, contributing factors and evidence gaps.
- Recovery actions, approvals and service validation results.
- Lessons learned, monitoring improvements, preventive controls and a tracked action register.
- A management-ready summary and a technical record for knowledge transfer.

### Jira and Confluence integration

The proposed platform can integrate with the customer's existing Atlassian environment, connecting infrastructure monitoring to established IT service management (ITSM), incident management, problem management and knowledge management processes. Jira Service Management (JSM), where available, can act as the service desk and incident system of record; Jira can track engineering work and improvement actions; Confluence can act as the operational knowledge base. The exact integration depends on the customer's Jira and Confluence editions, licensing, permissions and deployment model.

| Lifecycle stage | Jira / Jira Service Management | Confluence |
| --- | --- | --- |
| Initial alert | Create or update an incident automatically from a Zabbix webhook via an approved API integration. Include event ID, severity, affected Proxmox host or guest and Grafana dashboard link. | Link the relevant service overview and troubleshooting runbook. |
| Triage and escalation | Assign the responsible team, assess business impact and urgency, track acknowledgement and applicable SLAs, and invoke the major incident process where appropriate. | Provide service dependencies, escalation contacts and known-error guidance. |
| Investigation | Record findings, related incidents, technical tasks, timestamps and evidence links. Proposed AI can draft summaries and suggested next steps for review. | Provide searchable historical incidents, architecture diagrams and approved diagnostic procedures. |
| Mitigation and restoration | Track recovery tasks, link any required change record and record approvals, actions and outcomes. | Provide version-controlled or versioned recovery instructions, including validation and rollback steps. |
| Recovery and closure | Record restoration evidence, customer confirmation where required, resolution time and closure reason. | Update service documentation and capture any new troubleshooting knowledge. |
| Incident wash-up | Link the incident to a problem record or engineering backlog; create corrective and preventive action tickets with owners, due dates and acceptance criteria. | Draft, review and publish a blameless post-incident review with the timeline, impact, root cause evidence, lessons learned and linked actions. |
| Continuous improvement | Track outstanding actions, recurrence, trends and delivery against commitments through Jira reports and service reviews. | Maintain approved runbooks, known errors, service documentation and lessons learned for future incidents. |

### Integration workflow

```text
Proxmox host / guest
        |
        v
Zabbix alert -----> Grafana evidence and dashboards
        |
        v
Integration service / approved webhook
        |
        +---------> Jira Service Management incident
        |                     |
        |              Triage / assignment / escalation
        |                     |
        +---------> AI-assisted analysis (proposed)
                              |
                     Engineer-reviewed findings
                              |
                     Recovery and validation
                              |
                   Confluence post-incident review
                              |
                     Jira improvement actions
                              |
               Updated runbooks and monitoring rules
```

We would use a stable Zabbix problem event ID and, where appropriate, service correlation rules to avoid duplicate tickets. Repeat notifications can update the existing incident rather than generating new ones. Recovery events can add evidence and flag the incident for review; ticket closure remains governed by the customer's workflow and service validation requirements.

### Worked example: from alert to accountable improvement

The following identifiers and records are illustrative.

1. **Jira incident INC-1042:** Zabbix reports a runaway AI workload on a Proxmox guest. The incident includes the relevant Grafana dashboard, affected host and guest, alert timestamps and severity. The service desk validates business impact and assigns the infrastructure or application team.
2. **Technical investigation:** An approved AI integration drafts a summary of resource saturation, relevant application logs and possible causes. Engineers verify the findings, record the actual cause when established and link the appropriate Confluence recovery runbook.
3. **Recovery:** An authorised operator cancels the offending query. Jira records the action and any required approval. Zabbix and Grafana provide evidence that resource utilisation and dependent services have recovered.
4. **Confluence post-incident review:** A proposed AI-assisted draft captures the incident timeline, business impact, contributing factors, restoration evidence and lessons learned. The incident manager and technical owners validate it before publication.
5. **Jira improvement backlog:** Create linked actions to introduce an application query timeout, review Proxmox CPU limits, improve alert thresholds and update the Confluence runbook. Each action has an owner, due date and testable completion criteria.
6. **Close the improvement loop:** Review the actions at the next service review, verify that changes are effective and update the monitoring configuration and operational knowledge base.

### AI-assisted knowledge and reporting

Subject to approval, AI can retrieve relevant Confluence runbooks and previous incident reviews using permission-aware access, compare that guidance against current monitoring evidence, and draft Jira updates, technical handovers and management summaries. All generated content is treated as a draft until reviewed; sources, uncertainty and approval records must be retained. AI must not bypass access controls, execute unrestricted production changes, or close incidents independently.

### Commercial and governance considerations

The proposed integration is designed to complement existing Jira and Confluence environments, not replace them. We can help configure event-to-ticket mappings, escalation rules, issue templates, knowledge-base structure, review templates and reporting. Service accounts should have least-privilege access, sensitive telemetry should be minimised or redacted, and integrations should use approved APIs, encrypted transport, retry controls and auditable activity. Jira and Confluence licensing, additional connector development and customer-specific workflow customisation are subject to discovery and separate agreement where outside the contracted scope. If the customer uses cloud-hosted Atlassian services, the locally hosted monitoring platform would transmit only approved data; local hosting alone does not guarantee that all incident information remains on-premises.

**Business value:** a traceable journey from monitoring event to restored service, documented knowledge and completed preventive actions, with reduced manual copying between monitoring, service desk and knowledge management tools.

### Optional Git integration

Where the customer already uses Git, or wishes to introduce it, we can optionally integrate the incident lifecycle with version-controlled infrastructure, configuration and application changes. Git provides an engineering audit trail alongside Jira's incident and change records and Confluence's operational knowledge base. The solution is repository-provider independent and can work with approved environments such as GitHub, GitLab, Bitbucket or an internally hosted Git service.

Git is not a prerequisite for Zabbix, Grafana or Proxmox monitoring. Customers can adopt this capability incrementally without replacing their existing operational processes.

| Lifecycle stage | Optional Git capability | Operational benefit |
| --- | --- | --- |
| Before an incident | Store monitoring templates, alert definitions, Grafana dashboard JSON, infrastructure configuration and automation code in Git where appropriate. | A reviewed, recoverable configuration baseline. |
| Initial detection | Attach the deployed version, commit SHA or release identifier to the Jira incident where deployment metadata is available. | Immediate context about the affected software or configuration. |
| Investigation | Correlate incident timestamps with deployment events, pull requests and configuration changes. Compare the current deployed version with a known-good baseline. | Helps engineers test whether a recent change contributed to the incident, without assuming correlation proves causation. |
| Recovery | Identify a previous known-good configuration or release and prepare a controlled rollback or corrective change through the customer's approved deployment pipeline. | Repeatable recovery with change control and validation. |
| Incident wash-up | Link relevant commits, pull requests, deployment records and configuration diffs to Jira and the Confluence post-incident review. | Traceability from technical evidence to the incident outcome. |
| Preventative engineering | Link Jira improvement tickets to branches and reviewed pull requests for monitoring, application or infrastructure changes. | Clear ownership, peer review and evidence that improvements were implemented. |
| Continuous improvement | Validate changes through automated tests, track deployment status and use monitoring evidence to confirm effectiveness. | Measurable improvement and reduced risk of configuration drift. |

#### Example: runaway AI query

Continuing the illustrative Jira incident INC-1042:

1. The engineer checks Git and deployment records to determine whether a recent application release changed query timeout or resource management behaviour.
2. The proposed AI integration can summarise relevant commit differences and deployment history, alongside Zabbix and Grafana evidence, using approved read-only access. Engineers validate any suggested causal relationship.
3. If a recent change is confirmed as a contributing factor, an authorised engineer prepares a corrective change or rollback, using the appropriate emergency change procedure where necessary.
4. A linked Jira improvement action is used to introduce query execution timeouts and regression tests. A Git branch and pull request contain the implementation, review and test evidence.
5. Once the change is approved and deployed through the customer's CI/CD process, Zabbix and Grafana help verify that the expected improvement has occurred.
6. The Confluence wash-up records the verified findings, links the relevant Jira actions and Git changes, and updates the operational runbook.

#### Connecting monitoring to engineering delivery

```text
Zabbix alert / Grafana evidence
              |
              v
        Jira incident <---- Git deployment / commit history
              |
     Investigation and recovery
              |
              v
   Confluence post-incident review
              |
              v
     Jira improvement action
              |
              v
   Git branch / reviewed pull request
              |
      Automated tests / approval
              |
       Controlled deployment
              |
              v
   Zabbix / Grafana validation
              |
       Close improvement action
```

#### Governance and safe automation

Git repositories should use least-privilege access, protected branches, peer review and appropriate CI/CD controls. Proposed AI may assist with read-only change analysis, drafting patches or suggesting tests, but production changes require the customer's authorised review and deployment process. Keep credentials, raw sensitive incident logs and customer data out of repositories; use approved secrets management and evidence storage. Git is not a backup for live virtual machine disks, databases or runtime state, and a configuration rollback does not by itself reverse data changes.

Where Git or a deployment pipeline is not available, the same incident lifecycle can continue using Jira, Confluence and the customer's existing change management and recovery procedures. Any additional Git integration, pipeline development, migration or repository hosting costs are subject to discovery and agreement.

**Business value:** close the gap between incident management and engineering delivery, so that lessons learned become reviewed, tested and traceable changes rather than undocumented manual fixes.

### Operational boundaries and service value

The monitoring platform can detect and notify 24/7. Human incident assistance is delivered within the agreed support hours, scope and response targets; the customer retains incident command, business communications approval and production change authority unless explicitly delegated. ITSM integration, AI-generated reports and automated remediation are proposed enhancements subject to discovery, testing and approval. Ordinary monitoring and alerting continue independently of AI availability.

The value is not simply knowing when something has gone wrong. It is helping teams establish what happened, restore service safely, demonstrate recovery and use the incident to improve the next response. Success can be assessed against agreed measures such as time to detect, acknowledge and restore, actionable-alert rate, recurrence and completion of post-incident actions.

## Commercial proposal

### Indicative enterprise scope

Planning assumption: up to 50 Proxmox hypervisors and 500 virtual machines and containers. Actual monitored item volume, polling intervals, retention, integrations, service criticality and operational coverage must be agreed during discovery.

### Initial implementation

| Deliverable | One-off fee |
| --- | ---: |
| Infrastructure discovery and consultancy | £3,000 |
| Enterprise architecture and design | £4,000 |
| Zabbix deployment and configuration | £4,000 |
| Grafana dashboards and reporting | £4,000 |
| Proxmox API integration | £3,000 |
| AI integration and incident analysis | £5,000 |
| High availability and disaster recovery | £3,000 |
| Testing and operational acceptance | £2,000 |
| Documentation and knowledge transfer | £2,000 |
| **Total** | **£30,000** |

### Annual maintenance

| Service | Annual fee |
| --- | ---: |
| Platform maintenance and administration | £6,000 |
| Software patching and lifecycle management | £4,000 |
| Dashboard development and enhancement | £4,000 |
| Monitoring and alerting optimisation | £4,000 |
| AI integration maintenance | £5,000 |
| Technical support and incident investigation | £8,000 |
| Disaster recovery testing | £3,000 |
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
| Human technical support | Business hours | 24/7 proposed |
| Critical incident response target | 4 business hours | 1 hour proposed |
| Operational reviews | Monthly | Weekly |
| Annual fee | £36,000 | From £75,000 |

Response targets are not resolution guarantees. Premium coverage requires a suitably staffed support organisation or delivery partner. Support hours, allowances, exclusions, escalation and service levels must be contractually agreed.

### Local hosting and total cost of ownership

No dedicated cloud hosting is required. Zabbix, Grafana OSS and PostgreSQL have no mandatory per-device monitoring software fee. Proxmox VE is assumed to be already deployed; optional vendor support and subscription costs are separate.

Illustrative enterprise budget assumptions, not capacity-tested sizing:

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
| 7. Ongoing service | Maintenance, incident support, monthly reviews and improvement backlog |

### Success measures

Agree baseline and targets for monitoring coverage, time to detect, time to acknowledge, time to restore, alert noise, monitoring platform availability and backup recovery. Validate AI recommendations for accuracy and operator usefulness before wider adoption. No improvement percentages or production SLA are guaranteed until measured and agreed.

### Responsibilities

The customer supplies local infrastructure, connectivity, access approvals and operational ownership for its workloads. The delivery provider implements and maintains the agreed monitoring platform, documentation and integration scope. Incident resolution ownership, change authority and escalation boundaries are defined in the statement of work.

### Next step

A discovery workshop to confirm the size of the Proxmox estate, existing monitoring, critical services, hosting capacity, AI policy and support requirements, followed by an agreed commercial quotation.
