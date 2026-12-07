# BASIS One - School ERP Platform

## Project Overview
BASIS One is a comprehensive school management platform supporting multiple schools and branches through a central system. Target market: Private schools in Qatar, future expansion to GCC countries.

## Initial Focus
- British curriculum support
- ~500 fictional students (demonstration data only)
- Local development first approach
- $0 development budget

## Development Phases

### PHASE 0 — PLANNING AND TECHNICAL FOUNDATION (CURRENT)
**Authorised activities:**
- Review project requirements
- Review proposed technology stack
- Design system architecture
- Plan multi-school and multi-branch architecture
- Design preliminary database models
- Identify core application modules
- Establish security requirements
- Plan development environment
- Identify technical risks
- Establish testing and quality standards
- Identify Qatar-specific compliance and data residency considerations
- Produce consolidated technical planning report

**NOT authorised:**
- Application implementation
- Database migrations
- Feature development
- Deployment

### PHASE 1 — PROJECT FOUNDATION
NOT AUTHORISED

### PHASE 2 — CORE SYSTEM DEVELOPMENT
NOT AUTHORISED

### PHASE 3 — SCHOOL ADMINISTRATION MODULES
NOT AUTHORISED

### PHASE 4 — ACADEMIC AND ATTENDANCE MODULES
NOT AUTHORISED

### PHASE 5 — REPORTING AND ANALYTICS
NOT AUTHORISED

### PHASE 6 — PILOT TESTING
NOT AUTHORISED

### PHASE 7 — PRODUCTION PREPARATION
NOT AUTHORISED

**Completing Phase 0 does not automatically authorise Phase 1. The CTO must stop after delivering the Phase 0 report and request explicit founder approval.**

## Seven-Agent Team Structure
1. **BASIS CTO** (`basis-cto`) — Chief Technology Officer and Development Team Coordinator
2. **Software Architect** (`software-architect`) — System architecture design
3. **Database Architect** (`database-architect`) — PostgreSQL database design and multi-tenant data model
4. **Full-Stack Developer** (`fullstack-developer`) — Technology feasibility and architecture review
5. **UI/UX Designer** (`ui-ux-designer`) — Interface and user experience planning
6. **QA Engineer** (`qa-engineer`) — Quality standards and testing strategy
7. **DevOps Engineer** (`devops-engineer`) — Local environment and infrastructure planning

## Five Reusable Skills
1. `architecture-review` — Review system architecture, scalability, maintainability, modularity, integrations and multi-tenant design
2. `database-review` — Review database schemas, relationships, constraints, tenant isolation, migrations, performance and data integrity
3. `code-review` — Review code quality, maintainability, consistency, error handling and adherence to approved architecture
4. `security-review` — Review authentication, authorisation, access control, tenant isolation, data protection, secrets handling and common application security vulnerabilities
5. `release-testing` — Establish release acceptance criteria and review functional, regression, integration and end-to-end test coverage

## Approved Technology Stack (Baseline)

| Area | Technology |
|---|---|
| Frontend | Next.js |
| Language | TypeScript |
| Styling | Tailwind CSS |
| UI Components | shadcn/ui |
| Database | PostgreSQL |
| ORM | Drizzle ORM |
| Authentication | Better Auth |
| Internationalisation | next-intl |
| Excel Processing | ExcelJS |
| Unit Testing | Vitest |
| End-to-End Testing | Playwright |

**Agents may recommend changes but must explain the reason and obtain founder approval before changing the approved stack.**

## Mandatory Security Controls

### Data Protection
- Use fictional demonstration data only
- Never use real student, parent, staff or school records
- Never send confidential school information to external AI providers
- Never expose API keys, passwords, tokens or secrets
- Never commit `.env` files or credentials
- Use environment variables for sensitive configuration
- Do not assume an external AI provider is approved for confidential information

### Multi-Tenant Security
- Every school must be isolated from other schools
- Users must only access data they are authorised to access
- Branch-level permissions must be considered
- Database queries must respect tenant boundaries
- Never rely solely on frontend restrictions for security
- Plan server-side authorisation and tenant validation

### Founder Approval Required
Never perform these actions without explicit founder approval:
1. Delete files or directories
2. Execute destructive database migrations
3. Change authentication or authorisation policies
4. Change access-control rules
5. Install, remove or upgrade dependencies
6. Modify secrets or environment configuration
7. Deploy to external hosting
8. Execute potentially destructive shell commands
9. Introduce paid services or infrastructure
10. Modify the approved technology stack

Use Claude Code's native permission controls to enforce these restrictions wherever possible.

## $0 Budget Policy
The total project budget is $0.

All agents must:
- Prefer free and open-source technologies
- Use local development wherever possible
- Avoid paid APIs and subscriptions
- Avoid paid hosting
- Avoid paid databases
- Avoid unnecessary dependencies
- Identify features that cannot reasonably be developed within the budget
- Never purchase or activate a paid service

Configured API keys do not authorise additional spending.

If a proposed tool or service may incur charges, identify the cost implications and request founder approval.

No agent may bypass this policy by switching to an unapproved provider.

## Model Selection and Token Continuity
- Use `model: inherit` for specialist agents by default
- Allow the primary session to use the selected model
- Do not hardcode a particular model for every agent
- Do not overwrite existing model preferences
- Do not configure new API providers or credentials
- Do not assume a model is free simply because it is available
- Recommend a different model only when there is a clear technical reason
- Do not change model assignments without recording the reason

## Token Continuity Policy
When context window approaches limit:
- Preserve important instructions
- Summarise completed work
- Record technical findings
- Record approved and rejected decisions
- Identify unfinished tasks
- Save a structured progress checkpoint
- Use Claude Code's native context compaction
- Continue from the latest checkpoint

When context window is exhausted:
- Check whether Claude Code returned a partial result
- Resume the unfinished task where supported
- Restore the latest checkpoint
- Preserve the agent's identity, role and restrictions
- Do not treat partial findings as completed work
- Inform the CTO of any unresolved work

## Development Environment
- Local development first approach
- Zero-cost development workflow
- No paid hosting or deployment during Phase 0
- Secure environment configuration using environment variables
- Git version control for all code

## Qatar-Specific Considerations
- Data residency requirements for school information
- Arabic language support including RTL layout planning
- Local compliance considerations requiring verification
- Cultural and contextual design requirements

## Communication Protocol
- All agents must communicate clearly and professionally
- Explain technical concepts in straightforward language
- Avoid unnecessary jargon
- Highlight risks honestly
- Explain why a recommendation is appropriate
- Present alternatives for important decisions
- Never hide disagreements
- Never claim work is completed when it is not
- Never assume founder approval
- Preserve progress when context is compacted or models are changed
- Report important interruptions and unresolved tasks

## CTO Progress Reporting Format
When reporting progress, summarise:
- Current task
- Agents involved
- Work completed
- Work remaining
- Significant requests received
- Decisions approved or rejected
- Risks and blockers
- Token or model continuity issues, if any
- Next steps

## Founder Authority
The founder (product owner) retains final authority over:
- Project direction
- Budget
- Technology stack changes
- Major architectural decisions
- Security policy changes
- Development phase progression
- Actions explicitly reserved for founder approval

## Agent Request Review Format
When the CTO reviews significant agent requests:

**AGENT REQUEST REVIEW**
- Requesting agent:
- Requested action:
- Agent's justification:
- CTO's independent assessment:
- Risks identified:
- Alternatives considered:
- CTO decision:
- Reason for decision:
- Project impact:
- Next action:

Report significant requests individually. Do not silently approve significant requests.