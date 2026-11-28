# Career Profile & CV Management System

A version-controlled, Markdown-based single source of truth for my academic background, technical skills, projects, certifications, achievements, and role-specific CVs.

## Purpose

I am a Computer Science undergraduate targeting internships and entry-level roles across three tracks:

1. **Software Engineering**
2. **AI Engineering**
3. **DevOps / Cloud Engineering**

This repository evolves incrementally as I complete projects, certifications, open-source contributions, hackathons, and technical milestones. Every entry is evidence-based and backed by links wherever possible.

## Repository Structure

```text
career-profile/
├── README.md                          # Repository overview and workflows
├── AGENTS.md                          # Operating rules and quality guardrails
├── changelog.md                       # Chronological log of profile & CV updates
├── .gitignore                         # Excludes private notes, secrets, and PDF exports
├── profile/                           # Master profile (single source of truth)
│   ├── contact.md
│   ├── education.md
│   ├── skills.md
│   ├── projects.md
│   ├── certifications.md
│   ├── experience.md
│   └── achievements.md
├── resumes/                           # Role-specific, 1-page ATS-friendly Markdown CVs
│   ├── software-engineering/cv.md
│   ├── ai-engineering/cv.md
│   └── devops-engineering/cv.md
├── job-evaluations/                   # Role-organized JD fit analyses
│   ├── software-engineering/
│   ├── ai-engineering/
│   └── devops-engineering/
├── templates/                         # Reusable Markdown templates
│   ├── cv-template.md
│   └── job-evaluation-template.md
├── .markdownlint-cli2.jsonc           # Markdown lint rules for CVs and docs
├── .lychee.toml                       # Link-checker configuration
└── .github/
    └── workflows/
        └── validate.yml               # Lightweight CI (lint, links, privacy)
```

## Core Workflows

### 1. Incremental Profile Updates
1. Update the relevant file in `profile/` first with supporting evidence (repo link, PR, certificate, live demo, or docs).
2. Update only the role-specific CV(s) under `resumes/` where the addition is relevant.
3. Log the update in `changelog.md`.
4. Review diffs, links, and formatting before committing.

### 2. Job Description Evaluation
1. Compare job requirements against `profile/` using `templates/job-evaluation-template.md`.
2. Identify strong matches, partial matches, missing requirements, and learning gaps honestly.
3. Draft targeted CV adjustments without inventing skills or metrics.
4. Keep any confidential application notes inside gitignored `private/` folders or `*.private.md` files.

## Privacy Policy

This is a public repository. Only public contact information (GitHub, LinkedIn, portfolio, public email, and general location) is committed. Private contact details, secrets, and confidential job application notes are excluded via `.gitignore`.

## Validation & CI

Every pull request and push to `main` runs `.github/workflows/validate.yml`:

- **Markdown Lint (`markdownlint-cli2`):** Enforces clean, consistent Markdown formatting across profile files, CVs, and docs.
- **Broken Link Check (`lychee`):** Verifies internal relative file links and public repository/deployment URLs (excluding `templates/` placeholders and LinkedIn's bot-blocking responses).
- **Profile Integrity & Privacy Check:** Confirms required profile and CV files exist, catches unresolved `[TODO:]` markers in `profile/` or `resumes/`, and guards against accidental phone numbers or secret tokens.

## Commit Message Conventions

- `feat(profile): ...` — new project, skill, experience, or achievement in `profile/`
- `feat(cv): ...` — role-specific CV additions or tailored updates
- `update(profile): ...` — updates to existing profile entries or certifications
- `refactor(cv): ...` — structural or formatting improvements to CVs
- `docs: ...` — documentation, workflow, or changelog updates
