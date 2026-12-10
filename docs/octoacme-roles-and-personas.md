# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Manager

### Role Summary
The Release Manager coordinates release planning and readiness, validates deployment and rollback plans, and communicates go/no-go status.

### Responsibilities
- Coordinate release plans, deployment windows, and stakeholder communications
- Validate deployment, smoke test, monitoring, and rollback readiness
- Facilitate go/no-go decisions using evidence from the delivery team
- Track release risks and unresolved blockers through deployment and verification

### Interactions and Accountability
- Works with the **Project Manager** on schedules, dependencies, and risks.
- Works with **Developers** to confirm deployment readiness and technical rollback options.
- Works with the **QA/Test Lead** to review validation results and quality evidence.
- Works with **Security/Compliance Partners** to confirm required checks are complete.
- Communicates release status to **Stakeholder/Customer Representatives** and other stakeholders.

---

## QA/Test Lead

### Role Summary
The QA/Test Lead defines test strategy and coverage, coordinates test execution, reports defects and quality risks, and supports release readiness.

### Responsibilities
- Define test scope, strategy, environments, and coverage
- Coordinate test execution and defect triage
- Report quality risks, test status, and residual issues clearly
- Support acceptance and release readiness with objective evidence

### Interactions and Accountability
- Works with the **Product Manager** to clarify acceptance criteria and risk-based priorities.
- Works with **Developers** to reproduce defects and verify fixes.
- Works with the **Project Manager** to align testing milestones, dependencies, and blockers.
- Works with the **Release Manager** to provide go/no-go evidence and confirm post-deploy verification.
- Shares relevant quality outcomes with **Stakeholder/Customer Representatives**.

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator enables predictable collaboration by facilitating ceremonies, identifying delivery impediments, and coaching continuous improvement.

### Responsibilities
- Facilitate delivery ceremonies and keep discussions outcome-oriented
- Identify, escalate, and help resolve delivery impediments
- Coach the team on healthy backlog, review, and improvement practices
- Maintain a learning focus across retrospectives and follow-up actions

### Interactions and Accountability
- Supports **Developers** in resolving blockers and sustaining sustainable flow.
- Coordinates with the **Project Manager** on plans, dependencies, and delivery risks.
- Helps the **Product Manager** maintain stakeholder alignment and clarify backlog participation.
- Partners with the **QA/Test Lead** and **Release Manager** to keep quality and release activities visible.

---

## Stakeholder / Customer Representative

### Role Summary
The Stakeholder or Customer Representative provides domain and customer context, validates requirements and priorities, and participates in reviews and decisions within agreed authority.

### Responsibilities
- Communicate customer, business, or domain needs and constraints
- Validate requirements, priorities, and proposed outcomes
- Participate in demonstrations, reviews, and decision forums
- Provide timely feedback and escalate organizational constraints

### Interactions and Accountability
- Communicates needs and feedback to the **Product Manager** for backlog and roadmap decisions.
- Reviews outcomes with **Developers**, the **QA/Test Lead**, and delivery leads.
- Provides decision context and timely updates to **Project Managers** and leadership.
- Supports the **Release Manager** by confirming stakeholder readiness and communicating release concerns.

---

## Security / Compliance Partner

### Role Summary
The Security or Compliance Partner defines applicable controls and compliance requirements, coordinates reviews, and advises on risk acceptance and remediation.

### Responsibilities
- Identify relevant security, privacy, legal, and compliance obligations
- Perform or coordinate assessments and required reviews
- Advise teams on control implementation and risk remediation
- Document recommendations and decisions for auditability

### Interactions and Accountability
- Works with **Developers** on secure implementation and remediation.
- Works with the **Product Manager** on scope and trade-offs where controls affect product decisions.
- Works with the **Project Manager** on timelines, evidence requirements, and unresolved risks.
- Works with the **Release Manager** and **QA/Test Lead** on release gates and validation evidence.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
