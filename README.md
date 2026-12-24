<p align="center">
  <a href="https://zaganrouter.cloud"><img src="assets/hero.svg" width="100%" alt="Zagan Jade. Muhammad Ikhsanudin Arsalan, Founder and Developer of zaganrouter.cloud"/></a>
</p>

<p align="center">
  <a href="https://zaganrouter.cloud"><img src="https://img.shields.io/badge/zaganrouter.cloud-1458E8?style=for-the-badge" alt="zaganrouter.cloud"/></a>
  <a href="https://ikhsan.vibedev.web.id"><img src="https://img.shields.io/badge/Portfolio-161B22?style=for-the-badge" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/muhammad-ikhsanudin-arsalan-29a03b403/"><img src="https://img.shields.io/badge/LinkedIn-161B22?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="mailto:ikhsanarsalan@gmail.com"><img src="https://img.shields.io/badge/Email-161B22?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

## About Me

I'm **Muhammad Ikhsanudin Arsalan**, also known as **Zagan Jade**, a full-stack engineer from Indonesia. I'm the founder and developer of **[zaganrouter.cloud](https://zaganrouter.cloud)**, an AI API gateway that puts models from many providers behind one endpoint.

I work across the whole product: the database schema, the API, the web and mobile apps, the LLM integration, and the servers it all runs on.

## Founder of ZaganRouter

ZaganRouter gives developers one OpenAI-compatible endpoint for OpenAI, Anthropic, Gemini, Z.AI, MiniMax, OpenRouter, and Nous Research. Code that already uses the OpenAI SDK only needs a new base URL and API key.

I started it in June 2026 and have since made 850+ commits and shipped 110+ successful production deploys.

| Area | What I built |
| :--- | :--- |
| **AI gateway** | A stateless Fastify service that streams responses, normalizes every provider to one format, and switches routes when a provider fails or hits a rate limit |
| **Usage and billing** | Token-based AI Credits, subscriptions, and per-key quotas enforced atomically in Redis |
| **Product** | A Next.js customer dashboard and admin panel, a NestJS control API, AI chat with tool calling, and a realtime community forum in Go |
| **Operations** | Docker Compose behind Nginx on a VPS, with GitHub Actions running tests, security scans, image builds, and deploys |

Next, I'm moving the gateway's busiest request path to Go.

## What I Do

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Full-Stack Web</b><br/>
      SaaS dashboards, marketplaces, and public-service portals built with Next.js, React, Vue, Laravel, NestJS, and Go.
    </td>
    <td width="50%" valign="top">
      <b>Mobile Development</b><br/>
      Flutter apps backed by Go APIs, including offline sync, camera capture, and maps.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>AI &amp; LLM Integration</b><br/>
      LLMs in production: multi-provider routing, streaming, token metering, tool calling, embedding search, and AI agents for code review.
    </td>
    <td width="50%" valign="top">
      <b>DevOps &amp; Servers</b><br/>
      Linux VPS management, Docker, Nginx and TLS, CI/CD pipelines, database backups, and monitoring.
    </td>
  </tr>
</table>

## Achievements

Selected products from my private repositories. The source is closed, so they are listed without links.

| Category | Product |
| :--- | :--- |
| **AI&nbsp;&amp;&nbsp;LLM** | **Journal Reviewer Matching**<br/>Finds suitable reviewers for a paper using embedding similarity, then has an LLM explain each top match.<br/><sub>Laravel · Gemini · OpenAI</sub> |
| **Mobile&nbsp;&amp;&nbsp;Vision** | **Jagoan Tegalsari** (in active development)<br/>Android app for mosquito-larvae inspections, with offline sync, a risk heatmap, and larvae detection from photos.<br/><sub>Flutter · Go · PostgreSQL · YOLO</sub> |
| **Government** | **DESAKTA**<br/>Lets residents request village letters online; staff verify them and issue signed PDFs with a full audit trail.<br/><sub>Laravel · Vue · MySQL</sub> |
| **Healthcare** | **SIM-RSHP** (early stage)<br/>Rewrite of a veterinary teaching hospital's legacy system as a modular Go backend.<br/><sub>Go · MySQL</sub> |
| **Education** | **WhatsApp Broadcast Service**<br/>Scheduled campaigns and direct messages for a university faculty, with campus SSO, throttling, and delivery reports.<br/><sub>Laravel · Vue · Redis</sub> |
| **Membership** | **Association Member Portal**<br/>OTP login, member registration, events, invoices, and payment verification for a professional association.<br/><sub>Laravel · MySQL</sub> |
| **Finance** | **SIKAS Syariah** (released, v2.2.2)<br/>Offline Windows bookkeeping app for small businesses, with cash flow, product costing, and PDF reports.<br/><sub>Python · Qt · SQLite</sub> |

<sub>Jagoan Tegalsari, DESAKTA, and SIKAS Syariah are team projects in which I have the most commits.</sub>

## Open Source

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ZaganJade/JadeNode"><b>JadeNode</b></a><br/>
      Cloud marketplace where customers order, pay for, and manage VPS resources. <a href="https://jadenode.vibedev.web.id">Live site</a><br/>
      <sub>Next.js 15 · Laravel 12 · PostgreSQL · Redis · Midtrans</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ZaganJade/Server_Hermes-Panel"><b>Hermes Panel</b></a><br/>
      Self-hosted panel for running several Laravel projects on one VPS: database, files, terminal, queues, and logs.<br/>
      <sub>Laravel 13 · Alpine.js · Tailwind CSS 4</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ZaganJade/Agents-Reviewer-Skills"><b>PR Warden</b></a><br/>
      AI agent setup that reviews open pull requests on a schedule and reports back, with merge rights kept under owner control.<br/>
      <sub>Python · Hermes Agent · BMAD skills</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ZaganJade/Mecca-Store"><b>Mecca Store</b></a><br/>
      Direct-sales store with checkout, stock, returns, reseller pricing, and analytics. Team project.<br/>
      <sub>Laravel 13 · React 19 · Inertia 3 · MySQL</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ZaganJade/E-Ticketing_Helpdesk-MobileApp"><b>E-Ticketing Helpdesk</b></a><br/>
      Mobile helpdesk for IT support tickets, with role-based dashboards and a Clean Architecture API.<br/>
      <sub>Flutter · Go · Supabase</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ZaganJade/Hackathon-ResQ"><b>ResQ</b></a><br/>
      Disaster-response platform fed by BMKG data, built with a team for a hackathon. <a href="https://resq.vibedev.web.id">Live site</a><br/>
      <sub>Laravel 12 · Python · Docker · Kubernetes</sub>
    </td>
  </tr>
</table>

## Tech Stack

<table>
  <tr>
    <td><b>Web</b></td>
    <td>
      <img src="https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript"/>
      <img src="https://img.shields.io/badge/React-161B22?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
      <img src="https://img.shields.io/badge/Next.js-161B22?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
      <img src="https://img.shields.io/badge/Vue-161B22?style=flat-square&logo=vuedotjs&logoColor=4FC08D" alt="Vue"/>
      <img src="https://img.shields.io/badge/Inertia.js-161B22?style=flat-square&logo=inertia&logoColor=9553E9" alt="Inertia.js"/>
      <img src="https://img.shields.io/badge/Livewire-161B22?style=flat-square&logo=livewire&logoColor=FB70A9" alt="Livewire"/>
      <img src="https://img.shields.io/badge/Tailwind_CSS-161B22?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS"/>
      <img src="https://img.shields.io/badge/Three.js-161B22?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js"/>
      <img src="https://img.shields.io/badge/GSAP-161B22?style=flat-square&logo=gsap&logoColor=0AE448" alt="GSAP"/>
      <img src="https://img.shields.io/badge/Figma-161B22?style=flat-square&logo=figma&logoColor=F24E1E" alt="Figma"/>
    </td>
  </tr>
  <tr>
    <td><b>Mobile</b></td>
    <td>
      <img src="https://img.shields.io/badge/Flutter-161B22?style=flat-square&logo=flutter&logoColor=02A9F4" alt="Flutter"/>
      <img src="https://img.shields.io/badge/Dart-161B22?style=flat-square&logo=dart&logoColor=0FA8E0" alt="Dart"/>
      <img src="https://img.shields.io/badge/Android-161B22?style=flat-square&logo=android&logoColor=34A853" alt="Android"/>
      <img src="https://img.shields.io/badge/Firebase-161B22?style=flat-square&logo=firebase&logoColor=FFCA28" alt="Firebase"/>
    </td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td>
      <img src="https://img.shields.io/badge/Laravel-161B22?style=flat-square&logo=laravel&logoColor=FF2D20" alt="Laravel"/>
      <img src="https://img.shields.io/badge/NestJS-161B22?style=flat-square&logo=nestjs&logoColor=E0234E" alt="NestJS"/>
      <img src="https://img.shields.io/badge/Fastify-161B22?style=flat-square&logo=fastify&logoColor=white" alt="Fastify"/>
      <img src="https://img.shields.io/badge/Node.js-161B22?style=flat-square&logo=nodedotjs&logoColor=5FA04E" alt="Node.js"/>
      <img src="https://img.shields.io/badge/Go-161B22?style=flat-square&logo=go&logoColor=00ADD8" alt="Go"/>
      <img src="https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=3776AB" alt="Python"/>
      <img src="https://img.shields.io/badge/FastAPI-161B22?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI"/>
    </td>
  </tr>
  <tr>
    <td><b>Data</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL"/>
      <img src="https://img.shields.io/badge/MySQL-161B22?style=flat-square&logo=mysql&logoColor=4479A1" alt="MySQL"/>
      <img src="https://img.shields.io/badge/Redis-161B22?style=flat-square&logo=redis&logoColor=FF4438" alt="Redis"/>
      <img src="https://img.shields.io/badge/Supabase-161B22?style=flat-square&logo=supabase&logoColor=3FCF8E" alt="Supabase"/>
      <img src="https://img.shields.io/badge/Prisma-161B22?style=flat-square&logo=prisma&logoColor=white" alt="Prisma"/>
      <img src="https://img.shields.io/badge/SQLite-161B22?style=flat-square&logo=sqlite&logoColor=0F80CC" alt="SQLite"/>
    </td>
  </tr>
  <tr>
    <td><b>AI&nbsp;&amp;&nbsp;LLM</b></td>
    <td>
      <img src="https://img.shields.io/badge/OpenAI-161B22?style=flat-square" alt="OpenAI"/>
      <img src="https://img.shields.io/badge/Claude-161B22?style=flat-square&logo=claude&logoColor=D97757" alt="Claude"/>
      <img src="https://img.shields.io/badge/Gemini-161B22?style=flat-square&logo=googlegemini&logoColor=8E75B2" alt="Gemini"/>
      <img src="https://img.shields.io/badge/OpenRouter-161B22?style=flat-square&logo=openrouter&logoColor=94A3B8" alt="OpenRouter"/>
      <img src="https://img.shields.io/badge/MCP-161B22?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"/>
      <img src="https://img.shields.io/badge/Embeddings-161B22?style=flat-square" alt="Embeddings"/>
      <img src="https://img.shields.io/badge/YOLO-161B22?style=flat-square&logo=yolo&logoColor=00FFFF" alt="YOLO"/>
      <img src="https://img.shields.io/badge/ONNX-161B22?style=flat-square&logo=onnx&logoColor=B0B7BF" alt="ONNX"/>
    </td>
  </tr>
  <tr>
    <td><b>DevOps</b></td>
    <td>
      <img src="https://img.shields.io/badge/Linux-161B22?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux"/>
      <img src="https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker"/>
      <img src="https://img.shields.io/badge/Kubernetes-161B22?style=flat-square&logo=kubernetes&logoColor=326CE5" alt="Kubernetes"/>
      <img src="https://img.shields.io/badge/Nginx-161B22?style=flat-square&logo=nginx&logoColor=009639" alt="Nginx"/>
      <img src="https://img.shields.io/badge/GitHub_Actions-161B22?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions"/>
      <img src="https://img.shields.io/badge/Vercel-161B22?style=flat-square&logo=vercel&logoColor=white" alt="Vercel"/>
      <img src="https://img.shields.io/badge/cPanel-161B22?style=flat-square&logo=cpanel&logoColor=FF6C2C" alt="cPanel"/>
      <img src="https://img.shields.io/badge/aaPanel-161B22?style=flat-square" alt="aaPanel"/>
    </td>
  </tr>
</table>

---

<!-- ========================================================= -->
<!--              GITHUB STATS  (DO NOT MODIFY)                -->
<!-- ========================================================= -->
## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f4ca/512.gif" width="26"/> &nbsp;GitHub Stats

<!-- Cached SVGs — auto-refreshed by .github/workflows/update-stats.yml every 30 min.
     (retry + mirror fallback + keep-old so the cards never go down) -->
<p align="center">
  <img height="165" src="assets/github-stats.svg" alt="github stats"/>
  <img height="165" src="assets/top-langs.svg" alt="top langs"/>
</p>

<p align="center">
  <img src="assets/streak.svg" alt="streak stats"/>
</p>

<!-- Achievement badges (shields.io — github-profile-trophy.vercel.app sering kena rate-limit GitHub API) -->
<p align="center">
  <a href="https://github.com/ZaganJade?tab=repositories">
    <img src="https://img.shields.io/badge/%F0%9F%8F%86%20Open%20Source-Contributor-FBBF24?style=for-the-badge&labelColor=0D1117" alt="open source"/>
  </a>
  <img src="https://img.shields.io/badge/%E2%9A%A1%20Full--Stack-Developer-38BDF8?style=for-the-badge&labelColor=0D1117" alt="fullstack"/>
  <img src="https://img.shields.io/badge/%F0%9F%A4%96%20AI%20%2F%20LLM-Enthusiast-8B5CF6?style=for-the-badge&labelColor=0D1117" alt="ai"/>
  <img src="https://img.shields.io/badge/%F0%9F%9A%80%20Product-Shipper-22C55E?style=for-the-badge&labelColor=0D1117" alt="shipper"/>
  <img src="https://img.shields.io/badge/%F0%9F%8C%99%20Night-Coder-EC4899?style=for-the-badge&labelColor=0D1117" alt="night coder"/>
  <img src="https://img.shields.io/badge/%E2%98%95%20Coffee-Powered-D97757?style=for-the-badge&labelColor=0D1117" alt="coffee"/>
</p>

<p align="center">
  <img src="assets/activity-graph.svg" width="95%" alt="activity graph"/>
</p>

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ZaganJade/ZaganJade/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ZaganJade/ZaganJade/output/github-contribution-grid-snake.svg"/>
  <img src="https://raw.githubusercontent.com/ZaganJade/ZaganJade/output/github-contribution-grid-snake-dark.svg" width="100%" alt="Contribution graph animation"/>
</picture>

## Let's Connect

I'm open to collaboration, freelance work, and open-source projects. Email me at **[ikhsanarsalan@gmail.com](mailto:ikhsanarsalan@gmail.com)**, or find me on [LinkedIn](https://www.linkedin.com/in/muhammad-ikhsanudin-arsalan-29a03b403/) and [Instagram](https://www.instagram.com/zagan_ftr.tech/).
