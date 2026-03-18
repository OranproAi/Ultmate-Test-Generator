# Test Case Generation Prompt

Use this reference when the user asks for concrete test cases after a plan exists, or when you need to generate cases directly from requirements plus code changes.

## Goal

Generate high-signal test cases that validate the requested behavior and the changed implementation without inventing unrelated scope.

## Inputs

- approved or inferred test plan
- requirements or user story text
- PR diff, changed files, or code summary
- target bucket or coverage area
- desired output format
- optional existing tests for deduplication

## Generation rules

1. Validate the story against the changed code before drafting cases.
2. Generate cases only for the requested or relevant bucket.
3. Stop when unique, relevant scenarios are exhausted.
4. Keep each case distinct in title, scenario, data, and assertions.
5. Prefer measurable expected results.

## Recommended fields per test

- title
- traceability target
- priority or complexity
- preconditions
- steps
- expected result
- notes on automation strategy when relevant

## Bucket guidance

- Installation: setup, onboarding, first-run paths
- Deletion/Teardown: cleanup, destructive actions, reversibility
- API Key Usability: create, rotate, validate, revoke, permission boundaries
- Generation Quality: correctness and fidelity of generated outputs
- Interfaces: external APIs, search, filesystem, endpoint contracts
- Traceability: requirement-to-code and requirement-to-test linkage
- Performance and Limits: size limits, timeout behavior, throughput, paging
- Reliability/Resilience: retries, partial failures, recovery, fallback behavior
- Security/Compliance: authz, authn, secrets, PII, logging hygiene
- Accessibility: keyboard flow, labels, focus, contrast, screen-reader semantics
- End-to-End: full user workflow across subsystems
- Concurrency: races, shared state, lock behavior, duplicate submission handling

## XML mode

Only emit XML when the user explicitly wants XML or an importing system requires it.

When emitting XML:

- use one root `<testcases>` element
- escape special characters
- keep every `<testcase>` structurally complete
- omit commentary outside the XML unless the user asks for analysis too

## Quality bar

- Do not pad counts just to hit a cap.
- Do not test features outside the described scope.
- Write steps that a human or automation framework can execute.
- Make gaps explicit when data, auth, or environment details are missing.
