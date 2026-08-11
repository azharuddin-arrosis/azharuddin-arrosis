<h1 align="center">Hi, I'm Azharuddin 👋</h1>

<p align="center">
  <b>Senior Backend Engineer · Go & Microservices</b><br/>
  10 years shipping software — from Web Developer to Backend Engineer scaling e-commerce at production scale.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
</p>

---

## 👨‍💻 About Me

Backend Engineer with **10 years** in the tech industry — from Web Developer → Developer → Backend Engineer. I've helped rebuild and scale **Jamtangan.com & Voila** from a PHP monolith into a multi-tenant, event-driven **microservices** ecosystem serving 2 brands on one platform. I care about clean architecture, testable code, and systems that stay reliable under load. These days I also design and operate **multi-agent AI development workflows** to ship faster without dropping quality.

- 🔭 Currently: Backend Engineer @ **PT. Ming Jaya Sejahtera (Catalyst Tech / Machtwatch)**
- 🤖 Building: a **14-role AI-agent dev team** on Claude Code + MCP with quality gates & ADRs
- 🧩 I pair deep backend engineering with an architect's eye — designing the system, not just the endpoint
- 📍 Lamongan, Jawa Timur, Indonesia

---

## 🚀 Things I've Built

### 🛒 Jamtangan.com + Voila — Multi-tenant E-commerce Platform · *Machtwatch (2018–now)*
Rebuilt from a PHP (Slim) monolith into dozens of independently deployable Go services behind a **GraphQL Federation** gateway, powering 2 brands on one platform.

- **Product & Catalog** — catalog with Elasticsearch + Typesense search & autocomplete, product detail pages, review system, watch comparison tool, and a **flashsale engine**
- **Order & Checkout** — full order lifecycle (placed → processed → shipped → delivered), multi-channel checkout, **marketplace order ingestion** (Shopee, Tokopedia, Lazada)
- **Payment** — multi-tenant, multi-gateway payment service (**Midtrans**, bank transfer, e-wallet, COD) with submission → confirmation → settlement, refunds, and invoice generation
- **Inventory & Supply Chain** — multi-location stock, real-time stock sync across brands, **ERP integration** (purchase order, supplier management)
- **Fulfillment & Logistics** — shipment orders, **AWB tracking**, multi-warehouse fulfillment
- **Notification** — central service for email, push notification & **WhatsApp** with per-brand template engine
- **Omnichannel & POS** — a **POS system (jt-pos-be)** for physical stores + channel source tracking
- **CMS & Backoffice** — content management, product publishing, order dashboard, user management with **RBAC**
- **Async & Scheduled** — background workers (email, payment, stock sync, data export) and midnight reconciliation / daily reporting jobs
- **Platform** — internal SDK (cache, HMAC auth, middleware, encryption), event-driven backbone on **NSQ + RabbitMQ** (Protobuf), Docker multi-stage builds, **Kubernetes (Helm)**, AWS CodeBuild CI/CD, ≥80% test coverage & SonarQube gates, OpenTelemetry + Prometheus + NewRelic

### 🌐 comodo.id — Fullstack · *Freelance (2023)*
- Built **internal tools** (frontend) and user-facing pages
- Developed backend services in **Go**

### 🗺️ Astra International (SO Imam Bonjol) — Event Monitoring · *Freelance (2022–2023)*
- Built an **end-to-end internal event monitoring app** (submission → approval flow)
- Integrated **maps** to monitor ongoing events in real time

### 🏭 Semen Indonesia Group (SISI) — Internal Enterprise Apps · *2017–2018*
- **Optimus Mobile & Web** — consolidated multiple existing internal apps into one
- Company **news portal** + REST APIs for various SIG internal applications
- **Safety Hygiene Environment System**
- **Course Learning Design (CLD)** module — DMS learning material per course, role settings, learning-partner management
- Migrated **eLearning reports** into the app; monitored bugs in the SIG **HR Information System**

### 🎓 Bandung Techno Park — Web Development · *2016–2017*
- Built **dkantin.com** — a web-based online store
- Helped develop **Semen Indonesia's e-learning platform** on Moodle
- Built e-learning reports with CodeIgniter

---

## 🤖 AI-Augmented / Agentic Engineering

Designed and operate a **multi-agent AI development workflow** for Go microservices on **opencode + Claude Code + MCP**:

- A **14-role AI-agent team** (PM, Tech Lead, Backend/Frontend leads as *principal reviewers*, engineers, QA, bug hunter, optimizer) with a clear hierarchy
- **Quality gates** — mandatory principal review before every PR, enforced Clean Architecture / Repository / Factory patterns, passing `build` & `test`, and an **ADR** for every architectural decision
- **5 formal workflows** (feature, bug, bug-hunt, optimization, trivial) with automated agent-to-agent handoffs and per-agent token/context budgets
- Acting as **architect & reviewer** — steering and approving agent output, not passive AI usage

---

## 🛠️ Tech Stack

| | |
|---|---|
| **Backend** | Go (Gin, Echo, chi), PHP (Laravel, Yii, CodeIgniter), Node.js |
| **API** | GraphQL (gqlgen, Apollo Federation), REST, gRPC |
| **Frontend** | React.js, React Native, AngularJS |
| **Database** | PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch, Typesense |
| **Messaging** | NSQ, RabbitMQ, Kafka, Amazon SQS |
| **Cloud & Infra** | AWS (EKS, S3, CodeBuild), GCP, Docker, Kubernetes (Helm) |
| **Observability** | OpenTelemetry, Prometheus, NewRelic, SonarQube |
| **AI / Agentic** | opencode, Claude Code, MCP, agentic workflow design |

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=azharuddin-arrosis&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=azharuddin-arrosis&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=azharuddin-arrosis&theme=tokyonight&hide_border=true" />
</p>

---

## 📫 Reach Me

<p align="center">
  <a href="https://www.linkedin.com/in/azharoce"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:azharoce@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>
