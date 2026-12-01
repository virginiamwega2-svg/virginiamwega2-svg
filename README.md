# Hi, I'm Virginia Mwega 👋

### AI Developer Experience Engineer

**AI APIs & SDKs · LLM Evaluation & Reliability · LLM Observability · OpenTelemetry · Developer Documentation**

I work at the intersection of **AI engineering, software development, and Developer Experience (DevEx)**.

I build developer-facing applications and AI integrations, explore practical approaches to evaluating and improving AI system reliability, and create technical documentation that helps developers understand, integrate, test, and troubleshoot complex technologies.

My work combines hands-on engineering with technical communication: building working examples, validating implementation workflows, documenting engineering decisions, and identifying friction throughout the developer journey.

I believe great Developer Experience is more than good documentation. It brings together reliable software, intuitive interfaces, practical examples, actionable errors, and well-designed workflows that developers can understand and trust.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/virginiamwega/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Explore-1A7F37?logo=vercel&logoColor=white)](https://virginia-mwega.vercel.app/)
[![Technical Writing](https://img.shields.io/badge/Technical_Writing-Read-7C3AED?logo=hashnode&logoColor=white)](https://virginiamwega-com.vercel.app/)

---

## What I Work On

- **AI Developer Experience** — improving how developers discover, integrate, configure, and troubleshoot AI technologies.
- **AI APIs & SDKs** — building practical integrations and documenting API workflows, implementation patterns, and common challenges.
- **LLM Evaluation & Reliability** — designing evaluation approaches, testing AI system behaviour, and assessing correctness, consistency, and evidence.
- **LLM Observability** — exploring traces, metrics, instrumentation, and visibility across AI-powered application workflows.
- **OpenTelemetry** — applying instrumentation and telemetry concepts to application monitoring, debugging, and observability.
- **Developer Documentation** — creating QuickStarts, API references, integration guides, troubleshooting resources, and tutorials grounded in working implementations.

---

## Featured Projects

### 01. [AI Customer Support Response Evaluator](https://github.com/virginiamwega2-svg/ai-customer-support-evaluator)

**Making AI-generated customer-support responses measurable, testable, and more reliable.**

An engineering project exploring how AI-generated customer-support responses can be evaluated against verified context, explicit expectations, and structured quality criteria.

The project focuses on distinguishing verifiable claims from qualitative response quality and building repeatable evaluation workflows.

**Engineering focus:**
- Deterministic evaluation of verifiable customer-support claims.
- Refund and payout accuracy, including conflicting dates and unsupported promises.
- Structured evaluation datasets and benchmark development.
- Evidence-based validation rather than relying on plausible-sounding responses.
- Evaluation reliability, consistency, and explainability.

**Focus:** AI evaluation, test engineering, evidence engineering, measurement, and response reliability.

### 02. [OpenAI SDK Documentation Practice](https://github.com/virginiamwega2-svg/openai-sdk-docs-practice)

**Engineering better developer experiences for AI APIs and SDKs.**

A practical project using the OpenAI JavaScript SDK and Responses API to demonstrate how implementation, documentation, testing, observability, and evaluation work together.

**Engineering focus:**
- SDK setup, QuickStarts, API guidance, and troubleshooting.
- Input validation and actionable error handling.
- Automated tests and repeatable CI workflows.
- Application-level OpenTelemetry instrumentation and metrics.
- Token usage, streaming performance, and privacy-conscious telemetry.
- Simulated and optional live pairwise evaluation workflows.

**Focus:** AI API documentation, SDK integration, developer onboarding, observability, and evaluation.

### 03. [AI Developer Experience Lab](https://github.com/virginiamwega2-svg/ai-developer-experience-lab)

**Build it. Test it. Find the friction. Improve the journey.**

An Express and TypeScript API project examining the developer experience behind a working API, from initial setup and successful requests to validation failures and troubleshooting.

**Engineering focus:**
- REST API development with TypeScript and Zod validation.
- Automated testing of successful and invalid requests.
- OpenAPI documentation and API specification validation.
- Developer experience audits and troubleshooting guides.
- GitHub Actions and repeatable development workflows.
- Practical documentation informed by implementation and testing.

**Focus:** API usability, developer onboarding, testing, and documentation quality.

### Additional Project

**[FamNest](https://famnest-iota.vercel.app/)** — A full-stack family wellness and organization application demonstrating product development and application engineering with Next.js, React, and TypeScript.

[Explore the source code](https://github.com/virginiamwega2-svg/Famnest)

---

## Open-Source Contributions

I contribute to open-source software through application-level engineering, AI integrations, developer experience improvements, and practical implementation examples.

**Five merged external pull requests** across two open-source projects:

### [answerLoops — Support Self-Hosted Chat Provider Defaults](https://github.com/answerLoops/answerLoops/pull/779)

Added server-wide defaults for self-hosted chat providers and models, extending configuration support across multiple AI providers.

- Added support for OpenAI, Anthropic, Google Gemini, Groq, and Mistral provider defaults.
- Preserved workspace-specific provider and API-key configuration precedence.
- Added model configuration requirements for non-OpenAI providers.
- Improved the Simulation model picker and AI settings experience.
- Updated configuration examples, documentation, logging warnings, and tests.

**Focus:** AI provider integrations, configuration workflows, developer experience, and reliable self-hosted deployments.

### [answerLoops — Handle Non-JSON HTTP Error Responses in the Agent SDK](https://github.com/answerLoops/answerLoops/pull/714)

Improved Agent SDK error handling so unsuccessful HTTP responses with non-JSON bodies are handled through the existing `AgentApiError` mechanism.

- Handled malformed and empty HTTP error response bodies.
- Preserved structured error details and error codes when valid JSON is returned.
- Prevented JSON parsing failures from obscuring the original HTTP error.
- Added regression tests covering different response body scenarios.

**Focus:** SDK reliability, error handling, API usability, and regression testing.

### [FiscalLM — Add Vercel AI SDK Usage Example](https://github.com/magna56/fiscallm/pull/25)

Added a practical Vercel AI SDK integration example to demonstrate AI-powered application workflows.

- Demonstrated `generateText` and `streamText` in a Next.js App Router application.
- Integrated usage tracking with `meter.track(...)`.
- Included background reporting with `waitUntil`.
- Documented dependencies, environment variables, and example requests.

*The contribution disclosed that local type-checking and test execution could not be completed in the Windows environment.*

### [answerLoops — Fix GitHub Ticket Message Markdown Rendering](https://github.com/answerLoops/answerLoops/pull/628)

Improved how GitHub ticket messages are rendered within the application.

- Added Markdown and GitHub Flavored Markdown rendering.
- Preserved plain-text rendering for other communication channels.
- Addressed safe handling of links, images, and raw HTML.
- Maintained attachment support and added focused regression tests.

### [answerLoops — Style Documentation Sidebar Actions](https://github.com/answerLoops/answerLoops/pull/549)

Improved the documentation sidebar's Log in and Start trial actions.

- Refined primary and secondary button styling.
- Reused existing documentation theme variables.
- Improved interaction states and responsive behaviour.
- Added focused tests for the documentation layout.

**Open-source interests:** AI integrations, developer tooling, API usability, technical documentation, and reliable software.

---

## Technologies & Tools

**Languages**

TypeScript · JavaScript · Python

**Web & Backend Engineering**

Node.js · Express · React · Next.js

**AI & APIs**

OpenAI JavaScript SDK · Responses API · LLM APIs · REST APIs · Vercel AI SDK

**Evaluation & Reliability**

Deterministic Evaluation · Scenario-Based Testing · Benchmarking · Pairwise Evaluation · Evidence-Based Validation

**Observability**

OpenTelemetry · Application Instrumentation · Distributed Tracing Concepts · Metrics · Token Usage Monitoring

**Testing & Automation**

Vitest · Supertest · Automated API Testing · GitHub Actions · CI Workflows

**Documentation & Developer Experience**

Markdown · QuickStarts · API References · Integration Examples · Troubleshooting Guides · OpenAPI · Docs-as-Code

**Developer Workflow**

Git · GitHub · CI/CD · Reproducible Development Workflows

---

## Writing & Technical Communication

I write about practical engineering topics across AI integrations, Developer Experience, API documentation, LLM evaluation, observability, and open-source software.

My writing connects engineering concepts with practical implementation, helping developers understand not just how technologies work, but how to use, test, and troubleshoot them.

- [Technical Writing Portfolio](https://virginiamwega-com.vercel.app/)
- [Medium](https://medium.com/@virginia-mwega2)
- [Hashnode](https://hashnode.com/@veemwega)
- [Portfolio Website](https://virginia-mwega.vercel.app/)

---

## My Approach to Developer Experience

I see Developer Experience as an engineering discipline that connects the quality of a technology with the experience of the developers building with it.

My approach brings together:

**Build → Test → Understand → Document → Observe → Evaluate → Improve**

Whether I am building an AI SDK integration, evaluating an AI-powered workflow, improving application observability, writing technical documentation, or contributing to open source, my goal is to make technical systems easier to understand, more reliable to use, and better for developers.

---

## Let's Connect

I'm interested in opportunities and collaborations involving:

**AI Developer Experience · AI Developer Documentation · Developer Relations · AI APIs & SDKs · LLM Evaluation · LLM Observability**

[LinkedIn](https://www.linkedin.com/in/virginia-mwega/) · [Portfolio](https://virginia-mwega.vercel.app/) · [Technical Writing](https://virginia-mwega-com.vercel.app/)
