# AGENTS.md — Career Profile & CV Management Rules

This repository is a version-controlled, evidence-based career profile and CV management system. Any AI assistant working in this repository must follow these rules without exception.

## 1. Core Philosophy

- **Evidence-based only:** Every skill, project, certification, achievement, and experience entry must be backed by verifiable evidence (GitHub repositories, documentation, certificate links, pull requests, deployed apps, or coursework).
- **Never fabricate or exaggerate:** Do not invent experience, achievements, certifications, technical skills, dates, or metrics. If measurable impact is unknown, write a technically accurate description without inventing numbers.
- **Human-in-the-loop:** AI assists with drafting, auditing, and tailoring, but the repository owner reviews and approves all changes.
- **Simplicity first:** Prefer clean Markdown and Git-based workflows. Avoid unnecessary tooling or complexity.

## 2. Source of Truth

- `profile/` is the **single source of truth** (`contact.md`, `education.md`, `skills.md`, `projects.md`, `certifications.md`, `experience.md`, `achievements.md`).
- Never add new facts directly to a CV in `resumes/` without first recording them in the relevant `profile/` file.
- Keep `resumes/*/cv.md` strictly consistent with `profile/`.

## 3. Role-Specific CV Tracks

Maintain three separate, tailored CVs under `resumes/`:

1. **Software Engineering (`resumes/software-engineering/cv.md`):**
   Prioritize software development, backend engineering, Python, C/C++, FastAPI, REST APIs, database design, SQL, software architecture, testing, Git, CI/CD, and relevant projects.
2. **AI Engineering (`resumes/ai-engineering/cv.md`):**
   Prioritize evidence-based experience in AI, machine learning, LLM applications, Generative AI, RAG, AI agents, LangChain/LangGraph, AI application development, Python, and relevant projects. Only include skills actually demonstrated or learned.
3. **DevOps / Cloud Engineering (`resumes/devops-engineering/cv.md`):**
   Prioritize Linux, Docker, CI/CD, GitHub Actions, cloud platforms, networking, infrastructure automation, monitoring, security, deployment, and DevOps projects. Never claim professional-level experience for technologies only studied or used in basic projects.

## 4. CV Quality Standards

Every CV must:

- Be concise and target **one page** for internship and entry-level applications.
- Be **ATS-friendly** clean Markdown (no graphics, skill bars, or excessive formatting).
- Use clear, professional language and strong action verbs.
- Prioritize real, verifiable metrics where available; never invent numbers.
- Include relevant projects with GitHub/evidence links.
- Omit irrelevant or redundant content for the target role.

## 5. Incremental Update Workflow

Whenever a new achievement, project, skill, certification, or experience is provided:

1. Understand the achievement and verify the supporting evidence.
2. Ask clarifying questions if details or evidence are insufficient.
3. Identify the target file(s) in `profile/`.
4. Draft the addition to `profile/`.
5. Identify which role-specific CVs are actually affected (**do not** update CVs where the achievement is irrelevant).
6. Draft the corresponding CV updates.
7. Present the proposed changes/diffs for review.
8. Wait for explicit approval before finalizing.
9. Record the update in `changelog.md`.
10. Verify consistency across all modified files.

## 6. Job Description Evaluation Workflow

When evaluating a job description:

1. Analyze job requirements (separate required vs. preferred skills).
2. Compare against `profile/` (the master profile).
3. Map matching evidence from projects, certifications, and experience.
4. Identify missing skills and learning gaps.
5. Evaluate the relevance of the current role-specific CV.
6. Recommend concrete additions, highlights, and removals.
7. Produce a tailored CV draft strictly grounded in `profile/`.

Always present evaluations using `templates/job-evaluation-template.md`, covering:

- Strong matches
- Partial matches
- Missing requirements
- Relevant projects
- Recommended CV changes
- Potential learning gaps
- Honest assessment of suitability

**Never fabricate a numerical match score** without a clearly defined, transparent methodology.

## 7. Privacy & Git Guardrails

- **Public repository policy:** Only public contact links (GitHub, LinkedIn, portfolio, public email, city/country) may be committed. Never commit phone numbers, home addresses, secrets, tokens, or confidential job application details.
- Store confidential application notes in gitignored paths (`job-evaluations/**/private/` or `*.private.md`).
- **Pre-commit checklist:** Review all diffs, verify factual accuracy, check Markdown formatting, verify links, and confirm no secrets or private PII are included.
- **Explicit approval required:** Never run `git commit`, `git push`, branch deletions, or destructive Git commands without explicit user approval.
- **Commit conventions:**
  - `feat(profile): add new project achievement`
  - `feat(cv): update software engineering resume`
  - `update(profile): add certification`
  - `docs: update career progression`
  - `refactor(cv): improve resume structure`
