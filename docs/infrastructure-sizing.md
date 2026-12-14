# Pubsilon DevSecOps Platform — Infrastructure Sizing and Budget
 
**Status:** Draft — Pending CTO Validation  
**Project:** Pubsilon DevSecOps Platform  

## 1. Purpose

This document provides preliminary infrastructure requirements, resource estimates, hosting options, and budget scenarios for the Pubsilon DevSecOps Platform.

The objective is to identify a cost-effective pilot environment capable of supporting:

- A lightweight Kubernetes/K3s cluster.
- Two pilot applications, subject to CTO selection.
- Application deployment and management.
- Security assessment tools.
- Prometheus, Grafana, and Loki.
- An internal DevSecOps dashboard.

These estimates are planning assumptions. Actual requirements must be validated against Pubsilon's applications, infrastructure, and operational constraints.

## 2. Pilot Environment Assumptions

The initial sizing is based on the following assumptions:

| Parameter | Planning assumption |
|---|---|
| Environment | Non-production pilot |
| Kubernetes topology | Single-node K3s |
| Pilot applications | Two lightweight applications |
| Application traffic | Low |
| CI/CD execution | GitHub-hosted runners |
| Container registry | GitHub Container Registry, proposed |
| Observability | Prometheus, Grafana, Loki, and log collector |
| Security | Semgrep, Trivy, Kubescape |
| Operating system | Linux |
| Availability | No high-availability guarantee |
| Monitoring retention | Initially 7 days, subject to validation |

The sizing must be revised if the pilot applications require databases, significant traffic, heavy workloads, or longer retention periods.

## 3. K3s Infrastructure Requirements

K3s is proposed as the Kubernetes distribution for the pilot environment.

According to the official K3s documentation, the minimum server-node requirements are:

- 2 CPU cores.
- 2 GB RAM.
- SSD storage recommended.

These values represent baseline K3s requirements, not the total resources needed by the DevSecOps platform.

### 3.1 Proposed Pilot Configurations

| Resource | Minimal pilot | Recommended pilot |
|---|---|---|
| vCPU | 4 | 8 |
| RAM | 8 GB | 16 GB |
| Storage target | 80 GB SSD or more | 100–160 GB SSD |
| Operating system | Linux | Linux |
| Kubernetes | Single-node K3s | Single-node K3s |
| High availability | No | No |

The minimal pilot may require limiting concurrently running services, log retention, and application resource consumption.

The recommended pilot provides additional capacity but must still be validated through monitoring and load tests.

## 4. Workload Resource Planning

The following values are preliminary resource planning allowances, not measured consumption or mandatory Kubernetes resource limits.

| Component | Initial RAM planning allowance |
|---|---|
| K3s and essential cluster services | 2–3 GB |
| Two lightweight pilot applications | 1–2 GB combined |
| Prometheus | 0.5–1 GB |
| Grafana | 0.25–0.5 GB |
| Loki and log collector | 0.5–1.5 GB combined |
| Internal dashboard | 0.5–1 GB |
| System overhead and headroom | Remaining capacity |

Total usage depends on deployment configuration, concurrency, active datasets, retention, background workloads, and application behavior.

These allowances are not guaranteed maximums. Resource requests and limits should be defined and adjusted after measuring actual utilization.

GitHub-hosted CI/CD jobs run outside the proposed K3s host, reducing the need to allocate cluster CPU and memory to routine build jobs.

## 5. Storage Requirements

SSD storage is recommended for the pilot.

Proposed initial storage allocation:

| Storage category | Initial allowance |
|---|---|
| Operating system and K3s | 15 GB |
| Container images and runtime data | 20 GB |
| Prometheus metrics | 10 GB |
| Loki logs | 15 GB |
| Application persistent data | 10 GB |
| Free capacity and operational headroom | 30 GB |
| **Total planning target** | **100 GB** |

This allocation is illustrative.

Prometheus and Loki storage consumption depends on collection frequency, application traffic, log volume, label cardinality, retention policies, and compression.

Persistent data must be stored on appropriately configured volumes. A single-node cluster does not provide automatic protection against host or disk failure.

External backup storage, snapshots, and any database requirements must be budgeted separately.

## 6. Infrastructure Hosting Options

### Option A — Local Development Environment

The pilot can initially run on an existing development machine or virtual machine.

**Advantages:**
- No recurring cloud virtual-machine rental.
- Suitable for installation and integration learning.
- Full control of the development environment.

**Limitations:**
- Limited availability.
- Depends on local hardware resources.
- Requires additional networking configuration.
- Not suitable as a production environment without further design.

The incremental hosting cost may be zero if appropriate hardware is already available, excluding electricity, network access, maintenance, and hardware costs.

### Option B — Existing Pubsilon Infrastructure

The platform may be deployed on company-managed on-premises or cloud infrastructure, subject to authorization.

**Advantages:**
- May reuse existing hardware and operational services.
- Can align with Pubsilon's security and networking requirements.
- Avoids unnecessary infrastructure duplication.

**Limitations:**
- Requires access approval.
- Available capacity is currently unknown.
- Internal infrastructure and operational constraints must be confirmed.

Cost cannot be determined until Pubsilon's available resources are inventoried.

