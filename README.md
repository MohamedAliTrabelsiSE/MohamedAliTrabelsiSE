<p align="center">
  <img src="https://github.com/MohamedAliTrabelsiSE/MohamedAliTrabelsiSE/raw/main/assets/header.gif?v=4" alt="Mohamed Ali Trabelsi — Software Engineer, Backend and AI Systems" width="900" />
</p>

<p align="center">
  I build backend services and real-time AI systems.<br />
  At IT Strategix, I helped reduce API response times by 35%.<br />
  My open-source work includes a streaming voice agent and a Python job-search assistant.
</p>

<p align="center">
  Tunis, Tunisia · Open to relocation in Europe and remote work
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-0b0d11?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-0b0d11?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
  <img src="https://img.shields.io/badge/NestJS-0b0d11?style=flat-square&logo=nestjs&logoColor=E0234E" alt="NestJS" />
  <img src="https://img.shields.io/badge/Node.js-0b0d11?style=flat-square&logo=nodedotjs&logoColor=5FA04E" alt="Node.js" />
  <img src="https://img.shields.io/badge/React-0b0d11?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/PostgreSQL-0b0d11?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MongoDB-0b0d11?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Docker-0b0d11?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-0b0d11?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Playwright-0b0d11?style=flat-square&logo=playwright&logoColor=2EAD33" alt="Playwright" />
</p>

<p align="center">
  <a href="https://mohamedali-trabelsi.web.app/">Portfolio</a>
  ·
  <a href="https://linkedin.com/in/mohamedalitrabelsi">LinkedIn</a>
  ·
  <a href="mailto:trabelsi.mohamedali.dev@gmail.com">trabelsi.mohamedali.dev@gmail.com</a>
  ·
  +216 28 751 504
</p>

Software engineer with two years of industry experience building backend services for web and mobile products with TypeScript, NestJS, PostgreSQL, and MongoDB. Contributed to production deployments and helped reduce API response times by 35% at IT Strategix. Built open-source projects involving real-time voice streaming, validated LLM tool calls, and Python workflow automation.

**Looking for Backend Engineer and Software Engineer — AI Systems roles.**

---

### Selected work

