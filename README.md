# Permit Automation Tool — Research

Foundation repair permit automation feasibility across the DFW, Austin, and Killeen-Temple MSAs.

## Scope

- **Permit type:** Foundation repair (residential; commercial where applicable)
- **Automation goals (in order):** submission > status polling > inspection scheduling
- **Assumption:** contractor has active logins + registrations in every city studied
- **Cities studied:** 30 (top 10 by population in each of 3 MSAs; Waco MSA excluded)

## Headline finding

**30 cities → 9 platforms.** Automation effort is platform-driven, not city-driven. The three biggest platform clusters cover 20 of 30 cities (67%), meaning roughly three well-built RPA modules handle two-thirds of the target footprint.

## Platform cluster roll-up

| Platform | Cities | Automation tier |
|---|---|---|
| **MyGovernmentOnline (MGO Connect)** | Irving, Georgetown, Cedar Park, San Marcos, Buda, Killeen, Temple, Copperas Cove, Harker Heights, Belton, Lampasas | A (one module covers 11) |
| **Tyler EnerGov (CSS)** | McKinney, Grand Prairie, Mesquite, Leander, Kyle | A (one module covers 5) |
| **Accela Civic Platform** | Dallas, Fort Worth, Austin, Arlington | A–B (Arlington has interview-wizard layer) |
| **eTRAKiT / CRW TRAKiT** | Plano, Frisco | B (legacy ASP.NET, ViewState/CSRF) |
| **Cityworks PLL (Trimble)** | Round Rock | B (newer; less documented) |
| **GovWell** | Hutto | B (modern stack; low volume) |
| **CentralSquare TRAKiT Public Access** | Pflugerville | C (legacy WebForms + captcha) |
| **Municipal Online Services (Tyler/MuniciPAY)** | Nolanville | C (low volume justifies limited investment) |
| **Custom / Unknown** | Garland | C (investigate before committing) |
| **Offline (PDF only)** | Gatesville, Morgan's Point Resort, Troy | C (not automatable beyond email) |

## Automation tier definitions

- **Tier A** — Clean portal with consistent DOM, stable URL patterns, foundation repair as a named permit type, online inspection scheduling and status polling. Build RPA here first.
- **Tier B** — Automatable but with friction: legacy stateful forms, non-standard wizards, captchas, recent platform migrations, or unclear vendor. Build after Tier A proves out.
- **Tier C** — Don't build dedicated automation. Either the portal is offline, the volume is too low to justify per-city work, or the system is custom/unknown and needs recon first.

## Recommended build order

**Phase 1 — "MGO module" (11 cities, ~37% of footprint)**
Single Playwright module hitting `mgoconnect.org`. Jurisdiction selector handles per-city differences. Covers Irving + 4 Austin-area + 6 Killeen-Temple cities.

**Phase 2 — "Tyler EnerGov CSS module" (5 cities)**
Same stack across McKinney, Grand Prairie, Mesquite, Leander, Kyle. URL pattern is uniform (`*-energovpub.tylerhost.net/Apps/SelfService` or `*/EnerGov_Prod/SelfService`). One module, 5 cities. Note: Mesquite requires a "Professional License" enumeration step before permit submission.

**Phase 3 — "Accela module" (3 cities, plus 1 in B)**
Dallas, Fort Worth, Austin are vanilla `aca-prod.accela.com`-style portals. Arlington uses the same backend but routes contractors through an interview wizard (`sfjsp`) — defer Arlington to Phase 4. Austin adds a CityBase payment redirect with up to 90-minute settlement delay — design around async payment confirmation.

**Phase 4 — "Legacy eTRAKiT module" (Plano, Frisco) + Arlington wizard**
Shared ASP.NET patterns. Must handle ViewState/__EVENTVALIDATION/CSRF tokens. Frisco requires R-number validity check before submission. Plan for brittleness.

**Phase 5 — One-offs (prioritize by user volume):**
- Round Rock (Cityworks)
- Hutto (GovWell) — modern, probably easy once spec'd
- Pflugerville (legacy TRAKiT Public Access) — hardest
- Nolanville (MOS)
- Garland — start with logged-in recon to identify the custom platform before scoping

**Deprioritized (offline or negligible volume):** Gatesville, Morgan's Point Resort, Troy. Best "automation" is an email template + inbox parser if volume ever warrants it.

## Cross-cutting foundation-repair mechanics

Across almost every city studied:

1. **No Texas-level foundation repair license exists** (HB 613 failed). Cities treat foundation contractors as general contractors. Your existing GC/contractor registration per city is the authorization artifact.
2. **Sealed PE engineer's letter/plans** are almost universally required as an upload. The automation layer needs a document-attachment step, not just form fields. Build a per-job document packet assembler.
3. **Plumbing test as a linked sub-permit.** If foundation movement disturbs drain lines, a Texas RMP must pull a **separate plumbing permit** and perform a hydrostatic/static test. Explicitly confirmed in Fort Worth, Plano, Frisco, Grand Prairie, Round Rock, Buda, Temple. Likely required but less explicitly documented elsewhere. **Schema implication:** model foundation permits as parents with optional linked plumbing sub-permits, each with its own lifecycle.
4. **Contractor registration is a prerequisite for permit submission** in every city. Automation must validate registration status (R-number / license / renewal date) before attempting a submission — otherwise you waste filing attempts. Build a nightly registration-status check per city.
5. **Post-repair engineer's certification letter** is required for final inspection in several cities (Round Rock, Plano, Georgetown). The automation needs a second document-upload pass between rough and final inspections.

## Open questions / known gaps

- **Garland** — custom portal; no public vendor fingerprint. Needs a logged-in walkthrough before any code is written.
- **Foundation-specific contractor registration (Yes/No column)** — research distinguishes general GC registration (universal) from a *dedicated* "foundation contractor" class (only Kyle names it explicitly). If any city is later found to have a foundation-specific registration, it slots in as a pre-check step.
- **Plumbing-test-separate column** — marked "Likely Yes" or "Unknown" for several cities where documentation didn't confirm. Easy to resolve by pulling one permit in each unknown city and observing the workflow.
- **Permit-type dropdown contents** — Most portals hide the full permit-type list behind login. Research relied on URL fingerprinting + city documentation. Once logged in, the first task per city is: screenshot the permit-type list to confirm "Foundation Repair" (or equivalent) is selectable.

## Files

- `data/cities.csv` — full fingerprint table (30 rows × 14 columns)
- `README.md` — this document

## Next steps

1. **Validate the CSV against user's actual permit history** — which of these 30 cities does the contractor actually file in, and at what volume? Cities with zero filings in the last 12 months should drop out of the roadmap regardless of tier.
2. **Logged-in recon for Garland** — 30 minutes inside the portal to identify the vendor and confirm foundation repair is a submittable type online.
3. **Pick Phase 1 city as pilot** — recommend starting with a mid-volume MGO city (e.g., Temple or Georgetown) rather than Killeen. Reason: MGO module built against a mid-volume city gets the kinks out before running against the highest-volume jurisdiction, and the same code then ships to 10 other cities.
4. **Build a per-city test-fixture set** — one real permit application for each Tier A city under the contractor's login, kept fresh, used as regression fixtures when the portal changes.
