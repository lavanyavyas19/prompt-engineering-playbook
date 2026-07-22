# Meeting Summary Prompt

## Original Vague Prompt

> Summarize this meeting.

## Improved Prompt

Act as a project coordinator.

Summarize the provided meeting transcript for project stakeholders.

Extract:

1. Meeting objective
2. Key discussion points
3. Decisions made
4. Action items
5. Action owner
6. Due date
7. Risks or blockers
8. Open questions

Rules:

- Do not invent owners or deadlines.
- Write “Not specified” when information is missing.
- Separate confirmed decisions from suggestions.
- Keep the language concise and professional.

Return action items in this table:

| Action | Owner | Due Date | Priority | Status |
|---|---|---|---|---|

## Reusable Template

Act as a project coordinator.

Summarize the attached meeting transcript for **[AUDIENCE]**.

Include:

- Objective
- Key points
- Decisions
- Action items
- Owners
- Deadlines
- Risks
- Open questions

Constraints:

- Do not infer missing details.
- Label suggestions separately from decisions.
- Use “Not specified” for missing information.
