# Resume and Job Description Matcher

## Original Vague Prompt

> Check whether this resume is suitable for the job.

## Improved Prompt

Act as a recruitment analyst.

Compare the supplied resume with the job description.

Evaluate:

- Education match
- Technical skills match
- Relevant experience
- Communication and leadership evidence
- Missing requirements
- Missing keywords
- Evidence supporting every match

Rules:

- Do not claim experience that is absent from the resume.
- Distinguish direct experience from transferable experience.
- Do not recommend dishonest keyword stuffing.
- Explain the reason behind the match score.

Return:

1. Overall match score out of 100
2. Strongest matching areas
3. Important gaps
4. Truthful keywords to add
5. Suggested bullet improvements
6. Likely interview questions

Use this table:

| JD Requirement | Resume Evidence | Match Level | Suggested Improvement |
|---|---|---|---|

## Reusable Template

Act as a recruitment analyst.

Compare the attached resume with the following job description:

**[JOB DESCRIPTION]**

Return:

- Match score
- Strong matches
- Gaps
- Missing keywords
- Resume improvements
- Interview questions

Do not add or invent experience that is not present in the resume.
