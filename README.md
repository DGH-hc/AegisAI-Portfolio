# AegisAI — Infrastructure Security & Automation Platform

## Overview

AegisAI is an independent cybersecurity engineering project
exploring infrastructure automation, security orchestration,
system observability, and automated security validation.

The project evolved from a network automation platform into
a broader environment for investigating infrastructure security,
operational resilience, and security-focused decision-making.

## Engineering Objectives

- Automate infrastructure and network operations.
- Implement authentication and role-based access control.
- Investigate infrastructure failures and security events.
- Explore structured security evidence and decision traceability.
- Integrate security validation into software delivery pipelines.

## Technical Architecture

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI, REST APIs |
| Persistence | PostgreSQL, SQLAlchemy, Alembic |
| Asynchronous execution | Celery, Redis |
| Containerization | Docker, Docker Compose |
| Orchestration | Kubernetes, Helm |
| Observability | Prometheus, Grafana |
| Runtime security | Falco |
| Secret management | HashiCorp Vault |
| Security validation | Ruff, Bandit, Gitleaks, pip-audit |
| CI/CD | GitHub Actions |

## Architectural Flow

```mermaid
flowchart TD
    A[API Client] --> B[FastAPI Application]
    B --> C[Authentication and RBAC]
    B --> D[PostgreSQL]
    B --> E[Redis Broker]
    E --> F[Celery Workers]
    F --> G[Infrastructure Operations]
    B --> H[Prometheus and Grafana]
    G --> I[Security and Operational Signals]
    I --> J[Decision and Response Simulation]
```

## Repository Structure

| Directory | Purpose |
|---|---|
| app/ | Application, authentication and background workers |
| charts/ | Helm deployment configurations |
| k8s/ | Kubernetes infrastructure configurations |
| scripts/ | Automation and security-related utilities |
| tests/ | Validation and regression test modules |
| schemas/ | Structured data contracts |
| rules/ | Decision and security rules |
| decision_playbooks/ | Structured response playbooks |
| action_catalog/ | Action definitions |
| docs/ | Selected engineering documentation |

## Current Development Direction

The next development focus is TrustGate, a proposed deterministic
security gate for inspecting Terraform changes and AWS IAM trust
relationships involving GitHub Actions OIDC.

Its intended purpose is to identify unsafe trust configurations
before infrastructure changes are merged.

TrustGate is currently under development.

## Project Status

This project is an independent development and laboratory
environment, not a production-ready security product.

This repository is a selected source-code snapshot. Original
development history, operational evidence, credentials and
environment-specific material are excluded from this public edition.

Some tests and deployment configurations depend on resources
that are not included in the snapshot. Full reproducibility,
dependency remediation and CI/CD validation remain ongoing.

## Academic Interests

- Cloud and infrastructure security
- Automated security verification
- Identity and access management
- Software supply chain security
- Security decision systems
- Infrastructure resilience
