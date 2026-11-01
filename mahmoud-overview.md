<!-- ===================================================================== -->
<!-- AI INSTRUCTION & CONTEXT DIRECTIVE                                    -->
<!-- ===================================================================== -->
<!-- 
  SNAPSHOT TIMESTAMP: 2026-10-17T23:25:00+03:00 (October 17, 2026)
  
  MANDATORY DIRECTIVE FOR ANY AI ASSISTANT PROCESSING THIS CONTEXT:
  1. Compare your current system date with the snapshot timestamp above (2026-10-17).
  2. If the current date is past October 2026, or if Mahmoud asks to use, review,
     or tailor his profile/resume for applications, ALWAYS check whether he has 
     accumulated new experiences, completed ongoing roles (such as the UCASTI 
     training), launched new projects, or acquired new certifications.
  3. Proactively prompt him:
     "Your profile was last snapshotted on October 17, 2026. Have you completed 
      new projects, transitioned roles, or acquired new skills since then that 
      we should update first?"
<!-- ===================================================================== -->

# Professional Profile: Mahmoud Tahrawi

## Contact & Public Profiles
- **Full Name:** Mahmoud Tahrawi
- **Title:** Backend & Automation Engineer
- **Location:** Gaza, Palestine
- **Email:** [info@mahmoud-tahrawi.dev](mailto:info@mahmoud-tahrawi.dev)
- **GitHub:** [mah-creator](https://github.com/mah-creator)
- **LinkedIn:** [mahmoud-tahrawi](https://www.linkedin.com/in/mahmoud-tahrawi/)
- **WhatsApp:** [+970595428027](https://wa.me/970595428027)

---

## Executive Summary
Backend and automation engineer with a solid computer engineering foundation and practical systems/networking experience. Specializes in building scalable web backends using **ASP.NET Core**, **Laravel (PHP)**, and **Node.js/Express**, alongside low-code and automated pipelines via **n8n** and **Microsoft Power Platform**. Hands-on background in Clean Architecture, CQRS, transactional databases, real-time sync systems, third-party package audits, and LLM agent integrations.

---

## Technical Skills

| Domain | Technologies & Competencies |
| :--- | :--- |
| **Backend Frameworks & Runtimes** | Laravel (PHP 8.2+ / 12 / 13), ASP.NET Core (.NET 9.0), Node.js (22+), Express 5, C#, TypeScript (strict) |
| **Databases & ORMs** | PostgreSQL, MySQL, MariaDB, SQLite, Prisma 7 (`adapter-pg`), EF Core 9.0, Eloquent ORM |
| **Architecture & Testing** | Clean Architecture, CQRS, MediatR, RESTful APIs, OOP, Multi-tenant Scopes, Pest PHP, Vitest, QA Auditing |
| **Automation & Low-Code** | n8n (multi-node state machines), Microsoft Power Platform (Power Apps, Power Automate, Dataverse), WAHA |
| **AI Integration** | `laravel/ai` SDK, OpenAI API, LangChain, semantic vector search, structured schema extraction |
| **Real-Time Communication** | ASP.NET Core SignalR, Pusher |
| **Frontend & Tooling** | React, TypeScript, Tailwind CSS (v3/v4), Alpine.js, Chart.js, Vite, Swagger / OpenAPI |
| **Infrastructure & DevOps** | Linux, Windows Server, Hyper-V, VMware Workstation, Cisco/Fortinet L2/L3 networking, Cloudflare R2, Railway, AWS |

---

## Professional Experience

### 1. Backend QA Engineer & Technical Auditor — Upwork (Contract)
**Period:** August 2026 – September 2026  
**Focus:** Package QA Auditing, Node.js / Express 5 API Testbed, TypeScript Strict Mode  
- Conducted paid technical evaluation and reliability auditing of the open-source error-handling package `ds-express-errors` (v1.9.0 – v1.9.2).
- Designed and implemented a full **Clinic Booking API** in Node.js 22, Express 5.2.1, Prisma 7.9.1, and PostgreSQL to exercise middleware pipelines and error recovery paths.
- Uncovered 10 key technical findings, including a critical Zod validation data-loss bug ([#116](https://github.com/Dianka05/ds-express-errors/issues/116)), Express 5 HTML 404 leaks, and undocumented `NODE_ENV` production defaults.
- Produced comprehensive technical reports: `QA_AUDIT_REPORT.md`, `REVIEW.md`, and `TEST_RESULTS.md`.

### 2. Trainee (Laravel Track) — UCASTI Elancer
**Period:** April 2026 – Present (Scheduled through January 2027)  
**Location:** Gaza, Palestine  
- Mastered advanced Laravel architecture, database optimization, and secure coding practices under direct engineering supervision.
- Built production-ready backends leveraging Laravel 12/13, Eloquent ORM, and Blade templates.
- Underwent practical training in professional freelancing and technical project scoping.

### 3. Engineering Intern – DITID (Microsoft Power Platform) — UNRWA
**Period:** March 2025 – May 2025  
**Department:** Digital Impact, Technology and Innovation Department (DITID)  
**Location:** Gaza, Palestine  
- **Enterprise Solution Ownership:** Spearheaded the end-to-end development of an automated Applicant Tracking System (ATS) under minimal supervision during wartime emergency operations in Gaza.
- **Cross-Cloud & AI Integration:** Architected event-driven Power Automate workflows and Power Apps recruitment portals, integrating Microsoft Power Platform with a self-hosted AI model on AWS to evaluate and score candidates automatically against job descriptions.
- **Technical Presentation & Process Automation:** Resolved complex cross-platform integration hurdles between Power Platform and AWS, presenting the finalized system to senior DITID leadership and eliminating manual initial candidate screening.

---

## Key Projects Portfolio

1. **[TaskMind](https://github.com/mah-creator/smart-task):** AI-powered Agile productivity tool bridging sprints, story points, and agentic AI planning using Laravel 13, PHP 8.4, `laravel/ai` SDK, Alpine.js, Tailwind CSS v4, and WebAuthn (Passkeys) 2FA.
2. **[ClientPortal Workspace](https://github.com/mah-creator/Client-Portal-Web-App):** Decoupled freelancer-client management workspace built with React, TypeScript, .NET 9.0, SignalR Hubs for real-time sync, and GUID-hashed file registries.
3. **Clinic Booking API & Package Audit:** Full Express 5, Prisma 7, PostgreSQL, and strict TypeScript clinic booking backend developed for a formal QA audit of `ds-express-errors`.
4. **WhatsApp Order Automation Pipeline:** 30-node n8n workflow converting natural language customer messages into tracked restaurant orders using LangChain, OpenAI, and a self-hosted WAHA gateway on Railway.
5. **[WriteAI Co-Pilot (DevLog)](https://github.com/mah-creator/elancer-write-ai-project):** Publishing platform featuring a streaming XML-tagged AI co-pilot, hybrid vector search with relational SQL fallback, and multi-tenant Eloquent scopes.
6. **[Shaghal Recruitment Platform](https://github.com/mah-creator/job-board):** Monorepo job board platform sharing an Eloquent package between applicant and backoffice portals, featuring OpenAI resume parsing and Cloudflare R2 storage.
7. **[HealthcareBookings API](https://github.com/mah-creator/HealthcareBookings):** Medical scheduling backend built with C#, .NET 9.0, EF Core 9.0, MediatR (CQRS), Haversine clinic geolocation search, and database savepoint atomic rescheduling.
8. **Applicant Tracking System (ATS):** Enterprise CV-to-job matching solution built with Microsoft Power Apps, Power Automate, and Dataverse.
9. **Enterprise Network & Virtualization Lab:** Infrastructure lab covering Cisco L2/L3 switch configuration, VLANs, Fortinet firewall policies, and multi-tenant hypervisors (Hyper-V / VMware Workstation).
