# Andaman Trip Planner

This is the planner we used for our Andaman trip. It covers the route and daily maps, the budget, bookings and preparation, and a document wallet for trip confirmations.

[Open the live Andaman trip planner](https://siddhartha42.github.io/andaman-dec-2026/) · [Copy the prompt](#trip-planning-prompt)

## Trip-planning prompt

Copy the block into ChatGPT or another planning assistant. Replace the bracketed fields with your destination, dates or trip length, group size, budget and preferences. Keep the GitHub link so the assistant can use this planner as a reference.

```text
Help me plan a trip and build a trip planner I can use while travelling.

Use this GitHub repo as a reference for the planner’s structure:
https://github.com/siddhartha42/andaman-dec-2026
The example brings daily plans, maps, costs, booking decisions, trip prep and a document wallet into one place. Use it as a reference for the structure. Use the inputs below for my destination, dates and costs.

MY TRIP
- Starting city and destination(s): [origin, destination or shortlist, and where I need to end]
- Dates and duration: [dates or flexible travel window, number of days and nights, known arrival and departure times]
- Travellers: [number of adults and children, relevant ages, and any subgroup plans]
- Budget: [amount, currency, whole-group or per-person cap, what it includes, and any amounts already paid]
- Priorities and pace: [must-dos, interests, trip purpose, relaxed or busy, and things to skip]
- Stays and transport: [comfort level, rooms or beds needed, transport preferences, luggage, and anything already booked]
- Specifics: [diet, accessibility needs, time limits, activity restrictions, and other preferences]

Ask only questions that would materially change the route, dates or budget. State the assumptions you use for the remaining inputs. Build the plan around fixed bookings and hard constraints. If the budget or timing makes something infeasible, show the gap and give a feasible alternative with its trade-off.

BUILD THE TRIP PLANNER
1. Route and dates. Show the day-by-day route, overnight bases and number of nights. Include a simple trip-at-a-glance summary.
2. Daily plan. Give realistic local-time windows, opening and last-entry times where relevant, transfer durations, meal or rest breaks and check-in and check-out. Allow time for queues, boarding, traffic and delays. Check for overlaps and tight connections. Link the relevant station, terminal, entrance, meeting point and other key stops in Google Maps or another accessible map. Add an alternative for any activity that depends on weather, season or access.
3. Budget. Use my currency and show the estimated group total, per-person cost and remaining spend. Break costs down by transport, stays, meals, activities, fees and contingency as relevant. Show which costs are shared and who participates in optional activities. Account for deposits, refunds, taxes and currency conversion where applicable. Use ranges when quotes vary, label excluded costs, and avoid counting amounts already paid twice.
4. Booking and preparation. Put the time-sensitive bookings first. Include official or operator links, booking windows, deadlines, fare or cancellation terms, permits and eligibility details where relevant. Say what can wait and identify which amounts or arrangements still need checking. Finish with a short trip-specific preparation and packing checklist.
5. Document wallet. Include a checklist or wallet layout for transport tickets, stays, permits and activity confirmations. Use sample documents or placeholders in the public version. Keep real documents, booking references and traveller details in a private, access-controlled copy.
6. Sources and output. When browsing is available, verify time-sensitive details against official or operator sources and include links and the date checked. Label estimates and anything you could not verify. Produce the trip planner as a mobile-friendly static HTML page with sections readers can jump to. If you can create files, provide a working index.html and any assets it needs. Keep booking references, traveller contact details and payment information out of the shareable planner.
```
