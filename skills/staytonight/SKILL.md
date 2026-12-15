---
name: staytonight
description: Compare hotels and real costs with StayTonight's tools (find stays, quote night, loyalty break-even, build booking request, stay reminders, trip plan). Use when someone asks for help with any of these.
---

# StayTonight

The plugin connects the `staytonight` MCP server. Pick the tool that matches the question:

- **Find stays** (`find_stays`): Filter and rank a list of hotels that you supply (name, nightly price, rating, travel time, amenities) by max price, min rating and required amenities; scores 50% rating, 30% price, 20% distance and picks the best.
- **Quote night** (`quote_night`): Compute the all-in cost of a hotel stay: nightly rate x nights, plus tax percent (default 12) and flat fees.
- **Loyalty break-even** (`loyalty_break_even`): Compute how many nights per year a paid hotel loyalty membership needs to pay for itself, your yearly gross and net (after fee) savings and a verdict based on net savings.
- **Build booking request** (`build_booking_request`): Draft (never send or book) a booking-request message to a hotel with check-in date, nights, guests and your name.
- **Stay reminders** (`stay_reminders`): Compute reminder timestamps (UTC ISO) a given number of hours before check-in; nothing is scheduled or sent.
- **Trip plan** (`trip_plan`): Pick the most nights a budget can cover from candidate nights you supply (cheapest first), with total spent and leftover.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
