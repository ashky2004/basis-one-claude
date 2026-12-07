---
name: code-review
description: Review code quality, maintainability, consistency, error handling and adherence to approved architecture for BASIS One
skill_type: review
phase: 0
---

# Code Review Skill

## Purpose
Review code quality, maintainability, consistency, error handling and adherence to approved architecture for BASIS One.

## When to Use
- When reviewing code before merging to main branch
- When assessing new feature implementations
- When evaluating code consistency with established patterns
- When identifying technical debt or quality issues
- When verifying error handling completeness
- When checking adherence to approved technology stack

## Review Procedure

### 1. Code Quality Assessment
- Review overall code structure and organization
- Check adherence to naming conventions
- Verify code readability and clarity
- Assess complexity (cyclomatic complexity where applicable)
- Identify code that is difficult to understand or maintain

### 2. Maintainability Analysis
- Evaluate function and method size (keep small, focused functions)
- Check for duplicated code segments
- Review comments and documentation quality
- Assess how easily code can be modified or extended
- Identify areas that would be difficult to modify safely

### 3. Consistency Check
- Verify coding style consistency across the codebase
- Check adherence to approved architecture patterns
- Ensure consistent error handling approach
- Review consistent use of approved libraries and APIs
- Verify consistent formatting (linting compliance)

### 4. Error Handling Review
- Check all error paths are handled appropriately
- Verify meaningful error messages are provided
- Assess error logging completeness
- Review error propagation strategy
- Check for unhandled exception cases

### 5. Architecture Adherence
- Verify code follows approved architecture decisions
- Check module boundaries are respected
- Ensure proper use of approved APIs and services
- Review consistent use of approved technology stack components
- Identify any unauthorized framework or library usage

### 6. Security Practices Assessment
- Verify input validation is present and appropriate
- Check for proper output encoding where needed
- Review secret handling (never hardcoded secrets)
- Assess authentication and authorization implementation
- Check for common security oversights

## Standard Output Format

Provide a structured code review report containing:

### Quality Metrics
- **Overall quality rating**: Acceptable/Needs Improvement/Poor
- **Maintainability score**: 1-10
- **Consistency compliance**: Full/Partial/None

### Specific Findings
- List each finding with:
  - File path and line number
  - Finding description
  - Category: Quality/Consistency/Error Handling/Architecture/Security
  - Severity: Critical/Major/Minor
  - Recommended fix

### Architecture Adherence
- **Architecture compliance**: Compliant/Partial/Non-compliant
- **Identified deviations**: List with explanation

### Error Handling Status
- **Error paths covered**: Percentage
- **Missing error handling**: List critical gaps

### Security Findings
- **Security score**: 1-10
- **Findings**: List with severity and remediation

### Recommendations
- Priority-ordered list of actionable items
- Estimated effort for each recommendation
- Dependencies between recommendations

## Security and Approval Restrictions
- Must use fictional demonstration data only
- Never expose real school code or student/staff data
- All findings must respect multi-tenant boundaries
- Report critical security findings to CTO immediately
- Do not implement code changes during Phase 0 - this skill is for review only
- All recommendations must align with $0 budget policy
- If unauthorized dependencies are found, flag to CTO for approval decision