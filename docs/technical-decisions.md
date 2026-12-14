# Pubsilon DevSecOps Platform — Technical Decisions

**Project:** Pubsilon DevSecOps Platform  

## 1. Purpose

This document presents the technical choices for the proposed Pubsilon DevSecOps Platform.

The objective is to explain the role of each technology, compare relevant alternatives, and identify decisions requiring CTO approval.

## 2. Project Technology Requirements

The internship project identifies the following technologies:

- GitHub Actions for CI/CD automation.
- Docker for application containerization.
- Kubernetes/K3s for container orchestration.
- Semgrep for static application security testing.
- Trivy for vulnerability scanning.
- Kubescape for Kubernetes security assessment.
- Prometheus for monitoring.
- Grafana for visualization.
- Loki for log aggregation.

The internal dashboard technology stack has not yet been confirmed.

## 3. Technology Comparison

| Component | Project Technology | Alternative | Technical Justification |
|---|---|---|---|
| CI/CD | GitHub Actions | Jenkins, GitLab CI | Supports automated pipelines and reusable workflows integrated with GitHub repositories |
| Containerization | Docker | Podman | Standardizes application packaging and deployment |
| Orchestration | Kubernetes/K3s | Docker Compose | Supports declarative deployments, workload management, Services, and rolling updates |
| SAST | Semgrep | SonarQube | Analyzes source code using configurable security rules |
| Vulnerability scanning | Trivy | Grype | Supports dependency and container image vulnerability scanning |
| Kubernetes security | Kubescape | kube-bench | Assesses Kubernetes configuration and security posture |
| Metrics | Prometheus | VictoriaMetrics | Collects and stores time-series metrics |
| Visualization | Grafana | Custom visualization | Provides dashboards and alerting integrations |
| Logs | Loki | Elasticsearch | Supports centralized log storage and integration with Grafana |

The alternatives are included for comparative analysis. They are not additional technologies required for implementation.

## 4. CI/CD — GitHub Actions

GitHub Actions is part of the specified project technology stack.

It will automate:

- Application testing.
- Source code security scanning.
- Container image building.
- Vulnerability scanning.
- Controlled application deployment.

Reusable workflows will support consistent automation across multiple applications.

**Current progress:** An initial Semgrep workflow has been implemented and successfully executed.

## 5. Containerization — Docker

Docker will be used to package applications and their dependencies into container images.

Benefits include:

- Consistent application execution environments.
- Reproducible builds.
- Versioned deployment artifacts.
- Compatibility with container orchestration platforms.

The final Docker configurations depend on the selected pilot applications.

## 6. Orchestration — Kubernetes/K3s

Kubernetes/K3s will manage containerized applications.

Key capabilities include:

- Declarative application deployments.
- Pod and replica management.
- Internal service discovery.
- Rolling application updates.
- Configuration and secret references.

K3s is considered a suitable option for an initial lightweight pilot. The final deployment topology depends on available infrastructure.

## 7. Security Technologies

### Semgrep

Semgrep performs static application security testing by analyzing source code against configured rules.

### Trivy

Trivy scans application dependencies, container images, and supported configurations for known vulnerabilities and security issues.

### Kubescape

Kubescape assesses Kubernetes configuration and cluster security posture.

These tools address different security concerns and are complementary.

## 8. Observability Technologies

### Prometheus

Prometheus collects and stores application and infrastructure metrics.

### Grafana

Grafana queries monitoring data sources and provides visualization and alerting capabilities.

### Loki

Loki stores and enables querying of logs collected from applications and infrastructure.

Together, these technologies provide operational visibility into deployed workloads.

## 9. Internal Dashboard Technology

The project requires an internal web dashboard for displaying application status, deployments, alerts, and security indicators.

The frontend and backend frameworks have not been specified in the confirmed project requirements.

React and FastAPI are possible implementation options, but no final selection has been made.

Technology selection must consider:

- Existing Pubsilon development practices.
- Available developer skills.
- Security and authentication requirements.
- Integration with GitHub and Kubernetes.
- Monitoring and reporting requirements.

**Decision status:** Pending CTO validation.

## 10. Open Technical Decisions

The following items require confirmation:

1. Existing Pubsilon repositories and development tools.
2. Available infrastructure and hosting environment.
3. Selection of two pilot applications.
4. Container registry selection.
5. Kubernetes/K3s deployment topology.
6. Security rules and release-blocking criteria.
7. Dashboard implementation technologies.
8. Monitoring and log retention requirements.

## 11. Conclusion

The proposed technical architecture combines CI/CD automation, containerization, orchestration, automated security assessments, and observability.
