# Milestone 1: WOC Problem Statement and Stakeholder Analysis

**Track:** Digital Transformation

## Problem statement

WOC runs its outdoor equipment rental business across three locations (Park City, Downtown SLC and Sandy), but each location tracks bookings, check-outs and returns in its own manual records. Nobody has a shared, real-time view of inventory, and no required inspection happens before gear is rented out again. As a result, WOC's rental data records three recurring errors:

1. **Double bookings:** the same item is promised to two customers.
2. **Rented while damaged:** damaged gear goes back on the shelf and out to the next customer.
3. **Late returns:** overdue gear blocks the next booking.

**Evidence from the WOC dataset (`woc_track_a_rentals.csv`):** 34 of 155 rentals at the Sandy location came back damaged (about 22%), the highest damage count of the three locations. Double-booking errors appear across equipment categories, which points to a system problem rather than one location's mistake.

## Why it matters

| Value at stake | How the problem affects WOC |
| --- | --- |
| Revenue | Double bookings lead to refunds, lost rentals and lost repeat customers |
| Cost | Repairs and replacements for damaged gear; staff time spent checking spreadsheets and phoning other stores |
| Customer experience | Booked gear isn't available, or is handed over damaged |
| Risk | Renting out damaged gear creates safety and liability exposure |
| Efficiency | Data is entered late or inconsistently, so managers can't act on trends |

## Stakeholders and pain points

| Stakeholder | Pain point today |
| --- | --- |
| Customers | Booked gear isn't there, or is damaged at pickup |
| Counter staff | Confirm availability by phone and spreadsheet; disputes over who caused damage |
| Location managers | Can't see damage or booking patterns until a problem has already happened |
| Owner and finance | No reliable numbers on lost bookings, refunds or repair spend |

## Recommendation (one sentence)

WOC should replace its manual, location-by-location rental tracking with one cloud rental-management platform: shared real-time inventory across Park City, Downtown SLC and Sandy, a required digital damage check-in, and a live Tableau dashboard, piloted at Sandy first.
