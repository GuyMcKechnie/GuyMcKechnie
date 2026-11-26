# Guy McKechnie

**Backend & Systems Software Engineer | Director @ [Yamukelwa Software Studio](https://yamukelwa.co.za)**  
*Specializing in high-throughput C# / .NET backends, industrial OPC UA telemetry, large-scale databases, and self-hosted Linux/Docker infrastructure.*

[![Status](https://img.shields.io/badge/STATUS-OPEN%20TO%20BACKEND%20ROLES%20%26%20B2B-10B981?style=flat-square)](#contact--availability)
[![Location](https://img.shields.io/badge/LOCATION-SOUTH%20AFRICA%20%7C%20REMOTE%20%26%20RELOCATION-1E293B?style=flat-square)](#contact--availability)
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-guymckechnie.com-0EA5E9?style=flat-square)](https://guymckechnie.com)
[![Studio](https://img.shields.io/badge/STUDIO-yamukelwa.co.za-6366F1?style=flat-square)](https://yamukelwa.co.za)
[![Forgejo](https://img.shields.io/badge/SELF--HOSTED%20GIT-dynamo.guymckechnie.com-FB923C?style=flat-square&logo=forgejo&logoColor=white)](https://dynamo.guymckechnie.com/PUNK)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-in%2Fguymckechnie-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/guymckechnie/)
[![Email](https://img.shields.io/badge/EMAIL-mckechnieguy.mg%40gmail.com-EF4444?style=flat-square&logo=gmail&logoColor=white)](mailto:mckechnieguy.mg@gmail.com)

> **Note for Recruiters & Engineers:** Most of my active commercial, SaaS, and infrastructure repositories are hosted on my self-hosted **Forgejo** instance running on Ubuntu Linux (Oracle Cloud Infrastructure) at **[dynamo.guymckechnie.com/PUNK](https://dynamo.guymckechnie.com/PUNK)**.

---

## Engineering Overview

I build reliable backend systems where throughput, data accuracy, and maintainability matter—ranging from industrial SCADA telemetry and 450M+ record analytical pipelines to multi-tenant PostgreSQL SaaS platforms.

* **Industrial & Enterprise Systems (`PAS Automation Services`, May 2025 – Nov 2026):** Direct full-time backend engineer on a 6-developer team architecting `.NET 10` & `.NET Framework` systems monitoring **8,000–15,000 SCADA points (1M+ telemetry points/day)**, an **OPC UA Control & Data Plane ingestion server**, **EyeLytix (450M+ trade records)**, and the **Aegis HAZOP/alarm suite**.
* **Software Studio & Ventures:** **Director & Backend Architect** at **[Yamukelwa Software Studio (YSS)](https://yamukelwa.co.za)** (Dec 2026 – Present) building custom B2B software, industrial/mining workflows, **Qaydence** (active beta multi-tenant SaaS), and **AgriSilo**; Founder of **[Booklidio](https://booklidio.com)** (active commercial platform, 2022 – Present).
* **Self-Hosted Cloud & DevOps:** Run my own containerized production infrastructure on **Ubuntu Linux (Oracle Cloud Infrastructure)** using **Docker**, **Traefik**, **Forgejo**, **GitHub Actions**, and **Cloudflare**.

---

## Technical Capabilities // Matrix

| Pillar | Domain | Core Technologies | Production Proof |
| :--- | :--- | :--- | :--- |
| **01** | **Backend & Distributed Systems** | `C#`, `.NET 10`, `.NET Framework`, `ASP.NET Core`, `EF Core`, `Clean Architecture`, `OPC UA`, `xUnit`, `JWT / RBAC` | Architected OPC UA Control/Data Plane ingestion server, Aegis HAZOP suite, SciNapse API, Choco logger, and DLL deployment tooling. |
| **02** | **Databases & High-Volume Data** | `PostgreSQL`, `Supabase RLS`, `SQLite3`, `High-Throughput TSDB`, `Redis`, `Complex LINQ`, `High-Cardinality Modeling` | Designed iterative time-series schemas for **450M+ trade records** (EyeLytix), **1M+ daily SCADA points**, and multi-tenant RLS isolation (Qaydence). |
| **03** | **DevOps & Linux Infrastructure** | `Ubuntu Linux`, `Oracle Cloud (OCI)`, `Docker`, `Docker Compose (Non-Root)`, `GitHub Actions`, `Traefik`, `IIS`, `Cloudflare` | Self-hosted Git, apps, and reverse-proxied Docker infrastructure on OCI; automated CI/CD for Booklidio and client platforms. |
| **04** | **Full-Stack & Automation** | `TypeScript`, `React.js`, `Node.js`, `Tailwind CSS`, `Astro`, `WebSockets`, `Python (AsyncIO)`, `Java (Spring Boot)` | Real-time React SCADA dashboard builder, Lidio Stock inventory/PDF invoicing, and Python automation across 50K+ member communities. |

---

## Production Systems & Selected Work

### Tier 01 · Industrial & Enterprise Backend (`PAS Automation Services`, 2025 – 2026)
* **High-Frequency SCADA & OPC UA Telemetry Server** — `.NET` · `OPC UA` · `High-Throughput TSDB` · `Async I/O`  
  Engineered backend monitoring across **~8,000 and ~15,000 industrial SCADA points** ingesting **1,000,000+ records/day**, powered by a dedicated OPC UA ingestion server with separated **Control Plane** and **Data Plane** layers.
* **EyeLytix — Big Data Trade Analytics** — `C#` · `.NET` · `Analytical TSDB` · `Token Access Control`  
  Co-engineered iterative time-series database designs handling **450+ million South African international trade records**, addressing high-cardinality and data-accuracy validation challenges alongside feature-level token access & usage metering.
* **Aegis Suite — HAZOP & Alarm Rationalisation** — `.NET 10` · `SQLite3` · `Central TSDB Sync`  
  Built industrial alarm documentation, rationalisation, and HAZOP management software in `.NET 10` backed by `SQLite3`, merged into the central time-series datastore as a single source of truth.
* **Core Platform Tooling (`SciNapse`, `Choco`, Release Sync & SCADA UI)** — `.NET 10` · `.NET Framework` · `React.js` · `TypeScript`  
  Built the core enterprise API (`SciNapse`, 10–15 industrial/commercial clients daily), indexed production logger (`Choco`, hundreds of thousands of logs/month), `.NET 10` dev-to-prod DLL deployment tooling, and a drag-and-drop React SCADA dashboard engine.

### Tier 02 · Studio SaaS, Commercial Platforms & Ventures
* **[Qaydence](https://qaydence.com)** *(Active Beta — Built End-to-End @ YSS)* — `TypeScript` · `React` · `PostgreSQL RLS`  
  Multi-tenant dance studio SaaS featuring strict tenant-isolated **PostgreSQL Row Level Security (RLS)**, competition matrix management, and automated split billing.
* **[Booklidio](https://booklidio.com)** *(Active & Running — Founder, 2022 – Present)* — `C# / .NET` · `PostgreSQL` · `React` · `Docker`  
  Commercial platform comprising storefront, **Lidio Stock** inventory & automated PDF invoicing, and C#/.NET backend CRM microservices deployed via GitHub Actions and hardened non-root Docker containers.
* **AgriSilo & YSS Client Delivery** *(@ [Yamukelwa Software Studio](https://yamukelwa.co.za))* — `TypeScript` · `Node.js` · `C#`  
  Built **AgriSilo** (custom quote configurators & maintenance lead collectors), solely engineered the **YSS** web platform, and built feature tokenization for **eazyEPC**.

### Tier 03 · Infrastructure, Automation & Community Scale
* **Self-Hosted Cloud Stack** — `Ubuntu Linux` · `Oracle Cloud (OCI)` · `Docker` · `Forgejo` · `Traefik` · `Cloudflare`  
  Migrated personal production infrastructure from bare-metal to OCI with OCI-managed SSH and containerized services.
* **Community Analytics & Bots** — `Python` · `AsyncIO` · `Java` · `GitHub Actions`  
  Founded **[r/BusinessEmpireRichman](https://www.reddit.com/r/BusinessEmpireRichman/)** (**1–2M annual views**) and **50,000+ member** communities; engineered Python scraping pipelines (`MemberCountScraper`) and Python/Java Discord bots (`Saddu`) for engagement analytics.
* **Hospital Digitisation System & Kosmos** — `Java` · `Spring Boot` · `Redis` · `Docker`  
  Containerized healthcare workflow backend ([`HospitalApplication`](https://github.com/GuyMcKechnie/HospitalApplication)) with Redis caching and health checks, plus `Kosmos`, a production-grade modular Java Minecraft plugin framework.

---

## Recognition, Writing & Education

* **Top 3 in South Africa — FNB App of the Year Hackathon (2024):** Co-built an investor-to-entrepreneur funding platform engineered to curb unemployment and empower job creation.
* **Technical Writing (Feb 2026):** Sole-authored [*Applying Statistical Foundations to Industrial Process Monitoring*](https://www.linkedin.com/pulse/applying-statistical-foundations-industrial-process-guy-mckechnie-nbepf/) (LinkedIn) — applying continuous ratio-scale statistics, descriptive visualization, and inferential analysis to real-time industrial compressor telemetry.
* **BSc in Information Technology (Distance)** — North-West University *(2026 – 2028)* | Year 1 Sem 1 Avg: **75.5% (4 Distinctions)**
* **NQF Level 5 in Software Development** — Melsoft Academy *(2025)* | **82% Overall** · **90% Practical Avg** · **94% Final Capstone** · *First student to sit the formal external examination*

---

## Core Technology Stack

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![.NET 10](https://img.shields.io/badge/.NET%2010%20%2F%20Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2F%20RLS-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite3-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ubuntu Linux](https://img.shields.io/badge/Ubuntu%20Linux-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle%20Cloud%20OCI-F80000?style=flat-square&logo=oracle&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React.js-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

---

## Contact & Availability

Available immediately for **full-time Backend / Systems Software Engineer roles** (Remote International, South Africa, or Relocation) and **B2B / Freelance engineering contracts** via **[Yamukelwa Software Studio](https://yamukelwa.co.za)**.

* **Portfolio:** [guymckechnie.com](https://guymckechnie.com)
* **Studio:** [yamukelwa.co.za](https://yamukelwa.co.za)
* **LinkedIn:** [linkedin.com/in/guymckechnie](https://www.linkedin.com/in/guymckechnie/)
* **Self-Hosted Git:** [dynamo.guymckechnie.com/PUNK](https://dynamo.guymckechnie.com/PUNK)
* **Email:** [mckechnieguy.mg@gmail.com](mailto:mckechnieguy.mg@gmail.com)
