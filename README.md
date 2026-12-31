# Brian Salinas

**Computer Science Student | Software Engineer | Full-Stack Developer | AI Systems Developer | Backend Engineer | DevOps & Automation Developer | Systems Developer | FinTech Developer | Age: 19**

Building software, engineering backend systems, automating development workflows, and continuing to empower teams and bring them to their fullest potential is my goal in collaborative workplaces.

---

# Featured Projects

## 1. KentroCherma
**AI-Powered Investment Intelligence Platform | In Production**

[ Visit KentroCherma](https://www.kentrocherma.me)

A centralized investment platform designed to consolidate investment portfolios, brokerage integrations, financial analytics, market intelligence, and AI-assisted research into one application.

**Engineering Highlights**
- Designed and developed a full-stack investment research platform using Django.
- Integrated SnapTrade for brokerage aggregation.
- Centralized Investment Portfolio for Users.
- Integrated financial market data providers.
- Developed AI-assisted financial research using Anthropic Claude.
- Implemented Redis caching and Celery background-processing workflows.
- Built PostgreSQL database architecture, authentication safeguards, and rate limiting.
- Conducted Locust load testing to evaluate p50, p90, and p99 performance.

**Technologies:** Python, Django, PostgreSQL, Redis, Celery, JavaScript, Tailwind CSS, SnapTrade, Alpaca, Anthropic, Railway, Cloudflare, Locust.

---

## 2. MarketSight
**AI-Powered Paper Trading & Financial Analytics Platform**

An investment simulation platform designed to provide users with virtual trading capabilities, portfolio analytics, and AI-assisted market research.

**Engineering Highlights**
- Developed a paper-trading system integrated with Alpaca.
- Implemented simulated buy/sell transactions.
- Built equity search functionality covering 8,000+ active US equities.
- Implemented transactional integrity and equity validation.
- Integrated Anthropic-generated market summaries and research.
- Developed interactive portfolio dashboards using Chart.js.
- Built backend workflows for portfolio management and trade execution.

**Technologies:** Python, Django, PostgreSQL, SQLite, Alpaca API, Anthropic Claude, Chart.js, JavaScript.

---

## 3. ARETE
**Full-Stack Hackathon Project | Technical Lead & Systems Integration | IN PRODUCTION**
[ Visit Arete](https://arete-iri9.onrender.com/)

A collaborative full-stack environmental intelligence platform integrating energy data, environmental analytics, carbon management, and grant discovery into a unified application.

### Application Engineering
- Centralized energy data to establish a consistent foundation for environmental features and analytics.
- Integrated independently developed team modules into a cohesive full-stack application.
- Integrated grant discovery functionality into the platform.
- Extended the platform toward global applicability through generalized data integration.
- Developed authentication, account management, and user onboarding workflows.
- Implemented secure password recovery using single-use, time-limited tokens and asynchronous email delivery.

### Systems Architecture & Integration
- Coordinated frontend and backend integration across multiple development branches.
- Consolidated independently developed functionality into a unified application architecture.
- Resolved integration conflicts and maintained compatibility between application components.
- Investigated PostgreSQL migration dependencies and Supabase database connectivity.

### Developer Experience & DevOps
- Developed a C#/.NET 10 graphical launcher for automated project initialization.
- Implemented Git synchronization, branch management, and interactive merge-conflict resolution.
- Developed an independent executable self-update mechanism.
- Established Docker-based reproducible development environments.
- Automated Django and React/Vite service initialization using PowerShell and VS Code tasks.
- Developed database backup, integrity verification, diagnostic, and centralized logging tooling.
- Established automated regression testing for launcher functionality.

**Technologies:** C#, .NET 10, Windows Forms, PowerShell, Python, Django, React, Vite, PostgreSQL, Supabase, Celery, Docker, Git, VS Code.

**Core Engineering Focus:** Full-Stack Development, Systems Integration, Data Centralization, Environmental Intelligence, Developer Experience, DevOps Automation, Database Operations, Technical Leadership.
---

## 4. Centurion
**AI-Assisted 3D Generation & Spatial Simulation Platform | In Development**

An ambitious computational platform exploring the intersection of artificial intelligence, 3D generation, spatial computing, and GPU-accelerated processing.

The long-term vision is to support applications across architecture, construction, engineering, and digital visualization.

**Engineering Direction**
- Exploring AI-assisted 3D generation and interactive editing.
- Designing a modular frontend and backend architecture.
- Exploring Blender-based rendering and 3D processing workflows.
- Investigating CUDA-accelerated computation and GPU processing.
- Planning containerized processing environments and distributed workloads.
- Exploring spatial analysis and visualization capabilities.

**Planned Technologies:** C#, Python, React, Vite, Django REST Framework, Blender, CUDA, Docker.
--
## 5. Investment Platfor
**Full-Stack Club Portal, FinTech Analytics & Developer Control Center | In Active Development**

A full-stack member portal and operations platform built for the Quantitative Finance Society, combining market intelligence, paper trading, networking events, role-based membership workflows, and a custom Windows developer launcher.

### Application & FinTech Engineering
- Built a full-stack member and guest portal using Django, React, Vite, and Tailwind CSS with real-time account identity and role-aware navigation.
- Implemented **Top Stocks** volume rankings powered by Alpaca’s screener API with a 5-minute cache and an automatic **FINRA** daily consolidated NMS off-exchange volume fallback.
- Enhanced **Financial News** with ticker-based filtering and quick-pick chips so members can reorganize market headlines around specific stocks.
- Integrated S&P 500 / FRED market mood analytics and Calgary **Networking Events** gated by verified membership (`is_a_member`).
- Built an in-site **Membership Application & Review** workflow with approval/decline actions restricted to authorized reviewers (granting ordinary membership only).

### Security, Permissions & Database Operations
- Developed a server-owned role and permission system (`PermissionEvent`, executive/developer delegation, and review rights) independent of Django flags.
- Built a loopback-only **C# Permission Handler** (`08 Permission Handler`) inside the launcher with a searchable checklist table to toggle `is_a_member`, `is_verified`, `paper_trading`, and `is_active` across Docker Local PostgreSQL (`127.0.0.1`), SQLite, and Supabase.
- Hardened local PostgreSQL inside Docker (bound exclusively to `127.0.0.1`) with automated backups, readiness checks, and a PostgreSQL/Supabase resource-scan script (`Test-DbCostHealth.ps1`) covering bloat, cache hit ratio, sequential scans, unused indexes, connection health, and slow queries.
- Integrated automated security auditing and Google OAuth / local admin enrollment safeguards.

### Developer Experience & Automation
- Built and maintained a custom **C# Windows Forms Launcher** (`QfsLauncher.exe`) with full scrolling, administration views, diagnostics, security analysis, resource handling, and Git operations.
- Engineered a resilient **Git pull/sync and conflict-resolution workflow** (pulling and syncing branches first, falling back to rebuilding the launcher first if a pull fails, plus binary `QfsLauncher.exe` conflict handling).
- Automated Django, Vite, and PowerShell build/test workflows backed by an 85+ test Django regression suite.

**Technologies:** Python, Django, React, Vite, Tailwind CSS, C#, Windows Forms, PowerShell, PostgreSQL, Supabase, SQLite, Docker, Alpaca API, FINRA Data, FRED API, Git.

**Core Engineering Focus:** Full-Stack Development, FinTech Data Integration, RBAC & Membership Workflows, Security Auditing, Database Operations, DevOps Automation, Developer Tooling.

---


#  Technology Stack

### Languages & Core Development

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![AArch64 Assembly](https://img.shields.io/badge/AArch64_Assembly-555555?style=for-the-badge&logo=arm&logoColor=white)

### Backend & Frameworks

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/Django_REST_Framework-ff1709?style=for-the-badge&logo=django&logoColor=white)
![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

### Frontend & Visualization

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-F5788D?style=for-the-badge&logo=chart.js&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

### Databases & Infrastructure

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

### DevOps, Automation & Testing

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Locust](https://img.shields.io/badge/Locust-00A98F?style=for-the-badge&logo=locust&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

#  AI & Machine Learning Stack

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![OpenAI Gym](https://img.shields.io/badge/OpenAI_Gym-0081A5?style=for-the-badge&logo=openaigym&logoColor=white)

---


