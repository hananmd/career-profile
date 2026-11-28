# Projects

> All projects below are sourced from verified repositories, live deployments, and documentation. Only real, measured outcomes are recorded.

---

## VitalWatch — Multi-Tenant Healthcare Monitoring Platform

- **Role / Type:** Team / Backend & Infrastructure Project
- **Dates:** November 2026 – Present *(In progress)*
- **Target Tracks:** Software Engineering, DevOps
- **Tech Stack:** Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, Docker, GitHub Actions
- **Evidence:**
  - Repository: https://github.com/hananmd/VitalWatch
- **Overview:** Multi-tenant remote patient monitoring platform for care homes (monorepo with `backend`, `admin-portal`, and `caregiver-app`) supporting live vitals ingestion, safe zones, role-based access control (RBAC), and tenant-scoped data isolation.
- **Key Contributions & Technical Details:**
  - Developing a multi-tenant FastAPI backend for remote patient monitoring with role-based access control and strict tenant-scoped data isolation.
  - Implemented JWT authentication and designed relational database models and schema migrations using SQLAlchemy and Alembic with PostgreSQL.
  - Built automated test suites and GitHub Actions CI workflows to validate API functionality, security, and tenant isolation.

---

## MarkItDown PWA — PDF to Markdown Converter

- **Role / Type:** Personal Project (Full-Stack, Security & Containerization)
- **Dates:** November 2026
- **Target Tracks:** Software Engineering, DevOps, AI Engineering
- **Tech Stack:** Python 3.12, FastAPI, Microsoft MarkItDown, React 19, TypeScript, Vite, Tailwind CSS, Docker, Docker Compose, Render, Pytest, HTTPX
- **Evidence:**
  - Repository: https://github.com/hananmd/markitdown
- **Overview:** Installable Progressive Web App (PWA) converting single or batched PDF documents into clean Markdown in memory using Microsoft's open-source `MarkItDown` engine, packaged as a hardened multi-stage Docker service.
- **Key Contributions & Technical Details:**
  - Built a FastAPI REST API (`/api/convert`, `/api/convert/batch`, `/api/convert/download`, `/api/export/zip`, `/api/sample`, `/api/health`) paired with a React 19 + TypeScript + Vite PWA featuring offline shell caching (`sw.js`) and rendered (DOMPurify-sanitized), raw, and split-view Markdown preview.
  - Engineered zero-disk-retention in-memory file processing (`io.BytesIO`) with `%PDF-` magic-byte validation, path-traversal filename sanitization, configurable size/batch limits (50 MB / 20 files), and streamed ZIP batch exports with conversion manifests.
  - Containerized with a multi-stage, non-root (`appuser:1001`) Dockerfile, Docker Compose, and `render.yaml`, verified with unit and integration tests using `pytest` and `httpx`.

---

## SmartWrite — AI Writing Assistant

- **Role / Type:** Personal Project (Full-Stack & Backend)
- **Status:** Deployed
- **Target Tracks:** Software Engineering, AI Engineering, DevOps
- **Tech Stack:** Python, FastAPI, PostgreSQL, Groq (Llama 3.3 70B), Render, PWA, Chrome Extension
- **Evidence:**
  - Repository: https://github.com/hananmd/SmartWrite
- **Overview:** AI-powered writing assistant built and deployed as an installable Progressive Web App (PWA) and Chrome extension, supporting grammar correction and text rewriting across four tones.
- **Key Contributions & Technical Details:**
  - Built and deployed an AI-powered writing assistant as an installable PWA and Chrome extension supporting grammar correction and rewriting across four tones using Groq (Llama 3.3 70B).
  - Designed asynchronous REST APIs with FastAPI, JWT authentication, and Fernet-encrypted correction history persisted in PostgreSQL.
  - Implemented retry logic with exponential backoff to handle external API rate limits reliably.
  - Wrote 55 automated tests and deployed the backend service on Render.

---

## ML Opsidian: Genesis — IEEE UCSC ML Competition 2026

- **Role / Type:** Team Project (4-person team; Infrastructure & Integration Owner)
- **Dates:** 2026
- **Target Tracks:** AI Engineering, DevOps, Software Engineering
- **Tech Stack:** Python, FastAPI, Docker, GitHub Actions, Render
- **Evidence:**
  - Repository: https://github.com/hananmd/ML-opsidian-genesis
- **Overview:** End-to-end machine learning serving pipeline packaging the team's tabular ML models behind a containerized FastAPI service for the IEEE UCSC ML Competition 2026.
- **Key Contributions & Technical Details:**
  - Collaborated in a four-person team on an end-to-end ML inference pipeline, integrating the team's tabular ML models into a containerized FastAPI serving API.
  - Owned infrastructure and integration: configured GitHub Actions CI/CD (linting, import checks, dependency caching) and automated Render deployment.
  - Maintained team code quality through a protected `main` branch and pull-request review workflow.

---

## Chord & Kademlia DHT

- **Role / Type:** Academic Coursework Project (`SCS2314 Middleware Architecture`)
- **Target Tracks:** Software Engineering, DevOps
- **Tech Stack:** Python, UDP
- **Evidence:**
  - Repository: https://github.com/hananmd/chord-kademlia
