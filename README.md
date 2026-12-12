# Job Finding Tool

A **\$0, no-GPU, AI-assisted job search workflow** designed for job seekers who want a structured, repeatable system to score roles, tailor CVs, monitor local & government job boards, and track applications without paying for subscriptions or running heavy local LLMs.

> **Privacy first:** Never commit personal data (`cv.md`, `profile.yml`, `portals.yml`, `.env`, or personal tracker spreadsheets/CSVs) to a public repository. They are excluded by default in `.gitignore`.

## Why This Workflow?

- **\$0 Budget:** Uses free tiers and open-source tools only.
- **No GPU Required:** Runs on any standard laptop (e.g., Ryzen/Intel ultrabook) by offloading AI tasks to cloud AI (such as Antigravity) instead of local LLMs.
- **Structured & Repeatable:** Separates setup, daily/weekly job monitoring, application tracking, and bi-weekly reviews.

## Tech Stack

| Role | Tool | Cost |
|---|---|---|
| Job scoring, CV tailoring, tracking | Career-Ops (run inside Antigravity) | Free (uses your existing AI subscription/quota) |
| Form autofill | Simplify browser extension | Free tier |
| CV layout & PDF export | Reactive Resume (browser) | Free |
| Gov / autonomous-body daily monitoring | Distill Web Monitor or Visualping | Free tier |
| Backup tracker | Spreadsheet (Google Sheets / LibreOffice / Excel) | Free |

## Quick Start

1. **Clone this repository:**
   ```bash
   git clone https://github.com/<your-username>/job-finding-tool.git
   cd job-finding-tool
   ```
2. **Follow the setup guide:** Open [`01-setup-and-career-ops.md`](01-setup-and-career-ops.md) and walk through Phase 0 (Verify), Phase 1 (Install), Phase 2 (Configure), and Phase 3 (5-job trial).
3. **Add your private files locally** (`cv.md`, `profile.yml`, `portals.yml`). These are already listed in `.gitignore` so they stay on your machine.
4. **Set up job monitoring:** Follow [`02-job-sources-and-monitoring.md`](02-job-sources-and-monitoring.md) to configure alerts and page monitors.
5. **Run the weekly routine:** Use [`03-weekly-routine-and-review.md`](03-weekly-routine-and-review.md) to stay consistent and review your conversion rate every two weeks.

## Customizing for Your City / Country

The example job boards and employers in [`02-job-sources-and-monitoring.md`](02-job-sources-and-monitoring.md) are tailored for **Islamabad/Rawalpindi & Pakistan** (e.g., Rozee.pk, NADRA, NJP, FPSC, PPSC). To adapt this for your own location:

1. **Local Tech & Private-Sector Boards:** Replace the local company list and regional job boards (e.g., Rozee.pk) with the top job boards and target employers in your city/country (such as LinkedIn, Indeed, Glassdoor, Wellfound, or local tech directories).
2. **Government & Public-Sector Portals:** Swap the Pakistan government portals in `portals.yml` / Distill Web Monitor with your country's civil service, federal/state, or public-sector career pages.
3. **Target Roles & Keywords:** Update `profile.yml` with your own target job titles, salary expectations, and location/remote preferences.

## Documents

1. [`01-setup-and-career-ops.md`](01-setup-and-career-ops.md) — Phase 0 (Verify), Phase 1 (Install), Phase 2 (Configure), Phase 3 (5-job trial)
2. [`02-job-sources-and-monitoring.md`](02-job-sources-and-monitoring.md) — Local tech companies, job-board alerts, and government/autonomous-body monitoring
3. [`03-weekly-routine-and-review.md`](03-weekly-routine-and-review.md) — Phase 4 (Weekly routine), Phase 5 (Bi-weekly review), Risks & Mitigations
4. [`04-future-github-cv-portal.md`](04-future-github-cv-portal.md) — Phase 6 (Later project): GitHub commit analyzer, `cv.md` updater, and LinkedIn sync reminders

## License

This project is licensed under the [MIT License](LICENSE).
