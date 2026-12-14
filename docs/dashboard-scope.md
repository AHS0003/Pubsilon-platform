# Pubsilon DevSecOps Platform — Technical Backlog

**Project:** Pubsilon DevSecOps Platform

## 1. Purpose

This document defines the technical implementation backlog for the Pubsilon DevSecOps Platform.

Each task includes an identifier, priority, status, and acceptance criteria to make progress measurable and verifiable.

The backlog is aligned with the project objectives and will be refined after the selection of the two pilot applications and confirmation of infrastructure requirements.

## 2. CI/CD Automation

### CI-01 — Initial GitHub Actions Workflow
- **Priority:** High
- **Status:** Completed
- **Description:** Create and execute an initial GitHub Actions workflow.
- **Acceptance Criteria:** The workflow runs successfully on GitHub Actions.

### CI-02 — Semgrep SAST Integration
- **Priority:** High
- **Status:** Initial implementation completed
- **Description:** Integrate Semgrep for automated source code security analysis.
- **Acceptance Criteria:** The Semgrep workflow executes successfully and analyzes the repository using a configured ruleset.
- **Note:** Application-level validation remains pending until a pilot application is available.

### CI-03 — Structured Security Reports
- **Priority:** High
- **Status:** To Do
- **Description:** Generate structured Semgrep security reports.
- **Acceptance Criteria:** JSON or SARIF reports are generated and accessible as GitHub Actions artifacts.

### CI-04 — Reusable Application Testing
- **Priority:** High
- **Status:** To Do
- **Description:** Develop reusable workflows for automated application testing.
- **Acceptance Criteria:** A pilot application successfully invokes the reusable testing workflow.

### CI-05 — Docker Image Build
- **Priority:** High
- **Status:** To Do
- **Description:** Automatically build versioned container images.
- **Acceptance Criteria:** A valid container image is generated from a pilot application.

### CI-06 — Container Registry Publishing
- **Priority:** High
- **Status:** To Do
- **Description:** Publish approved container images to a configured registry.
- **Acceptance Criteria:** The image is available with a traceable version or digest.

### CI-07 — Automated Application Deployment
- **Priority:** High
- **Status:** To Do
- **Description:** Deploy approved images to the pilot Kubernetes/K3s environment.
- **Acceptance Criteria:** A controlled workflow successfully updates a pilot application and verifies the rollout.

## 3. Security

### SEC-01 — Define Security Policies
- **Priority:** High
- **Status:** Draft prepared — Pending approval
- **Description:** Define security scanning rules, release gates, and exception procedures.
- **Acceptance Criteria:** Security requirements are documented and validated by authorized stakeholders.

### SEC-02 — Trivy Integration
- **Priority:** High
- **Status:** To Do
- **Description:** Integrate dependency and container image vulnerability scanning.
- **Acceptance Criteria:** Trivy scans an application image and produces an accessible report.

### SEC-03 — Kubescape Integration
- **Priority:** High
- **Status:** To Do
- **Description:** Assess Kubernetes manifests and cluster security.
- **Acceptance Criteria:** Kubescape produces actionable security assessment results.

### SEC-04 — Security Findings Aggregation
- **Priority:** Medium
- **Status:** To Do
- **Description:** Normalize security findings from different scanning tools.
- **Acceptance Criteria:** Security scan summaries can be retrieved consistently by the dashboard backend.

## 4. Infrastructure and Containerization

### INF-01 — Infrastructure Assessment
- **Priority:** High
- **Status:** Draft sizing prepared — Pending validation
- **Description:** Assess available infrastructure, hosting options, and resource requirements.
- **Acceptance Criteria:** Infrastructure topology, capacity, and budget are reviewed with the CTO.

### INF-02 — Pilot Application Containerization
- **Priority:** High
- **Status:** To Do
- **Description:** Containerize the selected pilot applications.
- **Acceptance Criteria:** Applications run successfully from built container images.

### INF-03 — K3s Pilot Cluster
- **Priority:** High
- **Status:** To Do
- **Description:** Provision and configure an isolated K3s pilot cluster.
- **Acceptance Criteria:** Cluster nodes are healthy and accessible to authorized administrators.

### INF-04 — Kubernetes Deployment Resources
- **Priority:** High
- **Status:** To Do
- **Description:** Create Deployment, Service, ConfigMap, and Ingress manifests as needed.
- **Acceptance Criteria:** A pilot application is accessible through its intended service endpoint.

