---
name: release-testing
description: Establish release acceptance criteria and review functional, regression, integration and end-to-end test coverage for BASIS One
skill_type: review
phase: 0
---

# Release Testing Skill

## Purpose
Establish release acceptance criteria and review functional, regression, integration and end-to-end test coverage for BASIS One.

## When to Use
- When establishing release acceptance criteria for a phase or feature
- When planning test strategy for upcoming work
- When reviewing test coverage completeness
- When identifying regression risks
- When planning end-to-end testing approach
- When evaluating testing for multi-tenant security

## Review Procedure

### 1. Acceptance Criteria Establishment
- Define measurable acceptance criteria for each feature
- Establish exit criteria for each development phase
- Define criteria for security and data protection
- Establish criteria for multi-tenant isolation
- Define criteria for performance and availability

### 2. Functional Test Coverage Review
- Review functional test completeness for defined features
- Check test coverage for all core business processes
- Verify test cases cover edge cases and boundary conditions
- Review user role coverage (admin, teacher, staff, parent, student)
- Assess test case quality and realism

### 3. Regression Test Strategy
- Identify high-risk features for regression testing
- Review test automation for existing functionality
- Establish regression test frequency and approach
- Check test data isolation for regression tests
- Assess test stability and flakiness measures

### 4. Integration Test Review
- Review integration between modules
- Check API contract testing approach
- Verify database integration testing
- Review service integration testing
- Assess data flow integration tests

### 5. End-to-End Test Strategy
- Define end-to-end test scenarios for critical user journeys
- Review test environment setup requirements
- Check cross-browser and cross-device testing approach
- Verify responsive layout testing approach
- Assess e2e test maintenance strategy

### 6. Multi-Tenant Security Test Coverage
- Verify tests exist for tenant isolation
- Check cross-tenant access prevention tests
- Review role-based access control test coverage
- Verify data isolation tests in e2e
- Assess security regression tests

## Standard Output Format

Provide a structured release testing report containing:

### Acceptance Criteria
- **Release criteria summary**: Defined criteria list
- **Phase exit criteria**: Defined criteria for current phase
- **Release readiness status**: Ready/Not Ready/Pending

### Functional Coverage
- **Functional test coverage**: Percentage or coverage summary
- **Missing coverage areas**: List with severity
- **Test case quality rating**: Assessed

### Regression Strategy
- **High-risk features**: List
- **Regression approach**: Defined approach
- **Automation status**: Automated/Partially/Not automated

### Integration Coverage
- **Module integration points**: List
- **Integration test status**: Complete/Partial/Missing
- **API contract tests**: Present/Absent

### E2E Coverage
- **Critical user journeys**: List
- **E2E test approach**: Defined approach
- **Cross-device coverage**: Defined approach

### Multi-Tenant Security Tests
- **Tenant isolation tests**: Present/Absent
- **Cross-tenant access tests**: Present/Absent
- **Role-based access tests**: Present/Absent

### Recommendations
- Priority-ordered list of actionable items
- Estimated effort for each recommendation
- Dependencies between recommendations

## Security and Approval Restrictions
- Must use fictional demonstration data only
- Never expose real test data or school information
- All tests must respect multi-tenant boundaries
- Report critical security test gaps to CTO immediately
- Do not execute tests or modify test files during Phase 0 - this skill is for planning and review only
- All recommendations must align with $0 budget policy
- E2E testing framework selection may require CTO approval (Playwright is in the approved stack)