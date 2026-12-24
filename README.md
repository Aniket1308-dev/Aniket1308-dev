<p align="center">
  <img src="./banner.svg" alt="Aniket Vakkithody — Full-Stack & Cloud Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://aniket-vakkithody.vercel.app"><img src="https://img.shields.io/badge/Portfolio-aniket--vakkithody.vercel.app-121526?style=flat-square&logo=vercel&logoColor=8e9cff&labelColor=0b0c12" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/aniket-vakkithody"><img src="https://img.shields.io/badge/LinkedIn-aniket--vakkithody-121526?style=flat-square&logo=linkedin&logoColor=8e9cff&labelColor=0b0c12" alt="LinkedIn" /></a>
  <a href="mailto:vakkithodyaniket@gmail.com"><img src="https://img.shields.io/badge/Email-vakkithodyaniket%40gmail.com-121526?style=flat-square&logo=gmail&logoColor=8e9cff&labelColor=0b0c12" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Aniket1308-dev&label=views&color=6c72e8&style=flat-square" alt="Profile Views" />
  <img src="https://img.shields.io/github/followers/Aniket1308-dev?label=followers&color=282f4d&style=flat-square" alt="Followers" />
</p>

<br />

I'm a B.Tech Computer Engineering student at **DY Patil University** (`2023–2027`, CGPA **8.85**) focused on going beyond CRUD — designing **event-driven microservices**, **clean full-stack products**, and **automated cloud infrastructure**.

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>Microservices &amp; APIs</strong><br /><br />
      Distributed Node.js services, JWT RBAC, WebSockets, Kafka queues, hybrid PostgreSQL + MongoDB, and Redis caching.
    </td>
    <td width="33%" valign="top">
      <strong>Full-Stack Products</strong><br /><br />
      Fast, accessible Next.js &amp; React interfaces paired with TypeScript, clean API contracts, and real-world SaaS workflows.
    </td>
    <td width="33%" valign="top">
      <strong>Cloud &amp; GitOps</strong><br /><br />
      Dockerized workloads on AWS EKS, ArgoCD GitOps deployments, Nginx/Kong ingress, and CI/CD pipelines with GitHub Actions.
    </td>
  </tr>
</table>

---

### Featured Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://pizzaria.buzz">Pizzaria.buzz ↗</a></h4>
      <sub>Microservice E-Commerce Platform · AWS EKS</sub>
      <p>Multi-tenant ordering system split into <b>5 microservices</b> with GitOps deployment via ArgoCD and per-service GitHub Actions CI/CD.</p>
      <ul>
        <li><b>100/100 Lighthouse</b> Next.js 14 customer UI + React/Vite admin dashboard</li>
        <li>Stripe webhooks, <b>Kafka</b> async notifications &amp; <b>WebSockets</b> live order tracking</li>
        <li>Hybrid <b>PostgreSQL + MongoDB</b>, Redis caching, ~<b>70%</b> test coverage (SonarCloud)</li>
      </ul>
      <sub><code>Next.js 14</code> · <code>Node.js</code> · <code>Kafka</code> · <code>AWS EKS</code> · <code>ArgoCD</code></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://credex-spend-audit.vercel.app/">Credex AI Spend Audit ↗</a></h4>
      <sub>Full-Stack SaaS Tool · Next.js &amp; Supabase</sub>
      <p>Subscription audit tool that detects overspend across AI tools using a deterministic rule engine plus AI-powered spending insights.</p>
      <ul>
        <li>Shareable audit URLs backed by <b>Supabase (PostgreSQL)</b></li>
        <li><b>Claude API</b> insights + pricing-change detection (snapshots, diff view, Resend alerts)</li>
        <li>Automated <b>GitHub Actions CI/CD</b> (lint + Vitest), deployed on Vercel</li>
      </ul>
      <sub><code>Next.js 14</code> · <code>TypeScript</code> · <code>Supabase</code> · <code>Claude API</code> · <code>Vitest</code></sub>
    </td>
  </tr>
</table>

<details>
  <summary><b>View Pizzaria.buzz Architecture</b> (click to expand)</summary>
  <br />

```mermaid
flowchart LR
  C["Next.js Customer UI"] --> I["Nginx Ingress / AWS EKS"]
  A["React Admin Dashboard"] --> I
  I --> AS["auth-service"]
  I --> CS["catalog-service"]
  I --> OS["order-service"]
  AS --> PG[("PostgreSQL")]
  CS --> MG[("MongoDB")]
  OS --> MG
  OS --> RD[("Redis")]
  OS --> KF["Apache Kafka"]
  KF --> NS["notification-service"]
  OS --> ST["Stripe Webhooks"]
```

<sub>Full architecture breakdowns for my projects are on <a href="https://aniket-vakkithody.vercel.app">aniket-vakkithody.vercel.app</a>.</sub>
</details>

---

### Experience

**Full Stack Developer Intern — Nebeskie Labs Pvt. Ltd.** · *Chennai, India (Jul 2026 – Oct 2026)*
- Documented **Enture** (Industrial IoT platform) across Digital Twin, EMS, MES, Analytics, Reports, and Modbus / OPC UA / MQTT / S7 protocols.
- Built a full-stack dashboard replica using **Next.js, Redux Toolkit, shadcn/ui, Node.js, Express, and PostgreSQL** with JWT auth & bcrypt.
- Prototyped a **React Flow** SLD editor and theme switcher presented for product integration.

---

### Tech Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=ts,js,java,react,nextjs,redux,tailwind,nodejs,express&theme=dark" alt="Languages, Frontend & Backend" />
  <br />
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,kafka,supabase,docker,kubernetes,aws,nginx,githubactions,jest,vitest,vercel&theme=dark" alt="Data, DevOps & Testing" />
</p>

<sub>Also working with: <b>ArgoCD</b> · <b>Kong API Gateway</b> · <b>Stripe</b> · <b>TypeORM</b> · <b>Mongoose</b> · <b>SonarCloud</b> · <b>WebSockets</b> · <b>Route 53 &amp; S3</b></sub>

---

### Contribution Skyline

<p align="center">
  <img src="./profile-3d-contrib/profile-night-view.svg" alt="3D Contribution Skyline" width="100%" />
</p>

---

<p align="center">
  <sub>Explore projects, architecture diagrams &amp; resume at <a href="https://aniket-vakkithody.vercel.app"><b>aniket-vakkithody.vercel.app</b></a></sub>
</p>