**[Realtime Voice Agent](https://github.com/MohamedAliTrabelsiSE/realtime-voice-agent)** — AI voice receptionist. Speech-to-speech booking over WebSocket.

NestJS backend that streams microphone audio to the OpenAI Realtime API. The model books, finds, and cancels appointments through typed tools. Mock mode runs the full stack offline without an API key.

WebSocket audio streaming with barge-in · appointment tools validated with Zod · offline end-to-end tests with no API key.

`NestJS` `TypeScript` `OpenAI Realtime` `WebSocket` `Zod` `Jest` `Docker`

**[Job Search Agency](https://github.com/MohamedAliTrabelsiSE/job-search-agency)** — Local Python workflow for public job boards. You decide whether to apply.

A deterministic Python workflow with coding-assistant integration. It collects jobs from public Ashby, Lever, and Greenhouse boards, explains eligibility and skill gaps, flags uncertain cases, and checks résumé drafts against confirmed candidate facts. The user makes the final application decision.

`Python` `SQLite` `Public ATS APIs` `GitHub Actions`

**[Delivery Route Tracker](https://github.com/MohamedAliTrabelsiSE/delivery-route-tracker)** — Courier map on a phone with live tracking and no Google Maps key.

Expo app and NestJS API for a driver tour and a customer tracking code. Routing and geocoding use OSRM and Nominatim on OpenStreetMap. A WebSocket stream moves the driver, updates the ETA, and redraws the road still left. OSRM falls back to straight lines when a request fails.

`NestJS` `Expo` `React Native` `TypeScript` `WebSocket` `OSRM` `OpenStreetMap`

### Also built

- **Smart delivery mobile app (CONFIRMIA)** — Capstone, pre-production, confidential. NestJS microservices, RabbitMQ, Supabase, MongoDB, three roles, Google Maps, QR confirmation, and a Darija voice assistant on OpenAI Realtime. Demo coming soon.
- **[GoTogether](https://gotogether-green.vercel.app/)** — Group travel planner. Invites, map itinerary, expenses, chat, community, and TOTP 2FA. Next.js, MongoDB, Socket.io.
- **[AI-powered education platform](https://lnkd.in/p/dzaUgJsP)** — Mobile tutoring app where LLaMA matches students with teachers. Expo, NestJS, PostgreSQL.
- **AI-powered fitness coaching app (GainUP)** — Beginner iOS coach. Swift client, NestJS API, MongoDB, with Gemini and Mistral isolated in the API.

---

<p align="center">
  <img src="https://github.com/MohamedAliTrabelsiSE/MohamedAliTrabelsiSE/raw/main/assets/runtime-and-delivery.gif?v=4" alt="How I design software: services, realtime, and delivery" width="900" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">

### Realtime

Live systems stay on the socket, with a boundary around tools and providers.

- **Socket** — WebSocket audio and live positions, not a batch later
- **Tools** — appointment tools validated before they run
- **Fallback** — routing falls back when the provider fails
- **Offline** — end-to-end tests when there is no API key
- **Decision** — a résumé draft is checked, then the person decides

    </td>
    <td width="50%" valign="top">

### Platform

The backend should stay readable after the product ships.

- **Layers** — controller → application → domain → persistence
- **Data** — PostgreSQL and MongoDB stay behind the service
- **Queues** — jobs that should not block the response
- **Checks** — Jest on the change, GitHub Actions on the pull request
- **Delivery** — image, recette, then prod. Not laptop-to-prod.

    </td>
  </tr>
</table>

I do not label work DDD, hexagonal, or CQRS unless that was the real architecture.

---

### Experience

**Full-Stack Engineer — IT Strategix** · Sep 2024 – present · Tunis, Tunisia

- Cut API response times by 35% on the REST APIs and backend services I build and maintain in NestJS and TypeScript for web and mobile products, on PostgreSQL and MongoDB.
- Take part in architecture decisions across several client projects, as one of two backend engineers on the team, with the team lead.
- Take part in production deployments across several client projects (details confidential).
- Write Jest tests for the backend services and APIs.
- Maintain CI/CD pipelines in GitHub Actions.
- Work in 2–3 week sprints with cross-functional teams to pin down requirements for new features.
- Build features on the React Native (Expo) apps that use these APIs.

`NestJS` `TypeScript` `PostgreSQL` `MongoDB` `React Native` `Expo` `Python` `Jest` `GitHub Actions`

**Full-Stack Developer Intern — NAXXUM GROUP** · Jul – Aug 2024 and Jun – Jul 2025 · Tunis, Tunisia

- Built backend services and responsive interfaces for an online teaching platform, including real-time student monitoring.
- Worked on backend scalability and frontend performance of an educational platform, and added AI-powered recommendations.

`Node.js` `Express` `React` `MongoDB` `REST APIs`

**End-of-Studies Intern — SIGA** · Feb – Jun 2023 · Tunis, Tunisia

- Built a task-tracking web application with Spring Boot, Angular and PostgreSQL.
- Wrote the REST APIs and the user management module used by internal teams.

`Java` `Spring Boot` `Angular` `PostgreSQL`

---

### Stack

| | |
| :--- | :--- |
| **Programming languages** | TypeScript, JavaScript, Java, Python |
| **Backend** | NestJS, Node.js, Express, Spring Boot, REST APIs, Microservices, RabbitMQ, WebSocket, Socket.io, JWT |
| **Databases** | PostgreSQL, MongoDB, SQLite, Supabase |
| **AI** | OpenAI Realtime API, Function calling, LLaMA, Gemini, Mistral, Prompt engineering |
| **Frontend and mobile** | React, React Native, Expo, Next.js, Tailwind CSS, Angular, Swift |
| **DevOps** | Docker, GitHub Actions, CI/CD, DigitalOcean, Vercel, Firebase, Git |
| **Testing** | Jest, Playwright, Python unittest |

### Education

**ESPRIT** — Engineering Degree in Software Engineering · 2023 – 2026 · Tunis, Tunisia

**Faculty of Sciences of Tunis (FST)** — Bachelor's Degree in Computer Science · 2020 – 2023 · Tunis, Tunisia

**Activities** — Tunisian Red Crescent · IEEE Student Branch, FST · Engineers Spark, FST · Hult Prize, ESSEC Tunis

**Languages** — Arabic (Native) · English (C1) · French (B2)

---

<p align="center">
  Looking for <strong>Backend Engineer</strong> and <strong>Software Engineer — AI Systems</strong> roles.<br />
  <a href="https://mohamedali-trabelsi.web.app/">mohamedali-trabelsi.web.app</a>
</p>
