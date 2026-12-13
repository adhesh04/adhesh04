<!--
  Fast-first-paint GitHub profile.
  All essential identity and project details are native Markdown.
  SVGs are local, theme-aware enhancements; no external image services.
-->

# Adhesh Murali

**AI engineer · software engineer · systems builder**  
Chennai, India · Curious about the space between research and production.

I build intelligent systems that **perceive, reason, and act** — and I care just as much about the engineering that makes them reliable as the ideas that make them interesting.

[**Explore my work ↓**](#selected-work) &nbsp;·&nbsp; [**Research ↗**](https://doi.org/10.1109/ICEARS67481.2026.11416747) &nbsp;·&nbsp; [**LinkedIn ↗**](https://www.linkedin.com/in/adhesh-m-28399b257/) &nbsp;·&nbsp; [**Email ↗**](mailto:adhesh04@gmail.com)

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="./assets/identity-mobile-dark.svg">
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="./assets/identity-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/identity-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/identity-light.svg">
  <img alt="Adhesh's visual signature: Build carefully. Stay curious. From exploring ideas to shipping systems." src="./assets/identity-light.svg" width="100%">
</picture>

### A few things I've put into the world

**Production.** Helped deliver KaarTech's enterprise AI use-case platform; led a three-intern team across research, implementation, testing, and deployment, with **400+ AI use cases across 8 industries**.

**Research.** Co-authored a **2026 IEEE conference paper** on multimodal attention and distraction detection for online learning.

**Independent builds.** From contextual-bandit interventions and document-grounded AI agents to operations-research route optimization.

---

## Selected work

### 01 / [EmoFocus AI — attention-aware computing](https://github.com/adhesh04/EmoFocusAI)

**Research-minded ML, built as an application.** A multimodal productivity system that combines visual attention cues, emotional signals, and browser behavior to estimate focus and choose personalized micro-interventions.

`MediaPipe` `OpenCV` `PyTorch` `Contextual bandits` `FastAPI` `PostgreSQL` `Docker`

**Interesting engineering decision:** separate perception from decision-making. Signals describe the current attention state; a contextual policy selects an intervention; recovery feedback informs later decisions.

[Explore the architecture and code ↗](https://github.com/adhesh04/EmoFocusAI)

### 02 / [Financial Document Analyzer — grounded agent workflows](https://github.com/adhesh04/Financial_Document_Analyzer_AI)

**Agent orchestration with operational constraints.** A financial-PDF analysis workflow built around FastAPI and CrewAI, with document-grounded prompts, explicit missing-data handling, and asynchronous tasks for long-running inference.

`Python` `FastAPI` `CrewAI` `Ollama` `Redis` `Celery`

**Interesting engineering decision:** move slow model work out of the request cycle, and constrain generated answers to what the uploaded document actually supports.

[Inspect the pipeline ↗](https://github.com/adhesh04/Financial_Document_Analyzer_AI)

### 03 / [Public Transit Route Optimization — algorithms in the real world](https://github.com/adhesh04/Public-Transit-Route-Optimisation-System)

**Optimization beyond a toy dataset.** A route-planning system applying Google OR-Tools to vehicle-routing problems, with OpenStreetMap data and a containerized web application.

`Python` `Google OR-Tools` `OpenStreetMap` `Docker` `Azure`

**Interesting engineering decision:** model operational constraints explicitly, then connect the solver to practical geographic inputs.

[See the project ↗](https://github.com/adhesh04/Public-Transit-Route-Optimisation-System)

<details>
<summary><strong>More experiments, tools, and side quests</strong></summary>

<br>

- **[Local PDF RAG Assistant](https://github.com/adhesh04/Ragbot-telegram-bot)** — privacy-first Telegram PDF Q&A with Ollama, ChromaDB, and local embeddings.
- **[Real Estate Price Prediction](https://github.com/adhesh04/Real-Estate-Price-Prediction-System)** — a Flask-based ML application using random forests.
- **[HR Onboarding Automation](https://github.com/adhesh04/HR_Onboarding_Automation)** — UiPath automation for employee onboarding documents.
- **[Employee Reward Management](https://github.com/adhesh04/Emp-Reward-Mng-System)** — full-stack performance and rewards workflows.
- **[Browse everything I've built](https://github.com/adhesh04?tab=repositories)** — small experiments included. Curiosity rarely stays in one stack.

</details>

---

## From paper to product

**[Efficient Distraction Detection System using Hybrid AI for Attention Sensitive Online Learning](https://doi.org/10.1109/ICEARS67481.2026.11416747)**  
*ICEARS 2026 · IEEE · Co-author*

The paper investigates multimodal signals for detecting attention drift in online learning, combining visual, emotional, and behavioral information. It connects closely to the questions explored in EmoFocus AI: what should a system observe, when should it respond, and how should it adapt?

[Read the publication ↗](https://doi.org/10.1109/ICEARS67481.2026.11416747) &nbsp;·&nbsp; [Explore EmoFocus ↗](https://github.com/adhesh04/EmoFocusAI)

## Engineering in practice

**AI Forward Deployed Engineer Intern · KaarTech**  
*November 2025 – May 2026 · KCSM enterprise AI use-case platform*

- Led a **three-intern team** through delivery of an AI-use-case discovery and management platform deployed to production.
- Built across **Angular / TypeScript**, **Node.js / Express**, and **MongoDB**, including API, UI, and data-model work.
- Contributed **400+ AI use cases across eight industries**, search workflows, analytics dashboards, and release validation.

I enjoy the entire path from a sketch on a whiteboard to the awkward, necessary details of getting software into production.

---

## A system in motion

A tiny visual explanation of the *EmoFocus* decision loop. **The diagram is optional; the system works as a story even when the image doesn't load.** The animation illustrates a conceptual pipeline, not live application telemetry.

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="./assets/system-flow-mobile-dark.svg">
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="./assets/system-flow-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/system-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/system-flow-light.svg">
  <img alt="EmoFocus flow: perceive visual and behavioral signals, estimate attention, select a contextual policy, intervene, and use recovery feedback to improve later decisions." src="./assets/system-flow-light.svg" width="100%">
</picture>

The design principle behind the loop: **separate sensing, reasoning, and action**. Make each stage inspectable. Make feedback useful.

<details>
<summary><strong>Under the hood — the tools I reach for</strong></summary>

<br>

| Problem space | Tools and ideas |
| :-- | :-- |
| Intelligent systems | Python, PyTorch, contextual bandits, RAG, LangChain, CrewAI |
| API and application engineering | FastAPI, Flask, Node.js, Express, TypeScript, Angular |
| Data and asynchronous work | PostgreSQL, MongoDB, Redis, Celery, ChromaDB |
| Infrastructure and automation | Docker, Azure, Git, UiPath |
| Optimization and perception | Google OR-Tools, OpenCV, MediaPipe |

</details>

---

### Let's build something worthwhile.

I like ambitious ideas, clear interfaces, thoughtful trade-offs, and the kind of debugging session where the architecture gets better afterward.

[**GitHub**](https://github.com/adhesh04) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/adhesh-m-28399b257/) &nbsp;·&nbsp; [**Email**](mailto:adhesh04@gmail.com) &nbsp;·&nbsp; [**IEEE publication**](https://doi.org/10.1109/ICEARS67481.2026.11416747)

<sub>Designed for the reader first. Built from local SVG assets; no external stats widgets, remote badges, or JavaScript.</sub>
