# Job Description Evaluation — Sample Dry-Run: Backend Software Engineering Intern

> **Dry-Run Notice:** This is a sanitized sample evaluation created during repository setup to validate the JD Evaluation Workflow against `profile/` and `resumes/software-engineering/cv.md`. It is not tied to a real employer application.
> **Scoring Policy:** Qualitative, evidence-based assessment only — no fabricated numerical match score.

## 1. Role Overview

- **Target Track:** Software Engineering
- **Role Title:** Backend Software Engineering Intern (Sample Dry-Run)
- **Company / Organization:** Sample Tech Company (Sanitized Benchmark JD)
- **Level:** Undergraduate Internship
- **Evaluation Date:** 2026-11-28
- **Baseline CV Evaluated:** [resumes/software-engineering/cv.md](../../resumes/software-engineering/cv.md)

## 2. Job Requirements Breakdown

### Required Qualifications
- Pursuing a Bachelor's degree in Computer Science or Software Engineering
- Strong programming foundation in Python (or similar backend language)
- Experience designing and building RESTful APIs (FastAPI, Django, or Flask)
- Working knowledge of relational databases and SQL (PostgreSQL or MySQL)
- Experience with Git, pull-request workflows, and automated unit/integration testing
- Understanding of authentication/authorization fundamentals (JWT, RBAC, or OAuth2)

### Preferred / Nice-to-Have Qualifications
- Experience with Docker and CI/CD pipelines (GitHub Actions)
- Familiarity with asynchronous Python and ORM/migration tools (SQLAlchemy, Alembic)
- Exposure to Redis / caching or message queues (RabbitMQ, Kafka)
- Experience deploying and operating production services on AWS or GCP
- Exposure to Kubernetes or Terraform

## 3. Evidence Mapping Against Master Profile

