# Lab 9 — deployment evidence

Verified independently by **Hà Trần Bội Anh (`@htbaax`)** from a fresh clone (`assistant_lab09_fresh`) at `main` (`9b71912`, after PR #105 merged) on macOS (Docker `29.9.3`, Docker Compose `v5.7.1`).

| Item | Evidence (link / screenshot / command output) |
|---|---|
| `docker compose up --build` works on a teammate's laptop | Fresh clone + `cp .env.example .env` + `docker compose up --build -d` built `study-assistant-api:0.9` and `study-assistant-ui:0.9`, created volume `assistant_lab09_fresh_assistant-data` and network `assistant_lab09_fresh_default`, and started both containers (`Container assistant_lab09_fresh-api-1 Healthy`, `Container assistant_lab09_fresh-ui-1 Started`). `curl -s http://localhost:8000/health` returned `{"status":"ok","version":"1.0.0"}`. |
| `docker compose ps` shows api healthy | `assistant_lab09_fresh-api-1` (`study-assistant-api:0.9`) `Up 10 seconds (healthy)` on `0.0.0.0:8000->8000/tcp`; `assistant_lab09_fresh-ui-1` (`study-assistant-ui:0.9`) `Up 5 seconds` on `0.0.0.0:8501->8501/tcp`. |
| UI answers a question inside containers | Opened `http://localhost:8501` in browser, submitted `"tuition for 18 credits and 2 retakes"`, and the containerized UI returned `"Your tuition is 9,450,000 VND."` via `http://api:8000`. Screenshot: [ui_compose_answer.png](../docs/evidence/lab09/ui_compose_answer.png) |
| CI green on the last PR | PR #105 (`ci: enable pytest step and full Docker smoke test workflow (C4)`): both `test` and `docker` jobs passed on GitHub Actions ([PR #105](https://github.com/Computational-Thinking-Project/assistant_core_lab/pull/105), [CI run #47244898515](https://github.com/Computational-Thinking-Project/assistant_core_lab/actions/runs/47244898515)). |
| image tags used for this release (e.g. 0.9) | `study-assistant-api:0.9`, `study-assistant-ui:0.9` (release tag: `v0.9-deploy`). |
| where the secrets live (not in the repo!) | Local runtime secrets stay in `.env` on the host machine (excluded by `.gitignore` and `.dockerignore`, injected at runtime via `env_file: .env`); CI secrets (if real LLM checks are enabled) live in GitHub Actions Secrets (`Settings -> Secrets and variables -> Actions`). |
| (if deployed) public / staging URL | `N/A (scope C1–H2, no staging deployment bonus)` |
