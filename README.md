<div align="center">

# Hi there, I'm Kadari Suresh 👋
### SDET | Java Automation | Selenium | Playwright | API Testing | CI/CD | GenAI Testing

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kadari_Suresh-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suresh-sdet/)
[![GitHub](https://img.shields.io/badge/GitHub-sdet--kadarisuresh-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sdet-kadarisuresh)
[![Email](https://img.shields.io/badge/Email-suresh2k02%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:suresh2k02@gmail.com)

<p align="center">
  <strong>Hands-on SDET building reliable UI & API automation frameworks, distributed CI/CD pipelines, containerized test infrastructure, and GenAI quality evaluations.</strong>
</p>

</div>

---

## 🎯 What I Build

- **Reliable Web UI Automation:** Multi-browser test suites using **Java / Selenium 4** and **Playwright / TypeScript** with explicit synchronization and dynamic wait strategies.
- **API & Contract Testing:** Automated microservices testing using **REST Assured** with Jackson POJO serialization and strict JSON Schema validation.
- **Parallel & Containerized Testing:** Distributed cross-browser execution using **Selenium Grid 4** and **Docker Compose** to accelerate regression pipeline runtimes.
- **CI/CD Quality Pipelines:** Automated regression gates and scheduled nightly builds using **GitHub Actions** and **Jenkins**.
- **Rich Diagnostics & Reporting:** Failure diagnostics using screenshots, execution traces, network logs, and automated test reports.
- **GenAI & LLM Quality Evals:** Evaluation suites measuring RAG faithfulness, prompt injection robustness, and Model Context Protocol (MCP) server compliance.

---

## 🏛️ Portfolio Automation Architecture

```mermaid
flowchart TD
    subgraph DOM["Testing & Evaluation Domains"]
        UI["Web UI Automation<br/>Java & Selenium"]
        PW["Browser Automation<br/>Playwright & TypeScript"]
        API["API Testing<br/>REST Assured & Jackson"]
        AI["GenAI & MCP Evaluations<br/>Vitest & Zod"]
    end

    subgraph CI["CI/CD Orchestration"]
        GHA["GitHub Actions<br/>PR & Workflow Execution"]
        JNK["Jenkins<br/>Scheduled Regression"]
    end

    subgraph EXEC["Test Execution Infrastructure"]
        TNG["TestNG Runner"]
        GRID["Selenium Grid 4<br/>Docker Hub & Browser Nodes"]
        APIRUN["REST Assured Execution<br/>Direct HTTP Transport"]
        PWT["Playwright Test Runner<br/>Chromium, Firefox & WebKit"]
        VIT["Vitest Evaluation Runner"]
    end

    subgraph REPORT["Reporting & Diagnostics"]
        ALR["Allure Reports"]
        PWR["Playwright HTML Reports<br/>Traces & Screenshots"]
        EVAL["GenAI Evaluation Results"]
    end

    GHA --> UI
    GHA --> PW
    GHA --> API
    GHA --> AI
    JNK --> UI

    UI --> TNG
    TNG --> GRID
    GRID --> ALR

    PW --> PWT
    PWT --> PWR

    API --> APIRUN
    APIRUN --> ALR

    AI --> VIT
    VIT --> EVAL
```

---

## 🚀 Featured Portfolio Projects

Six hands-on projects demonstrating scalable test automation frameworks, infrastructure engineering, and modern quality evaluation practices:

| Project | Tech Stack | Key Implementations | CI Pipeline |
| :--- | :--- | :--- | :--- |
| **[🤖 genai-agent-mcp-testing-framework](https://github.com/sdet-kadarisuresh/genai-agent-mcp-testing-framework)** | TypeScript, Vitest, `@modelcontextprotocol/sdk`, Zod | **GenAI & MCP Server Testing:** Built an evaluation suite testing Model Context Protocol (MCP) servers, JSON-RPC 2.0 tool contracts, RAG faithfulness scoring, prompt injection defense, and multi-step agent trajectories. | [![CI](https://github.com/sdet-kadarisuresh/genai-agent-mcp-testing-framework/actions/workflows/ai-evals.yml/badge.svg)](https://github.com/sdet-kadarisuresh/genai-agent-mcp-testing-framework) |
| **[🐳 sdet-dockerized-grid-platform](https://github.com/sdet-kadarisuresh/sdet-dockerized-grid-platform)** | Docker Compose, Selenium Grid 4, Java 17, TestNG | **Containerized Test Infrastructure:** Built a Docker-based Selenium Grid 4 platform supporting parallel Chrome and Firefox execution, dynamic node scaling, shared memory optimization, and pre-flight cluster healthchecks. | [![CI](https://github.com/sdet-kadarisuresh/sdet-dockerized-grid-platform/actions/workflows/docker-grid-test.yml/badge.svg)](https://github.com/sdet-kadarisuresh/sdet-dockerized-grid-platform) |
| **[⚡ sdet-playwright-framework](https://github.com/sdet-kadarisuresh/sdet-playwright-framework)** | TypeScript, Playwright Test, Allure | **Modern Web Automation:** Automated complex browser scenarios across Chromium, Firefox, and WebKit using custom test fixtures, native auto-waiting, network route mocking, HTTP 500 failure simulation, and Shadow DOM locator handling. | [![CI](https://github.com/sdet-kadarisuresh/sdet-playwright-framework/actions/workflows/playwright.yml/badge.svg)](https://github.com/sdet-kadarisuresh/sdet-playwright-framework) |
| **[🔌 sdet-api-automation-framework](https://github.com/sdet-kadarisuresh/sdet-api-automation-framework)** | Java 17, REST Assured 5, Jackson, TestNG | **Microservices API Testing:** Implemented automated CRUD testing for booking services with Jackson POJO models, dynamic test data generation (JavaFaker), strict Draft-07 JSON Schema validation, and token authentication. | [![CI](https://github.com/sdet-kadarisuresh/sdet-api-automation-framework/actions/workflows/api-tests.yml/badge.svg)](https://github.com/sdet-kadarisuresh/sdet-api-automation-framework) |
| **[🏢 orangehrm-enterprise-automation](https://github.com/sdet-kadarisuresh/orangehrm-enterprise-automation)** | Java 17, Selenium 4, Jenkins, Allure, TestNG | **Enterprise HRMS Automation:** Automated 42 regression scenarios across 7 core modules. Handled Vue.js asynchronous loading with a custom `SpinnerWait`, component-based WebTable models, and scheduled nightly Jenkins CI runs. | [![CI](https://github.com/sdet-kadarisuresh/orangehrm-enterprise-automation/actions/workflows/nightly-build.yml/badge.svg)](https://github.com/sdet-kadarisuresh/orangehrm-enterprise-automation) |
| **[🛒 sdet-java-automation](https://github.com/sdet-kadarisuresh/sdet-java-automation)** | Java 17, Selenium 4, Owner API, AssertJ | **E-Commerce E2E Framework:** Built a thread-safe parallel test framework using `ThreadLocal<WebDriver>`, fluent Page Object Model (method chaining), and type-safe environment configuration via the Owner API. | [![CI](https://github.com/sdet-kadarisuresh/sdet-java-automation/actions/workflows/tests.yml/badge.svg)](https://github.com/sdet-kadarisuresh/sdet-java-automation) |

---

## 🛠️ Technical Skills

### 🔹 Core Automation & Languages
- **Languages:** Java 17+, TypeScript, JavaScript, SQL
- **Web UI Automation:** Selenium WebDriver 4, Playwright
- **API Automation:** REST Assured, Postman, HTTP Client
- **Testing Frameworks:** TestNG, Vitest, Cucumber BDD
- **Design Patterns:** Page Object Model (POM), Fluent POM, Factory Pattern, Builder Pattern

### 🔹 Advanced & Infrastructure
- **Containerization & Grid:** Docker, Docker Compose, Selenium Grid 4 (Distributed & Scaled)
- **CI/CD & Build Tools:** GitHub Actions, Jenkins, Maven, Git
- **Contract & Schema Validation:** JSON Schema Validator (Draft-07), Jackson Databind, Zod
- **Reporting & Observability:** Allure Reports, Playwright Trace Viewer, Log4j2

### 🔹 GenAI & Quality Evaluations
- **MCP Testing:** Model Context Protocol server validation, JSON-RPC 2.0 message/request-response validation, tool schema contracts
- **LLM Evals:** RAG faithfulness, hallucination detection, answer relevance
- **AI Safety & Agent Evals:** Prompt injection and jailbreak testing, PII leakage detection, multi-step agent trajectory evaluation

---

## 🛡️ Reliability & Flaky-Test Prevention

1. **Explicit Synchronization Policy:**
   - Strict avoidance of arbitrary `Thread.sleep()`. All UI interactions route through explicit wait factories, Vue overlay handlers (`SpinnerWait`), or Playwright auto-waiting.
2. **Thread Safety & Parallel Isolation:**
   - Encapsulate browser sessions within `ThreadLocal<WebDriver>` and isolated browser contexts, preventing session collisions during parallel runs.
3. **Shift-Left API Contract Verification:**
   - Enforce schema contracts at the API layer to catch microservice payload regressions before they cascade into UI-level failures.
4. **Infrastructure Tuning:**
   - Configure container shared memory (`/dev/shm 2 GB`) and pre-flight healthcheck verification to reduce Chromium/browser instability in headless CI runners.

---

## 🤝 Let's Connect

I am open to **SDET and Automation Test Engineer** opportunities where I can contribute to scalable automation frameworks, API testing, CI/CD quality engineering, and GenAI testing.

- 💼 **LinkedIn:** [linkedin.com/in/suresh-sdet](https://www.linkedin.com/in/suresh-sdet/)
- 💻 **GitHub:** [github.com/sdet-kadarisuresh](https://github.com/sdet-kadarisuresh)
- 📧 **Email:** [suresh2k02@gmail.com](mailto:suresh2k02@gmail.com)

*Building reliable automation. Improving software quality. Exploring the future of AI-driven testing.*