### Strong Matches
*Requirements directly backed by project-proven skills, education, or verified credentials in `profile/`.*
- **Computer Science Undergraduate** — B.Sc. in Computer Science at UCSC (Year 2, Semester I, GPA 3.8/4.0, expected graduation 2028) ([education.md](../../profile/education.md)).
- **Python & FastAPI REST APIs** — Demonstrated across [VitalWatch](https://github.com/hananmd/VitalWatch), [SmartWrite](https://github.com/hananmd/SmartWrite), [MarkItDown PWA](https://github.com/hananmd/markitdown), and [ML Opsidian: Genesis](https://github.com/hananmd/ML-opsidian-genesis).
- **PostgreSQL, SQL, SQLAlchemy & Alembic** — Multi-tenant relational models and migrations in [VitalWatch](https://github.com/hananmd/VitalWatch), encrypted storage in [SmartWrite](https://github.com/hananmd/SmartWrite), chat persistence in [AI Chatbot](https://github.com/hananmd/chatbot), and Google *Tools of the Trade: Linux and SQL* (`6O9TEYI77FMR`).
- **Authentication & Security Fundamentals** — JWT auth + RBAC + tenant isolation in [VitalWatch](https://github.com/hananmd/VitalWatch); JWT + Fernet encryption in [SmartWrite](https://github.com/hananmd/SmartWrite); `%PDF-` magic-byte checks and path-traversal sanitization in [MarkItDown PWA](https://github.com/hananmd/markitdown).
- **Automated Testing & PR Workflows** — 55 automated tests in [SmartWrite](https://github.com/hananmd/SmartWrite), `pytest`/`httpx` suites in [MarkItDown PWA](https://github.com/hananmd/markitdown), CI test validation in [VitalWatch](https://github.com/hananmd/VitalWatch), and protected-`main` PR workflow in [ML Opsidian: Genesis](https://github.com/hananmd/ML-opsidian-genesis).
- **Docker & GitHub Actions CI/CD *(Preferred)*** — Multi-stage non-root Docker in [MarkItDown PWA](https://github.com/hananmd/markitdown), containerized FastAPI + GitHub Actions CI/CD in [ML Opsidian: Genesis](https://github.com/hananmd/ML-opsidian-genesis) and [VitalWatch](https://github.com/hananmd/VitalWatch).
- **Async Python *(Preferred)*** — Asynchronous FastAPI endpoints with exponential-backoff retries in [SmartWrite](https://github.com/hananmd/SmartWrite).

### Partial Matches
*Requirements where current evidence is adjacent or introductory.*
- **Cloud Platforms (AWS / GCP) *(Preferred)*** — Current evidence: Production PaaS deployments on Render, Vercel, and GitHub Pages plus introductory Azure Custom Vision training | Gap: No direct AWS or GCP hands-on deployment project yet.

### Missing Requirements
*Requirements not currently evidenced in `profile/`.*
- **Redis / Caching or Message Queues (RabbitMQ / Kafka)** — Preferred
- **Kubernetes or Terraform** — Preferred

## 4. Relevant Projects to Highlight

- **VitalWatch** ([hananmd/VitalWatch](https://github.com/hananmd/VitalWatch)) — Best match for backend internship scope: multi-tenant FastAPI architecture, PostgreSQL + SQLAlchemy + Alembic migrations, JWT/RBAC, Docker, and GitHub Actions CI.
- **SmartWrite** ([hananmd/SmartWrite](https://github.com/hananmd/SmartWrite)) — Strong proof of async REST APIs, external API resilience (exponential-backoff retries), Fernet encryption, 55 automated tests, and live deployment on Render.
- **MarkItDown PWA** ([hananmd/markitdown](https://github.com/hananmd/markitdown)) — Demonstrates defensive backend engineering (in-memory processing, magic-byte validation, path-traversal sanitization), `pytest`/`httpx` API tests, and non-root multi-stage Docker.
- **Chord & Kademlia DHT** ([hananmd/chord-kademlia](https://github.com/hananmd/chord-kademlia)) — Differentiates systems depth with measurable evaluation (4,096-node simulation reducing lookup hops from 2,029 to 6.95).

## 5. Recommended CV Changes

### Add / Highlight
- Keep **VitalWatch**, **SmartWrite**, and **MarkItDown PWA** as the top three projects, since they directly verify every required backend qualification and most preferred qualifications.
- Ensure `SQLAlchemy`, `Alembic`, `Pytest`, `HTTPX`, and `RBAC` appear clearly near the top of Technical Skills and project bullets for ATS keyword alignment.

### De-emphasize / Remove *(for a 1-page Backend-Specific Submission)*
- If tightening to give more whitespace to backend APIs and database design, omit **Maze of UCSC** (and optionally **Multilevel Queue CPU Scheduling Simulator**) from this specific web-backend tailored copy, since systems/C coursework is lower priority than FastAPI/PostgreSQL/Docker for this JD.
- Keep **Multilevel Queue CPU Scheduling Simulator** and **Maze of UCSC** in the general `resumes/software-engineering/cv.md` baseline for systems-oriented SWE roles.

### Rewording Suggestions (ATS Alignment — No Exaggeration)
- In **VitalWatch**, consider changing `"automated test suites"` to `"automated unit and integration test suites with Pytest"` **only if** both unit and integration tests are implemented in the repository (verify before applying).

## 6. Potential Learning Gaps

- **Caching & Asynchronous Job Queues (Redis / Celery or RQ)** — Adding Redis rate-limiting or background job processing to `VitalWatch` or `SmartWrite` would build genuine project-proven evidence for a common backend-intern preferred requirement.
- **Major Cloud Provider Hands-On Experience (AWS / GCP)** — Deploying one containerized FastAPI service to AWS (e.g., ECS/EC2 + RDS) or GCP Cloud Run with documented architecture notes would directly close the cloud-platform gap.

## 7. Honest Assessment of Suitability

- **Overall Fit:** Strong Fit
- **Rationale:** Every required qualification is backed by verifiable, public GitHub projects (FastAPI, PostgreSQL, SQLAlchemy/Alembic, JWT/RBAC, Pytest, Git PR workflows) plus a 3.8/4.0 CS GPA. Preferred Docker, GitHub Actions, and async Python items are also covered. The missing preferred skills (Redis/queues, AWS/GCP, Kubernetes) are typical stretch items for undergraduate interns and should not block applying—just avoid overclaiming them in interviews.

## 8. Tailored CV Draft Notes

- Baseline CV [resumes/software-engineering/cv.md](../../resumes/software-engineering/cv.md) is already well aligned.
- For a real application to a similar backend role, generate a tailored private draft at `job-evaluations/software-engineering/private/<company>-backend-intern-cv.private.md` (gitignored) trimming the two C projects to give breathing room and extra detail to VitalWatch, SmartWrite, and MarkItDown PWA.
