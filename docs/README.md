# OctoAcme Project Management Docs

## Overview
OctoAcme follows a structured, iterative project management approach focused on customer value, clear ownership, and continuous improvement. This folder is the canonical entry point for the project management process documents used across OctoAcme projects.

Use this README to quickly find the right process document for each phase of work and to understand core principles and how to contribute updates.

## Brief Process Overview
OctoAcme uses a five-stage project lifecycle: Initiation, Planning, Execution & Tracking, Release & Deployment, and Retrospective & Continuous Improvement. Each stage has clear artifacts and responsibilities:

- Initiation: validate the problem, create a one-pager, align stakeholders, and decide go/no-go.
- Planning: build a prioritized backlog, estimate effort, identify dependencies, and define the Definition of Done.
- Execution & Tracking: run sprints/iterations, use project boards and PR workflows, track velocity and risks, and maintain CI/QA.
- Release & Deployment: prepare release notes, run pre-release checks and smoke tests, deploy via an automated pipeline when possible, and have rollback plans.
- Retrospective: capture learnings, create action items, and measure impact.

## Core Principles
- Customer-first: prioritize customer value and usability.
- Iterative delivery: deliver small, testable increments.
- Clear ownership: each project has a named PM and Product Lead.
- Data-informed: measure impact and iterate based on evidence.
- Psychological safety: encourage feedback and learning.

## Quick Navigation
- [Project Management Overview](./octoacme-project-management-overview.md)
- [Project Initiation](./octoacme-project-initiation.md)
- [Project Planning](./octoacme-project-planning.md)
- [Execution & Tracking](./octoacme-execution-and-tracking.md)
- [Risk Management & Communication](./octoacme-risks-and-communication.md)
- [Release & Deployment](./octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
- [Roles & Personas](./octoacme-roles-and-personas.md)

## Project Lifecycle (Where to look)
1. Initiation — Start here when evaluating a new idea or feature.
   - See: Project Initiation
   - Key outputs: One-pager, stakeholder list, initial timeline, decision gate

2. Planning — After initiation approval, use the planning doc to create a deliverable plan.
   - See: Project Planning
   - Key outputs: prioritized backlog, release plan, Definition of Done, risk register

3. Execution & Tracking — During active delivery, follow the execution guide.
   - See: Execution & Tracking
   - Key outputs: standups, delivery cadence, CI/PR conventions, metrics

4. Release & Deployment — When ready to ship, follow the release checklist and playbooks.
   - See: Release & Deployment
   - Key outputs: release notes, smoke tests, rollback plan

5. Retrospective & Continuous Improvement — After milestones or incidents, capture learnings and actions.
   - See: Retrospective & Continuous Improvement
   - Key outputs: action items, follow-ups, measurable improvements

## Cross-cutting Guidance
- Roles, responsibilities, and communication cadence are summarized in Project Management Overview.
- Use Roles & Personas for role-specific expectations and communication patterns.
- Record and monitor risks in the Risk Management & Communication doc.

## How to Use These Docs
- Newcomers: Read the Project Management Overview first (10–15 minutes) to get the mental model.
- PMs/PdMs: Use Initiation and Planning during early work, keep the One-pager and risk register updated in the project repo.
- Delivery Teams: Follow Execution & Tracking during development and consult Release & Deployment before shipping.
- After release or incident: Run a Retrospective and add action items to the backlog.

## How to Propose Changes
To propose edits or new content for these process documents, please use the "Add Content to Project Management Process Docs" issue template:
- .github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml

That template collects: which doc to update, a summary of changes, rationale, suggested text, and acceptance criteria.

## Acceptance Criteria for this folder
- Documents are discoverable from this README.
- Each process doc contains scope, purpose, and actionable steps.
- Changes to process docs follow the issue template and are reviewed by stakeholders when necessary.

---

This pull request adds the new docs/README.md as requested in issue #2. It provides a central index plus a short overview of OctoAcme's project management processes.
