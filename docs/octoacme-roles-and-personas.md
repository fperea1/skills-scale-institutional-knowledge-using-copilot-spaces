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

## Technical Leads

### Role Summary
Technical Leads provide technical direction and coordinate engineering decisions across architecture, implementation, integration, and delivery standards.

### Responsibilities
- Guide implementation approaches and resolve technical trade-offs
- Coordinate architecture and integration decisions
- Review technical designs and identify delivery dependencies
- Promote engineering standards and maintainable solutions
- Surface technical risks and recommend mitigations

### Goals
- Deliver reliable, coherent solutions across systems
- Reduce avoidable technical debt and integration failures
- Help developers make consistent decisions within the project constraints

### Typical Communication
- Technical design reviews and architecture discussions
- Developer planning and estimation sessions
- Technical risk updates with Project Managers
- Feasibility and scope discussions with Product Managers

### Interactions with Existing Roles
- With Developers: guides implementation direction, reviews designs, and resolves technical issues.
- With Product Managers: explains feasibility, trade-offs, and delivery options for proposed outcomes.
- With Project Managers: identifies technical dependencies, risks, sequencing needs, and escalation points.
- With QA/Testing and Release Managers: ensures testability and operational readiness are considered in technical decisions.

---

## QA Leads

### Role Summary
QA Leads define and coordinate quality expectations, test coverage, acceptance validation, and release quality gates.

### Responsibilities
- Define the test strategy and quality acceptance approach
- Identify coverage gaps and prioritize defects
- Coordinate manual and automated testing activities
- Define quality gates and validate that acceptance criteria are met
- Surface quality risks and participate in release decisions

### Goals
- Prevent defects from reaching customers
- Provide consistent, evidence-based quality decisions
- Ensure acceptance criteria are testable and validated

### Typical Communication
- Test planning and defect triage
- Acceptance reviews with Product Managers
- Quality risk reports with Project Managers
- Testability and remediation discussions with Developers

### Interactions with Existing Roles
- With Developers: clarifies testability, reproduces defects, and validates fixes.
- With Product Managers: confirms acceptance criteria and prioritizes quality risks against customer outcomes.
- With Project Managers: reports testing status, blocked work, and release readiness.
- With Release Managers and Security Leads: supplies quality evidence and coordinates validation for release and security gates.

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness, deployment activities, rollback planning, and release communications.

### Responsibilities
- Maintain the release plan and deployment window
- Coordinate change readiness and required approvals
- Verify that pre-release checks, smoke tests, and rollback plans are complete
- Coordinate production deployment and post-deployment verification
- Communicate release status to stakeholders

### Goals
- Deliver releases safely and predictably
- Reduce deployment risk and recovery time
- Provide clear release status and escalation paths

### Typical Communication
- Release planning and go/no-go reviews
- Deployment coordination with Developers and QA/Testing
- Schedule and risk updates with Project Managers
- Scope and customer-impact updates with Product Managers

### Interactions with Existing Roles
- With Developers: confirms change readiness, dependencies, deployment steps, and rollback requirements.
- With QA Leads: verifies testing and quality gates before release.
- With Project Managers: coordinates timing, risks, stakeholders, and escalation.
- With Product Managers: aligns release content and communicates customer-facing impact.
- With Change or Service Owners: confirms operational readiness and post-release support.

---

## Security Leads

### Role Summary
Security Leads establish security requirements, coordinate security reviews, and support remediation and incident response.

### Responsibilities
- Define security requirements and risk expectations
- Coordinate threat modeling and security assessments
- Review security findings and prioritize remediation
- Support security incident triage and escalation
- Verify that security controls are included in delivery and release practices

### Goals
- Reduce security risk across the project lifecycle
- Ensure security findings receive clear ownership and timely remediation
- Improve secure design and incident readiness

### Typical Communication
- Threat modeling and security reviews
- Security defect triage with Developers
- Security test coverage discussions with QA Leads
- Risk and escalation reporting with Project Managers

### Interactions with Existing Roles
- With Developers: defines secure implementation requirements and validates remediation.
- With QA Leads: ensures security testing and verification are represented in the quality strategy.
- With Project Managers: identifies security dependencies, constraints, and escalation needs.
- With Release Managers: verifies required security checks and approve or block release based on security policy.

---

## Change or Service Owners

### Role Summary
Change or Service Owners coordinate operational readiness and ensure a delivered change has clear support, documentation, and ongoing ownership.

### Responsibilities
- Assess operational impact and readiness requirements
- Coordinate support enablement, runbooks, and known-issue communication
- Identify ownership, monitoring, and maintenance needs after release
- Facilitate transition from delivery to operations or support
- Track unresolved operational risks and follow-up actions

### Goals
- Reduce operational disruption and support gaps
- Ensure the team is prepared to operate and support the change
- Establish clear post-release ownership

### Typical Communication
- Operational readiness reviews
- Support and stakeholder briefings
- Deployment and rollback coordination with Release Managers
- Operational requirement discussions with Developers

### Interactions with Existing Roles
- With Release Managers: confirms deployment readiness, support coverage, rollback communication, and post-release checks.
- With Developers: defines monitoring, runbook, troubleshooting, and maintenance needs.
- With Product Managers: communicates operational impact and prioritizes follow-up work.
- With Project Managers: identifies operational risks, dependencies, and unresolved transition actions.
- With Stakeholders and Support: provides known issues, documentation, and escalation contacts.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

