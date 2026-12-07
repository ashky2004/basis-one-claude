---
name: security-review
description: Review authentication, authorisation, access control, tenant isolation, data protection, secrets handling and common application security vulnerabilities for BASIS One
skill_type: review
phase: 0
---

# Security Review Skill

## Purpose
Review authentication, authorisation, access control, tenant isolation, data protection, secrets handling and common application security vulnerabilities for BASIS One.

## When to Use
- When evaluating authentication and authorization design
- When reviewing access control policies
- When assessing tenant isolation security
- When examining data protection measures
- When reviewing secrets and credential management
- When identifying common application security vulnerabilities
- Before deploying any new features or components

## Review Procedure

### 1. Authentication Review
- Verify authentication mechanism design
- Check password policy appropriateness
- Review session management strategy
- Ensure password hashing uses strong algorithms
- Check for authentication bypass vulnerabilities

### 2. Authorisation and Access Control
- Review role-based access control (RBAC) design
- Verify principle of least privilege is enforced
- Check school-level permission boundaries
- Review admin vs. teacher vs. staff vs. student role distinctions
- Ensure permissions are granted at most granular necessary level

### 3. Multi-Tenant Isolation Security
- Verify tenant isolation is enforced at all levels
- Check for cross-tenant data access vulnerabilities
- Review per-school data separation mechanisms
- Ensure users cannot access data from other schools
- Verify role boundaries are school-scoped

### 4. Data Protection Assessment
- Review encryption strategy for data at rest
- Review encryption strategy for data in transit
- Check sensitive data identification (PII, grades, financial)
- Verify data masking or where appropriate
- Assess backup data protection

### 5. Secrets and Credential Management
- Verify no hardcoded secrets, API keys, or passwords
- Check environment variable usage for sensitive data
- Review secret rotation strategy
- Ensure .env files are not committed or exposed
- Check for secure credential storage practices

### 6. Common Vulnerability Screening
- Scan for SQL injection vulnerabilities
- Check for cross-site scripting (XSS) opportunities
- Review request validation and sanitization
- Verify CSRF protection is in place
- Check for path traversal vulnerabilities
- Assess insecure direct object references (IDOR)

## Standard Output Format

Provide a structured security review report containing:

### Authentication Security
- **Authentication design rating**: Acceptable/Needs Improvement/Poor
- **Password policy adequacy**: Adequate/Inadequate
- **Session management security**: Secure/Needs Attention/Poor

### Authorisation Findings
- **RBAC design completeness**: Complete/Partial/Minimal
- **Least privilege compliance**: Fully/Partial/Not enforced
- **Cross-tenant access risks**: None/Identified/Critical

### Data Protection
- **Encryption at rest**: Configured/Partial/None
- **Encryption in transit**: TLS/SSL/None
- **Sensitive data identification**: Complete/Partial/Minimal
- **Data masking adequacy**: Adequate/Inadequate/None

### Secrets Management
- **Hardcoded secrets**: None found/Identified count
- **Environment variable usage**: Proper/Partial/None
- **Secret rotation status**: Current/Needed/Not applicable

### Vulnerability Assessment
- **SQL injection risk**: None/Identified/High risk
- **XSS risk**: None/Identified/High risk
- **CSRF protection**: In place/Partial/None
- **Overall security score**: 1-10

### Recommendations
- Priority-ordered list of actionable security items
- Estimated effort for each recommendation
- Dependencies between recommendations
- CTO approval required for any changes

## Security and Approval Restrictions
- Must use fictional demonstration data only
- Never expose real school security configurations or data
- All findings must respect multi-tenant boundaries
- Report critical security findings to CTO immediately
- **DO NOT** implement security changes during Phase 0 - this skill is for review only
- Any recommended changes requiring dependency installation or configuration must be approved by CTO
- All recommendations must align with $0 budget policy
- If any finding could enable cross-tenant data access, flag as CRITICAL and CTO must review before any action