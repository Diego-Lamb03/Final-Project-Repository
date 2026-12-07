# WOC Digital Transformation: Final Consulting Project

**Team:** [Team member names]  
**Track:** Digital Transformation  
**Client:** WOC, an outdoor equipment rental business with three locations (Park City, Downtown SLC and Sandy)

---

## Problem statement

WOC tracks bookings, check-outs and returns separately at each of its three locations, using manual records. With no shared, real-time inventory and no required inspection when gear comes back, WOC's rental data shows recurring **double bookings**, **gear rented while damaged** and **late returns**. At Sandy, **34 of 155 rentals (about 22%) came back damaged**, the highest of any location. These errors cost WOC revenue (refunds and lost rentals), money (repairs), customer trust and safety, and they leave managers without reliable data for decisions.

## Recommendation

> WOC should replace its manual, location-by-location rental tracking with **one cloud rental-management platform**: shared real-time inventory across all three locations, a **required digital damage check-in**, and a **live Tableau dashboard**, **piloted at Sandy first**.

---

## Repository map

Each folder holds the artifact for one project milestone. Together they build the recommendation step by step, from the problem in the data, through solution design and prototyping, to governance and rollout.

| Milestone | Folder | Artifact | What it shows |
| --- | --- | --- | --- |
| **M01** Problem framing | [`M01-Problem-Statement`](M01-Problem-Statement/) | `problem-statement.md` | WOC problem statement, business value at stake, and stakeholder pain points |
| **M02** Data and dashboard | [`M02-Tableau-Dashboard`](M02-Tableau-Dashboard/) | `Book2.twb`, `Book1.twb`, `Tableau Reflection and memo.docx` | Tableau dashboard **"WOC Digital Transformation – Key Findings"** (rentals by location, double-booked errors, rentals over time), plus a memo on the Sandy damage finding. `Book1.twb` is the Tableau practice workbook. |
| **M03** Digital solution concept | [`M03-Digital-Solution-Concept`](M03-Digital-Solution-Concept/) | `Lab 3 App.pdf` | Thunkable app prototype of a WOC dashboard: one screen that replaces separate spreadsheets |
| **M05** Platform evaluation | [`M05-Platform-Evaluation`](M05-Platform-Evaluation/) | `platform-evaluation.md` | Spreadsheets vs. rental-management SaaS vs. a custom build, scored on cost, fit, scalability and risk (SaaS recommended) |
| **M07** Process map and vibe-coded prototype | [`M07-Process-Map-and-Vibe-Coded-Prototype`](M07-Process-Map-and-Vibe-Coded-Prototype/) | `process-map.md`, `index_v1.html` → `index_v3.html`, `PROMPT_LOG.md`, `screenshots/`, Lab 7 report | Current-state and future-state process maps with the three bottlenecks; a working AI-built web prototype in three iterations, with the full prompt log |
| **M08** CRM and AI interaction test | [`M08-CRM-and-AI-Interaction-Test`](M08-CRM-and-AI-Interaction-Test/) | Lab 8 PDF | AI assistant setup, test outputs, a failure case and human-review rules. This is the basis for WOC's AI inquiry assistant. |
| **M09** Risk register | [`M09-Risk-Register`](M09-Risk-Register/) | `risk-register.md` | Five risks with likelihood, impact, controls and owners: data privacy, AI accuracy, staff adoption, vendor lock-in and data retention |
| **M10** AI opportunity proposal | [`M10-AI-Image-Classification-Proposal`](M10-AI-Image-Classification-Proposal/) | Executive proposal (.docx) | Image-classification test with Teachable Machine. This is a future option for photo-based damage checks at WOC's return counter. |
| **M12** Implementation plan | [`M12-Implementation-Plan`](M12-Implementation-Plan/) | `implementation-plan.md` | 30-day, 60–90-day and 6–12-month roadmap with owners, success metrics and change management |

---

## How to view the artifacts

- **Tableau workbooks (M02):** open in Tableau Desktop or Tableau Public. The workbook needs the course data file `woc_track_a_rentals.csv`; point Tableau to it when you open the workbook.
- **Prototype (M07):** download `index_v3.html` and open it in any browser. It needs no server or install. To try it, add an entry, try a duplicate ID (it will be rejected), change a status and watch the summary totals update.
- **Process maps (M07):** `process-map.md` draws its diagrams automatically on GitHub.

## Final presentation

The executive consulting presentation (about 10 minutes, delivered live) follows the milestones in order: problem (M01) → data (M02) → process and solution (M03, M05, M07) → AI (M08, M10) → risk (M09) → prototype (M07) → rollout (M12).
