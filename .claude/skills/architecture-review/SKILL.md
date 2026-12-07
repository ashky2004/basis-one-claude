---
name: architecture-review
description: Review system architecture, scalability, maintainability, modularity, integrations and multi-tenant design for BASIS One
skill_type: review
phase: 0
---

# Architecture Review Skill

## Purpose
Review system architecture, scalability, maintainability, modularity, integrations and multi-tenant design for BASIS One.

## When to Use
- When evaluating architectural decisions before implementation
- When reviewing module boundaries and interfaces
- When assessing scalability strategy for growing school data
- When examining integration points with external systems
- When verifying multi-tenant data isolation design
- When planning technology stack changes

## Review Procedure

### 1. Architecture Overview
- Review overall system design and module decomposition
- Verify module boundaries are clear and well-defined
- Check that each module has a single responsibility
- Ensure no circular dependencies exist

### 2. Scalability Assessment
- Evaluate horizontal and vertical scalability strategy
- Review data partitioning strategy for multi-tenancy
- Assess load balancing requirements
- Check growth projections and capacity planning

### 3. Maintainability Analysis
- Review code organization and module structure
- Evaluate documentation completeness
- Check for redundant or duplicate functionality
- Verify error handling consistency across modules

### 4. Modularity Assessment
- Confirm modules can be developed independently
- Review interface contracts between modules
- Check for tight coupling that would hinder independent deployment
- Verify versioning strategy for module updates

### 5. Integration Review
- Examine external system integration points
- Verify API design consistency
- Check webhook and event handling design
- Assess third-party dependency management

### 6. Multi-Tenant Design Evaluation
- Review tenant isolation strategy (schema vs. row-level)
- Verify per-school data separation
- Check role-based access control at architectural level
- Ensure no cross-tenant data leakage pathways

## Standard Output Format

Provide a structured review report containing:

### Architecture Assessment
- **Overall design rating**: Acceptable/Needs Improvement/Poor
- **Module boundaries**: Clear/Unclear/Overlapping
- **Scalability strategy**: Adequate/Inadequate/Missing
- **Maintainability score**: 1-10

### Specific Findings
- List each finding with:
  - File/component reference
  - Finding description
  - Severity: Critical/Major/Minor
  - Recommendation

### Multi-Tenant Isolation
- Isolation method: Schema/Row-Level/Other
- Data separation completeness: Complete/Partial/None
- Risk assessment: Low/Medium/High

### Recommendations
- Priority-ordered list of actionable items
- Estimated effort for each recommendation
- Dependencies between recommendations

## Security and Approval Restrictions
- Must use fictional demonstration data only
- Never expose architectural details that reveal real school information
- All findings must respect multi-tenant boundaries
- Report significant architectural risks to CTO
- Do not implement architectural changes during Phase 0 - this skill is for review only