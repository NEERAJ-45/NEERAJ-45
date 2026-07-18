
<h1 align="center">Hi, I'm Neeraj 👋</h1> <h3 align="center">Backend Engineer • Distributed Systems • AI-Powered Products</h3> <p align="center"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=2F81F7&center=true&vCenter=true&width=600&lines=Building+production-grade+systems+solo;Payments+%7C+Idempotency+%7C+Fraud+Detection;Shipping+real+products%2C+end+to+end" alt="Typing SVG" /> </p>

----------

## 😎 About Me

-   🔧 Currently building **Hustle.ai** (AI-powered job matching platform) and a **Mini UPI Peer-to-Peer Payment Simulator** with idempotency, fraud detection, and async notifications
-   👥 Open to collaborating on backend-heavy projects: distributed systems, payment infrastructure, AI-powered products
-   🆘 Looking to connect with early-stage funded startups where production-grade engineering is the standard
-   🌱 Currently deepening my knowledge of Enterprise Java and distributed system design patterns
-   💬 Ask me about production-ready system design, workflow automation, and shipping solo projects to production standard
-   ⚡ Fun fact: I build every solo project — architecture, testing, deployment — to production standard, because owning the whole system is the fastest way to actually learn engineering

----------

## 🚀 Featured Projects

### 💳 [RevPay — Distributed Payment System](https://github.com/NEERAJ-45)

A UPI-style payment backend built around the failure modes real payment systems face, not just the happy path.

-   **Idempotency** — Redis-backed keys; identical retries within 24h return the original response, zero duplicate transfers
-   **Concurrency** — Optimistic locking (`@Version`) instead of table-level locks; **5,200 TPS** sustained, **P99 182ms**
-   **Reliability** — DB transactions + Kafka event log make debit/credit failures recoverable at every step
-   **Security** — JWT auth on all endpoints, per-UPI-ID rate limiting, secrets via environment variables only
-   **Observability** — CloudWatch, X-Ray, ALB, SNS provisioned via Terraform
-   **Stack:** `Java 21` `Spring Boot 3.3` `PostgreSQL` `Redis` `Kafka` `Docker Compose` `AWS` `Terraform`
-   **Tested:** 210 unit tests, 45 integration scenarios, 92% coverage, load-tested with k6 (500K+ requests, 0 double-spends)

### 🤖 [HustleAI — AI Job Matching Pipeline](https://github.com/NEERAJ-45)

A semantic job-candidate matching service built for production, not a notebook demo.

-   **Semantic Matching** — Sentence-BERT (`all-MiniLM-L6-v2`) embeddings + cosine similarity, matching on meaning rather than keywords
-   **Modular Architecture** — Clean separation of API, DB, and ML logic (`routers/`, `ml/`, `database.py`)
-   **Production Patterns** — Singleton model loading, persistent MongoDB client, structured logging, fail-fast validation
-   **Integration-Ready** — CORS-enabled, clean JSON responses, built to plug into Node.js/Express and modern frontends
-   **Stack:** `FastAPI` `Python` `MongoDB` `Sentence-BERT` `Docker/K8s`

----------

## 💻 Tech Stack

![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white) ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Next.js](https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)

![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white) ![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=Hibernate&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/rabbitmq-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white) ![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white) ![Redux](https://img.shields.io/badge/redux-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)

![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![Jest](https://img.shields.io/badge/-jest-%23C21325?style=for-the-badge&logo=jest&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

----------

## 🎮 Hobbies & Interests

-   🕹️ **Gaming** — unwinding the same way I debug: one problem at a time
-   ✍️ **Writing articles** — breaking down what I build and learn, over on [Medium](https://medium.com/@neerajsurnis)
-   📺 **Watching tech reviews** — staying up to date on new hardware, tools, and stacks
-   🤖 **Vibecoding** — yes, obviously

----------

## 🌐 Connect With Me

[![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://instagram.com/neeraj_.04s) [![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/neeraj-surnis-8739752b1) [![Medium](https://img.shields.io/badge/Medium-12100E?logo=medium&logoColor=white)](https://medium.com/@neerajsurnis) [![X](https://img.shields.io/badge/X-black.svg?logo=X&logoColor=white)](https://x.com/neerajsurnis04) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:neerajsurnis@gmail.com)

----------

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
