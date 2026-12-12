# Phase 1.5: Job Sources & Daily Monitoring

## 1. Islamabad & Rawalpindi Tech Companies
Build a one-time target list (30–50 companies) and feed it into Career-Ops:
- **Curated directory:** Check `hamza121star/tech-companies-in-pakistan` on GitHub and filter for Islamabad/Rawalpindi.
- **Tech hubs:** NSTP (NUST H-12), Software Technology Park (STP), Blue Area, F-sectors, G-sectors.
- **Categorize each company's careers page:**
  - **Standard ATS (Greenhouse, Lever, Ashby):** Add directly to `portals.yml` in Career-Ops.
  - **Custom HTML careers page:** Check weekly or paste individual job URLs into `/career-ops <url>`.

## 2. Private Job Boards (Alerts, Not Scrapers)
Avoid scraping LinkedIn or Indeed directly (risk of account/IP blocks and ToS violations). Instead:
- **Rozee.pk:** Set saved searches & email alerts for IT/software roles in Islamabad and Rawalpindi.
- **LinkedIn & Indeed:** Set saved searches & email alerts.
- **Workflow:** Paste promising links from your email alerts into `/career-ops <url>` to score and tailor.

## 3. Pakistan Government & Autonomous Bodies (Daily Monitor)
Government and autonomous-body portals (NADRA, NJP, FPSC, PPSC, NITB, PSEB, PTA, SBP, PAEC, NTS/OTS/PTS) rarely use standard ATS platforms and often post scanned PDFs or images. Do **not** build custom scrapers for them.

**Free, zero-code daily setup:**
1. Install **Distill Web Monitor** (free browser extension) or use **Visualping** (free tier).
2. Add your top 10–15 official career pages:
   - `careers.nadra.gov.pk` (NADRA)
   - `njp.gov.pk` (National Job Portal)
   - `fpsc.gov.pk` (FPSC)
   - `ppsc.gop.pk` (PPSC)
   - Plus NITB, PSEB, PTA, SBP, NTS/OTS/PTS as needed.
3. **Backup:** Set Google Alerts / Rozee.pk alerts for `"NADRA" Islamabad` or `"NADRA" IT`.
4. **When an alert fires:** Paste the posting text or PDF into Antigravity to check eligibility (BPS/contract, age limit, domicile, deadline) and log it in a separate **Gov Jobs** tab in your tracker.
