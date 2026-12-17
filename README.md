# OctoAcme Project Management Docs

OctoAcme runs projects through a clear lifecycle: initiation, planning, execution, release, and retrospective. Initiation validates the business need with a one-pager that defines the problem, SMART goal, success metrics, stakeholders, milestones, risks, and resource needs. A project moves into planning once the metrics are clear, stakeholders agree on priority, and team availability is confirmed. Planning turns approved work into a prioritized backlog with acceptance criteria, estimates, a Definition of Done, dependencies, a release timeline, and an initial test approach.

Delivery is organized around named ownership and shared personas. The Project Manager coordinates schedules, risks, dependencies, and communications; the Product Manager owns the product outcome, backlog prioritization, and success measures; Developers implement and test the solution; and QA/Testing validates quality and feature acceptance. Stakeholders provide input and approvals. The team uses a project board from Backlog through Ready, In Progress, In Review, QA, and Done, with small pull requests, linked issues, acceptance criteria, CI checks, and at least one approval before merging.

OctoAcme uses regular, lightweight communication to keep work visible and decisions timely. Daily standups focus on progress, blockers, and dependencies; weekly delivery and PM-PdM syncs cover status and risks; demos review completed increments; and monthly stakeholder updates provide broader visibility. Risks and dependencies are maintained in a risk register with impact, likelihood, ownership, mitigation, and status. Teams use a single source of truth, standard weekly and incident updates, and escalating paths from team triage to the PM, Product Lead, and Sponsor, with a separate security incident runbook for security issues.

Quality is built into planning and execution, not treated as a final handoff. The process requires unit and integration tests, end-to-end smoke tests for critical flows, CI-based linting and security scanning, and manual QA when needed. Releases require passing CI and security checks, met acceptance criteria, merged pull requests, release notes, rollback planning, and staging smoke tests; production deployments include post-deploy verification and stakeholder announcements. Failures trigger incident response and rollback when necessary, while retrospectives after sprints, releases, milestones, and incidents identify learnings and convert the top action items into owned, dated backlog work with measurable success criteria.

## Process documents

- [Project management overview](docs/octoacme-project-management-overview.md)
- [Project initiation](docs/octoacme-project-initiation.md)
- [Project planning](docs/octoacme-project-planning.md)
- [Execution and tracking](docs/octoacme-execution-and-tracking.md)
- [Risks and communication](docs/octoacme-risks-and-communication.md)
- [Release and deployment](docs/octoacme-release-and-deployment.md)
- [Retrospective and continuous improvement](docs/octoacme-retrospective-and-continuous-improvement.md)
- [Roles and personas](docs/octoacme-roles-and-personas.md)

