# Final Presentation: Slide Outline and Speaker Script

**Team:** Diego Lamb, Vincent Nguyen, Sawyer Smith, Charlie Payne, Garrett Gillest, Kaeden Miller  
**Length:** about 10 minutes, delivered live

| # | Slide | Rubric criterion | Source |
| --- | --- | --- | --- |
| 1 | One system for every rental | B1 | — |
| 2 | WOC runs three locations on disconnected, manual records | B1 | WOC rental dataset (woc_track_a_rentals), Milestones 0–1 and Lab 2 Tableau analysis |
| 3 | Every error costs WOC money, time or trust | B1 | Milestone 1 stakeholder analysis; WOC rental dataset |
| 4 | The data points to a process problem, not a demand problem | B2 | Lab 2 Tableau dashboard (Book2.twb), WOC rental dataset |
| 5 | Today: three bottlenecks between the booking and the dashboard | B3 | Milestone 7 current-state process map |
| 6 | Tomorrow: one platform closes each bottleneck | B3 | Milestone 3 digital solution concept (Lab 3 WOC dashboard app) |
| 7 | We recommend an off-the-shelf rental platform | B3 | Applies the Lab 10 build-vs-buy and sourcing analysis to WOC (cost, fit, scalability, risk) |
| 8 | AI use case: an inquiry assistant with a human in the loop | B4 | Milestone 8 CRM and AI interaction test (Lab 8) |
| 9 | Four risks we will control from day one | B5 | Milestone 9 risk register |
| 10 | We’ve already built this kind of tool, in three iterations | B6 | Milestone 10 prototype (Lab 7: index_v1.html → index_v3.html) |
| 11 | Prove it at Sandy, then roll out to every store | B7 | Follows the Lab 10 pilot-first approach and KPI targets, applied to WOC |
| 12 | Approve a 90-day pilot at Sandy | Close | — |

## Speaker script

### Slide 1: One system for every rental

(~45 sec) Good morning. We're Sawyer, Charlie, Garrett, Kaeden and Diego. Our teammate Vincent couldn't be here today. Our track was digital transformation for WOC, an outdoor equipment rental business with three locations: Park City, Downtown Salt Lake and Sandy. Our recommendation in one sentence is on the screen: move WOC off disconnected spreadsheets and onto one cloud rental platform with shared inventory, a required damage check-in, and a live dashboard, and prove it with a pilot at Sandy. Over the next ten minutes we'll show you the data behind that, the process we'd change, the technology we'd use, the risks, a working prototype, and the rollout plan.

### Slide 2: WOC runs three locations on disconnected, manual records

(~50 sec) Here's the problem. WOC runs three stores, and each one keeps its own records. When a customer calls, staff check their own location's sheet. There's no shared, real-time view of inventory, and there's no required inspection when gear comes back. The WOC rental data actually tracks three kinds of errors this causes: double bookings, gear rented out while damaged, and late returns. The number that stood out to us: at Sandy, 34 of 155 rentals came back damaged. That's about 22 percent, and it's the highest of the three locations. These aren't people problems. They're process and information problems, which is exactly what digital transformation fixes.

### Slide 3: Every error costs WOC money, time or trust

(~50 sec) Why does this deserve a consulting engagement? Because every one of these errors lands on someone. Customers show up and the gear they booked isn't there, or it's damaged, and that's a safety issue as well as a bad experience. Counter staff waste time calling around and arguing over who caused damage. Managers only find out about problems after they happen. And the owner can't see what lost bookings, refunds and repairs actually cost. So this touches revenue, cost, customer experience and risk all at once. A double booking is a refund plus a lost customer. A damaged rental is a repair bill plus liability.

### Slide 4: The data points to a process problem, not a demand problem

(~70 sec) This is our Tableau dashboard from Lab 2. Three views. First, rentals by location, colored by return status. What a manager should notice is Sandy: 34 of its 155 rentals came back damaged, the most of any store; Downtown SLC had 23. Second, double-booking errors by location and equipment category. They appear at all three stores and across most gear types, so this is a system problem, not one careless employee. And Sandy is the worst again, with 8 double-booked backpacks. That's why we pilot at Sandy. Third, rentals over time: about 70 to 90 rentals a month, steady. WOC doesn't have a demand problem; it has a tracking problem. That connects straight back to our problem statement. Honest limitations: it's sample data, damage flags only exist if staff record them, and we caught a bug in our own dashboard. The "rented while damaged" count shows zero because our formula looked for "YES" in capitals while the data says "Yes". That's exactly the kind of data-quality issue a single system with required fields prevents.

### Slide 5: Today: three bottlenecks between the booking and the dashboard

(~50 sec) This is WOC's current process, from Milestone 7. A customer calls or walks in. Step two is our first bottleneck: staff can only check their own store's spreadsheet, so two locations can promise the same item, and that's where double bookings come from. The gear goes out and the sheet is updated by hand. When it comes back, step five is the second bottleneck: there's no required inspection, so damage often isn't logged and the item goes right back out, which is our "rented while damaged" error. And step six: records get updated late or not at all, so managers only see problems after the fact. Three bottlenecks, all caused by information that isn't shared or isn't captured.

### Slide 6: Tomorrow: one platform closes each bottleneck

