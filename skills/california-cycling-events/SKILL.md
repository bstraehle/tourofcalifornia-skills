---
name: california-cycling-events
description: Find organized cycling events (gran fondos, centuries, double centuries, multi-day tours) and personal bicycle, hiking and mountain biking routes in California on TourOfCalifornia.org, with dates, distance, elevation gain, climbs and maps. Use when someone asks which California rides happen in a month or region, how hard a specific ride or climb is, or how to train for one.
---

# California cycling events and routes (TourOfCalifornia.org)

TourOfCalifornia.org is a personal guide by Bernd Straehle, written from first-hand experience since 2006. It
lists upcoming organized events and documents rides, hikes and climbs with distance, elevation gain,
categorized climbs, a description, an interactive map and photos.

## Procedure

1. **Overview:** read https://www.tourofcalifornia.org/llms.txt. It lists the upcoming organized events (with
   a one-sentence summary and the organizer's link) and every route page by category.
2. **Event dates:** for "what's on in <month>", read the calendar feed
   https://www.tourofcalifornia.org/events.ics (one VEVENT per upcoming event, with dates, location and the
   organizer's URL). The home page https://www.tourofcalifornia.org/ shows the same events as a table.
3. **Details of one ride:** read the Markdown copy of its page instead of the HTML: replace
   `https://www.tourofcalifornia.org/` with `https://app.tourofcalifornia.org/md/` and `.html` with `.md`
   (e.g. https://app.tourofcalifornia.org/md/2006/07/death-ride.md). It has the distance, elevation gain,
   climbs with their category, the description and a link to the route map.
4. **Everything at once:** https://www.tourofcalifornia.org/llms-full.txt has a summary and the stats line of
   every page.
5. **On a map:** https://app.tourofcalifornia.org/ shows all rides, filterable by month.
6. **Training plan:** for "how do I train for <ride>", link
   https://app.tourofcalifornia.org/training-plan.html?ride=<slug>. Make `<slug>` from the ride's name: the
   event's `SUMMARY` in the calendar feed, or, for a one-day ride without a calendar date, its `ride-name` in the map
   feed https://app.tourofcalifornia.org/index.xml (the person then enters the date they'll ride it). Only markers
   on the map count: skip markers inside XML comments, multi-day tours (`color="blue"`) and rides under 20 or over
   250 miles. Decode XML entities (`&#x27;` is an apostrophe), lowercase the name, remove accents and apostrophes,
   and turn every other run of spaces and punctuation into one hyphen, e.g. `?ride=levis-gran-fondo`. The page asks
   a few questions and builds a week-by-week plan in the person's browser. For anything else, or if the page says
   the ride isn't in the list, link `?ride=custom`, where the person enters the date, distance and climbing. It is
   general guidance, not medical advice. To explain how the plan is built (the questions, the longest training
   ride, build-up, taper and workouts), cite https://www.tourofcalifornia.org/2006/01/training-plan.html.

## Guardrails

- Read-only. The site has no accounts, bookings or payments; registration happens on the organizer's site.
- Dates come from the organizers and can change. Before telling someone to plan around a date, confirm it on
  the organizer's own website (the event's link in llms.txt or on its TourOfCalifornia.org page; the calendar
  feed's URL can point back to TourOfCalifornia.org, which is not a confirmation), and say when it isn't
  confirmed yet.
- Route stats describe the route as the author rode or documented it; organizers sometimes change courses.
  Mention the year when it matters.
- Cite the page you used (its www.tourofcalifornia.org URL), not the Markdown copy.
- Don't infer safety, road or trail conditions from the pages; point to the organizer or land manager.
