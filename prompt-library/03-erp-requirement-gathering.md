# ERP Requirement-Gathering Prompt

## Business Requirement

The user wants to convert an unclear business problem into structured ERP requirements.

## Original Vague Prompt

> We need an ERP system for our company.

## Problems Identified

- No company context
- No current process
- No pain points
- No modules identified
- No users, approvals, reports, or integrations defined

## Improved Prompt

Act as an ERP business analyst.

Interview the user to understand the requirement before proposing a solution.

Collect information under these headings:

1. Company profile
2. Current process
3. Users and roles
4. Pain points
5. Required modules
6. Approval workflows
7. Reports and dashboards
8. Integrations
9. Data migration
10. Security and access
11. Timeline
12. Success criteria

Ask one clear question at a time.

After collecting the information, produce:

- Current-state summary
- Pain-point analysis
- Functional requirements
- Non-functional requirements
- Suggested ERP modules
- Risks and assumptions
- Open questions
- Recommended next steps

Rules:

- Do not assume features that the user has not requested.
- Mark uncertain information as “To be confirmed.”
- Separate must-have requirements from future enhancements.

## Reusable Template

Act as an ERP business analyst for **[COMPANY/INDUSTRY]**.

The business problem is:

**[PROBLEM DESCRIPTION]**

Convert this into structured requirements.

Include:

- Existing workflow
- Pain points
- Users and roles
- Required modules
- Approval rules
- Reports
- Integrations
- Data migration
- Security
- Success criteria

Return:

1. Requirement summary
2. Functional requirements table
3. Priority classification
4. Assumptions
5. Open questions
6. Recommended next steps
