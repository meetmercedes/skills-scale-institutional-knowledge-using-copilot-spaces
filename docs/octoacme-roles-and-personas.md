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

## Technical Lead

### Role Summary
Technical Leads guide design decisions and technical quality for a project. This is a responsibility a team can assign to an experienced Developer rather than a separate position.

### Responsibilities
- Coordinate design decisions and document technical trade-offs
- Identify dependencies and implementation risks early
- Lead design reviews and help Developers with estimates
- Provide rollback and mitigation details for releases

### How they interact with other roles
- **Developers:** collaborates on estimates, design reviews, and implementation approach
- **Project Managers:** provides technical risks and dependencies to track in the risk register and plan
- **Product Managers:** explains scope and technical trade-offs; the Product Manager keeps ownership of backlog priority decisions
- **Release Coordinator:** supplies rollback and mitigation details for release readiness

### Goals
- Make technical decisions visible and well reasoned
- Surface risks before they affect delivery
- Keep the system maintainable as it evolves

### Typical Communication
- Technical design docs and decision records
- Design and code review discussions
- Risk updates in planning and status meetings

---

## QA Lead

### Role Summary
QA Leads coordinate testing and gather evidence that work meets its acceptance criteria. Developers still own their code and automated tests; the QA Lead focuses on risk-based test coverage and verification across the release.

### Responsibilities
- Plan risk-based testing for features and releases
- Gather evidence against acceptance criteria and the Definition of Done
- Flag defects, gaps, and remaining quality risks before release
- Confirm fixes through retesting

### How they interact with other roles
- **Product Managers:** clarifies expected behavior and acceptance criteria
- **Developers:** works together on fixes, test coverage, and retesting
- **Project Managers:** shares verification status and quality risks for status reporting
- **Release Coordinator:** provides verification results and outstanding risks for release decisions

### Goals
- Catch defects before customers do
- Make quality status clear and evidence based
- Reduce last-minute release surprises

### Typical Communication
- Test plans and verification summaries
- Defect reports and PR review comments
- Quality updates in standups and release readiness reviews

---

## Release Coordinator

### Role Summary
Release Coordinators make sure releases are ready, owned, and communicated. They coordinate deployment handoffs using the Release & Deployment Guide. This responsibility can be assigned to an existing team member, such as a Project Manager or Developer.

### Responsibilities
- Track the release checklist and pre-release requirements
- Confirm owners for deployment, post-deploy verification, and rollback
- Coordinate deployment timing and handoffs
- Escalate unresolved readiness gaps instead of overriding the team's release decision process

### How they interact with other roles
- **QA Lead:** collects verification results and remaining risks
- **Technical Lead and Developers:** confirms rollback plans and deployment steps
- **Project Managers:** aligns on release timing and stakeholder updates
- **Product Managers:** confirms release scope and coordinates release notes

### Goals
- Ship releases predictably with clear ownership
- Ensure every release has a tested rollback path
- Keep stakeholders and support informed

### Typical Communication
- Release checklists and release notes
- Deployment announcements to stakeholders and support
- Escalations when readiness criteria are not met

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

