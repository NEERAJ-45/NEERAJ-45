# Hey, I'm Neeraj 👋

Backend-leaning full-stack engineer based in Thane, India. I spend my days on payments (Spring Boot, Kafka, Redis) and my evenings building things I actually want to use.

I like the unglamorous parts of systems: retries, race conditions, and what happens when something dies halfway through.

## What I'm up to

- 💳 Building and maintaining payment APIs and Kafka workflows in production
- 🧠 Practising system design, and writing up what I learn
- 🛠️ Building **ProdigyOS**, my own study and interview-prep platform (web app live, native app in progress)
- 🔎 Open to backend / full-stack roles, especially payments and fintech

## Projects

### [RevPay](https://github.com/NEERAJ-45/RevPay-Distributed-Payment-System): payment platform built around failure cases
A UPI-style transfer flow that stays correct when clients retry, requests collide, or a service dies mid-transfer.

- Redis request IDs, so a retried transfer returns the original result instead of paying twice
- PostgreSQL optimistic locking for concurrent balance updates
- Transactional outbox, so a committed transfer always gets its Kafka event
- Tests for successful transfers, daily-limit failures, and retries
- `Java` `Spring Boot` `PostgreSQL` `Redis` `Kafka` `Docker`

### [ProdigyOS](https://github.com/NEERAJ-45/ProdigyOS): study planning and interview tracking in one place
Revision flow driven by topic mastery and spaced repetition, offline-first with deferred sync, and a built-in terminal with proper loading, offline and retry states.

- `Next.js` `MongoDB` `TypeScript`

### [HustleAI](https://github.com/NEERAJ-45/Hustle.ai): job matching on meaning, not keywords
FastAPI service that ranks jobs by cosine similarity between Sentence-BERT embeddings, with cached embeddings and per-candidate matches.

- `FastAPI` `Python` `MongoDB` `Sentence-BERT` `Next.js`

## Stack

**Languages:** Java, TypeScript, JavaScript, Python, C#, SQL
**Backend:** Spring Boot, ASP.NET, FastAPI, REST, Kafka, JWT
**Data:** PostgreSQL, Oracle, MongoDB, Redis
**Frontend:** React, Next.js, React Native
**Tooling:** Docker, Azure DevOps, Git, JUnit 5, Testcontainers, Postman

## Writing

I write about the bugs and design choices behind my projects on [Medium](https://medium.com/@neerajsurnis).

## Say hi

[LinkedIn](https://linkedin.com/in/neeraj-surnis-8739752b1) · [Medium](https://medium.com/@neerajsurnis) · [X](https://x.com/neerajsurnis04) · [Portfolio](https://neerajcodes.vercel.app) · [Email](mailto:neerajsurnis@gmail.com)

Off the clock: gaming, tech reviews, and reading about how other people's systems broke.
