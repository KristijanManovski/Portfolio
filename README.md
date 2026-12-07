# Kristijan Manovski

### QA Engineer · Manual & Automation Testing · AI-Assisted QA

I test web, mobile, and API products, and I use AI tools like Claude and ChatGPT to design tests faster and catch edge cases I might miss. I always verify AI output myself before using it. I also build test frameworks, including exercises for evaluating AI responses.

- 📍 Skopje, North Macedonia
- 🌍 Open to remote roles worldwide
- 📧 kristijan8822@gmail.com
- 🔗 [LinkedIn](https://www.linkedin.com/in/kristijan-manovski-734191297)

<!-- When your new CV is ready, add this line to the list above:
- 📄 [Download my CV (PDF)](./Kristijan_Manovski_QA_Engineer_CV.pdf)
-->

---

## Contents

- [About Me](#about-me)
- [Featured Project](#featured-project)
- [AI in My QA Work](#ai-in-my-qa-work)
- [Skills](#skills)
- [Work Experience](#work-experience)
- [Education & Certificates](#education--certificates)
- [More Projects](#more-projects)

---

## About Me

QA Engineer with hands-on experience in manual, API, and automated testing. I focus on risk-based testing, clear documentation, and close collaboration with developers and product teams. AI tools help me work faster, but quality decisions always stay with me.

---

## Featured Project

### ⭐ [AI-Powered QA Testing & Evaluation Framework](https://github.com/KristijanManovski/AI-Powered-QA-Framework)

A QA portfolio project that combines manual testing, UI automation, API testing, AI evaluation exercises, and CI in one repository.

| Area | What I built | Tools |
|---|---|---|
| **Manual testing** | Test cases, test scenarios, and bug reports for a fictional e-commerce app (ShopSmart): [test-cases](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/test-cases) · [bug-reports](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/bug-reports) | Test design, boundary analysis |
| **UI automation** | Automated end-to-end tests on SauceDemo: login, inventory, cart, checkout, cross-browser runs: [tests](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/tests) | Playwright, JavaScript, Node.js |
| **API testing** | REST API tests (GET, POST, PUT, PATCH, DELETE) and authentication checks: [api-tests](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/api-tests) | Playwright, Postman, JSONPlaceholder, httpbin |
| **AI evaluation** | Test datasets for hallucination, prompt injection, data leakage, and robustness: [ai-evaluation](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/ai-evaluation) · [ai-testing](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/ai-testing) | Promptfoo, ChatGPT |
| **CI/CD** | Automated test runs on every push: [workflows](https://github.com/KristijanManovski/AI-Powered-QA-Framework/tree/main/.github/workflows) | GitHub Actions |

> **Honest scope:** the AI evaluation exercises use predefined datasets and mock responses, not a live AI model. ShopSmart is a fictional app used for manual test documentation. Playwright tests run against the public SauceDemo demo site.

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

<details>
<summary><b>📚 AI QA Prompt Library</b> (click to open)</summary>

<br>

Replace the `[brackets]` with real context.

**1. Requirement review**
```
Act as a senior QA engineer. Review this user story and acceptance criteria.
List: (1) ambiguities, (2) missing acceptance criteria, (3) risks,
(4) questions I should ask the product owner. Be concise.

[paste story]
```

**2. Test case generation**
```
Act as a QA engineer. Write test cases for [feature] in table format:
ID | Title | Preconditions | Steps | Expected result | Priority.
Cover positive, negative, and boundary scenarios.
Do not invent behavior that is not in the requirements. Mark assumptions.

[paste requirements]
```

**3. Edge cases**
```
For [feature/field], list edge cases and negative inputs I might miss:
boundary values, special characters, empty/null, very long input,
permissions, concurrency, network failure, and locale/timezone issues.
Group by risk (high/medium/low).
```

**4. Exploratory test charter**
```
Create 5 exploratory test charters for [feature] using the format:
Explore [area] with [resources/tools] to discover [information].
Add a suggested time-box and risk focus for each.
```

**5. Bug report polishing**
```
Rewrite this bug report so it is clear and reproducible.
Keep all facts exactly as written. Do not add details I did not provide.
Format: Title | Environment | Steps to reproduce | Actual result |
Expected result | Severity | Notes.

[paste raw notes]
```

**6. Playwright test drafting**
```
Write a Playwright (JavaScript) test for this scenario using the Page Object
pattern, role-based locators, and web-first assertions. No fixed waits.

Scenario: [describe]
Page structure / selectors: [paste]
```

**7. Postman assertions**
```
Given this API response, write Postman test scripts (pm.test) that check:
status code, response time, required fields, data types, and key business
rules. Add negative cases for 400/401/404.

[paste sample response, no real data]
```

**8. SQL validation**
```
Write SQL to verify that [business rule] holds in these tables: [paste schema].
Return rows that VIOLATE the rule. Explain each query in one line.
```

**9. Error explanation**
```
Explain this browser console / network error in simple terms, list the most
likely causes, and tell me what to check next in DevTools:

[paste error, remove tokens and personal data]
```

</details>

<details>
<summary><b>🔬 How I review AI-generated tests</b> (click to open)</summary>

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
| **Test Documentation** | Test Plans · Test Cases · Bug Reports |
| **Automation & API** | Playwright (JavaScript) · Node.js · Postman · API Testing |
| **AI for QA** | Claude · ChatGPT · Prompt Engineering · AI-Assisted Test Design |
| **AI Evaluation** | Promptfoo · Hallucination Testing · Prompt Injection Testing · LLM Evaluation Basics |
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

### Independent Project — AI-Powered QA Testing & Evaluation Framework
*2026*
- Built a test framework combining manual test documentation, Playwright UI automation, API testing, and GitHub Actions CI
- Created AI evaluation exercises with Promptfoo covering hallucinations, prompt injection, and data leakage
- Used ChatGPT for AI-assisted test design, bug analysis, and test documentation
- [View project](https://github.com/KristijanManovski/AI-Powered-QA-Framework)

---

## Education & Certificates

**Software Testing Certification** — SEDC Academy, Skopje (2023 – 2024)
**Bachelor of Laws (LL.B.)** — Ss. Cyril and Methodius University of Skopje (2019 – 2022)

- [SEDC Software Testing Certificate](https://drive.google.com/file/d/1qiihwgKm7jfKbos8qDT1Iw-Eq8ZBxFBZ/view)
- [Udemy Software Testing Certificate](https://drive.google.com/file/d/1YCAoKwOnpPqEccIDndVx9PpUuPGXYvr1/view)
- [Udemy — AI & ChatGPT for QA Engineers](https://drive.google.com/file/d/1zvTuVAjzTm2h7-DmfeSmzevOel_YQkzY/view)

---

## More Projects

### 🎭 Playwright
- [End-to-End UI Automation (SauceDemo)](https://github.com/KristijanManovski/Portfolio/tree/main/Playwright-Portoflio-Projects-KristijanManovski)
- [Test Plan — SauceDemo](https://github.com/KristijanManovski/Portfolio/blob/main/Playwright-Portoflio-Projects-KristijanManovski/TEST_PLAN.md)

### 📬 Postman
- [FakeStore E-commerce Order Flow](https://github.com/KristijanManovski/Portfolio/blob/main/FakeStoreAPI%20E-commerce%20Order%20Flow.postman_collection.json)
- [Reqres CRUD API Testing](https://github.com/KristijanManovski/Portfolio/blob/main/Reqres_CRUD_API_Testing.postman_collection.json)

### 🗄️ SQL
- [SQL Backend Validation Examples](https://github.com/KristijanManovski/Portfolio/blob/main/sql_backend_validation.sql)

### 📝 Manual Testing — SauceDemo (https://www.saucedemo.com)

<details>
<summary><b>Test Cases</b> (click to open)</summary>

<br>

**Test users:** `standard_user`, `locked_out_user` (password for all: `secret_sauce`) · **Environment:** Chrome (latest)

| ID | Title | Steps | Expected result | Priority |
|---|---|---|---|---|
| TC-LOGIN-01 | Login with valid credentials | Enter `standard_user` + `secret_sauce`, click Login | Inventory page opens | High |
| TC-LOGIN-02 | Login with locked-out user | Enter `locked_out_user` + `secret_sauce`, click Login | Error says the user has been locked out; stays on login page | High |
| TC-LOGIN-03 | Login with wrong password | Enter `standard_user` + wrong password | Error: username and password do not match | High |
| TC-LOGIN-04 | Login with empty username | Leave username empty, enter password | Error: "Username is required" | Medium |
| TC-LOGIN-05 | Login with empty password | Enter username, leave password empty | Error: "Password is required" | Medium |
| TC-INV-01 | Sort by price (low to high) | Select "Price (low to high)" | Products ordered from lowest to highest price | Medium |
| TC-CART-01 | Add product to cart | Click "Add to cart" on any product | Button changes to "Remove"; cart badge shows 1 | High |
| TC-CART-02 | Remove product from cart | Open cart, click Remove | Item disappears; badge is gone | High |
| TC-CHK-01 | Complete a purchase | Cart → Checkout → fill the form → Finish | "Thank you for your order!" is displayed | High |
| TC-CHK-02 | Checkout without first name | Leave first name empty, Continue | Error: "First Name is required" | Medium |
| TC-CHK-03 | Checkout without postal code | Leave postal code empty, Continue | Error: "Postal Code is required" | Medium |
| TC-NAV-01 | Logout | Menu → Logout | Returns to login page | Medium |

</details>

<details>
<summary><b>Bug Reports</b> (click to open)</summary>

<br>

Found with the intentionally flawed `problem_user` (password: `secret_sauce`). Environment: Chrome (latest).

**BUG-001 — All products show the same image** · Severity: Medium
1. Log in as `problem_user`
2. Look at the product images on the inventory page

*Actual:* every product shows the same image. *Expected:* each product shows its own image.

**BUG-002 — Sorting does not change product order** · Severity: Medium
1. Log in as `problem_user`
2. Select "Price (low to high)" in the sort dropdown

*Actual:* the product order does not change. *Expected:* products are sorted by price.

**BUG-003 — Last Name cannot be entered in checkout** · Severity: High (blocks the purchase)
1. Log in as `problem_user` and add a product to the cart
2. Cart → Checkout
3. Type a value into the "Last Name" field

*Actual:* the Last Name field does not keep the typed value and checkout cannot be completed. *Expected:* the field accepts input and the order can be completed.

</details>
