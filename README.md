<p align="center">
  <img src="./assets/hero.svg" alt="Adhesh Murali — AI Engineer" width="100%"/>
</p>

<p align="center">
  <a href="https://linkedin.com/in/adhesh-m-28399b257">
    <img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>&nbsp;
  <a href="mailto:adhesh04@gmail.com">
    <img src="https://img.shields.io/badge/Email-ea4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>&nbsp;
  <a href="http://adhesh04.pythonanywhere.com/">
    <img src="https://img.shields.io/badge/Portfolio-0f0f0f?style=for-the-badge&logo=safari&logoColor=00f5ff" alt="Portfolio"/>
  </a>&nbsp;
  <a href="https://ieeexplore.ieee.org/document/11416747">
    <img src="https://img.shields.io/badge/IEEE_Published-00629b?style=for-the-badge&logo=ieee&logoColor=white" alt="IEEE"/>
  </a>&nbsp;
  <img src="https://komarev.com/ghpvc/?username=adhesh04&style=for-the-badge&color=blueviolet&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> whoami`

```python
class AdheshMurali:
    role     = "AI Engineer · Software Engineer · Systems Builder"
    location = "Chennai, Tamil Nadu, India"
    focus    = ["LLM Architectures", "RAG Systems", "Reinforcement Learning",
                "Multi-Agent Pipelines", "Multimodal ML", "Production MLOps"]
    research = "IEEE 2026 — Hybrid AI for Attention-Sensitive Online Learning"
    shipped  = "Enterprise AI SaaS platform (KCSM) @ KaarTech → Live Production"
    team_led = "3-intern team, end-to-end delivery across full SDLC"
```

> I build intelligent systems that reason, learn, and act — from research paper to deployed product.
> Six months of real production engineering at **KaarTech**, an IEEE publication, and multiple full-stack AI platforms shipped independently.

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> snapshot --achievements`

<table>
<tr>
<td align="center" width="25%">

**6 Months**
<br>Production AI Engineering
<br><sub>KaarTech · SaaS Platform</sub>

</td>
<td align="center" width="25%">

**3 Interns Led**
<br>End-to-end SDLC delivery
<br><sub>Research → Deployment</sub>

</td>
<td align="center" width="25%">

**IEEE 2026**
<br>Published Researcher
<br><sub>Hybrid AI · RL · Attention</sub>

</td>
<td align="center" width="25%">

**400+ AI Use Cases**
<br>Seeded & deployed to prod
<br><sub>8 industries · MongoDB</sub>

</td>
</tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> ls projects/ --flagship`

