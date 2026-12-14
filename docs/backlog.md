# Pubsilon DevSecOps Platform — Technical Backlog

**Status:** Draft — Pending CTO Validation

## 1. Purpose

This backlog organizes the technical work required to implement the DevSecOps platform.

Tasks are grouped according to the nine internship cycles.

The backlog is based on the project objectives and will be refined after confirmation of the existing Pubsilon environment and selection of the pilot applications.

## 2. Cycle 1 — Scoping and Architecture

| ID | Task | Status |
|---|---|---|
| C01-01 | Analyze existing Pubsilon development and deployment practices | Pending information |
| C01-02 | Inventory applications, technology stacks, and infrastructure | Pending information |
| C01-03 | Compare and justify technical choices | Draft prepared |
| C01-04 | Define architecture, budget, and resources | Draft prepared |
| C01-05 | Select two pilot applications with the CTO | Pending CTO |
| C01-06 | Define the backlog, security rules, and dashboard scope | Draft prepared |

**Expected deliverable:** L01 — Design Dossier.

## 3. Cycle 2 — Infrastructure and Containerization

| ID | Implementation activity | Status |
|---|---|---|
| INF-01 | Prepare the infrastructure for the pilot environment | To Do |
| INF-02 | Containerize the selected pilot applications using Docker | To Do |
| INF-03 | Configure Kubernetes/K3s for the pilot environment | To Do |
| INF-04 | Define the necessary Kubernetes deployment configurations | To Do |

**Dependency:** Infrastructure availability and pilot application selection.

## 4. Cycle 3 — CI/CD Automation

| ID | Implementation activity | Status |
|---|---|---|
| CI-01 | Prepare GitHub Actions workflows | Initial workflow completed |
| CI-02 | Automate application testing | To Do |
| CI-03 | Automate application builds | To Do |
| CI-04 | Implement reusable CI/CD pipelines | To Do |
| CI-05 | Integrate application deployment automation | To Do |

**Current progress:** An initial GitHub Actions workflow for Semgrep SAST has been executed successfully.

## 5. Cycle 4 — Application Security

| ID | Implementation activity | Status |
|---|---|---|
| SEC-01 | Integrate Semgrep source code scanning | Initial implementation completed |
| SEC-02 | Integrate Trivy vulnerability scanning | To Do |
| SEC-03 | Generate security scan reports | To Do |
| SEC-04 | Apply approved security requirements in CI/CD | To Do |

**Dependency:** Security policies require validation.

## 6. Cycle 5 — Kubernetes Security and Resilience

| ID | Implementation activity | Status |
|---|---|---|
| K8S-01 | Integrate Kubescape security assessment | To Do |
| K8S-02 | Assess the security of Kubernetes configurations | To Do |
| K8S-03 | Validate application resilience and deployment behavior | To Do |

**Dependency:** A working Kubernetes/K3s pilot environment.

## 7. Cycle 6 — Observability and Alerting

| ID | Implementation activity | Status |
|---|---|---|
| OBS-01 | Configure Prometheus for metrics collection | To Do |
| OBS-02 | Configure Grafana for monitoring visualization | To Do |
| OBS-03 | Configure Loki for centralized logs | To Do |
| OBS-04 | Implement monitoring dashboards and alerts | To Do |

**Dependency:** Deployed pilot applications and an operational infrastructure environment.

## 8. Cycle 7 — Internal Pubsilon Dashboard

| ID | Implementation activity | Status |
|---|---|---|
| DASH-01 | Confirm dashboard functional requirements | Draft prepared |
| DASH-02 | Develop the internal dashboard | To Do |
| DASH-03 | Integrate application and deployment status | To Do |
| DASH-04 | Integrate security indicators | To Do |
| DASH-05 | Integrate monitoring and alert information | To Do |

**Dependency:** Approved dashboard scope and available data sources.

## 9. Cycle 8 — Integration and Validation

| ID | Implementation activity | Status |
|---|---|---|
| VAL-01 | Integrate the platform components | To Do |
| VAL-02 | Validate the end-to-end application delivery process | To Do |
| VAL-03 | Verify security and monitoring integrations | To Do |

## 10. Cycle 9 — Stabilization and Handover

| ID | Implementation activity | Status |
|---|---|---|
| HAND-01 | Stabilize the pilot platform | To Do |
| HAND-02 | Finalize technical and operational documentation | To Do |
| HAND-03 | Prepare the project handover | To Do |

## 11. Status Definitions

- **To Do:** Work has not started.
- **In Progress:** Implementation is underway.
- **Draft Prepared:** Documentation has been drafted but may require review.
- **Pending Information:** Necessary information is unavailable.
- **Pending CTO:** Stakeholder decision or approval required.
- **Completed:** Work has been implemented and verified.

## 12. Dependencies

The following dependencies must be addressed before full implementation:

- Confirmation of existing Pubsilon development practices.
- Inventory of applications and infrastructure.
- CTO selection of two pilot applications.
- Validation of infrastructure resources.
- Approval of applicable security requirements.
- Confirmation of the internal dashboard scope.

## 13. Review and Maintenance

The backlog will be maintained throughout the internship.

Statuses should reflect verified progress, not only planned activities.
