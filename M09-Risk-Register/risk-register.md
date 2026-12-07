# Milestone 9: Risk Register

**Scope:** the proposed cloud rental-management platform, the required digital inspection, and the AI inquiry assistant.

| # | Risk (business terms) | Likelihood | Impact | Control sized for WOC | Owner |
| --- | --- | --- | --- | --- | --- |
| 1 | Customer names, phone numbers and payment details exposed through shared or stolen logins | Medium | High | One login per employee with two-step sign-in; role-based access, so staff see only what they need; card payments handled only by the vendor's certified (PCI-compliant) processor; no card numbers in spreadsheets | GM |
| 2 | AI assistant gives a wrong answer about fees, availability or safety | Medium | Medium | Assistant answers only from the approved policy sheet and live inventory; escalation rules send damage disputes, fees, refunds and safety questions to staff; staff approve every fee or refund message; 20 conversations reviewed weekly | Operations lead |
| 3 | Staff skip the inspection, so bad data and damaged gear slip through | High | Medium | Inspection is a required step before an item can be re-rented; staff training; weekly manager review of the dashboard | Location managers |
| 4 | Vendor outage or lock-in | Low | High | Monthly data export to WOC-owned storage; paper fallback checklist at each counter; contract terms checked for data ownership | Owner |
| 5 | Customer data kept longer than needed | Medium | Low | Retention rule: delete or anonymize inactive customer records after a set period; check the vendor's privacy terms | GM |

**Rating scale:** Likelihood and Impact are rated Low, Medium or High. Risks are reviewed every quarter (see the Milestone 12 implementation plan).
