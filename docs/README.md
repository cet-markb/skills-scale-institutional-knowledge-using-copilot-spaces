# OctoAcme Project Management Documentation

## Overview

OctoAcme follows a structured, lifecycle-driven approach to project management that spans five key phases: **Initiation, Planning, Execution, Release, and Retrospective**. Every project begins with a lightweight one-pager that captures the problem statement, SMART goals, success metrics, and stakeholder alignment before any planning begins. Work only advances to the planning phase once success metrics are clear, stakeholders agree on priority, and team availability is confirmed. During planning, the team breaks work into shippable increments, builds a prioritized backlog with acceptance criteria, defines a "Definition of Done," and captures risks and dependencies in a Risk Register — ensuring the team enters execution with a shared, actionable plan.

Day-to-day execution is governed by a consistent **team rhythm and workflow discipline**. The team holds 15-minute daily standups focused on progress, blockers, and dependencies, a weekly delivery sync, and end-of-sprint demos. Work flows through a GitHub Projects board (Backlog → Ready → In Progress → In Review → QA → Done), with Pull Requests kept small (≤400 lines where possible), linked to issues, and requiring at least one approval before merging. Quality is embedded throughout: unit, integration, and end-to-end smoke tests run in CI alongside security scanning, with manual QA reserved for feature acceptance. Blockers are triaged through a three-level escalation path — from team standup, to PM/Product Lead, to sponsor-level — keeping issues from lingering unresolved.

OctoAcme's **roles and communication model** ensure clear ownership and consistent information flow. Three core delivery personas — Developers, Product Managers, and Project Managers — each have well-defined responsibilities. PMs own delivery coordination, timelines, and risk management; PdMs own the product vision, backlog prioritization, and outcome measurement; Developers implement, test, and contribute to design and estimation. Communication is structured around a weekly PM/PdM sync, twice-weekly standups, monthly stakeholder updates, and a single source of truth (project README or release doc) for status. Risk communication follows a standard weekly status template and an incident communication template for urgent issues, with escalation paths that route from team-level triage up to the project sponsor for business-impacting concerns.

Finally, OctoAcme treats **releasing and learning as first-class activities**. Releases — whether patch, minor, or major — require all acceptance criteria met, passing CI and security scans, drafted release notes, smoke tests, and a documented rollback plan before deployment. Post-deploy verifications and stakeholder announcements close the release loop. After each sprint, release, or milestone, the team runs a timeboxed retrospective (45–75 minutes) structured around what went well, what could improve, and 2–3 actionable improvements with named owners and due dates. Those action items feed back into the project backlog and are reviewed at weekly PM syncs, creating a continuous improvement cycle that compounds team effectiveness over time.

## Document Index

| Document | Description |
|---|---|
| [Project Management Overview](octoacme-project-management-overview.md) | High-level introduction to OctoAcme's approach, roles, and key artifacts |
| [Project Initiation](octoacme-project-initiation.md) | Steps to validate and authorize new work |
| [Project Planning](octoacme-project-planning.md) | Turning an approved initiative into an actionable plan |
| [Execution & Tracking](octoacme-execution-and-tracking.md) | Day-to-day delivery management and progress tracking |
| [Risk Management & Communication](octoacme-risks-and-communication.md) | Identifying, managing, and communicating risks |
| [Release & Deployment](octoacme-release-and-deployment.md) | Standardized release and deployment procedures |
| [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Capturing learnings and driving iterative improvement |
| [Roles & Personas](octoacme-roles-and-personas.md) | Definitions of team roles used across OctoAcme projects |
