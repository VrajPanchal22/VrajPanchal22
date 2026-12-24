# Vraj Panchal

**Full Stack Engineer** · TypeScript, NestJS, .NET, PostgreSQL, AWS · Vadodara, India

I build and run the backend services behind a multi-brand lending platform, including a lead gateway that handles nearly 200,000 leads a day under a 10-second SLA.

[LinkedIn](https://www.linkedin.com/in/vrajpanchal22/) · [Featured projects](#featured-projects) · [Experience](#experience)

## About me

I have 4 years of experience across NestJS and .NET microservices, PostgreSQL and SQL Server, and React, Next.js and Angular front ends. Most of my work is on event-driven processing, third-party and payment integrations, and tracking down production issues.

Outside work I build with LLMs. My main project is a GitHub App that reviews pull requests.

I'm interested in backend and full stack engineering roles, remote or based in India.

## Featured projects

### [AI Code Review Assistant](https://github.com/VrajPanchal22/ai-code-review-assistant)

A GitHub App that gives every pull request an automated first review, so authors get feedback before a teammate picks it up.

```mermaid
flowchart LR
    A[GitHub webhook] --> B[NestJS API]
    B --> C[(PostgreSQL)]
    B --> D[Redis + BullMQ]
    D --> E[Review worker]
    E --> F[FastAPI review agents]
    F --> G[Gemini / OpenRouter / Groq]
    E --> H[PR review on GitHub]
```

- **Handles webhooks safely:** verifies HMAC signatures, then queues the review with retries and one job per commit.
- **Survives provider failures:** falls back across models and providers, with circuit breakers and prompt caching.
- **Reviews from two angles:** separate code-quality and test agents, with duplicate findings removed.
- **Keeps a history:** stores findings in PostgreSQL and shows them in a Next.js dashboard.

**Built with** NestJS, TypeScript, Python, FastAPI, PostgreSQL, TypeORM, Redis, BullMQ, Next.js, Docker

### [Gemini Chatbot](https://github.com/VrajPanchal22/gemini-chatbot)

A full stack chat app that saves each user's conversation, so it is still there the next time they sign in.

- Email and password sign-up with bcrypt hashing and JWT-based sign-in
- Chat history stored per user in PostgreSQL through TypeORM
- Syntax-highlighted code blocks in replies

**Built with** Next.js, TypeScript, Express, PostgreSQL, TypeORM, TanStack Query, Tailwind CSS, Gemini API

### [Contact Management App with Charts and Maps](https://github.com/VrajPanchal22/Contact-Management-App-with-Charts-and-Maps)

A React app that combines contact management with a COVID-19 dashboard built on live public data. **[Live demo](https://contact-management-app-with-charts-and-maps.vercel.app)**

- Create, edit and delete contacts, with shared state in React Context and a reducer
- Clustered world map with per-country figures, and a historical trend chart

**Built with** React, TypeScript, React Query, Leaflet, Chart.js, Tailwind CSS

## Experience

**Full Stack Engineer, Thrivos** · May 2023 to present

- Own the lead gateway: nearly 200,000 leads a day from 5+ providers, under a 10-second SLA.
- Replaced scheduled lead syncing with an event-driven .NET worker on PostgreSQL `LISTEN/NOTIFY`, which eliminated backlogs and protects against duplicate processing.
- Build and maintain 9+ NestJS microservices for a multi-brand lending platform.
- Moved payment integrations into an AWS-based service with retries, centralized error handling and S3 logging.

**Software Developer Intern, Cloudmate Technologies** · Dec 2022 to Apr 2023

- Built REST APIs with Node.js, Express and MongoDB, and front ends with React and Redux.

**B.Tech in Computer Science and Engineering, Parul Institute of Engineering and Technology** · 2019 to 2023 · CGPA 8.04/10

## Technical skills

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-334155?style=flat-square&logo=typescript&logoColor=white">
      <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-334155?style=flat-square&logo=javascript&logoColor=white">
      <img alt="C#" src="https://img.shields.io/badge/C%23-334155?style=flat-square">
      <img alt="Python" src="https://img.shields.io/badge/Python-334155?style=flat-square&logo=python&logoColor=white">
      <img alt="SQL" src="https://img.shields.io/badge/SQL-334155?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td>
      <img alt="NestJS" src="https://img.shields.io/badge/NestJS-334155?style=flat-square&logo=nestjs&logoColor=white">
      <img alt="Node.js" src="https://img.shields.io/badge/Node.js-334155?style=flat-square&logo=nodedotjs&logoColor=white">
      <img alt="Express" src="https://img.shields.io/badge/Express-334155?style=flat-square&logo=express&logoColor=white">
      <img alt=".NET / ASP.NET Core" src="https://img.shields.io/badge/.NET%20%2F%20ASP.NET%20Core-334155?style=flat-square&logo=dotnet&logoColor=white">
      <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-334155?style=flat-square&logo=fastapi&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td>
      <img alt="React" src="https://img.shields.io/badge/React-334155?style=flat-square&logo=react&logoColor=white">
      <img alt="Next.js" src="https://img.shields.io/badge/Next.js-334155?style=flat-square&logo=nextdotjs&logoColor=white">
      <img alt="Angular" src="https://img.shields.io/badge/Angular-334155?style=flat-square&logo=angular&logoColor=white">
      <img alt="Redux" src="https://img.shields.io/badge/Redux-334155?style=flat-square&logo=redux&logoColor=white">
      <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-334155?style=flat-square&logo=tailwindcss&logoColor=white">
      <img alt="HTML5" src="https://img.shields.io/badge/HTML5-334155?style=flat-square&logo=html5&logoColor=white">
      <img alt="CSS3" src="https://img.shields.io/badge/CSS3-334155?style=flat-square&logo=css&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Databases</b></td>
    <td>
      <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-334155?style=flat-square&logo=postgresql&logoColor=white">
      <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-334155?style=flat-square">
      <img alt="MySQL" src="https://img.shields.io/badge/MySQL-334155?style=flat-square&logo=mysql&logoColor=white">
      <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-334155?style=flat-square&logo=mongodb&logoColor=white">
      <img alt="Redis" src="https://img.shields.io/badge/Redis-334155?style=flat-square&logo=redis&logoColor=white">
      <img alt="Elasticsearch" src="https://img.shields.io/badge/Elasticsearch-334155?style=flat-square&logo=elasticsearch&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>ORM and queues</b></td>
    <td>
      <img alt="TypeORM" src="https://img.shields.io/badge/TypeORM-334155?style=flat-square&logo=typeorm&logoColor=white">
      <img alt="EF Core" src="https://img.shields.io/badge/EF%20Core-334155?style=flat-square&logo=dotnet&logoColor=white">
      <img alt="BullMQ" src="https://img.shields.io/badge/BullMQ-334155?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>Cloud and DevOps</b></td>
    <td>
      <img alt="AWS" src="https://img.shields.io/badge/AWS-334155?style=flat-square">
      <img alt="Docker" src="https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white">
      <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-334155?style=flat-square&logo=githubactions&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Tools</b></td>
    <td>
      <img alt="Git" src="https://img.shields.io/badge/Git-334155?style=flat-square&logo=git&logoColor=white">
      <img alt="Postman" src="https://img.shields.io/badge/Postman-334155?style=flat-square&logo=postman&logoColor=white">
      <img alt="Jira" src="https://img.shields.io/badge/Jira-334155?style=flat-square&logo=jira&logoColor=white">
      <img alt="Nx" src="https://img.shields.io/badge/Nx-334155?style=flat-square&logo=nx&logoColor=white">
      <img alt="Cursor" src="https://img.shields.io/badge/Cursor-334155?style=flat-square&logo=cursor&logoColor=white">
      <img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-334155?style=flat-square&logo=claude&logoColor=white">
    </td>
  </tr>
</table>

- **AWS services:** Lambda, S3, SES, SNS, Cognito, Secrets Manager, CloudWatch
- **Integrations:** Plaid, Twilio, CyberSource, Repay

## GitHub statistics

Public repositories only, so this doesn't include my work at Thrivos.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=VrajPanchal22&layout=compact&langs_count=3&hide=jupyter%20notebook%2Chtml%2Ccss&custom_title=Application%20code%20by%20language&hide_border=true&disable_animations=true&theme=github_dark">
  <img alt="Application code by language, excluding notebooks, HTML and CSS" src="https://github-readme-stats.vercel.app/api/top-langs/?username=VrajPanchal22&layout=compact&langs_count=3&hide=jupyter%20notebook%2Chtml%2Ccss&custom_title=Application%20code%20by%20language&hide_border=true&disable_animations=true&theme=default">
</picture>

## Get in touch

The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/vrajpanchal22/). You can browse the rest of my code in [my repositories](https://github.com/VrajPanchal22?tab=repositories).

---

<sub>I like systems that stay boring in production: no backlog, no duplicates, no surprises.</sub>
