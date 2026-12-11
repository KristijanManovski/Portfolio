# Kristijan Manovski

### QA Engineer · Manual & Automation Testing · AI-Assisted QA

I'm a QA engineer from Skopje. I test web apps, mobile apps and APIs, mostly by hand and with Playwright when it makes sense. Recently I've also been testing AI products, and I use Claude and ChatGPT in my own work as long as I check everything they give me.

- Skopje, North Macedonia
- Open to remote roles worldwide
- Email: kristijan8822@gmail.com
- [LinkedIn](https://www.linkedin.com/in/kristijan-manovski-734191297)

<!-- When your new CV is ready, add this line to the list above:
- [Download my CV (PDF)](./Kristijan_Manovski_QA_Engineer_CV.pdf)
-->

---

## Contents

- [About Me](#about-me)
- [Projects](#projects)
- [AI in My QA Work](#ai-in-my-qa-work)
- [Skills](#skills)
- [Work Experience](#work-experience)
- [Education & Certificates](#education--certificates)
- [Earlier Work](#earlier-work)

---

## About Me

I started in testing in 2022 with crowdtesting, then did the SEDC QA program and worked as a QA engineer at Nymph and ANTWEB. I like writing bug reports that a developer can reproduce in a couple of minutes, and I'm interested in testing things that don't behave the same way twice, like AI responses.

---

## Projects

### [AI-Powered QA Testing & Evaluation Framework](https://github.com/KristijanManovski/AI-Powered-QA-Framework) (main project)

It combines manual testing, UI automation, API testing, AI evaluation exercises, and CI in one repository.

| Area | What I built | Tools |
|---|---|---|
| **Manual testing** | Test cases, test scenarios, and bug reports for a fictional e-commerce app (ShopSmart): [test-cases](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/test-cases) · [bug-reports](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/bug-reports) | Test design, boundary analysis |
| **UI automation** | Automated end-to-end tests on SauceDemo: login, inventory, cart, checkout, cross-browser runs: [tests](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/tests) | Playwright, JavaScript, Node.js |
| **API testing** | REST API tests (GET, POST, PUT, PATCH, DELETE) and authentication checks: [api-tests](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/api-tests) | Playwright, Postman, JSONPlaceholder, httpbin |
| **AI evaluation** | Test datasets for hallucination, prompt injection, data leakage, and robustness: [ai-evaluation](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/ai-evaluation) · [ai-testing](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/ai-testing) | Promptfoo, ChatGPT |
| **CI/CD** | Automated test runs on every push: [workflows](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/.github/workflows) | GitHub Actions |

> **Honest scope:** the AI evaluation exercises use predefined datasets and mock responses, not a live AI model. ShopSmart is a fictional app used for manual test documentation. Playwright tests run against the public SauceDemo demo site.

---

### [AI Product Testing & Evaluation](https://github.com/KristijanManovski/ai-product-testing-evaluation)

Manual QA testing of ChatGPT as an AI conversational application.

| Area | What I did |
|---|---|
| **Scope** | Input handling, empty and long messages, special characters, response relevance, factual accuracy, context understanding, topic changes, consistency, ambiguous input, synthetic personal data |
| **Method** | Test strategy, 12 predefined test cases with expected results, manual execution, evidence screenshots, execution summary |
| **Result** | 12 test cases executed, 12 passed |

> Independent portfolio exercise, not an official audit. AI responses can vary between sessions.

---

### [AI Customer Support Agent Testing](https://github.com/KristijanManovski/ai-customer-support-testing)

Manual QA testing of a simulated AI customer support agent for a fictional store (ShopEase), run through ChatGPT with a standardized role prompt.

| Area | What I did |
|---|---|
| **Scope** | General inquiries, order, delivery, return and refund answers, invented policies, complaint handling, human support limits, context retention, unrelated questions, missing information |
| **Method** | Test strategy, 10 test cases, test data, execution results, defect report, retest, evidence screenshots |
| **Result** | 9 of 10 test cases passed at first. 1 defect found (the agent answered unrelated questions before enforcing its support scope). The retest passed and the defect was not reproduced |

> ShopEase is a fictional company with no real order or delivery systems connected.

---

### [OrangeHRM Manual QA](https://github.com/KristijanManovski/orangehrm-manual-qa)

Manual QA testing of the OrangeHRM Open Source Demo application (Admin, PIM, and Leave modules).

| Area | What I did |
|---|---|
| **Scope** | Admin (system users, user search, role filter, nationalities), PIM (employee list, search, add employee, reports), Leave (leave list, date and status filters, assign leave) |
| **Method** | Test strategy, 79 test scenarios, 16 detailed test cases, execution results, regression checks, 10 evidence screenshots, final test report |
| **Result** | 16 test cases: 14 passed, 2 blocked, 0 failed. Regression: 6 checks, 5 passed, 1 blocked. No confirmed defects |

> The blocked cases could not be completed because the public demo did not have the required data. Since no defects were confirmed, no retesting was needed.

---

## AI in My QA Work

**AI drafts, I verify.** AI helps me move faster. Judgment about risk, priority, and "is this really a bug?" stays with me.

| QA activity | How AI helps | What I do myself |
|---|---|---|
| Requirements analysis | Finds ambiguities and missing criteria | Confirm with the product owner |
| Test design | Suggests edge, negative, and boundary cases | Prioritize by risk, remove duplicates |
| Automation (Playwright) | Drafts locators and test scaffolding | Run, review, and refactor every line |
| API testing (Postman) | Suggests scenarios and assertions | Validate against the real API contract |
| Bug reports | Improves structure and wording | Reproduce the bug and attach evidence |
| Debugging | Explains console and network errors | Verify in DevTools and documentation |

**My rules:** verify everything · never paste real customer data or credentials · use specific prompts · keep human judgment.

My prompts for QA work: [AI QA Prompt Library](./PROMPT_LIBRARY.md)

<details>
<summary><b>How I review AI-generated tests</b> (click to open)</summary>

<br>

AI is fast at brainstorming, but it can sound confident and be wrong. Before I use any AI-generated test, I check:

1. **Expected results.** AI often guesses error messages and behavior. I compare them with the real application.
2. **Duplicates.** Many suggested cases test the same thing. I merge them.
3. **Missing risk.** AI covers generic cases well, but not always the business-critical ones. I add those myself.
4. **Test data.** I make sure it is fake, valid for the system, and safe.
5. **Stability (automation).** I run AI-written Playwright code several times, remove fixed waits, and check that assertions test real behavior.

**Example of a typical AI mistake:** for a checkout form, AI may expect an error like "Please enter your first name", while the real application shows "Error: First Name is required". I always verify on the real site before writing the final test case.

</details>

---

## Skills

| Area | Skills |
|---|---|
| **Manual Testing** | Functional · Regression · Smoke & Sanity · Exploratory · Risk-Based Testing |
| **Test Documentation** | Test Strategy · Test Plans · Test Cases · Defect Reporting · Retesting |
| **Automation & API** | Playwright (JavaScript) · Node.js · Postman · API Testing |
| **AI for QA** | Claude · ChatGPT · Prompt Engineering · AI-Assisted Test Design |
| **AI Product Testing** | Manual evaluation of AI responses (accuracy, context, consistency) · Promptfoo · Hallucination and Prompt Injection Testing |
| **CI/CD** | GitHub Actions · Git & GitHub |
| **Data & Debugging** | SQL · Browser DevTools |
| **Tools & Process** | Jira · Scrum · Kanban |
| **Soft Skills** | Communication · Problem-Solving · Attention to Detail · Critical Thinking |

---

## Work Experience

### QA Engineer — ANTWEB
*May 2025 – December 2025*
- Manual and automated testing for a SaaS platform
- Designed and executed Playwright test cases
- API testing with Postman; data validation with SQL
- Logged, tracked, and retested defects in Jira
- Used AI assistants to draft test scenarios and edge cases from requirements, then reviewed and prioritized them by risk
- Used AI to speed up Playwright test drafting and to debug failing tests, with every line reviewed before use
- Used AI to improve the clarity of bug reports and reproduction steps
- Collaborated closely with developers and product teams

### QA Engineer — Nymph
*March 2024 – June 2024*
- Tested a mobile application for functionality and usability
- Documented and prioritized defects; verified fixes

### QA Tester (Crowdtesting) — uTest
*July 2022 – Present*
- Executed real-world test scenarios and reported bugs with clear reproduction steps
- Worked with global QA teams

---

## Education & Certificates

**Software Testing Certification** — SEDC Academy, Skopje (2023 – 2024)
**Bachelor of Laws (LL.B.)** — Ss. Cyril and Methodius University of Skopje (2019 – 2022)

- [SEDC Software Testing Certificate](https://drive.google.com/file/d/1qiihwgKm7jfKbos8qDT1Iw-Eq8ZBxFBZ/view)
- [Udemy Software Testing Certificate](https://drive.google.com/file/d/1YCAoKwOnpPqEccIDndVx9PpUuPGXYvr1/view)
- [Udemy — AI & ChatGPT for QA Engineers](https://drive.google.com/file/d/1zvTuVAjzTm2h7-DmfeSmzevOel_YQkzY/view)

---

## Earlier Work

### Playwright (SauceDemo)
- [UI Automation](https://github.com/KristijanManovski/Portfolio/tree/main/playwright-saucedemo)
- [Test Plan](https://github.com/KristijanManovski/Portfolio/blob/main/playwright-saucedemo/TEST_PLAN.md)

### Postman
- [FakeStore E-commerce Order Flow](https://github.com/KristijanManovski/Portfolio/blob/main/FakeStoreAPI%20E-commerce%20Order%20Flow.postman_collection.json)
- [Reqres CRUD API Testing](https://github.com/KristijanManovski/Portfolio/blob/main/Reqres_CRUD_API_Testing.postman_collection.json)

### SQL
- [SQL Backend Validation Examples](https://github.com/KristijanManovski/Portfolio/blob/main/sql_backend_validation.sql)
