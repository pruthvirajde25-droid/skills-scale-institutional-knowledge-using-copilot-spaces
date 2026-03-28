# OctoAcme Project Management — README

## Overview

This README serves as a centralized entry point for all project management processes used by OctoAcme. Here, you'll find quick links to extensive guides as well as a concise summary of OctoAcme's project management approach, workflows, roles, communication strategies, and quality practices.

## OctoAcme Project Management Processes — Summary

OctoAcme employs a structured, iterative project management approach designed around customer value delivery, clear ownership, and data-informed decision-making. The framework spans five major lifecycle phases: Initiation, Planning, Execution, Release, and Retrospective. At its foundation are three core roles—Project Manager (PM), Product Manager (PdM), and delivery team members (Developers, QA/Testing)—who collaborate with stakeholders to transform business needs into shippable increments. The methodology emphasizes psychological safety, transparency through a single source of truth, and continuous learning through retrospectives and measured action items.

OctoAcme projects follow disciplined workflows with small pull requests (≤400 lines), automated CI testing and linting, and at least one approval before merging. Progress is tracked daily through standups, weekly delivery syncs, and visual project boards (GitHub Projects). Release activities are gated by pre-release checklists, staged deployment, and post-deploy verification. Throughout the lifecycle, risks are captured in a Risk Register and escalated through defined levels: team triage, PM-to-Product Lead, and sponsor-level escalation for business-impacting issues. Communication cadence is structured to maintain alignment through weekly syncs, twice-weekly standups, and monthly stakeholder updates.

Quality is embedded throughout the execution cycle via unit tests for new logic, integration tests where applicable, and end-to-end smoke tests for critical flows before release. CI pipelines enforce automated testing and security scanning as gating functions. Manual QA is applied for feature acceptance when needed. After each sprint, release, or milestone, the team conducts a retrospective (45–75 minutes) to identify improvements and generate 2–3 prioritized action items with clear owners and due dates. These improvements feed back into the project backlog, creating a virtuous cycle of measured, iterative enhancement that drives continuous organizational learning and repeatable delivery excellence.

## 📄 Key Process Docs

- [Project Management Overview](./octoacme-project-management-overview.md) — Core principles, roles, and lifecycle
- [Project Initiation Guide](./octoacme-project-initiation.md) — Starting new projects and one-pager template
- [Project Planning](./octoacme-project-planning.md) — Backlog, estimation, and risk management
- [Execution & Tracking](./octoacme-execution-and-tracking.md) — Day-to-day delivery rhythm and quality
- [Risk Management & Communication](./octoacme-risks-and-communication.md) — Risk registers and stakeholder communications
- [Release & Deployment](./octoacme-release-and-deployment.md) — Release checklists and deployment process
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) — Capturing learnings and improvements
- [Roles & Personas](./octoacme-roles-and-personas.md) — Role definitions and responsibilities

_Keep this list up to date as new documentation is added to the process._

## Getting Started

**For new team members:** Start with the [Project Management Overview](./octoacme-project-management-overview.md) to understand our core principles and roles, then explore the phase-specific guides as needed.

**For project leads:** Use the [Project Initiation Guide](./octoacme-project-initiation.md) to begin a new project, and refer to phase-specific docs throughout the project lifecycle.

**For continuous improvement:** Review the [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) guide to capture learnings and drive iterative enhancements.
