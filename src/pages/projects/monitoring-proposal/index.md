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

- Centralised monitoring of Proxmox hypervisors, clusters, virtual machines and LXC containers.
- Operational dashboards for engineering teams, service owners and management.
- Automatic discovery and configurable thresholds, dependencies and alert escalation.
- Historical performance reporting, capacity planning and service availability reporting.
- Proposed AI-assisted incident correlation, investigation and recommendations, with controlled remediation.

## Why this approach?

The value is in the integration, engineering, operational design and ongoing service rather than reselling the underlying open-source software. A working homelab monitoring environment provides the starting point for the proposition; enterprise performance, availability and AI workflows require separate validation before production commitments.

## Explore the proposal

- [Architecture and AI incident example](#architecture-and-ai-integration)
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
| 3. Deployment | Zabbix, Grafana, Proxmox API and guest integration; version-controlled configuration |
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
