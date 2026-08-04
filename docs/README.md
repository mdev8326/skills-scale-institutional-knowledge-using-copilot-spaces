# OctoAcme Project Management Docs

This README collects links to the OctoAcme project management process documents and provides a short summary of how OctoAcme runs projects, focusing on initiation, planning, execution, release, retrospectives, risk management, and roles.

OctoAcme organizes work into distinct lifecycle stages: Initiation, Planning, Execution, Release, and Retrospective. Initiation captures the problem statement, stakeholders, success metrics, and a lightweight One-pager to decide go/no‑go before committing resources. Planning breaks approved work into a prioritized backlog with acceptance criteria, estimates, a Definition of Done, and a release/milestone plan while identifying dependencies and risks in a simple Risk Register.

Day-to-day execution uses a project board (Backlog → Ready → In Progress → In Review → QA → Done) and a disciplined Pull Request workflow that favors small, focused PRs, links PRs to issues and acceptance criteria, and requires CI checks (tests, linting, security scans) and approvals before merging. Team rhythm includes short daily standups for progress and blockers, a weekly delivery sync for progress and risks, and demos at the end of sprints or milestones to validate outcomes with stakeholders.

Roles are explicit: Product Managers define outcomes and prioritize the backlog; Project Managers coordinate delivery, schedules, risks, and communications; Developers implement and test features; QA validates acceptance criteria and executes manual or automated tests as needed; Stakeholders provide input and approvals. Quality practices include unit and integration tests, end‑to‑end smoke tests for critical flows, security scanning in CI, and pre‑release checks (release notes, rollback plans, and smoke tests on staging). Retrospectives capture learnings and convert action items into backlog work; risk management and escalation paths are used to surface and address blockers.

Docs

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation Guide](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution & Tracking](octoacme-execution-and-tracking.md)
- [Release & Deployment Guide](octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Risk Management & Communication](octoacme-risks-and-communication.md)
- [Roles & Personas](octoacme-roles-and-personas.md)
