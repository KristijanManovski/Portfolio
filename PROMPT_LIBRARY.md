# AI QA Prompt Library

Prompts I use with Claude and ChatGPT in my QA work. Replace the `[brackets]` with real context.

> **Rules:** never paste real customer data, credentials, or confidential code. AI output is a draft. I review, run, and verify everything before using it.

## Contents
1. [Requirement review](#1-requirement-review)
2. [Test case generation](#2-test-case-generation)
3. [Edge cases & negative testing](#3-edge-cases--negative-testing)
4. [Exploratory test charter](#4-exploratory-test-charter)
5. [Bug report polishing](#5-bug-report-polishing)
6. [Playwright test drafting](#6-playwright-test-drafting)
7. [Postman assertions](#7-postman-assertions)
8. [SQL validation](#8-sql-validation)
9. [DevTools / error explanation](#9-devtools--error-explanation)
10. [Test data generation](#10-test-data-generation)

---

## 1. Requirement review
```
Act as a senior QA engineer. Review this user story and acceptance criteria.
List: (1) ambiguities, (2) missing acceptance criteria, (3) risks,
(4) questions I should ask the product owner. Be concise.

[paste story]
```

## 2. Test case generation
```
Act as a QA engineer. Write test cases for [feature] in table format:
ID | Title | Preconditions | Steps | Expected result | Priority.
Cover positive, negative, and boundary scenarios.
Do not invent behavior that is not in the requirements. Mark assumptions.

[paste requirements]
```

## 3. Edge cases & negative testing
```
For [feature/field], list edge cases and negative inputs I might miss:
boundary values, special characters, empty/null, very long input,
permissions, concurrency, network failure, and locale/timezone issues.
Group by risk (high/medium/low).
```

## 4. Exploratory test charter
```
Create 5 exploratory test charters for [feature] using the format:
Explore [area] with [resources/tools] to discover [information].
Add suggested time-box and risk focus for each.
```

## 5. Bug report polishing
```
Rewrite this bug report so it is clear and reproducible.
Keep all facts exactly as written. Do not add details I did not provide.
Format: Title | Environment | Steps to reproduce | Actual result |
Expected result | Severity | Notes.

[paste raw notes]
```

## 6. Playwright test drafting
```
Write a Playwright (JavaScript) test for this scenario using the Page Object
pattern, role-based locators, and web-first assertions. No fixed waits.

Scenario: [describe]
Page structure / selectors: [paste]
```
**My review checklist:** run it, check locators are stable, remove hard waits, confirm assertions test real behavior, refactor for readability.

## 7. Postman assertions
```
Given this API response, write Postman test scripts (pm.test) that check:
status code, response time, schema/required fields, data types, and
key business rules. Add negative cases for 400/401/404.

[paste sample response, no real data]
```

## 8. SQL validation
```
Write SQL to verify that [business rule] holds in these tables:
[paste schema]. Return rows that VIOLATE the rule.
Explain each query in one line.
```
**Always:** run on test/safe data first; read-only queries only.

## 9. DevTools / error explanation
```
Explain this browser console / network error in simple terms, list the most
likely causes, and tell me what to check next in DevTools:

[paste error, remove tokens and personal data]
```

## 10. Test data generation
```
Generate [N] fictional test records for [form/API] including valid,
invalid, and boundary values. Output as CSV. Use fake names, emails
(@example.com), and phone numbers only.
```
