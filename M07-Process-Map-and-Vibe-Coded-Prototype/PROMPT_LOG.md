# Prompt Log: Lab 7 Vibe-Coded Prototype

**Tool:** ChatGPT
**Prototype:** Northstar Finance supplier-invoice workflow website (a fictional company)
**How it ties to WOC:** this is a website we built for another client. We'll build a version for WOC the same way: a rental intake form with a double-booking check, a searchable rental tracker, and a live dashboard of gear that is out, damaged or overdue.

The prototype was built over three prompts. Each one built on the draft before it.

---

## Iteration 1: As-is page → `index_v1.html`

**Prompt**

> Create a responsive single-page finance operations website for a fictional company called Northstar Finance. The process is supplier invoice intake, verification, approval, and payment tracking. Users are employees, finance staff, managers, and accounts payable. The weakness is that invoice details and status can be spread across emails and spreadsheets. Include navigation, a hero section, About the Process, Process Updates, a basic invoice queue, a footer, and realistic fictional content. Provide one complete HTML file as index_v1.html.

**Result:** navigation, a process explanation, current updates and a sample invoice queue. The page shows information but can't change any records. It gives everyone the same picture of the process, but status updates are still manual.

Screenshot: [`screenshots/draft1_screenshot.png`](screenshots/draft1_screenshot.png)

---

## Iteration 2: Improved → `index_v2.html`

**Prompt**

> Improve the previous finance invoice process webpage. Add (1) an invoice intake form with required-field validation and duplicate invoice ID checking, and (2) a searchable invoice tracker with a status filter. Keep the process information, use client-side HTML/CSS/JavaScript in one file, comment the new features, and explain how they improve efficiency and accuracy. Save as index_v2.html.

**Result:** an invoice intake form with required fields and a duplicate-ID check, plus search and a status filter. Intake and record lookup now happen on one page, and new invoices appear in the tracker while the page is open. This means less searching, more consistent requests, and fewer incomplete or duplicate entries.

Screenshot: [`screenshots/draft2_screenshot.png`](screenshots/draft2_screenshot.png)

---

## Iteration 3: Innovative → `index_v3.html`

**Prompt**

> Build on Draft 2 for the Northstar Finance invoice workflow. Add (1) a live dashboard showing visible invoice count, total invoice value, and items needing action, and (2) editable workflow status for each invoice plus a cost-center field on new submissions. Keep search/filtering, required fields, duplicate ID checking, responsive layout, fictional sample data, and one standalone client-side HTML file named index_v3.html. Explain how the features improve visibility, prioritization, and handoffs.

**Result:** a cost-center field, editable workflow status, live queue totals and a count of items that need action, all on top of the Draft 2 features. Invoice entry, status updates, filtering and a simple dashboard now share one page. This gives better visibility, helps staff decide what to do first, and makes handoffs between review, approval and payment clearer.

Screenshot: [`screenshots/draft3_screenshot.png`](screenshots/draft3_screenshot.png)

---

## Review notes

- We reviewed the generated code ourselves and checked that each feature fixed a real process problem, not just how the page looked.
- Limitations: data is stored only while the page is open, the sample data is fictional, and the page isn't connected to a real accounting system.
- **To demo:** open `index_v3.html` in a browser. Add an invoice, try a duplicate ID to show it's rejected, change a status, and watch the summary totals update.

**Source:** Lab 7 report ([`Lab 7 - Diego Lamb.pdf`](Lab%207%20-%20Diego%20Lamb.pdf)), section 5, "ChatGPT Conversation Evidence."
