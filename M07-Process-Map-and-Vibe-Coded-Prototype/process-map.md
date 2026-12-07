# Milestone 7: WOC Process Map (Current State and Future State)

## Current state: three bottlenecks

```mermaid
flowchart LR
    A[1. Customer calls or walks in] --> B["2. Staff check their own store's spreadsheet<br/>⚠ Bottleneck A"]
    B --> C[3. Gear checked out; sheet updated by hand]
    C --> D[4. Gear returned to the counter]
    D --> E["5. Quick look, if anyone has time<br/>⚠ Bottleneck B"]
    E --> F["6. Records updated later, if at all<br/>⚠ Bottleneck C"]
```

| Bottleneck | Information gap | Error it causes |
| --- | --- | --- |
| **A: No shared inventory** | Each location sees only its own spreadsheet | Double bookings |
| **B: No required inspection** | Damage isn't logged at return | Gear rented while damaged (34 of 155 Sandy rentals returned damaged) |
| **C: Late, inconsistent data** | Records are updated after the fact | Managers can't see trends until after the problem shows up |

## Future state: one platform closes each bottleneck

```mermaid
flowchart LR
    A[1. Customer books online or at the counter] --> B["2. Live inventory for all three stores<br/>✔ Fixes A"]
    B --> C[3. Check-out by barcode scan]
    C --> D[4. Gear returned and scanned in]
    D --> E["5. Required photo inspection; damaged gear locked<br/>✔ Fixes B"]
    E --> F["6. Tableau dashboard updates on its own<br/>✔ Fixes C"]
```

| Fix | What changes |
| --- | --- |
| **A** | An item booked at any location is unavailable everywhere |
| **B** | An item can't be re-rented until it passes inspection; damage fees are applied by policy |
| **C** | Managers see damage, overdue and booking trends the same day |

## Related artifacts in this folder

The vibe-coded prototype (`index_v1.html` → `index_v3.html`) and [`PROMPT_LOG.md`](PROMPT_LOG.md) show how we would build WOC's rental intake, tracker and dashboard pages. The prototype was built for another client (Northstar Finance), and a WOC version would use the same features: a double-booking check, editable rental status, and a live count of items out, damaged and overdue.
