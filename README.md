# Adhesh Murali

**AI Engineer · Software Engineer · Systems Builder** &nbsp; · &nbsp; Chennai, India

I build intelligent systems that **perceive, reason, learn and ship** — from research prototypes to production software. I am particularly interested in the space where model behavior meets systems engineering.

[**LinkedIn ↗**](https://linkedin.com/in/adhesh-m-28399b257) &nbsp; / &nbsp; [**IEEE research ↗**](https://ieeexplore.ieee.org/document/11416747) &nbsp; / &nbsp; [**Selected work ↓**](#-ls-projects---flagship) &nbsp; / &nbsp; [**Email ↗**](mailto:adhesh04@gmail.com)

<p align="center">
  <picture>
    <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="./assets/hero-mobile-dark.svg" />
    <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="./assets/hero-mobile-light.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <img src="./assets/hero-dark.svg" width="100%" alt="From signal to system: an illustrated engineering architecture identity." />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="./assets/proof-mobile-dark.svg" />
    <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="./assets/proof-mobile-light.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/proof-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/proof-dark.svg" />
    <img src="./assets/proof-dark.svg" width="100%" alt="Six months in production at KaarTech, team of three led, IEEE 2026 publication, more than 400 AI use cases across eight industries." />
  </picture>
</p>

## `>` whoami

```python
class AdheshMurali:
    role      = "AI Engineer · Software Engineer · Systems Builder"
    location  = "Chennai, Tamil Nadu, India"
    interests = ["LLM Architectures", "RAG", "Reinforcement Learning",
                 "Multi-Agent Systems", "Multimodal ML", "Production MLOps"]
    research  = "IEEE 2026 · Hybrid AI for Attention-Sensitive Learning"
    shipped   = "KCSM Enterprise AI SaaS @ KaarTech · live production"
    team_led  = "Three interns · full software delivery lifecycle"
```

> **The work I enjoy most:** making an interesting AI idea work outside a notebook — designing interfaces, handling failure paths, connecting models to reliable infrastructure, and shipping something people can actually use.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <img src="./assets/divider-dark.svg" width="100%" alt="Section separator" />
  </picture>
</p>

## `>` ls projects/ --flagship

Three projects that describe the kind of engineering I like doing: **contextual intelligence**, **agent orchestration**, and **optimization under real-world constraints**.

### 01 / [EmoFocus AI — Real-Time Multimodal Attention Platform](https://github.com/adhesh04/EmoFocusAI)

`Nov 2025 – Present` · Research-aligned ML application · [View source ↗](https://github.com/adhesh04/EmoFocusAI)

<p align="center">
  <picture>
    <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="./assets/project-emofocus-mobile-dark.svg" />
    <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="./assets/project-emofocus-mobile-light.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/project-emofocus-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/project-emofocus-dark.svg" />
    <img src="./assets/project-emofocus-dark.svg" width="100%" alt="EmoFocus architecture: signals from face and behavior enter an attention state and reinforcement-learning intervention policy, with recovery feedback." />
  </picture>
</p>

An intelligent productivity system that estimates attention from **visual, emotional, and digital behavior signals** and selects personalized micro-interventions to help users recover focus.

**Architecture highlights**

- **Perception:** `MediaPipe` and `OpenCV` for facial-attention cues; `DeepFace` for emotion signals; browser/tab behavior as additional context.
- **Decision:** a deep contextual multi-armed bandit with user embeddings and `REINFORCE` policy updates, informed by a logarithmic recovery-time reward.
- **LLM assistant:** Focus Advisor RAG microservice using `LangChain`, `ChromaDB` and `Llama 3.2`, with semantic retrieval, safeguards and source attribution.
- **Deployment:** `FastAPI`, `PyTorch`, `PostgreSQL / Supabase`, `Docker` and `Azure Container Apps`.

**Why the architecture matters:** perception, policy selection, and recovery feedback are separated, making each layer easier to reason about and improve. Related to my [IEEE 2026 research](https://ieeexplore.ieee.org/document/11416747).

### 02 / [AI-Powered Financial Document Analyzer](https://github.com/adhesh04/Financial_Document_Analyzer_AI)

`Dec 2025 – Jan 2026` · Multi-agent system · [View source ↗](https://github.com/adhesh04/Financial_Document_Analyzer_AI)

<p align="center">
  <picture>
    <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="./assets/project-financial-mobile-dark.svg" />
    <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="./assets/project-financial-mobile-light.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/project-financial-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/project-financial-dark.svg" />
    <img src="./assets/project-financial-dark.svg" width="100%" alt="Four-stage CrewAI workflow for financial document verification, analysis, risk assessment and investment strategy." />
  </picture>
</p>

A document-analysis platform that coordinates specialist agents to extract financial information, assess risk, and produce grounded analysis from uploaded reports.

**Architecture highlights**

- **Orchestration:** `CrewAI` pipeline — Document Verifier → Financial Analyst → Risk Analyst → Investment Strategist.
- **Grounding:** uploaded reports guide agent responses; prompts enforce document-specific constraints to reduce unsupported assertions.
- **Async execution:** `Redis` and `Celery` decouple long-running inference from HTTP request handling.
- **Persistence:** `SQLite` audit and historical retrieval; `FastAPI` API layer and `Mistral` inference.

**Why the architecture matters:** agent roles are explicit, slow inference is decoupled from the API, and the system maintains traceability of its analysis.

### 03 / [Public Transit Route Optimisation System](https://github.com/adhesh04/Public-Transit-Route-Optimisation-System)

Operations research · Geospatial services · [View source ↗](https://github.com/adhesh04/Public-Transit-Route-Optimisation-System)

<p align="center">
  <picture>
    <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="./assets/project-transit-mobile-dark.svg" />
    <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="./assets/project-transit-mobile-light.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/project-transit-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/project-transit-dark.svg" />
    <img src="./assets/project-transit-dark.svg" width="100%" alt="Route optimisation architecture: road-network inputs, constraints and Google OR-Tools solver producing routes." />
  </picture>
</p>

A public-transport route planning system using mathematical optimization to improve operational efficiency under practical transport constraints.

- **Optimization engine:** `Google OR-Tools` vehicle-routing problem (VRP) solver.
- **Real-world map data:** `OpenStreetMap` for geospatial routing inputs.
- **Infrastructure:** `Python`, `Docker`, `Azure App Service`.

**Why the architecture matters:** operational constraints are modeled explicitly instead of approximating the problem with a simple shortest-path example.

### More things I've built

**[Ragbot — Telegram RAG Bot](https://github.com/adhesh04/Ragbot-telegram-bot)** · Conversational retrieval-augmented generation from a custom knowledge base, delivered through Telegram.

**[RealVal — Real Estate Price Prediction](https://github.com/adhesh04/Real-Estate-Price-Prediction-System)** · `Flask`, `Random Forest`, and an HTML/CSS/JS frontend with actual-versus-predicted price visualizations.

<details>
<summary><b>Explore the other experiments, automations and side quests</b></summary>

| Project | Stack | What I explored |
|---|---|---|
| [EmpPerks](https://github.com/adhesh04/Emp-Reward-Mng-System) | Full-stack · MySQL | Employee reward and performance management |
| [HR Onboarding Automation](https://github.com/adhesh04/HR_Onboarding_Automation) | UiPath REFramework | ID and offer-letter generation, employee email workflows |
| Retro Rush | Flutter · Flame | Arcade-style cross-platform game |
| Budget Buddy | Flutter | Expense tracking and category analytics |
| IoT Water Converter | Arduino | TDS-driven water-routing concept |
| [Flights Tracker](https://github.com/adhesh04/Flights-Tracker-Automation) | Python | Flight listing tracking automation |
| [Job Listings Tracker](https://github.com/adhesh04/Job-Lisitings-Tracker-Automation) | Python | Job listings scraping and tracking |
| [Netflix Clone](https://github.com/adhesh04/Netflix-Clone-Proj) | HTML · CSS · JS | Frontend interface reproduction |
| [Advanced RPA](https://github.com/adhesh04/Advanced-Robotic-Process-Automation-Practices) | UiPath | Automation practices and workflows |

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <img src="./assets/divider-dark.svg" width="100%" alt="Section separator" />
  </picture>
</p>

## `>` cat experience.log

### AI Forward Deployed Engineer — Intern · **KaarTech**

`Nov 2025 – May 2026` · **KCSM — Enterprise AI Use Case Repository** · Shipped to live production

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/production-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/production-dark.svg" />
    <img src="./assets/production-dark.svg" width="100%" alt="KaarTech KCSM production platform: 18 MongoDB collections, 400 plus AI use cases across eight industries." />
  </picture>
</p>

Led a **three-intern team** through research, architecture, implementation, validation, and deployment of an enterprise SaaS platform for AI use-case discovery, creation and management.

| Engineering area | Contributions |
|---|---|
| **Frontend** | Angular + TypeScript landing pages, catalog, responsive dashboards and product interfaces |
| **Backend** | Node.js + Express REST APIs, CRUD, search and service logic |
| **Data** | MongoDB modeling across 18 collections; seeding **400+ AI use cases spanning eight industries** |
| **AI workflows** | AI-assisted content generation, prompt engineering and keyword + semantic hybrid search |
| **Analytics** | DAU / WAU / MAU telemetry, ApexCharts, amCharts4 and ag-grid drilldowns |
| **Quality / release** | Validated migration scripts, integration/regression testing and environment promotion |

`Angular` · `TypeScript` · `Node.js` · `Express` · `MongoDB` · `Postman` · `Analytics` · `Generative AI`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <img src="./assets/divider-dark.svg" width="100%" alt="Section separator" />
  </picture>
</p>

## `>` cat publication.md

### Efficient Distraction Detection System using Hybrid AI for Attention Sensitive Online Learning

**IEEE · Published March 9, 2026** · [Read on IEEE Xplore ↗](https://ieeexplore.ieee.org/document/11416747)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/research-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/research-dark.svg" />
    <img src="./assets/research-dark.svg" width="100%" alt="IEEE 2026 publication illustrating multimodal signals, user-aware policy, recovery-time reward, and online learning." />
  </picture>
</p>

Research into **user-embedded deep policy learning** for context-sensitive, personalized cognitive interventions.

- Multimodal visual, behavioral and emotional signals inform policy state.
- A neural policy with user-specific embeddings chooses interventions.
- A logarithmic recovery-time reward is used to evaluate attention restoration.
- Online stochastic policy-gradient updates support adaptation over sessions.
- The paper reports improved recovery against non-adaptive baselines under its controlled evaluation setup.

This research informs the design of **[EmoFocus AI](https://github.com/adhesh04/EmoFocusAI)** — connecting controlled model evaluation with a larger end-to-end application.

### `> trace systems --animate`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/system-loop-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/system-loop-dark.svg" />
    <img src="./assets/system-loop-dark.svg" width="100%" alt="Subtle animated five-stage engineering flow: perceive, understand, decide, execute, learn." />
  </picture>
</p>

*A separate, self-contained SVG below the core engineering evidence. The README remains fully readable without it; motion is disabled for reduced-motion preferences where supported.*

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <img src="./assets/divider-dark.svg" width="100%" alt="Section separator" />
  </picture>
</p>

## `>` skills --matrix

I work across the full path from a model idea to a deployed interface. This is the stack I reach for, not a list of logos for its own sake.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/capabilities-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/capabilities-dark.svg" />
    <img src="./assets/capabilities-dark.svg" width="100%" alt="Five engineering capability clusters: AI and research, applications, data systems, deployment and exploration." />
  </picture>
</p>

| Discipline | Technologies & approaches |
|---|---|
| **LLMs & agents** | LangChain, CrewAI, Ollama, LLaMA 3 / 3.2, Mistral, ChromaDB, multi-agent orchestration, RAG |
| **RL & computer vision** | PyTorch, TensorFlow, contextual bandits, REINFORCE, MediaPipe, DeepFace, OpenCV, online learning |
| **Backend & MLOps** | FastAPI, Flask, Node.js, Express.js, Celery, Redis, Docker, Supabase, scikit-learn |
| **Languages** | Python, JavaScript, TypeScript, Java, C, SQL, PL/SQL, HTML, CSS |
| **Frontend & mobile** | Angular, Flutter, web UI, dashboards, data visualization |
| **Data** | MongoDB, PostgreSQL, MySQL, SQLite, Redis |
| **Cloud & delivery** | Microsoft Azure (Container Apps, App Service, resource groups), AWS, GCP, Git, Postman |
| **Automation** | UiPath Studio, REFramework, Orchestrator Queues |

<details>
<summary><b>Notes from the workbench — tools by domain</b></summary>

**Modeling / perception:** PyTorch · TensorFlow · OpenCV · MediaPipe · DeepFace · scikit-learn

**Agent systems:** CrewAI · LangChain · ChromaDB · Ollama · Llama · Mistral · retrieval and prompt controls

**Applications:** Angular · TypeScript · Node.js · Express · FastAPI · Flask · Flutter · Python

**Infra / data:** Azure · AWS · Google Cloud · Docker · MongoDB · PostgreSQL · MySQL · Redis · SQLite · Supabase

**Automation:** UiPath REFramework · Orchestrator Queues · workflow scripting

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <img src="./assets/divider-dark.svg" width="100%" alt="Section separator" />
  </picture>
</p>

## `>` github --pulse

I use GitHub as a workbench: some repositories are polished deliverables; others document the iterations and experiments behind them.

[**Browse my repositories ↗**](https://github.com/adhesh04?tab=repositories) · [**Explore my contributions ↗**](https://github.com/adhesh04)

<details>
<summary><b>Live GitHub statistics (optional third-party widgets)</b></summary>

The cards below are provided by external services and may load independently or be unavailable. They are intentionally **below** the profile's primary content.

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=adhesh04&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true" width="48%" alt="GitHub contribution statistics" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=adhesh04&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true" width="48%" alt="Most-used public repository languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=adhesh04&amp;theme=tokyonight-duo&amp;hide_border=true" width="62%" alt="GitHub streak statistics" />
</p>

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <img src="./assets/divider-dark.svg" width="100%" alt="Section separator" />
  </picture>
</p>

## `>` ls certifications/

<details>
<summary><b>Credentials and continuous learning (18)</b></summary>

| Certification | Issuer | Year |
|---|---|---|
| AWS Academy Cloud Architecting | AWS | 2023 |
| Google Cloud Computing Foundations | Google | 2023 |
| Level 3 GenAI: Prompt Engineering | Google | 2023 |
| Career Essentials in Generative AI | Microsoft + LinkedIn | 2024 |
| Design & Implementation of Human-Computer Interfaces | NPTEL | 2024 |
| Cyber Security and Privacy | NPTEL | 2024 |
| AI in Project Management | LinkedIn | 2024 |
| Introduction to Artificial Intelligence | LinkedIn | 2024 |
| Artificial Intelligence Primer | Infosys Springboard | 2024 |
| Machine Learning Bootcamp | TensorFlow User Group (TFUG) | — |
| Introduction to MongoDB | MongoDB | — |
| Database Programming with SQL | Oracle | — |
| Database Programming with PL/SQL | Oracle | — |
| Automation Explorer | UiPath | — |
| Flutter Development | HCL GUVI | 2024 |
| Introduction to IoT | NPTEL | 2023 |
| Joy of Computing Using Python | NPTEL | — |
| The Complete Python Developer | Udemy | 2024 |

</details>

## `>` cat awards.log

| Recognition | Issuer | Year |
|---|---|---|
| **Winner — Idea Contest '24** | Enactus REC | 2024 |
| **Winner — Product Contest '24** | Rajalakshmi Engineering College | 2024 |
| **Winner — Technical Quiz** | CASHYUM National Symposium | — |
| **Runner-up — Coding Treasure Blazers** | CASHYUM National Symposium | — |
| **Runner — Coding Treasure Blazers** | SRM Ramapuram | 2023 |

## `>` cat roles.log

| Role | Organization | Period |
|---|---|---|
| **Event Administrator** | LEO Club REC | Jul 2024 – Mar 2026 |
| **Technical Specialist** | Intellexa REC (AI Club) | Jan 2024 – Nov 2024 |
| **Product Recruit** | Enactus REC | Oct 2024 – Feb 2025 |
| **Delegate of Colombia** | SSN Model United Nations | Aug 2024 |

## `>` cat education.md

**B.E. Computer Science Engineering · CGPA 7.8**  
Rajalakshmi Engineering College, Chennai · `Jan 2022 – May 2026`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <img src="./assets/divider-dark.svg" width="100%" alt="Section separator" />
  </picture>
</p>

## `>` contact --open

| Channel | Where to find me |
|---|---|
| **Email** | [adhesh04@gmail.com](mailto:adhesh04@gmail.com) |
| **LinkedIn** | [adhesh-m-28399b257](https://linkedin.com/in/adhesh-m-28399b257) |
| **Website** | [adhesh04.pythonanywhere.com](http://adhesh04.pythonanywhere.com/) |
| **GitHub** | [github.com/adhesh04](https://github.com/adhesh04) |
| **IEEE** | [Publication · document 11416747](https://ieeexplore.ieee.org/document/11416747) |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
    <img src="./assets/footer-dark.svg" width="100%" alt="Build carefully. Stay curious. Adhesh04." />
  </picture>
</p>

<!-- <p align="center"><sub>Hand-crafted SVGs · no JavaScript · every project and experience section remains readable when images are disabled</sub></p> -->
