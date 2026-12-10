# OctoAcme Project Management Docs

This README provides an entry point to OctoAcme's project management guidance and a brief overview of how projects are initiated, planned, delivered, released, and improved.

## Project management process overview

OctoAcme uses an iterative lifecycle based on clear ownership, measurable outcomes, and incremental delivery. Work begins with initiation, where teams confirm the business need, define success metrics, identify stakeholders, and assess the proposed timeline and risks. Approved initiatives move into planning, where teams prioritize backlog items, estimate scope, define acceptance criteria and the Definition of Done, identify dependencies, and establish release milestones.

During execution, teams use a shared project board to make work visible across Backlog, Ready, In Progress, In Review, QA, and Done. Developers implement small, reviewable pull requests that are linked to issues and acceptance criteria, with CI running tests and linting before review. Project Managers coordinate delivery, schedules, risks, dependencies, and status; Product Managers prioritize the roadmap and validate outcomes; Developers build and test features; and QA validates quality and feature acceptance. Stakeholders provide approvals and subject-matter input.

Communication is built around a regular rhythm: daily standups for blockers and progress, weekly delivery and PM/Product syncs, milestone demos, and stakeholder updates. A single source of truth records status and decisions, while the risk register identifies impact, likelihood, ownership, mitigation, and status. Escalation proceeds from team triage to the Project Manager, Product Lead, and Sponsor as needed, with security incidents following the dedicated security runbook.

Quality is addressed throughout delivery. Unit, integration, and end-to-end smoke tests complement automated CI and security scanning, while manual QA is used when appropriate. Releases require acceptance criteria to be met, CI and security checks to pass, release notes and rollback plans to be prepared, staging and smoke verification to succeed, and post-deployment checks to confirm stability. Retrospectives after sprints, releases, milestones, or incidents convert lessons into prioritized, owned action items for continuous improvement.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution and Tracking](octoacme-execution-and-tracking.md)
- [Risk Management and Communication](octoacme-risks-and-communication.md)
- [Release and Deployment](octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](octoacme-roles-and-personas.md)
