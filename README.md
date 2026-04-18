# 🍕 Pizzaria — Production-Grade Distributed E-Commerce Platform

> A multi-tenant pizza ordering platform built with microservices, event-driven architecture, and deployed live on AWS EKS.

🌐 *Live:* [pizzaria.buzz](https://www.pizzaria.buzz)

-----

## 🏗️ Services

|Service             |Description                                    |
|--------------------|-----------------------------------------------|
|auth-service        |JWT authentication + RBAC using PostgreSQL     |
|catalog-service     |Products, categories & toppings using MongoDB  |
|order-service       |Orders, coupons & Stripe payments using MongoDB|
|notification-service|Kafka consumer + email notifications           |
|ws-service          |Real-time order tracking via WebSockets        |
|client-ui           |Customer frontend — Next.js 14 + shadcn/ui     |
|admin-ui            |Admin dashboard — React + Vite + Ant Design    |

-----

## 🚀 Tech Stack

*Frontend:* Next.js 14, React, Vite, TypeScript, shadcn/ui, Ant Design, Redux Toolkit, Zustand

*Backend:* Node.js, Express.js, REST APIs, WebSockets

*Databases:* PostgreSQL, MongoDB, Redis

*Messaging:* Apache Kafka

*Auth & Payments:* JWT, Stripe

*Testing:* Jest, Vitest, Supertest, SonarCloud (~70% coverage)

*DevOps:* Docker, Kubernetes, ArgoCD, GitHub Actions, AWS EKS, Nginx, Kong

-----

> 🔍 Actively seeking internship opportunities in Backend / Full-Stack / DevOps engineering.
