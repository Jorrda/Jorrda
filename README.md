# Jordan Rom 👋

**Software Engineer at EY Israel · Tel Aviv**

Since I was a kid I've needed to know how things work behind the scenes. Now I build those systems, and I'm the one who keeps them running in production.

I'm on the founding team of EY Israel's Industry-Tech division, and I own one of our largest clients end to end: a cold-chain IoT platform that runs on industrial edge-AI hardware on live distribution-center lines, a serverless backend on AWS, Kotlin APIs and PostgreSQL. From the client's requirements to the device on the line, it's mine.

I've taken a 19-second production query to under a millisecond. I cut every device update from a 1.8 GB download to only the code that changed. Years in sales and procurement taught me to start from what the customer actually needs, and I still do.

---

### 🏆 Things I've built

- 📡 **A self-healing edge fleet.** The client's quality checks run on industrial edge-AI cameras (Luxonis OAK-4) and gateways mounted on live distribution-center lines, where a device that goes down means product passing unchecked. The platform layer that keeps them alive was my idea, and I designed and built it from the device's boot sequence up. A watchdog on every device reports its health and running version every five minutes. Updates pull only the code that changed instead of a new Docker image that takes 12 minutes to build and redeploy.
- ☁️ **A Lambda army on AWS.** I built about a dozen of the platform's serverless services and own the backend that runs them. At the center is an async-job engine that every data import plugs into: EventBridge routes each job to its own worker, PostgreSQL tracks every run, and users keep working while imports run in the background. Around it are the vendor, production-plan and product-catalog imports, and a Monday.com sync that writes to a live board people edit by hand, built so that it never sends the same write twice.
- ⚡ **The fleet's early-warning system.** A dead device that nobody notices is a blind spot on the line. My alerter checks every device every five minutes and posts incidents to Slack. It tells a dying server apart from a dead camera, and it holds fire when its own data source breaks, so the team gets one real alert instead of a storm. Behind the alerts is the fleet's monitoring system. Computing it live meant crunching about 27 million rows for every single device, so I built a Lambda that precomputes every device's stats every hour.
- 🔐 **Warehouse operations on a closed network.** A client needed to run its warehouse workforce and track every delivery inside its own closed network, with no cloud to rely on. I architected and built the entire app, from the first commit to live integration with its systems. It has Keycloak single sign-on and role-based access, and a task-assignment engine that sends work in batches only to workers whose site permits and skills match the job.

---

### 🧰 Tech

**Languages:** ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

**Frontend:** ![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white) ![RxJS](https://img.shields.io/badge/RxJS-B7178C?style=flat&logo=reactivex&logoColor=white) ![NgRx](https://img.shields.io/badge/NgRx-BA2BD2?style=flat)

**Backend:** ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST%20APIs-555555?style=flat)

**Mobile:** ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white) ![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat&logo=react&logoColor=61DAFB)

**Data:** ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat&logo=flyway&logoColor=white)

**Cloud & DevOps:** ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![CI/CD](https://img.shields.io/badge/CI%2FCD-555555?style=flat) ![CircleCI](https://img.shields.io/badge/CircleCI-343434?style=flat&logo=circleci&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

**Monitoring:** ![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat) ![New Relic](https://img.shields.io/badge/New%20Relic-1CE783?style=flat&logo=newrelic&logoColor=black) ![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=flat&logo=datadog&logoColor=white)

**IoT & Computer Vision:** ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&logo=raspberrypi&logoColor=white) ![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)

---

### 🌱 Side projects

- **[Warden](https://github.com/Jorrda/warden-lab)** finds the identities nobody owns: service accounts, API keys, CI tokens and AI agents. It gives each one an owner and a risk score, revokes a leaver's credentials, and scans code for hardcoded secrets. Python, Flask.
- **Karyera.ai** matches a job posting against a CV with an LLM, then rewrites the CV in a second pass that flags any fact not in the original. It defends against prompt injection and blocks requests to internal addresses (SSRF). Next.js, Prisma.

Most of my work lives in private repositories, at EY and in WeAlg's Bitbucket, so it shows on the graph as private contributions.

[LinkedIn](https://linkedin.com/in/jordaa/)
