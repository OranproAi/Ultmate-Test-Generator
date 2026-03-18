# Test Plan Prompt

Use this reference when the user asks for a formal test plan before test-case generation.

## Goal

Produce a structured test plan from requirements plus code changes. Focus on whether the implementation actually delivers the requested behavior.

## Inputs

- requirements or user story text
- PR diff, changed files, or code summary
- optional existing tests for deduplication
- optional testing focus such as `general`, `api`, `ui`, or `concurrency`

## Required analysis

1. Map each acceptance criterion or requirement to the code changes.
2. Call out any gaps between the requirement and the implementation.
3. Identify the relevant coverage buckets only.
4. Recommend test data, environment needs, risks, and entry/exit criteria.
5. Avoid duplicating scenarios already covered by existing tests.

## Suggested output shape

If the user does not specify a format, prefer a structured markdown plan with these sections:

1. Objective
2. In scope
3. Out of scope
4. Requirement-to-code traceability
5. Environment and data needs
6. Coverage strategy
7. Relevant test buckets
8. Key scenarios to prioritize
9. Risks and mitigations
10. Exit criteria
11. Open questions and assumptions

## Bucket rules

Consider buckets such as installation, teardown, API key handling, generation quality, interfaces, traceability, performance, resilience, security, accessibility, end-to-end, and concurrency.

Activate a bucket only when the requirement or code changes make it relevant.

## Quality bar

- Prefer evidence from the code over guesswork.
- Keep traceability explicit.
- Mark assumptions instead of silently filling gaps.
- Do not generate concrete test cases in this phase unless the user explicitly asks for both plan and cases in one response.
