# Ayush Jadaun

**Backend engineer. I build event pipelines, job queues and notification systems, and I load-test them before I call them fast.**

Software Engineer (part-time) at **Flabs** · B.Tech ECE at MNNIT Allahabad (2028)

[![Portfolio](https://img.shields.io/badge/Portfolio-ayushjadaun.vercel.app-0E75B6?style=flat-square&logo=vercel&logoColor=white)](https://ayushjadaun.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ayush--jadaun-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayush-jadaun-677199311/)
[![Email](https://img.shields.io/badge/Email-ayushjadaun6@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ayushjadaun6@gmail.com)
[![npm](https://img.shields.io/badge/npm-@psyqueue/core-CB3837?style=flat-square&logo=npm&logoColor=white)](https://www.npmjs.com/package/@psyqueue/core)

---

## Now: Flabs (part-time, Jun 2026 – present)

Flabs makes software for diagnostic labs. I've merged 500+ pull requests there, across Go services, a Node backend and three React Native apps. That work lives in private repos, so here's what it is.

**Pulse**: the engagement analytics service behind every announcement, survey and feedback widget in Flabs' products. It replaced Frill.co.

```
widget / apps ──▶ track API (Go) ──▶ Redis Streams ──▶ worker (dedup, batch) ──▶ ClickHouse (raw + daily rollups)
```

- About 35 analytics endpoints for funnels, cohort retention, A/B tests and churn scores.
- Raised worker throughput 4–5× (10k to 40–50k events/s) by batching Redis dedup checks into one call instead of one per event.
- Load test on one machine: 80k+ events/s ingested at p99 ~4 ms, with 583,836 of 583,836 events stored.
- Found and fixed a misconfigured circuit breaker that was silently dropping ~99.75% of production events.

**Herald**: the notification service for email, SMS, WhatsApp and push.

- A Go worker on AWS SQS with a dead-letter queue. It grew from 1 channel to 4, across 7 providers, without changing the core send loop.
- Atomic claims and crash-recovery leases mean a worker that dies mid-send never causes a duplicate message.
- Email opens and clicks are tracked with HMAC-signed links (~620k signatures/s per core in benchmarks).

I also work on the lab staff, phlebotomist and patient apps (React Native, Expo), a sales CRM backend, a Google Business Profile manager for labs, and Slack bots on the Claude Agent SDK that triage bug reports.

---

## Projects

### [`PsyQueue`](https://github.com/ayush-jadaun/psyqueue): a job queue where everything is a plugin
[![npm version](https://img.shields.io/npm/v/@psyqueue/core.svg?style=flat-square)](https://www.npmjs.com/package/@psyqueue/core)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](https://opensource.org/licenses/MIT)

A ~500-line TypeScript kernel with 20+ plugins: DAG workflows, saga compensation, per-tenant fair scheduling, circuit breakers and idempotent enqueue. Starts on SQLite with no infrastructure, then moves to Redis or Postgres without code changes. In a fair benchmark against BullMQ (both on defaults), it runs 12,982 vs 12,276 jobs/s with an empty handler, and within a few percent once handlers do real work. [Run the benchmark yourself](https://github.com/ayush-jadaun/psyqueue#benchmark-results).

`TypeScript` `Redis` `PostgreSQL` `SQLite` `Node.js`

### [`MarlOS`](https://github.com/ayush-jadaun/MarlOS): a peer-to-peer compute network with no central scheduler
[![PyPI](https://img.shields.io/pypi/v/marlos?style=flat-square)](https://pypi.org/project/marlos/)
[![Demo](https://img.shields.io/badge/Demo-YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/EGv7Z3kXv30)

Nodes gossip over ZeroMQ and sign bids with Ed25519. A PPO agent on each node decides whether to bid on a job, forward it or defer it, and a backup node takes over when one fails. In simulation, the fairness layer cut the Gini coefficient of work from 0.822 to 0.549 with 100% of nodes participating. Built at Hack36 9.0.

`Python` `PyTorch` `Stable Baselines3` `ZeroMQ` `Docker`

### [`native-mate`](https://github.com/native-mate/native-mate): React Native components you own
28 typed, themeable components you copy into your app, in the style of shadcn/ui. Ships with a CLI, MCP server, VS Code extension and [docs site](https://native-mate.vercel.app), all in one Turborepo.

`React Native` `TypeScript` `Turborepo` `Next.js`

### More
- [`DAIOS`](https://github.com/ayush-jadaun/daios): multi-agent orchestration (Dev, Debug and Ops agents) over a Redis message bus.
- [`TBuddy`](https://github.com/ayush-jadaun/tbuddy): five travel-planning agents on LangGraph, streamed over SSE.
- [`AllProfanity`](https://github.com/ayush-jadaun/allprofanity): a zero-dependency profanity filter for 9 languages, including native scripts. [![npm downloads](https://img.shields.io/npm/dw/allprofanity?style=flat-square&color=CB3837)](https://www.npmjs.com/package/allprofanity)

---

## Elsewhere

- **[Goat Society](https://goatsociety.in)**, freelance: built and run an online perfume store in Next.js on my own, including its admin panel. Launched in September 2026: about 60k visitors in November, growing about 20% a month, 300 orders so far, and it runs on AWS for under $15 a month.
- **Computer Coding Club, MNNIT**: third-year lead, organising Weekend of Code 2027.

---

## Education

- **MNNIT Allahabad**: B.Tech in Electronics and Communication Engineering, 2024 – 2028. CPI 7.6 through semester 4.
- **Smt Sridevi Awasiya Vidyapeeth**: Class XII (CBSE), 2024. 93%.
- **St. Francis Convent School**: Class X (CBSE), 2022. 96.2%.

---

## Hackathons

| | Competition | Year |
|---|---|---|
| 🥉 | 3rd place, TrueFoundry Hackathon, IIT Bombay | 2026 |
| 🏆 | 4th place, IIIT Delhi Hackathon | 2026 |
| 🥇 | CodeSangam 2026: 1st in DroidRush and Softablitz, 2nd in Webster and Logical Rhythm | 2026 |
| 🥇 | CodeSangam 2025: 1st in DroidRush, Logical Rhythm and ContriHub | 2025 |
| 🥇 | Winner, Hactivate and Galactic Heist (Botrush 3.0, MNNIT) | 2025 |
| 🥇 | Winner, Robowars (Botrush 3.0, MNNIT) | 2025 |
| 🏆 | 3rd place, DevJam, Weekend of Code (MNNIT) | 2025 |
| 🏆 | Top 10, Hack36 9.0 (only first-year team in the offline round) | 2025 |
| 🥇 | Winner, AIML Hackathon (Culrav/Avishkar, MNNIT) | 2024 |
| 🥈 | Runner-up, Quintathlon mock interview (ES Society, MNNIT) | 2024 |

---

## Stack

```
Languages     Go  TypeScript  Python  C++
Backend       Node.js  Express  FastAPI  Redis  PostgreSQL  MongoDB  ClickHouse
Messaging     Redis Streams  AWS SQS  Kafka
Infra         AWS (ECS · SQS · SES · CloudFront)  Docker  Terraform  Nginx
Frontend      React  Next.js  React Native (Expo)
```

---

## Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ayush-jadaun&show_icons=true&theme=tokyonight&count_private=true&hide_rank=false" height="150"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=ayush-jadaun&layout=compact&theme=tokyonight" height="150"/>
</div>
