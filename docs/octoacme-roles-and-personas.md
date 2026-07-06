# OctoAcme Personas (expanded)

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises, with additional cross-functional personas to improve clarity and handoffs.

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

### Handoffs / Typical Contacts
- Product Manager (for acceptance criteria and priorities)
- Project Manager (for delivery coordination)
- QA/Testing (for verification)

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

## Release Engineer

### Role Summary
Owns release engineering, CI/CD pipeline health, release automation, rollback plans, and pre-release verification steps.

### Responsibilities
- Maintain release pipelines and automation; validate release artifacts before deploy
- Run pre-release verification and coordinate smoke tests
- Produce rollback and mitigation steps for each release
- Track pipeline reliability metrics and surface systemic issues

### Interactions / Handoffs
- Works with Developers for pipeline changes and artifact builds
- Coordinates release windows with Product Manager and Project Manager
- Executes or coordinates smoke tests with QA
- Notifies Support Liaison / On-call and hands off monitoring checks post-release

### Typical Communication Channels
- Release channel in chat, release ticket/PR, and runbook links

---

## Design Lead (or Design Representative)

### Role Summary
Ensures UX consistency and validates major design changes before acceptance.

### Responsibilities
- Review/approve UX changes that affect product flows
- Provide design clarifications to Developers during implementation

### Interactions
- Works with Product Managers on acceptance criteria and Developers during implementation; consults Researchers for validation

---

## Data Analyst / Metrics Owner

### Role Summary
Owns success metrics, dashboards, and instrumentation to measure outcomes.

### Responsibilities
- Define and maintain key metrics and dashboards
- Ensure instrumentation is implemented and validated before releases
- Support experiments and interpret results for stakeholders

### Interactions
- Partners with Product Managers on success criteria, Developers on instrumentation, and stakeholders on metric interpretation

---

## Support Liaison (or Customer Operations Representative)

### Role Summary
Bridges support/ops and product teams; triages customer issues and ensures feedback is tracked.

### Responsibilities
- Triage customer incidents, create issues with reproducible context, and ensure follow-up tasks enter backlog
- Coordinate communications to stakeholders for customer-impacting issues

### Interactions
- Escalates to Product Manager/Developers, works with Data Analyst for telemetry, and coordinates post-incident communication

---

## Security / Compliance Contact

### Role Summary
Ensures security and compliance checks are included in planning and release activities.

### Responsibilities
- Provide security review and required compliance checks during planning and before release
- Maintain the security checklist and advise on mitigation steps

### Interactions
- Engages with Product Managers during planning; with Developers for secure implementation; with Security on incidents

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
