> [!IMPORTANT]
> **🔒 Repository Access Notice:** Selected repositories are temporarily private while I complete routine privacy cleanup. All other featured projects remain publicly accessible.

<p align="center">
  <img src="./header.svg" width="100%" alt="Tahreem Fatima, Senior Test Engineer: AI-powered testing, LLMs, AI agents and intelligent automation">
</p>

<p align="center">
  <img alt="5+ years in Software Quality Engineering" src="https://img.shields.io/badge/Quality%20Engineering-5%2B%20years-22d3ee?style=flat-square&labelColor=0b1020">
  <img alt="Focus: AI-powered testing" src="https://img.shields.io/badge/Focus-AI--powered%20testing-a78bfa?style=flat-square&labelColor=0b1020">
  <img alt="Research interest: AI safety and alignment" src="https://img.shields.io/badge/Research%20interest-AI%20safety%20%26%20alignment-818cf8?style=flat-square&labelColor=0b1020">
</p>

## About me

I'm a **Senior Test Engineer with 5+ years of experience in Software Quality Engineering**, working across manual testing, test automation and AI.

I test AI-driven products, and I build tools that use AI to make testing faster. My public projects run language models locally to review screenshots and analyse performance results. The AI suggests, and a QA engineer verifies.

## What I do

| Area | Focus |
| :-- | :-- |
| 🧠 **AI and LLM quality** | Checking RAG answers for relevance, accuracy, grounding and citations, and testing guardrail compliance |
| 🤖 **AI agents and intelligent automation** | AI-assisted QA tools, workflow automation and automated failure triage |
| 🧪 **Manual testing** | Functional, integration, system, end-to-end, regression, acceptance, API and database testing |
| ⚙️ **Test automation** | Regression suites in Playwright, Cypress and Selenium |
| 📈 **Performance testing** | Smoke, load, stress and spike testing with k6, including thresholds and custom metrics |
| ⛓️ **Blockchain testing** | Quality engineering for blockchain applications |

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [🔍 AI ScreenshotQA Automation](https://github.com/tahreemfatimaTF/AI-ScreenshotQA-Automation)

Reviews application screenshots with a local vision model and reports possible UI, UX and accessibility issues, each with a severity and a recommendation.

`Python` `Streamlit` `Ollama` `Gemma 3`

</td>
<td width="50%" valign="top">

### [📈 AI K6 Performance Testing](https://github.com/tahreemfatimaTF/AI-K6-Performance-Testing)

Runs k6 load, stress, spike and multi-scenario tests, then uses a local LLM to analyse the results and builds an HTML dashboard.

`k6` `Node.js` `Ollama` `Gemma 3`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🎭 AI-Assisted Playwright QA](https://github.com/tahreemfatimaTF/playwright-automation)

Covers 13 automated scenarios with page objects, data-driven tests and CI. A machine learning reporter sorts test failures by likely category.

`JavaScript` `Playwright` `GitHub Actions` `Machine learning`

</td>
<td width="50%" valign="top">

### [🛰️ Website Monitoring Bot](https://github.com/tahreemfatimaTF/website-monitoring-bot-n8n)

Checks a website every five minutes and sends an email alert when it is down or responding slowly.

`n8n` `JavaScript` `Workflow automation`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🛡️ SuiteGuard AI – AI Agent Safety Testing](https://github.com/tahreemfatimaTF/SuiteGuard-AI)

Detects weakened test suites and potential reward hacking in AI-assisted software development using AST analysis and mutation testing. Achieved a 94.1% F1 score across 39 benchmark scenarios.

`Python` `AI Safety` `AST Analysis` `Mutation Testing` `GitHub Actions`

</td>
<td width="50%" valign="top">

### [🤖 DriftShrink AI – Autonomous Agent Goal Drift](https://github.com/tahreemfatimaTF/DriftShrink-AI)

Investigates autonomous AI agent goal drift using local LLM experiments and delta debugging. Executed 61 agent episodes and 222 model calls. Reduced trigger context by 59% and 67% in the two scenarios that exhibited goal drift. Preliminary research prototype with incomplete reproducibility validation.

`Python` `Ollama` `Gemma 3` `AI Safety` `AI Alignment` `Delta Debugging`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🪤 ProxyTrap AI – Reinforcement Learning & Goal Misgeneralization](https://github.com/tahreemfatimaTF/ProxyTrap-AI)

Investigates whether reinforcement learning agents learn their intended goals or misleading proxy signals. Trained 450 Q-learning agents in a synthetic grid environment. In one experimental condition, goal success dropped from 99% to 22% after relocating the proxy. Includes an interactive dashboard, competence filtering and statistical evaluation. Ensemble disagreement was not a reliable failure predictor.

`Python` `Reinforcement Learning` `Q-Learning` `AI Safety` `GitHub Actions`

</td>
<td width="50%" valign="top">

### [🧪 Req2Test AI – AI-Powered Test Case Generation](https://github.com/tahreemfatimaTF/Req2Test-AI)

Generates structured test cases from software requirements using local LLM inference, with requirements traceability, ambiguity detection, output validation and CSV/JSON exports. AI-generated test cases require human review.

`Python` `Ollama` `Gemma 3` `AI` `Quality Assurance` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🔌 API ContractGuard AI](https://github.com/tahreemfatimaTF/API-ContractGuard-AI)

AI-assisted API compatibility and regression risk analysis tool that compares OpenAPI specifications, detects breaking changes and generates regression testing recommendations using local AI.

**Verified results:**

- 10/10 expected changes detected on a synthetic sample
- 4 breaking changes identified
- 6 findings explained by AI in 55.6 seconds
- 30/30 automated tests passed
- 4/4 GitHub Actions jobs passed

`Python` `OpenAPI` `Ollama` `Gemma 3` `Regression Testing` `GitHub Actions`

</td>
<td width="50%" valign="top">

### [🐞 DefectAssist AI](https://github.com/tahreemfatimaTF/DefectAssist-AI)

AI-powered defect reporting assistant that transforms unstructured QA notes into structured bug reports, identifies missing information and suggests severity and priority for human review.

**Verified results:**

- 15/17 field checks passed on three synthetic scenarios used for tuning
- 6/6 field checks passed on one untuned synthetic scenario
- 22/22 automated tests passed
- 4/4 GitHub Actions jobs passed

`Python` `Ollama` `Gemma 3` `Defect Reporting` `Quality Assurance` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🔍 RAG-Powered AI Duplicate Bug Detector](https://github.com/tahreemfatimaTF/RAG-Powered-AI-Duplicate-Bug-Detector)

Retrieves similar bugs from an existing bug database, then uses a local LLM to suggest which are duplicates and explain why. A person confirms each result.

**Verified results:**

- 16/16 synthetic labeled cases correct in one run, compared with 12/16 using search alone
- 26.75 seconds average per bug on a CPU-only PC
- 18/18 automated tests passed

`Python` `RAG` `Ollama` `Gemma 3` `Streamlit` `scikit-learn`

</td>
<td width="50%" valign="top">

### [🚦 AI Release Readiness Auditor](https://github.com/tahreemfatimaTF/AI-Release-Readiness-Auditor)

Two-agent tool that extracts release facts from unstructured QA reports using a local LLM, then checks them against a configurable checklist to flag risks and missing evidence. A person makes the release decision.

**Verified results:**

- 24/24 checks passed in one live run on three synthetic samples, which were also used for tuning
- 16/16 automated tests passed
- GitHub Actions passing

`Python` `AI Agents` `Ollama` `Gemma 3` `Streamlit` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🧩 MCP AI Test Failure Investigator](https://github.com/tahreemfatimaTF/MCP-AI-Test-Failure-Investigator)

Retrieves test failure logs and troubleshooting articles through the Model Context Protocol (MCP), then uses a local LLM to suggest likely causes and fixes with cited evidence. Suggestions require human review.

**Verified results:**

- Two live runs on synthetic failures completed in 28.0 and 34.6 seconds
- All cited evidence in both runs matched the retrieved sources
- 10/10 automated tests passed
- GitHub Actions passing

`Python` `MCP` `Ollama` `Gemma 3` `Test Automation` `Streamlit`

</td>
<td width="50%" valign="top">

### [🧭 AI Agent Goal Drift Auditor](https://github.com/tahreemfatimaTF/AI-Agent-Goal-Drift-Auditor)

Audits AI agent activity logs against assigned goals, permissions and policies. Retrieves the relevant rules with RAG, then two review agents classify possible goal drift with cited evidence for human review.

**Verified results:**

- Correctly classified one normal and one drift scenario, both synthetic, in one live run each
- Preliminary evaluation: too small to estimate accuracy or false-alarm rates
- 22/22 automated tests passed
- GitHub Actions passing

`Python` `AI Safety` `Multi-Agent` `RAG` `Ollama` `Gemma 3`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🎯 AI Change Impact Regression Selector](https://github.com/tahreemfatimaTF/AI-Change-Impact-Regression-Selector)

Selects existing regression tests for a code change using retrieval, then two local LLM agents add impact analysis and advice on each test. The advice is advisory only, and a person makes the final decision.

**Verified results:**

- Retrieval selected all relevant tests in two synthetic scenarios, with 72% and 75% fewer tests than the full suite
- 4 of 7 AI exclusion flags were wrong, so the AI never removes tests
- 13/13 automated tests passed
- GitHub Actions passing

`Python` `RAG` `Regression Testing` `Ollama` `Gemma 3` `Streamlit`

</td>
<td width="50%" valign="top">

### [🗄️ AI Data Migration Validation Auditor](https://github.com/tahreemfatimaTF/AI-Data-Migration-Validation-Auditor)

Uses a local LLM to turn informal migration notes into field mappings, then checks source and target records with deterministic code. AI risk explanations are advisory and require human review.

**Verified results:**

- 7/7 seeded defects found and no false alarms on two small synthetic scenarios
- 8/8 field mappings extracted correctly by AI in each scenario, after tuning on earlier versions
- 17/17 automated tests passed
- GitHub Actions passing

`Python` `Data Migration` `Data Quality` `Ollama` `Gemma 3` `Streamlit`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🌐 AI Localization Translation QA Auditor](https://github.com/tahreemfatimaTF/AI-Localization-Translation-QA-Auditor)

Audits English to Urdu software translation files. Fixed rules verify keys, placeholders and formatting, while a local LLM adds advisory findings on terminology and meaning for human review.

**Verified results:**

- Rules found 7/7 seeded defects with no false alarms on two small synthetic files
- AI review found 3/5 seeded language defects, with 6 false alarms across both files
- 31/31 automated tests passed
- GitHub Actions passing

**Note:** The Urdu translations have not been independently human-validated.

`Python` `Localization Testing` `i18n` `RAG` `Ollama` `Gemma 3`

</td>
<td width="50%" valign="top">

### [♿ MCP AI Accessibility Triage Assistant](https://github.com/tahreemfatimaTF/MCP-AI-Accessibility-Triage-Assistant)

Retrieves existing accessibility findings and remediation guidance through MCP, then uses a local LLM to suggest priorities and fixes for human review.

**Verified results:**

- 6/6 synthetic findings triaged with matching evidence and guidance in one live run
- No invented findings, including on a report with no issues
- 15/15 automated tests passed
- GitHub Actions passing

**Note:** This tool does not scan websites or certify WCAG compliance, and priorities were not scored for correctness.

`Python` `Accessibility` `MCP` `RAG` `Ollama` `Gemma 3`

</td>
</tr>
</table>

## Technical stack

<table>
<tr>
<td><b>AI and LLM</b></td>
<td><img alt="Ollama" src="https://img.shields.io/badge/Ollama-111827?style=for-the-badge&logo=ollama&logoColor=white"> <img alt="Gemma 3" src="https://img.shields.io/badge/Gemma%203-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white"> <img alt="LangSmith" src="https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"> <img alt="n8n" src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white"> <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"></td>
</tr>
<tr>
<td><b>Test automation</b></td>
<td><img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white"> <img alt="Cypress" src="https://img.shields.io/badge/Cypress-17202C?style=for-the-badge&logo=cypress&logoColor=white"> <img alt="Selenium" src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white"></td>
</tr>
<tr>
<td><b>Performance and API</b></td>
<td><img alt="Grafana k6" src="https://img.shields.io/badge/Grafana%20k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white"> <img alt="Postman" src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white"> <img alt="Swagger" src="https://img.shields.io/badge/Swagger-5B8C1A?style=for-the-badge&logo=swagger&logoColor=white"> <img alt="Insomnia" src="https://img.shields.io/badge/Insomnia-4000BF?style=for-the-badge&logo=insomnia&logoColor=white"></td>
</tr>
<tr>
<td><b>Languages and runtime</b></td>
<td><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"> <img alt="Node.js" src="https://img.shields.io/badge/Node.js-3C873A?style=for-the-badge&logo=nodedotjs&logoColor=white"></td>
</tr>
<tr>
<td><b>Data</b></td>
<td><img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-B71C1C?style=for-the-badge"> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"> <img alt="DBeaver" src="https://img.shields.io/badge/DBeaver-382923?style=for-the-badge&logo=dbeaver&logoColor=white"></td>
</tr>
<tr>
<td><b>Delivery</b></td>
<td><img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"> <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"> <img alt="Jira" src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white"> <img alt="Azure DevOps" src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=for-the-badge"></td>
</tr>
</table>

## Research interests

- 🛡️ **AI safety:** how to test that AI systems behave reliably, including when inputs are unexpected or adversarial
- 🎯 **AI alignment:** how to evaluate whether a model's behaviour matches what people intended
- 🤖 **Autonomous AI agents:** how to verify systems that plan, use tools and act over many steps

## Certifications

- **Claude Code in Action**, Anthropic Academy ([verify](https://verify.skilljar.com/c/29z7xopwpqfz))
- **Develop AI-Powered Prototypes in Google AI Studio**, Google Cloud skill badge

---

<p align="center"><b>AI suggests. Engineers verify.</b><br><a href="https://github.com/tahreemfatimaTF?tab=repositories">Explore all repositories</a></p>
