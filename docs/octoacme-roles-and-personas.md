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

## UX/Design Leads

### Role Summary
UX/Design Leads own user research, experience design, usability testing, and design quality. They ensure solutions are understandable and usable while balancing customer needs, technical constraints, and delivery goals.

### Responsibilities
- Plan and conduct user research and usability testing
- Translate customer needs into workflows, prototypes, and design specifications
- Maintain accessibility and design-quality standards
- Partner on prioritization, acceptance criteria, and solution validation
- Identify design risks and unresolved customer assumptions

### Goals
- Deliver usable, accessible, and coherent experiences
- Ground product decisions in validated customer needs
- Reduce rework caused by unclear or late design decisions

### Typical Communication
- Discovery sessions and design reviews
- Prototypes, research findings, and annotated specifications
- Design critique and handoff discussions with engineering

### Interactions and Handoffs
- UX/Design Leads work with **Product Managers** to define customer problems and validate proposed priorities.
- They work with **Developers** on feasibility and implementation details and review delivered experiences against design intent.
- They give **Project Managers** early visibility into discovery activities, design dependencies, and review milestones.
- UX decisions or unresolved usability risks are escalated through the Project Manager or Product Manager when they affect scope, schedule, or product direction.

---

## QA/Test Leads

### Role Summary
QA/Test Leads define testing strategy and quality gates. They ensure the team has the coverage, environments, and evidence needed to release reliable software.

### Responsibilities
- Define test plans, quality metrics, and automated-test coverage
- Establish entry and exit criteria for testing and release readiness
- Coordinate exploratory, integration, performance, security, and regression testing
- Track defects and verify that fixes meet acceptance criteria
- Identify quality risks and testing dependencies

### Goals
- Prevent defects from reaching customers
- Provide consistent, evidence-based release readiness decisions
- Increase test automation and reduce manual regression effort

### Typical Communication
- Test planning and defect triage
- Quality dashboards and release-readiness reports
- Test evidence, regression reports, and go/no-go recommendations

### Interactions and Handoffs
- QA/Test Leads work with **Developers** to improve testability and resolve defects.
- They align acceptance criteria and edge cases with **Product Managers**.
- They provide **Project Managers** with test schedules, quality risks, and release dependencies.
- The QA/Test Lead recommends release readiness; final scope or business trade-offs remain with the Product Manager and delivery team.

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads protect customer and organizational assets by defining security and compliance expectations, reviewing risks, and coordinating required controls.

### Responsibilities
- Lead threat modeling and security or compliance assessments
- Define control requirements and evidence needed for approvals
- Review high-risk designs and critical releases
- Track remediation plans and residual risk
- Advise on privacy, regulatory, and contractual obligations

### Goals
- Reduce security and compliance exposure
- Make risk decisions explicit and auditable
- Integrate required controls without avoidable delivery delays

### Typical Communication
- Threat-model and control-review sessions
- Risk assessments and remediation tracking
- Compliance evidence and decision logs

### Interactions and Handoffs
- Security/Compliance Leads advise **Developers** on secure implementation and remediation.
- They partner with **Product Managers** on privacy, regulatory, and customer-impact trade-offs.
- They identify review dependencies and escalations for **Project Managers**.
- Risk acceptance is documented and escalated to the appropriate organizational authority; unresolved blocking risks are included in project status and release decisions.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define measurement, instrumentation, and analysis approaches. They ensure project outcomes can be observed and validated with reliable data.

### Responsibilities
- Define success metrics and experiment plans
- Specify telemetry and data-quality requirements
- Validate event tracking and reporting implementation
- Analyze outcomes and communicate findings
- Identify measurement gaps and data risks

### Goals
- Produce trusted evidence about customer and business outcomes
- Ensure required telemetry is available before launch
- Improve the speed and accuracy of decisions

### Typical Communication
- Metric and instrumentation reviews
- Experiment plans and analysis reports
- Data-quality findings and outcome readouts

### Interactions and Handoffs
- Data/Analytics Leads collaborate with **Product Managers** to define success measures and interpret outcomes.
- They work with **Developers** to implement and validate telemetry.
- They inform **Project Managers** of analytics dependencies, reporting readiness, and data risks.
- Analytical findings are handed back to the Product Manager for prioritization and to the delivery team for follow-up actions.

---

## Release/Change Managers

### Role Summary
Release/Change Managers coordinate release readiness, approvals, operational handoffs, and change communication. They help teams deliver changes safely and consistently.

### Responsibilities
- Coordinate release schedules and change approvals
- Review rollback, deployment, monitoring, and support plans
- Communicate change impact to affected stakeholders
- Track release checkpoints and operational readiness
- Facilitate incident or rollback decisions as needed

### Goals
- Complete changes with minimal disruption
- Ensure operational teams and stakeholders are prepared
- Maintain clear rollback and recovery paths

### Typical Communication
- Release and change-control meetings
- Release checklists and stakeholder notices
- Deployment windows and go/no-go updates

### Interactions and Handoffs
- Release/Change Managers align schedules and risks with **Project Managers**.
- They coordinate deployment details and rollback readiness with **Developers**.
- They confirm test evidence and go-live criteria with **QA/Test Leads**.
- They coordinate customer impact and operational readiness with **Customer Success/Support Leads** and other stakeholders.
- The Release/Change Manager confirms operational readiness but does not replace the Product Manager's scope decisions or the team's technical ownership.

---

## Engineering/Technical Leads

### Role Summary
Engineering/Technical Leads provide technical direction, architecture guidance, and cross-team coordination. They help the team make feasible, maintainable implementation decisions.

### Responsibilities
- Define technical approaches and architecture principles
- Review significant designs and implementation risks
- Guide estimation and sequencing of technical work
- Coordinate dependencies across teams or services
- Promote engineering quality and knowledge sharing

### Goals
- Maintain a scalable, reliable technical direction
- Resolve technical ambiguity early
- Balance delivery speed with maintainability and operational risk

### Typical Communication
- Architecture and design reviews
- Technical planning and dependency discussions
- Code-review escalation and engineering status updates

### Interactions and Handoffs
- Engineering/Technical Leads guide **Developers** on architecture, implementation quality, and technical trade-offs.
- They work with **Project Managers** to identify and sequence technical dependencies and risks.
- They partner with **Product Managers** to explain feasibility, estimates, and scope alternatives.
- Technical decisions that materially affect product direction or cost are surfaced to Product and Project Managers for alignment.

---

## Customer Success/Support Leads

### Role Summary
Customer Success/Support Leads represent customer adoption and support needs throughout delivery. They bring real customer feedback, known issues, and readiness concerns into planning and rollout.

### Responsibilities
- Gather and communicate customer feedback and recurring support issues
- Assess adoption and operational readiness for planned changes
- Coordinate customer-facing documentation and support enablement
- Track post-launch issues and customer impact
- Escalate adoption risks and urgent customer concerns

### Goals
- Improve successful customer adoption
- Reduce avoidable support demand and customer disruption
- Ensure customer feedback reaches product and delivery decisions

### Typical Communication
- Customer-readiness reviews and support briefings
- Feedback summaries and issue trends
- Rollout updates and post-launch retrospectives

### Interactions and Handoffs
- Customer Success/Support Leads help **Product Managers** validate needs, prioritization, and outcome signals.
- They work with **Project Managers** on rollout planning and stakeholder communications.
- They coordinate operational readiness and customer impact with **Release/Change Managers**.
- They share implementation concerns with **Developers** and testing gaps with **QA/Test Leads**.
- High-impact or unresolved customer issues are escalated through the Project Manager and Product Manager for prioritization and response.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

