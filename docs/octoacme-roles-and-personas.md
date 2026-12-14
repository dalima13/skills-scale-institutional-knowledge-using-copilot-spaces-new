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

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters or Delivery Leads facilitate team events, improve flow, and help remove impediments that prevent reliable delivery.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives
- Identify and remove team-level blockers
- Coach the team on agreed delivery practices and continuous improvement
- Maintain visibility into work-in-progress and team flow

### Accountability and Decision Boundaries
The Scrum Master or Delivery Lead is accountable for team process health and facilitation, not for individual delivery commitments or product priorities. Cross-team dependencies and delivery risks should be escalated to the Project Manager, while backlog priority remains with the Product Manager.

### Interactions with Other Roles
- Works with **Developers** and **QA/Testing** to address blockers and improve flow.
- Coordinates with the **Project Manager** on dependencies, risks, and delivery forecasts.
- Partners with the **Product Manager** to keep backlog items ready and commitments realistic.
- Uses sprint and delivery metrics to support retrospective improvements.

---

## Release Managers

### Role Summary
Release Managers coordinate production readiness and ensure that deployments and release communications follow agreed controls.

### Responsibilities
- Coordinate release windows, approvals, and deployment checklists
- Confirm rollback and incident-mitigation plans
- Coordinate release notes and stakeholder announcements
- Track release readiness across technical, operational, and business teams

### Accountability and Decision Boundaries
The Release Manager owns release coordination and release-governance execution. Technical implementation remains with Developers, quality acceptance with QA/Testing, and final business approval with the Product Manager or Sponsor as defined for the project.

### Interactions with Other Roles
- Works with **Developers** and **QA/Testing** to confirm acceptance criteria, CI status, and smoke-test results.
- Coordinates schedules and communications with the **Project Manager**.
- Partners with **Operations / Support** on monitoring, handoff, rollback, and post-release support.
- Consults **Security / Compliance** for release gates when required.

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts or Requirements Leads clarify business needs and turn them into unambiguous requirements that delivery teams can implement and validate.

### Responsibilities
- Elicit and document business needs and constraints
- Translate outcomes into requirements and acceptance criteria
- Facilitate stakeholder decisions and requirement tradeoffs
- Verify that delivered capabilities satisfy the stated business need

### Accountability and Decision Boundaries
The Business Analyst owns requirement clarity and traceability, not product priority or final acceptance approval. The Product Manager owns prioritization and outcome decisions, while the delivery team assesses feasibility and implementation.

### Interactions with Other Roles
- Partners with the **Product Manager** on priorities, success metrics, and scope.
- Works with **Stakeholders** to clarify needs and resolve tradeoffs.
- Collaborates with **Developers** and **QA/Testing** on requirements, test scenarios, and acceptance criteria.
- Provides decision and requirement context to the **Project Manager** for planning and risk management.

---

## UX / Design Leads

### Role Summary
UX and Design Leads represent customer usability, accessibility, consistency, and product experience throughout delivery.

### Responsibilities
- Lead or coordinate user research and design discovery
- Create interaction and visual designs
- Validate accessibility and usability requirements
- Ensure designs remain consistent across related features

### Accountability and Decision Boundaries
The UX / Design Lead owns the experience and design rationale within agreed product constraints. Final scope and priority remain with the Product Manager, and implementation feasibility remains with Developers.

### Interactions with Other Roles
- Partners with the **Product Manager** on customer outcomes and prioritization.
- Works with **Developers** on feasibility, implementation details, and design quality.
- Collaborates with **QA/Testing** and **Stakeholders** on usability and acceptance validation.
- Raises unresolved experience risks or dependencies to the **Project Manager**.

---

## Data / Analytics Owners

### Role Summary
Data and Analytics Owners define how project outcomes are measured and ensure that teams can use evidence to assess progress and impact.

### Responsibilities
- Define measurement plans and target metrics
- Validate required data collection and reporting
- Review results and identify evidence or data-quality limitations
- Recommend adjustments based on observed outcomes

### Accountability and Decision Boundaries
The Data / Analytics Owner is accountable for measurement quality and interpretation. Product priority and outcome decisions remain with the Product Manager, while implementation of instrumentation belongs to Developers.

### Interactions with Other Roles
- Partners with the **Product Manager** on success metrics and outcome hypotheses.
- Works with **Developers** to define events, instrumentation, and data requirements.
- Provides status and evidence to the **Project Manager** for reporting and decisions.
- Shares findings with **QA/Testing** and stakeholders to validate interpretation and quality.

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads ensure that security, privacy, regulatory, and policy requirements are identified and validated throughout the project.

### Responsibilities
- Define applicable security and compliance requirements
- Advise on threat and control decisions
- Review designs, implementations, and release evidence
- Help teams address findings and document residual risks

### Accountability and Decision Boundaries
The Security / Compliance Lead owns security and compliance guidance and formal review outcomes. Teams remain responsible for implementing controls and addressing findings, while the Executive Sponsor or designated approver owns acceptance of exceptional residual risk.

### Interactions with Other Roles
- Partners with **Developers** and **QA/Testing** on secure implementation and security testing.
- Coordinates release gates and evidence with the **Release Manager**.
- Raises high-impact risks and required decisions to the **Project Manager** and Sponsor.
- Works with **Operations / Support** on incident readiness and ongoing security operations.

---

## Operations / Support Leads

### Role Summary
Operations and Support Leads represent production readiness, observability, service stability, and the needs of users receiving ongoing support.

### Responsibilities
- Define operational readiness and support requirements
- Establish monitoring, alerting, and escalation expectations
- Prepare support documentation and staffing for release
- Coordinate incident handoffs and recurring operational improvements

### Accountability and Decision Boundaries
The Operations / Support Lead owns operational readiness and support processes for the service. Developers own production fixes and instrumentation, while the Release Manager owns release coordination and the Product Manager owns service priority.

### Interactions with Other Roles
- Works with **Developers** and **QA/Testing** on observability, failure modes, and acceptance.
- Partners with the **Release Manager** on deployment, rollback, and handoff.
- Raises operational risks and support impact to the **Project Manager**.
- Supports **Security / Compliance** on operational controls and incident response.

---

## Executive Sponsors

### Role Summary
Executive Sponsors provide strategic direction, organizational support, and authority to resolve high-level decisions and escalations.

### Responsibilities
- Confirm strategic alignment and sponsorship
- Approve or remove major scope and resource constraints
- Resolve escalations that exceed delivery-team authority
- Support stakeholder alignment and organizational change

### Accountability and Decision Boundaries
The Executive Sponsor owns strategic sponsorship and authority for major decisions. Day-to-day prioritization remains with the Product Manager, and delivery coordination remains with the Project Manager.

### Interactions with Other Roles
- Receives status and escalation summaries from the **Project Manager**.
- Aligns outcomes and tradeoffs with the **Product Manager**.
- Engages major **Stakeholders** on approvals and organizational impact.
- Works with **Security / Compliance** and other leads on exceptional risks requiring executive acceptance.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

