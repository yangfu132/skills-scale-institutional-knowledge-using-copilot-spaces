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

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator helps the delivery team follow agreed ways of working, resolve impediments, and maintain a sustainable pace.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Remove or escalate team-level impediments
- Protect the team from unclear or competing priorities
- Coach the team on incremental delivery and continuous improvement
- Make delivery risks and workflow constraints visible

### Goals
- Improve predictability and team flow
- Reduce avoidable interruptions and process waste
- Create an environment of psychological safety and active participation

### Interactions with Existing Roles
- Partners with the Project Manager on delivery risks, dependencies, and status
- Helps the Product Manager keep backlog items ready and clearly ordered
- Coordinates with Developers and QA/Testing on planning capacity and acceptance readiness
- Escalates cross-team or stakeholder decisions without bypassing the agreed owner

### Typical Communication
- Daily team ceremonies and focused blocker discussions
- Delivery flow and impediment updates
- Retrospective actions and follow-up

---

## UX Researcher / Designer

### Role Summary
The UX Researcher or Designer connects customer needs with usable product experiences and validates that proposed solutions meet those needs.

### Responsibilities
- Research users, jobs-to-be-done, and usability risks
- Create and test interaction flows, prototypes, and design specifications
- Define accessibility and usability requirements
- Validate designs with users and stakeholder feedback
- Maintain consistency with established design patterns

### Goals
- Improve usability and customer value
- Reduce rework caused by late discovery of user needs
- Ensure accessibility is considered during planning and implementation

### Interactions with Existing Roles
- Works with the Product Manager to turn outcomes and success metrics into validated experiences
- Collaborates with Developers on feasibility and implementation details
- Defines usability acceptance criteria with QA/Testing
- Reviews tradeoffs and customer feedback with the Project Manager and stakeholders

### Typical Communication
- Research findings, prototypes, and design critiques
- Refinement sessions with Product and Engineering
- Usability test results and design acceptance reviews

---

## Technical Lead / Architect

### Role Summary
The Technical Lead or Architect establishes technical direction and helps the team make maintainable, scalable, and reliable implementation decisions.

### Responsibilities
- Define technical approaches and architectural constraints
- Identify integration, scalability, security, and maintainability risks
- Guide design reviews and resolve significant technical tradeoffs
- Improve engineering standards, documentation, and observability
- Support Developers with difficult technical decisions

### Goals
- Deliver reliable and maintainable solutions
- Reduce architectural and integration risk
- Keep implementation aligned with long-term product and operational goals

### Interactions with Existing Roles
- Advises the Product Manager on technical feasibility and delivery tradeoffs
- Helps the Project Manager identify technical dependencies and escalation needs
- Reviews implementation approaches and shares technical guidance with Developers
- Coordinates with QA/Testing on testability and with Security or Operations roles on relevant requirements

### Typical Communication
- Architecture and design reviews
- Technical risk updates
- Implementation guidance and code review

---

## Release Manager / Deployment Owner

### Role Summary
The Release Manager or Deployment Owner coordinates release readiness, deployment execution, rollback planning, and post-release verification.

### Responsibilities
- Maintain release plans and deployment windows
- Confirm that acceptance criteria, tests, approvals, and rollback plans are complete
- Coordinate staged deployments and production verification
- Communicate release status and known issues
- Initiate rollback or incident procedures when required

### Goals
- Reduce deployment risk and release disruption
- Make release readiness and ownership unambiguous
- Restore service quickly when a release fails

### Interactions with Existing Roles
- Coordinates the final release checklist with Developers and QA/Testing
- Works with the Project Manager on scheduling, stakeholder communication, and risks
- Collaborates with Operations/SRE on monitoring and incident readiness
- Confirms support notes and customer communication with Support/Customer Success

### Typical Communication
- Release readiness reviews
- Deployment status updates
- Rollback and post-release verification reports

---

## Business Analyst

### Role Summary
The Business Analyst translates stakeholder needs into clear requirements and resolves ambiguity across business processes and delivery work.

### Responsibilities
- Gather, analyze, and document requirements
- Map current and future workflows
- Clarify acceptance criteria and process rules
- Identify scope, policy, and stakeholder dependencies
- Support prioritization and scope decisions with evidence

### Goals
- Ensure delivered features match real business needs
- Reduce rework caused by ambiguous or incomplete requirements
- Maintain traceability from stakeholder needs to acceptance criteria

