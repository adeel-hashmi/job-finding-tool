# Phase 6 (Future): GitHub-to-CV Portal & LinkedIn Sync

> **When to start:** Only after Phase 0–4 are running smoothly. Build this in its own separate repository.

## Goal
Keep your master `cv.md` and LinkedIn profile up to date based on your actual coding work, without manual guesswork.

## Architecture (Free, No GPU)
1. **Pull:** Use the GitHub API or `gh` CLI to fetch your commits and PRs from the last week/month (public repos by default; exclude confidential/private code).
2. **Analyze:** Pass commit messages and PR metadata to Antigravity to draft impact-focused CV bullet points.
3. **Review & Merge:** Output a local `proposed-updates.md` file. You review and approve each bullet before merging it into `cv.md`.
4. **LinkedIn Sync Reminder:**
   - LinkedIn has no free API to auto-edit your profile, and automating it risks account restriction.
   - Instead, schedule a monthly reminder (e.g. via Antigravity `/schedule`) that generates ready-to-paste headline, About, and experience bullets for you to paste manually.