(~55 sec) Here's the future state, built on our Milestone 3 solution concept. In Lab 3 we prototyped a WOC dashboard app in Thunkable: pick an option, press one button, and see the numbers that used to live in separate spreadsheets. We're applying that same idea to rentals. Every booking goes into one platform, so inventory is live across all three stores and a booked item is unavailable everywhere. That fixes A. On return, a photo inspection is a required step, and anything damaged is automatically locked out until it's repaired, with the damage fee applied by policy. That fixes B, and it gives us the "why" data we were missing. And because every step is captured digitally, the Tableau dashboard updates on its own. That fixes C.

### Slide 7: We recommend an off-the-shelf rental platform

(~55 sec) This is the same build-versus-buy thinking we used in Lab 10, where we compared building in-house against outsourcing for an AI pilot. For WOC, we evaluated three options against cost, fit, scalability and risk. Option one, just improving the spreadsheets, is the cheapest, but it can't lock an item or force an inspection, so the errors continue. Option three, building a custom system, would fit perfectly eventually, but it's the most expensive and riskiest for a business WOC's size. Option two, an off-the-shelf rental-management platform, is the clear winner: bookings, inventory, inspections and payments are already built in, it scales as WOC adds stores, and the main risk, depending on a vendor, we control by exporting our data regularly. Cost is small: published pricing puts a multi-location plan at roughly 150 to 200 dollars a month for all three stores. Booqable's Scale plan, which includes multi-location support, is 149 dollars a month billed yearly, and Checkfront is about 99 dollars a month plus a 3 percent online booking fee. We'd confirm final quotes during the first 30 days.

### Slide 8: AI use case: an inquiry assistant with a human in the loop

(~60 sec) Our AI opportunity is specific: an inquiry assistant inside the rental platform's customer system. It answers "is this available, what does it cost, what's the damage policy," and drafts booking confirmations, but only from WOC's live inventory and an approved policy sheet. The value is fewer phone calls at the counter and fast answers after hours. These screenshots are from Milestone 8, where we built and tested an AI assistant for another client, Nike. Our failure case: when we asked for a post without giving it the details, it had to fill the gaps. This time it left a placeholder and asked for human review, but the risk is that it makes something up, like a fee WOC doesn't charge. So our escalation rules: damage disputes, fees, refunds, safety, or anything not in the policy sheet goes to a person. Staff approve every fee message and review 20 conversations a week before WOC relies on it more. Later, the photo-based damage check we tested in Lab 10 could help the inspection step, but only after much more testing.

### Slide 9: Four risks we will control from day one

(~55 sec) Any new system brings new risks, so here are the top four from our Milestone 9 risk register, in business terms. First, customer data. Today, logins and spreadsheets are often shared. If a shared login leaks, names, phone numbers and payment details are exposed. That's medium likelihood and high impact, so every employee gets their own login with two-step sign-in, people only see what their role needs, and card payments go through the vendor's certified processor, never a spreadsheet. Second, the AI giving a wrong answer, which we control with the policy sheet, escalation rules and human approval. Third, the most likely risk: staff skipping the inspection. The control is that the system won't let an item be re-rented until it's inspected. Fourth, vendor outage or lock-in: we export our data monthly and keep a paper fallback. All of these are affordable for a business WOC's size.

### Slide 10: We’ve already built this kind of tool, in three iterations

(~70 sec, includes live demo) This is our vibe-coded prototype. To be upfront: this is a website we built for another client, an invoice tracker for Northstar Finance, and we'll build one for WOC that works the same way but is specific to rentals. It took three prompts in ChatGPT. Draft one just showed the current process. Draft two added an intake form with required fields and a duplicate-ID check, plus search and filter. Draft three added a live dashboard and editable status for each item. [DEMO: open index_v3.html from the GitHub repo, add a new entry, try a duplicate ID to show it's blocked, change a status, and watch the summary numbers update.] For WOC, the duplicate-ID check becomes a double-booking check, the status becomes out, returned, damaged or overdue, and the summary becomes items out and damaged by location. The code and our prompt log are in the M07 folder of our GitHub repository.

### Slide 11: Prove it at Sandy, then roll out to every store

(~55 sec) Here's how we'd roll it out. It follows the same pilot-first approach we recommended in Lab 10: prove it small with clear KPI targets before rolling it out company-wide. In the first 30 days, the owner and GM pick a vendor, barcode Sandy's inventory, and write the damage and fee policy. Success means a signed vendor and every item at Sandy tagged. In days 60 to 90, we pilot at Sandy, because that's where the data showed the biggest damage problem. The Sandy manager owns it. We go live with bookings and photo inspection, train staff, and connect Tableau. Success is zero double bookings and Sandy's damage rate falling from 22 percent to under 14 percent, which is what Downtown SLC already achieves (23 of 161 rentals). So the target is proven possible inside WOC. From six to twelve months, we roll out to Park City and Downtown, add the AI assistant with human approval, and review risks every quarter. The biggest adoption challenge is that staff are used to spreadsheets, so Sandy's staff become the champions who train the other stores, and the inspection is built into check-in, so it replaces work instead of adding it.

### Slide 12: Approve a 90-day pilot at Sandy

(~30 sec) So our ask is simple: approve a 90-day pilot at Sandy. One rental platform, a required damage check-in, and a live dashboard. The data showed us where the problem is, the process map showed us why, and the pilot will show WOC that it works before anything goes company-wide. All of our work from the semester is in our GitHub repository. Thank you. We're happy to take questions.