### Interactions with Existing Roles
- Acts as a bridge between Stakeholders and the Product Manager
- Converts priorities into clarified backlog details for Developers
- Defines expected behavior and edge cases with QA/Testing
- Helps the Project Manager track requirement dependencies and decisions

### Typical Communication
- Requirements and process documentation
- Stakeholder workshops and backlog refinement
- Acceptance criteria reviews and decision logs

---

## Operations / SRE / Reliability Engineer

### Role Summary
The Operations or SRE role owns operational readiness, observability, reliability goals, and incident response for the services delivered by the project.

### Responsibilities
- Define service-level objectives and operational requirements
- Establish monitoring, alerting, logging, and capacity plans
- Prepare runbooks, incident response, and on-call procedures
- Participate in release verification and rollback decisions
- Review recurring failures and reliability improvements

### Goals
- Improve availability, performance, and incident recovery
- Make operational risks visible before release
- Reduce operational burden for Developers

### Interactions with Existing Roles
- Partners with Developers and the Technical Lead during architecture and implementation
- Works with the Release Manager on deployment and production verification
- Reports operational risks and dependencies to the Project Manager
- Supports QA/Testing with resilience and operational scenarios

### Typical Communication
- Reliability and capacity reviews
- Monitoring dashboards and incident reports
- Runbooks and post-incident retrospectives

---

## Security / Compliance Lead

### Role Summary
The Security or Compliance Lead ensures that project decisions satisfy security, privacy, and regulatory requirements.

### Responsibilities
- Identify applicable security and compliance requirements
- Conduct or coordinate threat models and security reviews
- Define mitigation and evidence requirements
- Support vulnerability remediation and exception decisions
- Track unresolved security and compliance risks

### Goals
- Reduce security and compliance risk
- Make required controls visible early in delivery
- Ensure security validation is complete before release

### Interactions with Existing Roles
- Reviews architecture and implementation plans with the Technical Lead and Developers
- Helps QA/Testing define security validation and evidence
- Communicates material risks and approval needs to the Project Manager and stakeholders
- Coordinates release readiness with the Release Manager

### Typical Communication
- Threat models and risk assessments
- Security review findings
- Compliance evidence and remediation status

---

## Support / Customer Success Representative

### Role Summary
The Support or Customer Success Representative represents customer needs, operational experience, and readiness to adopt or support a released solution.

### Responsibilities
- Collect and summarize customer feedback and known issues
- Define support, training, and documentation needs
- Participate in release readiness and user communication
- Track post-release issues and communicate trends
- Provide customer context for prioritization decisions

### Goals
- Improve customer satisfaction and adoption
- Reduce support surprises at release
- Ensure customer-impacting issues reach the right owner quickly

### Interactions with Existing Roles
- Provides customer evidence and feedback to the Product Manager
- Coordinates launch messaging and known issues with the Project Manager and Release Manager
- Helps Developers and QA/Testing reproduce reported issues
- Raises urgent customer impact through agreed stakeholder or escalation channels

### Typical Communication
- Customer feedback summaries
- Release support and training plans
- Post-release issue trends and escalation updates

---

## Responsibility Summary

| Area | Primary owner | Key collaborators |
| --- | --- | --- |
| Customer outcomes and prioritization | Product Manager | UX Researcher/Designer, Business Analyst, Stakeholders |
| Delivery coordination and risk | Project Manager | Delivery Facilitator, Technical Lead, Release Manager |
| Team flow and impediment removal | Scrum Master / Delivery Facilitator | Project Manager, Developers, QA/Testing |
| Product experience and usability | UX Researcher / Designer | Product Manager, Developers, QA/Testing |
| Technical direction and maintainability | Technical Lead / Architect | Developers, Operations/SRE, Security/Compliance |
| Release readiness and deployment | Release Manager / Deployment Owner | Developers, QA/Testing, Project Manager, Operations/SRE |
| Requirements and process clarity | Business Analyst | Stakeholders, Product Manager, Developers, QA/Testing |
| Quality assurance and testing | QA/Testing | Developers, Product Manager, UX Researcher/Designer |
| Reliability and incident readiness | Operations / SRE | Technical Lead, Developers, Release Manager |
| Security and compliance validation | Security / Compliance Lead | Technical Lead, Developers, QA/Testing |
| Customer support and adoption | Support / Customer Success | Product Manager, Release Manager, Project Manager |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

