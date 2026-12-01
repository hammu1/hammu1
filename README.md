<h1 align="center">Syed Hammad Ali</h1>

<p align="center">
  <b>AI QA Engineer</b> · Software Quality Assurance · Karachi, Pakistan
</p>

<p align="center">
  I build AI agents that test software — and the frameworks they drive.
</p>

<p align="center">
  <a href="https://syedhammadali.netlify.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-syedhammadali.netlify.app-0A84FF?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/hammad-mazhar-8ab074151"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:hammadali633@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-hammadali633%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

---

## About

QA engineer working in manual and automation testing for web and mobile since 2022, currently at **Disrupt.com** (formerly Gaditek). My focus is the part of QA that most teams still do by hand: **turning exploratory testing, test-case authoring, and regression coverage into autonomous agent workflows.**

What that means in practice — I write LLM agents that open a real browser or a real device, discover an app's screens on their own, decide what's worth testing, execute it, and hand back evidence a human can audit. The repos below are that work.

- Test cases as **declarative data**, not code — one plan drives execution, docs, and reports
- Agents that **discover** flows instead of replaying hardcoded scripts
- Evidence-first reporting: screenshots, numbered repro steps, console and network logs
- `BLOCKED` is never counted as `PASS` — an unrun test is reported as unrun

---

## Featured work

### [`claude-qa-skills`](https://github.com/hammu1/claude-qa-skills) — AI QA agent workflows
Ten production Claude Code skills that turn an LLM into an autonomous QA engineer across **web, mobile, browser extensions, and native desktop**. Each skill drives a real browser or device, discovers the app's flows visually, generates maximum-coverage scenarios, and writes runnable tests with evidence.

`AppTester` (Android/iOS) · `webapp-testing` · `webextension-testing` · `native-qa` · `qa-automation` · `qa-test-planner` · `qa-test-case-creator` · `qa-task-reviewer` · `qa-frontend-tester` · `senior-qa`

### [`ai-qa-agent`](https://github.com/hammu1/ai-qa-agent) — multi-platform QA framework
One entrypoint that asks what you want to test, checks whether the machine *can* test it, scaffolds the project, runs a declarative plan, and produces an Excel test-case doc plus a PDF report with embedded evidence. Web · Browser extension · Android · iOS.

Every runner writes an identical results contract, so a single reporter serves all four platforms. Adding a platform means adding a runner — nothing downstream changes.

### [`appium-framework`](https://github.com/hammu1/appium-framework) — Java + TestNG mobile automation
Reusable Android framework with a generic **smoke crawler** that auto-explores *any* APK with no app-specific code: detects package and launch activity from the binary, manages the Appium server programmatically, taps and scrolls its way through the app, and reports activities visited plus crashes.

---

## Tech

| Area | Stack |
|---|---|
| **AI / Agents** | Claude (Agent SDK, Claude Code skills), MCP servers, prompt engineering, LLM-driven test generation |
| **Automation** | Playwright (Python), Appium + UiAutomator2, Selenium, TestNG, Pytest |
| **API & Performance** | Postman, REST API testing, Apache JMeter |
| **Databases** | SQL Server, MySQL — query-level data validation |
| **Test Management** | Jira, Azure DevOps, TestRail |
| **Analytics** | Mixpanel (event tracking + funnel verification) |
| **UI/UX Verification** | Figma, Zeplin, pixel-perfect review |
| **Tooling** | Git, Bitbucket, GitHub Actions, Docker |

---

## Experience

**QA Automation Engineer** — Disrupt.com (formerly Gaditek) · *Sep 2023 – Present*  
Test design and execution for Android and iOS apps; Playwright regression automation for a consumer web platform; API and integration validation with Postman; JMeter performance scripts; event-tracking verification in Mixpanel. Built and rolled out AI-assisted automation workflows using prompt engineering and no-code/low-code platforms to cover new features faster.

**Associate SQA Engineer** — Shispare Pvt. Ltd. · *Mar 2023 – Aug 2023*  
End-to-end manual testing for warehouse-management products, structured bug reporting, sprint planning with dev/design/product, and performance-bottleneck analysis.

**Junior SQA Engineer** — Kalsoft · *Feb 2022 – Mar 2023*  
Test-case authoring in TestRail for enterprise telecom apps, web and database validation, exploratory testing of pre-beta software, and client-facing issue reproduction.

---

## Education & Certifications

**BS Computer Science** — PAF-KIET University

Foundations of Prompt Engineering · Introduction to API Testing with Postman · API Testing and Basic Overview of JMeter · Introduction to GitHub & Copilot · QA Fundamentals

---

<p align="center">
  <sub>Open to conversations about AI-assisted QA, test automation, and agentic testing.</sub>
</p>