### Option C — Dedicated Cloud Virtual Machine

A cloud VM can provide a remotely accessible, isolated pilot environment.

**Advantages:**
- Predictable compute capacity.
- Remote access.
- Simplified provisioning.
- Configurable storage and networking.

**Limitations:**
- Recurring charges.
- Additional operational and security responsibilities.
- Potential charges for backups, storage, bandwidth, and other services.

A single cloud VM remains a single point of failure.

## 7. Preliminary Cloud Budget

DigitalOcean Basic Droplet public pricing is used solely as an illustrative cost reference.

| Configuration | Listed VM price |
|---|---:|
| 4 vCPU / 8 GB RAM / 160 GiB SSD | USD 48/month |
| 8 vCPU / 16 GB RAM / 320 GiB SSD | USD 96/month |

Source: DigitalOcean Droplet Pricing, consulted December 2026.

These configurations provide SSD capacity above the initial 100 GB storage planning target for the recommended pilot.

### 7.1 Estimated Monthly Costs

| Cost item | Minimal cloud pilot | Recommended cloud pilot |
|---|---:|---:|
| Virtual machine | $48 | $96 |
| Optional weekly backup at 20% of VM price | $9.60 | $19.20 |
| **Subtotal with weekly backup** | **$57.60** | **$115.20** |

These subtotals exclude additional storage, applicable taxes, possible network overages, domains, separately priced services, and engineering or operational labor.

Backup charges are based on the provider's published percentage-based weekly backup option. Backup configuration and actual prices must be confirmed before purchase.

### 7.2 Three-Month Illustrative Budget

| Scenario | Three-month subtotal |
|---|---:|
| Minimal pilot, VM only | $144 |
| Minimal pilot, VM plus weekly backup | $172.80 |
| Recommended pilot, VM only | $288 |
| Recommended pilot, VM plus weekly backup | $345.60 |

These figures assume three full months of unchanged monthly pricing and usage.

They are not quotations or approved project expenditures.

## 8. CI/CD and Container Registry Cost Considerations

The proposed architecture uses GitHub Actions and GitHub Container Registry.

Actual costs and limits depend on:

- Organization account and plan.
- Repository visibility.
- GitHub Actions runner type and execution time.
- Container registry storage and transfer usage.
- Security and access restrictions.

No assumption is made that all GitHub usage will be free.

Billing and access policies must be verified for the Pubsilon organization before implementation.

## 9. Network and Security Requirements

The pilot environment should consider:

- Restricted SSH or administrative access.
- Secure access to the Kubernetes API.
- Outbound HTTPS access to approved registries and repositories.
- HTTPS and certificate management for publicly exposed applications.
- Firewall configuration and minimal exposed ports.
- Controlled access to Grafana and the internal dashboard.
- Kubernetes role-based access control.
- Secure secret provisioning and storage.
- Backup and recovery procedures.

Production systems and company credentials must not be connected without explicit authorization.

## 10. Operational Limitations and Risks

| Risk | Proposed mitigation |
|---|---|
| Insufficient RAM | Monitor workload consumption and tune resource requests |
| Excessive log growth | Configure retention and storage limits |
| Disk exhaustion | Monitor disk utilization and provision headroom |
| Single-node failure | Document downtime and recovery procedures |
| Unauthorized access | Enforce least-privilege access and network restrictions |
| Cloud cost overrun | Configure billing alerts and cost reviews |
| Monitoring outage | Implement monitoring health checks |
| Data loss | Configure external backups and test restoration |

This initial pilot is intended to validate the architecture, not provide production-level availability guarantees.

## 11. Decisions Required from the CTO

The following questions must be resolved:

1. Does Pubsilon already have available servers or cloud infrastructure?
2. Which two applications will be selected for the pilot?
3. What are their CPU, memory, storage, and database requirements?
4. Should the pilot run locally, on-premises, or in the cloud?
5. Is there an approved infrastructure budget?
6. Are remote access, public endpoints, or private network connections required?
7. What monitoring and log retention periods are expected?
8. What backup and recovery requirements apply?
9. Which individuals will administer and access the platform?
10. Are there existing infrastructure security and compliance requirements?

## 12. Initial Recommendation

For the first implementation, use an isolated, single-node K3s environment.

Start with existing authorized hardware if sufficient resources are available.

If a dedicated cloud environment is required, use an adequately sized VM based on the selected applications and expected monitoring load.

An 8-vCPU, 16-GB RAM environment is the preferred planning scenario for a complete small pilot, while a 4-vCPU, 8-GB RAM configuration can be evaluated for a constrained demonstration.

Final infrastructure selection, budget approval, and pilot application selection remain the responsibility of Pubsilon's technical stakeholders.

## 13. References

- K3s requirements: https://docs.k3s.io/installation/requirements
- K3s resource profiling: https://docs.k3s.io/reference/resource-profiling
- DigitalOcean Droplet pricing: https://www.digitalocean.com/pricing/droplets

## 14. Approval Status

**Document status:** Draft  
**Resource estimates:** Preliminary  
**Infrastructure provider:** Not selected  
**Budget approval:** Pending  
**Pilot applications:** Pending CTO selection  
**Production authorization:** Not granted