### INF-05 — Deployment Recovery
- **Priority:** Medium
- **Status:** To Do
- **Description:** Define and test rollout validation and recovery procedures.
- **Acceptance Criteria:** A failed deployment can be detected and recovered through documented procedures.

## 5. Observability and Alerting

### OBS-01 — Prometheus Deployment
- **Priority:** High
- **Status:** To Do
- **Description:** Deploy and configure Prometheus for metric collection.
- **Acceptance Criteria:** Infrastructure metrics are collected and queryable.

### OBS-02 — Grafana Deployment
- **Priority:** High
- **Status:** To Do
- **Description:** Deploy Grafana and configure monitoring data sources.
- **Acceptance Criteria:** A functional monitoring dashboard displays current metrics.

### OBS-03 — Loki Log Collection
- **Priority:** High
- **Status:** To Do
- **Description:** Deploy Loki and a compatible log collector.
- **Acceptance Criteria:** Pilot application logs can be queried from Grafana.

### OBS-04 — Monitoring Alerts
- **Priority:** High
- **Status:** To Do
- **Description:** Configure alerts for application failures and resource anomalies.
- **Acceptance Criteria:** A simulated failure triggers the expected alert.

## 6. Internal Dashboard

### DASH-01 — Dashboard Requirements
- **Priority:** High
- **Status:** Draft prepared — Pending approval
- **Description:** Define dashboard users, features, data sources, and access requirements.
- **Acceptance Criteria:** The dashboard MVP scope is reviewed and approved.

### DASH-02 — Backend API
- **Priority:** High
- **Status:** To Do
- **Description:** Implement a backend service integrating authorized platform APIs.
- **Acceptance Criteria:** Backend endpoints expose validated application, deployment, and security data.

### DASH-03 — Frontend Interface
- **Priority:** High
- **Status:** To Do
- **Description:** Develop the internal dashboard interface using an approved technology stack.
- **Acceptance Criteria:** Users can view application status, deployment history, and security summaries.

### DASH-04 — Monitoring and Alert Integration
- **Priority:** Medium
- **Status:** To Do
- **Description:** Integrate operational metrics and alert status.
- **Acceptance Criteria:** Relevant monitoring information is available in the dashboard.

### DASH-05 — Access Control
- **Priority:** High
- **Status:** To Do
- **Description:** Implement authentication and authorization for dashboard users.
- **Acceptance Criteria:** Access is restricted according to approved user roles.

## 7. Validation and Handover

### VAL-01 — End-to-End Pipeline Validation
- **Priority:** High
- **Status:** To Do
- **Description:** Validate the entire application delivery lifecycle.
- **Acceptance Criteria:** A pilot application passes CI/CD, security, deployment, and monitoring checks.

### VAL-02 — Security Gate Testing
- **Priority:** High
- **Status:** To Do
- **Description:** Test mandatory vulnerability and policy enforcement.
- **Acceptance Criteria:** A deliberately non-compliant test release is blocked as expected.

### VAL-03 — Failure and Recovery Testing
- **Priority:** Medium
- **Status:** To Do
- **Description:** Validate application failure detection and recovery.
- **Acceptance Criteria:** A controlled failure is detected and recovery is demonstrated.

### VAL-04 — Operational Documentation
- **Priority:** High
- **Status:** To Do
- **Description:** Document deployment, monitoring, incident response, and maintenance procedures.
- **Acceptance Criteria:** An authorized team member can follow the procedures to operate the pilot.

### VAL-05 — Final Demonstration
- **Priority:** High
- **Status:** To Do
- **Description:** Present the pilot platform and demonstrate its end-to-end workflow.
- **Acceptance Criteria:** The platform's agreed capabilities are demonstrated and reviewed.

## 8. Dependencies and Open Decisions

Implementation depends on:

- Selection of two real pilot applications.
- Availability and approval of infrastructure resources.
- Definition of organizational security policies.
- Authorization to access company services and repositories.
- Validation of the dashboard MVP and technology choices.

## 9. Backlog Maintenance

The backlog should be reviewed regularly throughout the internship.

Task status should be updated based on verified implementation results, not planned work.

Suggested statuses:

- To Do
- In Progress
- Blocked
- Ready for Review
- Completed

## 10. Approval Status

**Backlog:** Draft  
**Priorities:** Proposed  
**Pilot applications:** Pending selection  
**Infrastructure:** Pending validation  
**CTO approval:** Pending