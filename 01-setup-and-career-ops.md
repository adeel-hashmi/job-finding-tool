# Phase 0–3: Setup, Configuration & Trial

> **Status:** Plan only — verify the Career-Ops repository before installing.

## Phase 0: Verify (30 min)
1. Read the Career-Ops README on GitHub (`career-ops-hq/career-ops`). Check:
   - Last commit date and open issues
   - License
   - Official Antigravity support
2. Confirm prerequisites in your terminal:
   ```powershell
   node -v   # Must be 22.13 or newer
   git --version
   ```
3. Decide what personal data you are comfortable sending to the AI. Leave out your phone number, home address, and ID numbers.

## Phase 1: Install (1 hr)
1. Create a **separate** working folder (not inside `career-master-record`), e.g.:
   `C:\Users\Adeel\Documents\GitHub\career-ops-workspace`
2. Initialize Career-Ops inside that folder:
   ```powershell
   npx @santifer/career-ops init
   ```
   *(If `npx` fails, clone the repo and run `npm install`.)*
3. Run the diagnostic check and fix anything it reports:
   ```powershell
   npm run doctor
   ```
4. Open `career-ops-workspace` in Antigravity.

## Phase 2: Configure (1–2 hrs)
1. **`cv.md`:** Write your master CV from your verified career record. Include only facts you can back up.
2. **`profile.yml`:** Set target roles, locations (e.g. Islamabad, Rawalpindi, Remote), salary floor, and deal-breakers.
3. **`portals.yml`:** Add 10–20 target companies (from [02-job-sources-and-monitoring.md](02-job-sources-and-monitoring.md)) and 2–3 job boards.
4. **Simplify:** Install the browser extension and fill in your profile for one-click form autofill.
5. **Reactive Resume:** Optional free web tool if you want cleaner PDF layouts.

## Phase 3: Trial Run (1 day)
1. Score 5 real job links:
   ```text
   /career-ops <job-url>
   ```
2. Check whether the 1.0–5.0 scores and gap analyses match your own judgement.
3. Generate one tailored CV:
   ```text
   /career-ops apply <job-url>
   ```
   Compare it line-by-line against `cv.md` and **remove any invented claims**.
4. Note how much Antigravity quota this used. Scale up only if the quota usage is acceptable.