### 🧠 EmoFocus AI — Real-Time Multimodal Attention Platform
> `Nov 2025 – Present` &nbsp;|&nbsp; [**→ Repository**](https://github.com/adhesh04/EmoFocusAI.git)

<p align="center">
  <img src="./assets/card_emofocus.svg" alt="EmoFocus AI" width="90%"/>
</p>

An intelligent productivity platform that monitors human attention in real time and restores focus through AI-driven cognitive interventions.

**Architecture Highlights:**
- **Perception Layer:** Facial landmark attention analysis via `MediaPipe` + `OpenCV`, emotion recognition via `DeepFace`, digital behavior features (tab-switch tracking)
- **Decision Layer:** Deep Contextual Multi-Armed Bandit with user embeddings, trained via `REINFORCE` policy gradient — logarithmic recovery-time reward
- **LLM Layer:** Focus Advisor RAG microservice — `LangChain + ChromaDB + Llama 3.2`, MMR-based semantic retrieval, multi-layer guardrails, cited source attribution
- **Infrastructure:** `FastAPI` + `PostgreSQL` (Supabase) + `Docker` → deployed on **Azure Container Apps**

```
Stack: FastAPI · PyTorch · MediaPipe · OpenCV · DeepFace · LangChain · ChromaDB
       LLaMA 3 · Docker · Azure Container Apps · Supabase · JWT Auth
```

> 📄 Directly underpins **IEEE 2026 publication** — *Efficient Distraction Detection System using Hybrid AI for Attention Sensitive Online Learning*

---

### 📊 AI-Powered Financial Document Analyzer
> `Dec 2025 – Jan 2026` &nbsp;|&nbsp; [**→ Repository**](https://github.com/adhesh04/Financial_Document_Analyzer.git)

<p align="center">
  <img src="./assets/card_finanalyzer.svg" alt="Financial Document Analyzer" width="90%"/>
</p>

A multi-agent AI system that extracts intelligence from corporate financial reports and delivers analysis, risk assessment, and investment recommendations.

**Pipeline:**
```
Document Verifier → Financial Analyst → Risk Analyst → Investment Strategist
                         (Sequential CrewAI Agents)
```

- **Framework:** `FastAPI + CrewAI` with document-grounded prompt constraints for deterministic LLM outputs
- **LLM:** `Mistral` via async task queue
- **Async Layer:** `Redis + Celery` for long-running LLM workloads without API blocking
- **Persistence:** `SQLite` audit trail and historical analysis retrieval

```
Stack: FastAPI · CrewAI · Mistral · Redis · Celery · SQLite
```

---

### 🚌 Bus Route Optimization (BRO)
> [**→ Repository**](https://github.com/adhesh04/BRO.git)

Intelligent transportation optimization platform reducing route inefficiency in public transit using combinatorial optimization.

- **Engine:** `Google OR-Tools` — Vehicle Routing Problem (VRP) solver
- **Geospatial:** `OpenStreetMap` APIs for real-world routing data
- **Deployment:** `Docker` → **Azure App Service** (fully cloud-native)

```
Stack: Python · Google OR-Tools · OpenStreetMap · Docker · Azure App Service
```

---

### 🤖 Ragbot — Telegram RAG Bot
> [**→ Repository**](https://github.com/adhesh04/Ragbot-telegram-bot)

Conversational RAG-based Q&A bot deployed on Telegram — retrieval over a custom knowledge base + LLM generation for real-time chat.

---

### 🏠 RealVal — Real Estate Price Prediction
> `Jan 2025 – Mar 2025` &nbsp;|&nbsp; [**→ Repository**](https://github.com/adhesh04/Real-Estate-Price-Prediction-System.git)

Web-based ML application predicting real estate prices from property features with Actual vs Predicted visualization.

```
Stack: Flask · Random Forest · HTML/CSS/JS
```

<details>
<summary><b>→ View All Projects</b></summary>

| Project | Stack | Description |
|---|---|---|
| [EmpPerks](https://github.com/adhesh04/Emp-Reward-Mng-System.git) | Full-stack · MySQL | Employee performance & reward management system |
| [HR Onboarding Automation](https://github.com/adhesh04/HR_Onboarding_Automation.git) | UiPath REFramework | Generates ID cards + offer letters, auto-emails to employees |
| [Retro Rush](https://github.com/adhesh04/adhesh04) | Flutter · Flame | Mobile/PC game with obstacle navigation |
| [Budget Buddy](https://github.com/adhesh04/adhesh04) | Flutter | Expense tracker with category analytics |
| [IoT Water Converter](https://github.com/adhesh04/adhesh04) | Arduino | TDS-based hard-to-soft water routing |
| [Flights Tracker](https://github.com/adhesh04/Flights-Tracker-Automation) | Python | Automated flight listings tracker |
| [Job Listings Tracker](https://github.com/adhesh04/Job-Lisitings-Tracker-Automation) | Python | Job board scraper & tracker |
| [Netflix Clone](https://github.com/adhesh04/Netflix-Clone-Proj) | HTML/CSS/JS | Netflix UI clone |
| [Advanced RPA](https://github.com/adhesh04/Advanced-Robotic-Process-Automation-Practices) | UiPath | Advanced automation patterns library |

</details>

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> cat experience.log`

<table>
<tr>
<td width="12" bgcolor="#00f5ff"> </td>
<td>

### AI Forward Deployed Engineer — Intern &nbsp;|&nbsp; **KaarTech** &nbsp;|&nbsp; `Nov 2025 – May 2026`

**Project: KCSM — Enterprise AI Use Case Repository** *(shipped to live production)*

Led a **3-intern team** to design and deliver an enterprise SaaS platform for AI use case discovery, creation, and management across full SDLC — research through deployment.

| Domain | Contributions |
|---|---|
| **Frontend** | Angular + TypeScript — landing pages, catalog views, dashboard, responsive UI components |
| **Backend** | Node.js + Express.js — REST APIs, search, CRUD, business logic, service architecture |
| **Database** | MongoDB schema design across 18 collections; seeded 400+ AI use cases across 8 industries |
| **AI Features** | AI-assisted content generation workflows, prompt engineering, hybrid search (keyword + semantic) |
| **Analytics** | Telemetry system tracking DAU/WAU/MAU, ApexCharts + amCharts4 dashboards, ag-grid drill-down |
| **QAL→PRD** | Executed verified mongosh migration scripts; functional, regression and integration testing |

```
Stack: Angular · TypeScript · Node.js · Express.js · MongoDB · Git · Postman
       Generative AI · Prompt Engineering · Hybrid Search
```

</td>
</tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> cat publication.md`

<table>
<tr>
<td align="center" width="80">

**IEEE**<br>2026

</td>
<td>

### Efficient Distraction Detection System using Hybrid AI for Attention Sensitive Online Learning

**Published:** March 9, 2026 &nbsp;|&nbsp; [**→ Read on IEEE Xplore**](https://ieeexplore.ieee.org/document/11416747)

A **user-embedded deep policy learning framework** for RL-based personalized cognitive intervention.

- Models intervention selection as a **contextual RL problem** — multimodal signals (visual attention, digital behavior, emotional state) form the policy state
- Neural policy network with **user-specific embedding vectors** enables personalized interventions across learners
- **Logarithmic recovery-time reward function** measures sustained attention restoration after interventions
- **Online stochastic policy gradient updates** persisting across sessions for longitudinal adaptation
- Outperforms non-adaptive baselines in sustained attention recovery in controlled evaluation scenarios

> *This publication directly underpins the [EmoFocus AI](https://github.com/adhesh04/EmoFocusAI.git) platform.*

</td>
</tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> skills --matrix`

### AI / Machine Learning
<p>
  <img src="https://skillicons.dev/icons?i=pytorch&theme=dark" height="40" title="PyTorch"/>
  <img src="https://skillicons.dev/icons?i=tensorflow&theme=dark" height="40" title="TensorFlow"/>
  <img src="https://skillicons.dev/icons?i=opencv&theme=dark" height="40" title="OpenCV"/>
  <img src="https://skillicons.dev/icons?i=docker&theme=dark" height="40" title="Docker"/>
</p>

**LLMs & Agents:** LangChain · CrewAI · Ollama (LLaMA 3 / 3.2) · Mistral · ChromaDB · Multi-Agent Systems · RAG  
**RL & CV:** Contextual Bandits · REINFORCE · MediaPipe · DeepFace · Online Learning  
**MLOps:** FastAPI · Celery · Redis · Supabase · PyTorch · scikit-learn

### Languages
<p>
  <img src="https://skillicons.dev/icons?i=python&theme=dark" height="40" title="Python"/>
  <img src="https://skillicons.dev/icons?i=javascript&theme=dark" height="40" title="JavaScript"/>
  <img src="https://skillicons.dev/icons?i=typescript&theme=dark" height="40" title="TypeScript"/>
  <img src="https://skillicons.dev/icons?i=java&theme=dark" height="40" title="Java"/>
  <img src="https://skillicons.dev/icons?i=c&theme=dark" height="40" title="C"/>
</p>

**Also:** SQL · PL/SQL · HTML · CSS · Node.js

### Frameworks & Tools
<p>
  <img src="https://skillicons.dev/icons?i=fastapi&theme=dark" height="40" title="FastAPI"/>
  <img src="https://skillicons.dev/icons?i=angular&theme=dark" height="40" title="Angular"/>
  <img src="https://skillicons.dev/icons?i=flask&theme=dark" height="40" title="Flask"/>
  <img src="https://skillicons.dev/icons?i=nodejs&theme=dark" height="40" title="Node.js"/>
  <img src="https://skillicons.dev/icons?i=express&theme=dark" height="40" title="Express.js"/>
  <img src="https://skillicons.dev/icons?i=flutter&theme=dark" height="40" title="Flutter"/>
  <img src="https://skillicons.dev/icons?i=postman&theme=dark" height="40" title="Postman"/>
  <img src="https://skillicons.dev/icons?i=git&theme=dark" height="40" title="Git"/>
</p>

### Databases
<p>
  <img src="https://skillicons.dev/icons?i=mongodb&theme=dark" height="40" title="MongoDB"/>
  <img src="https://skillicons.dev/icons?i=postgresql&theme=dark" height="40" title="PostgreSQL"/>
  <img src="https://skillicons.dev/icons?i=mysql&theme=dark" height="40" title="MySQL"/>
  <img src="https://skillicons.dev/icons?i=redis&theme=dark" height="40" title="Redis"/>
  <img src="https://skillicons.dev/icons?i=sqlite&theme=dark" height="40" title="SQLite"/>
</p>

### Cloud & Infrastructure
<p>
  <img src="https://skillicons.dev/icons?i=azure&theme=dark" height="40" title="Microsoft Azure"/>
  <img src="https://skillicons.dev/icons?i=aws&theme=dark" height="40" title="AWS"/>
  <img src="https://skillicons.dev/icons?i=gcp&theme=dark" height="40" title="Google Cloud"/>
  <img src="https://skillicons.dev/icons?i=docker&theme=dark" height="40" title="Docker"/>
  <img src="https://skillicons.dev/icons?i=github&theme=dark" height="40" title="GitHub"/>
</p>

**Azure:** Container Apps · App Service · Resource Groups  
**Automation:** UiPath Studio · REFramework · Orchestrator Queues

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> github --stats`

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=adhesh04&show_icons=true&theme=tokyonight&bg_color=050a0f&title_color=00f5ff&icon_color=a855f7&text_color=94a3b8&border_color=1e293b&border_radius=10&hide_border=false&rank_icon=github" alt="GitHub Stats" width="48%"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=adhesh04&layout=compact&theme=tokyonight&bg_color=050a0f&title_color=00f5ff&text_color=94a3b8&border_color=1e293b&border_radius=10" alt="Top Languages" width="48%"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=adhesh04&theme=tokyonight-duo&background=050a0f&ring=a855f7&fire=00f5ff&currStreakLabel=00f5ff&sideLabels=94a3b8&dates=64748b&border=1e293b&border_radius=10" alt="GitHub Streak" width="60%"/>
</p>

<p align="center">
  <img src="./assets/snake_header.svg" width="100%"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adhesh04/adhesh04/output/github-contribution-grid-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/adhesh04/adhesh04/output/github-contribution-grid-snake.svg"/>
    <img alt="Contribution Snake" src="https://raw.githubusercontent.com/adhesh04/adhesh04/output/github-contribution-grid-snake-dark.svg" width="100%"/>
  </picture>
</p>

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> ls certifications/`

<details>
<summary><b>→ View All Certifications</b></summary>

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

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> cat awards.log`

| 🏆 Award | Issuer | Year |
|---|---|---|
| **Winner — Idea Contest'24** | Enactus REC | 2024 |
| **Winner — Product Contest'24** | Rajalakshmi Engineering College | 2024 |
| **Winner — Technical Quiz** | CASHYUM National Symposium | — |
| **Runner-up — Coding Treasure Blazers** | CASHYUM National Symposium | — |
| **Runner — Coding Treasure Blazers** | SRM Ramapuram | 2023 |

---

## `> cat roles.log`

| Role | Organization | Period |
|---|---|---|
| **Event Administrator** | LEO Club REC | Jul 2024 – Mar 2026 |
| **Technical Specialist** | Intellexa REC (AI Club) | Jan 2024 – Nov 2024 |
| **Product Recruit** | Enactus REC | Oct 2024 – Feb 2025 |
| **Delegate of Colombia** | SSN Model United Nations | Aug 2024 |

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> cat education.md`

**B.E. Computer Science Engineering** — CGPA: **7.8**  
Rajalakshmi Engineering College, Chennai &nbsp;|&nbsp; `Jan 2022 – May 2026`

<p align="center">
  <img src="./assets/divider.svg" width="100%"/>
</p>

---

## `> contact --open`

<p align="center">

| Channel | Link |
|:---:|:---:|
| **Email** | [adhesh04@gmail.com](mailto:adhesh04@gmail.com) |
| **LinkedIn** | [adhesh-m-28399b257](https://linkedin.com/in/adhesh-m-28399b257) |
| **Portfolio** | [adhesh04.pythonanywhere.com](http://adhesh04.pythonanywhere.com/) |
| **GitHub** | [github.com/adhesh04](https://github.com/adhesh04) |
| **IEEE** | [ieeexplore.ieee.org/document/11416747](https://ieeexplore.ieee.org/document/11416747) |

</p>

<p align="center">
  <img src="./assets/hero.svg" alt="footer" width="100%"/>
</p>

<p align="center">
  <sub>Built with precision · Powered by intelligence · <code>adhesh04/adhesh04</code></sub>
</p>
