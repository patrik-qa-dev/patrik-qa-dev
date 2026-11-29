# Hi, I'm Patrik – QA Engineer 👋

**ISTQB-certified QA engineer with 3+ years of hands-on experience in manual and automated testing of web applications, API and performance testing, and backend testing in Java with JUnit and JMH microbenchmarks.**

## What I test

| | Area | What it covers |
|---|---|---|
| 🖥️ | **UI software testing** | Manual testing (test plan, test cases, bug reports, test summary) and automated end-to-end testing with **Playwright** or **Cypress**, including visual regression |
| ⚙️ | **Beyond the UI** | **API testing** with Postman + Newman, **performance and load testing** with k6, **backend unit testing** with JUnit and **microbenchmarks** with JMH |

Every project ends with **reports anyone can open in a browser** – no tools needed to see the results.

---

## How I test UI software

When I get a task – for example a website to test – I always work in the same order:
**first manual testing, then automation in the framework you prefer, with live reports at the end.**

```
your website  ──►  1. analyse  ──►  2. manual testing  ──►  3. automation (Playwright or Cypress)  ──►  4. CI + live reports
```

| Step | What I do | What you get |
|---|---|---|
| **1. Analyse** | Explore the application, its users and risks, and plan the scope | Test plan and coverage matrix (users × areas) |
| **2. Manual testing** | Structured test cases with expected / actual results, exploratory testing, bug hunting with every user role | Test case workbook, detailed bug reports with steps to reproduce and evidence, a one-page test summary |
| **3. Automation** | Playwright or Cypress with TypeScript – the framework you choose. Every manual test case is automated 1:1, and every bug is a test | A maintainable framework: page logic, test data and tests kept apart |
| **4. CI & reports** | GitHub Actions on every push, visual regression, reports published online | A green / red status for every change and a live HTML report |

### Project – Sauce Demo, from manual testing to automation

The full process on the [Sauce Demo](https://www.saucedemo.com) web shop: **185 test steps, 5 users, 64 bugs found**,
then the same test cases automated twice.

| | Repository | Live |
|---|---|---|
| 📝 **Manual testing** | [saucedemo-manual-testing](https://github.com/patrik-qa-dev/saucedemo-manual-testing) – test plan, test cases, 64 bug reports, test summary, evidence | [Test case workbook](https://patrik-qa-dev.github.io/saucedemo-manual-testing/) |
| 🎭 **Playwright + TypeScript** | [playwright-e2e-framework](https://github.com/patrik-qa-dev/saucedemo-automation-testing/tree/main/playwright-e2e-framework) – 158 tests, visual regression | [HTML report](https://patrik-qa-dev.github.io/saucedemo-automation-testing/playwright/) |
| 🌲 **Cypress + TypeScript** | [cypress-e2e-framework](https://github.com/patrik-qa-dev/saucedemo-automation-testing/tree/main/cypress-e2e-framework) – the same 158 tests | [Mochawesome report](https://patrik-qa-dev.github.io/saucedemo-automation-testing/cypress/) |

Both frameworks live in one repository with a shared CI: [saucedemo-automation-testing](https://github.com/patrik-qa-dev/saucedemo-automation-testing).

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

## How I test the API and performance of a web application

| Area | What I do | What you get |
|---|---|---|
| **API testing** | Postman collections with my own pre-request and test scripts, so every request and the whole collection run automatically – status codes, response content and response times checked, data passed between requests with variables. The collection runs from the command line and CI with Newman | Newman HTML report |
| **Performance & load testing** | k6 – load, stress and spike tests with thresholds (response time, error rate) | k6 HTML report with response times, throughput and errors |

### Project

🚧 *Coming soon – Postman + Newman and k6 tests of a public web API, with live reports.*

---

## How I test the backend – JUnit and JMH

| Area | What I do | What you get |
|---|---|---|
| **Unit testing** | JUnit tests of the Java code – behaviour, edge cases, error handling | HTML test report, results in CI |
| **Microbenchmarks** | JMH (Java Microbenchmark Harness) – how fast the critical code paths are, run with a PowerShell runner script | Benchmark report (throughput / average time per operation) |

### Project

🚧 *Coming soon – JUnit and JMH tests of a Java backend, with reports.*

---

## Tools

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-69D3A7?logo=cypress&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-CLI-FF6C37)
![k6](https://img.shields.io/badge/k6-7D64FF?logo=k6&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?logo=junit5&logoColor=white)
![JMH](https://img.shields.io/badge/JMH-benchmarks-5382A1)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Excel](https://img.shields.io/badge/Test%20cases-Excel-217346?logo=microsoftexcel&logoColor=white)
![ISTQB](https://img.shields.io/badge/ISTQB-certified-0A3D62)

---

*Need structured testing, a test automation framework, or API and performance tests for your product – with detailed, customer-friendly reports? Feel free to reach out.*
