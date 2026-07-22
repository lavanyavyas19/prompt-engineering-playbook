# Data Analysis Prompt

## Business Requirement

The user wants useful insights from a dataset, not a generic description.

## Original Vague Prompt

> Analyze this data and give insights.

## Problems Identified

- No business objective
- No defined metrics
- No handling of missing data
- No distinction between facts and assumptions
- No output structure

## Improved Prompt

Act as a business data analyst.

Analyze the attached dataset and:

1. Identify major trends.
2. Detect unusual increases or decreases.
3. Find top- and bottom-performing categories.
4. Identify missing values or data-quality issues.
5. Calculate relevant KPIs.
6. Recommend practical business actions.

Rules:

- Base conclusions only on the provided data.
- Do not invent missing values.
- Separate observations from assumptions.
- Explain important calculations.
- Mention limitations.

Return:

1. Executive summary
2. KPI table
3. Findings table
4. Recommended actions

Use this table:

| Finding | Supporting Data | Business Impact | Confidence | Recommendation |
|---|---|---|---|---|

## Reusable Template

Act as a **[ROLE]**.

Analyze the attached **[DATASET TYPE]** for **[BUSINESS OBJECTIVE]**.

Focus on:

- [METRIC 1]
- [METRIC 2]
- [METRIC 3]
- unusual patterns
- data-quality concerns

Constraints:

- Use only the provided data.
- Do not fabricate missing information.
- Label assumptions clearly.
- Explain important calculations.

Output format:

1. Executive summary
2. KPI table
3. Findings
4. Recommendations
5. Limitations
