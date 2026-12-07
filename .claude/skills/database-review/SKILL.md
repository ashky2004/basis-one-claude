---
name: database-review
description: Review database schemas, relationships, constraints, tenant isolation, migrations, performance and data integrity for BASIS One
skill_type: review
phase: 0
---

# Database Review Skill

## Purpose
Review database schemas, relationships, constraints, tenant isolation, migrations, performance and data integrity for BASIS One.

## When to Use
- When evaluating database design decisions before implementation
- When reviewing entity-relationship models
- When assessing migration strategies
- When examining query performance and index strategy
- When verifying multi-tenant data isolation at database level
- When planning database changes or additions

## Review Procedure

### 1. Schema Review
- Review all entity definitions and data types
- Verify naming conventions are consistent
- Check for appropriate primary keys on all tables
- Ensure foreign key constraints are defined where needed
- Review denormalization decisions and justification

### 2. Relationships and Constraints
- Verify relationship cardinality is correctly modeled
- Check for orphan risk (records referencing non-existent parents)
- Ensure cascade behaviors are appropriate and documented
- Review unique constraints for data integrity
- Check for appropriate NOT NULL constraints

### 3. Multi-Tenant Isolation Assessment
- Identify the tenant isolation strategy (schema/database per tenant vs. row-level isolation)
- Verify school-level data separation is enforced
- Check that queries always respect tenant boundaries
- Review row-level security policies if applicable
- Ensure no cross-tenant data access pathways exist

### 4. Index and Performance Review
- Evaluate critical query performance
- Review existing indexes and their necessity
- Check for missing indexes on frequently queried columns
- Assess index selectivity and avoiding over-indexing
- Plan for query pattern evolution

### 5. Migration Strategy Evaluation
- Review migration planning approach
- Check for data preservation strategies in migrations
- Verify migration reversibility where critical
- Assess migration testing strategy
- Review migration ordering for dependency management

### 6. Data Integrity Validation
- Verify check constraints are appropriate
- Review default value appropriateness
- Check for audit trail requirements
- Ensure data validation at appropriate layers
- Review enum or constraint value completeness

## Standard Output Format

Provide a structured database review report containing:

### Schema Assessment
- **Schema completeness**: Complete/Partial/Incomplete
- **Naming convention compliance**: Full/Partial/None
- **Primary key coverage**: All entities/Partial/None

### Relationship Analysis
- **Relationship accuracy**: Correct/Partial/Incorrect
- **Constraint coverage**: Comprehensive/Partial/Minimal
- **Orphan risk level**: Low/Medium/High

### Multi-Tenant Isolation
- **Isolation strategy**: Identified strategy
- **Data separation completeness**: Complete/Partial/None
- **Query tenant boundary compliance**: Yes/No/Partial
- **Cross-tenant risk assessment**: Low/Medium/High

### Performance Findings
- **Critical query performance**: Acceptable/Needs Attention/Poor
- **Index coverage**: Comprehensive/Partial/Missing
- **Recommended index additions**: List with justification

### Migration Planning
- **Migration strategy**: Identified approach
- **Testing approach**: Described strategy
- **Risk level**: Low/Medium/High

### Data Integrity
- **Constraint coverage**: Comprehensive/Partial/Minimal
- **Validation layers**: Identified
- **Recommended additions**: List with justification

## Security and Approval Restrictions
- Must use fictional demonstration data only
- Never expose real school database structures or student/staff data
- All findings must respect multi-tenant boundaries
- Report critical security findings to CTO
- Do not execute migrations or modify database during Phase 0 - this skill is for review only
- All recommendations must align with $0 budget policy