# Research Paper Analysis Prompt

## Business Requirement

The user wants to understand a research paper quickly without losing important methodological details.

## Original Vague Prompt

> Summarize this research paper.

## Problems Identified

- No required sections
- No instruction to avoid assumptions
- No distinction between author claims and interpretation
- No request for limitations or methodology
- No output format

## Improved Prompt

Act as an academic research assistant.

Analyze the supplied research paper and extract:

1. Research problem
2. Research objective
3. Dataset and sample size
4. Methodology
5. Models or algorithms used
6. Evaluation metrics
7. Main findings
8. Limitations
9. Future research directions

Rules:

- Use only information contained in the paper.
- Do not invent missing details.
- Clearly separate the authors' claims from your interpretation.
- Mention the page or section wherever possible.
- State “Not specified” when information is unavailable.

Return the result in a structured table.

## Reusable Template

Act as an academic research assistant.

Analyze the attached paper titled **[PAPER TITLE]**.

Extract:

- Research problem
- Objective
- Dataset
- Sample size
- Methodology
- Models
- Evaluation metrics
- Findings
- Limitations
- Future work

Constraints:

- Use only the supplied paper.
- Do not infer missing facts.
- Cite page or section references where possible.
- Distinguish author conclusions from your analysis.

Output format: structured table followed by a 150-word executive summary.

## Evaluation

- Accuracy: 5/5
- Relevance: 5/5
- Completeness: 5/5
- Clarity: 5/5
- Grounding: 5/5
- Format compliance: 5/5
