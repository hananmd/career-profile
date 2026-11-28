# Career Profile Changelog

All notable updates to the master profile, role-specific CVs, templates, and repository governance are documented here in reverse chronological order, grouped by impact.

## [Unreleased]

## [1.0.0] - 2026-11-28

### Added
- Repository foundation and governance (`README.md`, `AGENTS.md`, `.gitignore`, `changelog.md`).
- Master profile (`profile/`) populated with verified education, skills, 10 public/active projects (`VitalWatch`, `MarkItDown PWA`, `SmartWrite`, `ML Opsidian: Genesis`, `Chord & Kademlia DHT`, `AI Chatbot`, `Screen Recorder with Audio`, `Maze of UCSC`, `Multilevel Queue CPU Scheduling Simulator`, and `Personal Technical Blog`), verified credentials with Credential IDs (Anthropic & 4 Google Cybersecurity courses), and university leadership (`CSSL Club Finance Team`, `UCSC Student Union`, `Rotaract Club`, `IEEE Sri Lanka Section`).
- Three tailored, 1-page ATS-friendly Markdown CVs under `resumes/` (`software-engineering`, `ai-engineering`, `devops-engineering`) strictly derived from `profile/`.
- Reusable templates in `templates/` (`cv-template.md`, `job-evaluation-template.md`) and a sanitized Backend Intern JD evaluation dry-run (`job-evaluations/software-engineering/sample-backend-intern-evaluation.md`).
- Lightweight GitHub Actions validation workflow (`.github/workflows/validate.yml`) with `.markdownlint-cli2.jsonc`, `.lychee.toml`, and profile integrity/privacy checks.

### Changed
- Tracked the Google Cybersecurity Professional Certificate accurately as *In Progress (4 of 8 courses completed)* while keeping the 4 individually completed courses listed with their Credential IDs.
- Downgraded `Node.js` and `Next.js` to `Learning` in `profile/skills.md` and omitted them from CV skill sections until mastered.
- Reframed `ML Opsidian: Genesis` across `profile/` and CVs to accurately highlight FastAPI serving integration, Docker, GitHub Actions CI/CD, and Render deployment ownership.
- Documented gitignored private tailored-CV draft paths (`job-evaluations/<track>/private/<company>-<role>-cv.private.md`) in `templates/job-evaluation-template.md`.

### Removed
- Removed unfamiliar ML technologies (`XGBoost`, `LightGBM`, `PyTorch`, `MLflow`) from `profile/skills.md` and role-specific CVs while retaining `scikit-learn`.
- Removed `.github/workflows/.gitkeep` after introducing `.github/workflows/validate.yml`.