- **Overview:** Peer-to-peer distributed hash table (DHT) implementations of Chord ring routing and a localhost Kademlia network using Python and UDP.
- **Key Contributions & Technical Details:**
  - Implemented Chord ring routing and a localhost Kademlia network from scratch using Python and UDP.
  - Evaluated lookup efficiency on a simulated 4,096-node ring, reducing average lookup hops from 2,029 to 6.95 through finger-table routing.

---

## AI Chatbot

- **Role / Type:** Personal Project
- **Dates:** July 2026 *(Deployed)*
- **Target Tracks:** AI Engineering, Software Engineering
- **Tech Stack:** TypeScript, Next.js, Vercel AI SDK, PostgreSQL, Vercel
- **Evidence:**
  - Repository: https://github.com/hananmd/chatbot
  - Live Deployment: https://chatbot-hanan-md.vercel.app
- **Overview:** Multi-model AI chatbot web application built with TypeScript, Next.js, and Vercel AI SDK featuring user authentication and persistent PostgreSQL chat history.
- **Key Contributions & Technical Details:**
  - Built and deployed a multi-model AI chatbot using TypeScript, Next.js, and the Vercel AI SDK, live on Vercel.
  - Implemented user authentication and persistent chat history stored in PostgreSQL.

---

## Screen Recorder with Audio

- **Role / Type:** Personal Utility Project (MIT License)
- **Dates:** July 2026
- **Target Tracks:** Software Engineering
- **Tech Stack:** Python 3.12, OpenCV, mss, pyaudiowpatch (WASAPI), imageio-ffmpeg, NumPy
- **Evidence:**
  - Repository: https://github.com/hananmd/Screen_recorder
- **Overview:** Multithreaded Python desktop utility that captures 30 FPS screen video and system audio via WASAPI loopback, then merges both streams cleanly into an MP4 file.
- **Key Contributions & Technical Details:**
  - Implemented concurrent screen capture (`mss` + OpenCV `mp4v` codec) and background system-audio recording (`pyaudiowpatch` WASAPI loopback) with a live preview window and automatic temporary-file cleanup.
  - Resolved codec FPS drift and A/V synchronization bugs by replacing `pyautogui`/`XVID` with `mss`/`mp4v` and muxing streams without re-encoding via bundled FFmpeg (`imageio-ffmpeg`).

---

## Maze of UCSC (`MAZE-PROJECT`)

- **Role / Type:** Academic Coursework Project (`SCS1301`)
- **Dates:** June 2026
- **Target Tracks:** Software Engineering
- **Tech Stack:** C (`gcc`), Data Structures & Algorithms (BFS), File I/O
- **Evidence:**
  - Repository: https://github.com/hananmd/MAZE-PROJECT
- **Overview:** 3-player, 3-floor turn-based maze simulation implemented in pure C with file-driven map configuration, dynamic obstacles, and graph-based reachability verification.
- **Key Contributions & Technical Details:**
  - Implemented a 3-player, 3-floor turn-based maze engine in pure C supporting dynamic stair direction flipping, one-way poles, movement-point mechanics, player capture, and randomized hazard zones loaded from external configuration files.
  - Built BFS-based flag reachability validation, infinite-loop detection, spawn-zone wall sanitization, graceful fallback defaults for invalid input files, and structured event logging (`log.txt`), passing 7/7 test cases.

---

## Multilevel Queue CPU Scheduling Simulator (`MultiLevelQueue`)

- **Role / Type:** Solo Project (100% independently implemented)
- **Dates:** May 2026
- **Target Tracks:** Software Engineering
- **Tech Stack:** C (`gcc`), Linked Lists, Arrays, Operating Systems Scheduling
- **Evidence:**
  - Repository: https://github.com/hananmd/MultiLevelQueue
- **Overview:** Pure C CPU scheduling simulator implementing 4 priority-based queues with a 20-unit inter-queue time slice across distinct preemptive and non-preemptive scheduling algorithms.
- **Key Contributions & Technical Details:**
  - Built a 4-level priority queue scheduler in pure C using linked-list queues: Q0 Round Robin (quantum = 10, preemptive), Q1 Shortest Job First (preemptive), Q2 Shortest Job First (non-preemptive), and Q3 First-Come, First-Served (non-preemptive).
  - Implemented dynamic process arrival/priority handling, CPU idle-time skipping when queues are empty, real-time preemption and completion logging, and per-process plus average waiting-time and turnaround-time metrics.

---

## Personal Technical Blog

- **Role / Type:** Personal Project & Technical Writing
- **Status:** Live & Maintained
- **Target Tracks:** DevOps, Software Engineering
- **Tech Stack:** Hugo, Markdown, GitHub Actions, GitHub Pages
- **Evidence:**
  - Repository: https://github.com/hananmd/hananmd.github.io
  - Live Site: https://hananmd.github.io
- **Overview:** Technical blog documenting software engineering projects, Git workflows, and learning experiences with automated CI/CD publishing.
- **Key Contributions & Technical Details:**
  - Built and maintain a technical blog documenting software engineering projects and learning, featuring articles on Git, software development, and project experiences.
  - Automated static site build and deployment with GitHub Actions, publishing to GitHub Pages on every push to `main`.
