# Hi, I'm Patrik – QA Engineer 👋

**ISTQB-certified QA engineer – manual and automated testing of web applications.**

I test the way a product team needs it: first I understand the application and test it by hand,
then I turn the test cases into automated tests that run on every change, with readable reports
that anyone can open in a browser.

---

## How I test

| Step | What I do | What you get |
|---|---|---|
| **1. Analyse** | Explore the application, its users and risks, and plan the scope | Test plan and coverage matrix (users × areas) |
| **2. Manual testing** | Structured test cases with expected / actual results, exploratory testing, bug hunting with every user role | Test case workbook, detailed bug reports with steps to reproduce and evidence, a one-page test summary |
| **3. Automation** | Playwright or Cypress with TypeScript – every manual test case automated 1:1, every bug as a test | A maintainable framework: page logic, test data and tests kept apart |
| **4. CI & reports** | GitHub Actions on every push, visual regression, reports published online | A green / red status for every change and a live HTML report |

---

## Featured project – Sauce Demo, from manual testing to automation

The full process on the [Sauce Demo](https://www.saucedemo.com) web shop: **185 test steps, 5 users, 64 bugs found**,
then the same test cases automated twice.

| | Repository | Live |
|---|---|---|
| 📝 **Manual testing** | [saucedemo-manual-testing](https://github.com/patrik-qa-dev/saucedemo-manual-testing) – test cases, 64 bug reports, test summary, evidence | [Test case workbook](https://patrik-qa-dev.github.io/saucedemo-manual-testing/) |
| 🎭 **Playwright + TypeScript** | [playwright-e2e-framework](https://github.com/patrik-qa-dev/saucedemo-automation-testing/tree/main/playwright-e2e-framework) – 158 tests, visual regression | [HTML report](https://patrik-qa-dev.github.io/saucedemo-automation-testing/playwright/) |
| 🌲 **Cypress + TypeScript** | [cypress-e2e-framework](https://github.com/patrik-qa-dev/saucedemo-automation-testing/tree/main/cypress-e2e-framework) – the same 158 tests | [Mochawesome report](https://patrik-qa-dev.github.io/saucedemo-automation-testing/cypress/) |

Highlights:

- **Every manual test step is one automated test**, with the same numbering – the manual workbook and the
  report can be compared line by line.
- **Every bug is an automated test** with its bug ticket above it. It passes while the bug exists and turns red
  when the bug is fixed, so the pipeline stays green and the report still lists every open bug.
- **Beyond the happy path:** a hidden page found in the app's routes, direct URL access, empty orders, session
  expiry, keyboard use, console errors and the content of the generated PDF receipts.
- **Visual regression** with a baseline per platform, and diff images in the report.
- **The automation corrects the manual results too:** a "slow page" bug turned out to be random for every user,
  so it was removed from the manual workbook as well.

---

## Tools

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-69D3A7?logo=cypress&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Excel](https://img.shields.io/badge/Test%20cases-Excel-217346?logo=microsoftexcel&logoColor=white)
![ISTQB](https://img.shields.io/badge/ISTQB-certified-0A3D62)

---

*Need a structured test round or a test automation framework for your product? Feel free to reach out.*
