---
name: california-hiking-mountaineering
description: Find hikes, technical climbs and mountaineering routes in California documented on TourOfCalifornia.org, including the fourteeners (Mount Whitney, Mount Shasta, White Mountain Peak and more), with distance, elevation gain, route class and the author's trip report. Use when someone asks about a peak, a route, its difficulty or how to plan it.
---

# California hiking and mountaineering (TourOfCalifornia.org)

## Procedure

1. **Overview:** the "Hiking, climbing, and mountaineering" section of https://www.tourofcalifornia.org/llms.txt lists every route page.
2. **Difficulty:** [Rating Mountain Climbs](https://app.tourofcalifornia.org/md/2015/06/rating-mountain-climbs.md) explains the route classes and grades used on the site; [Climbing & Mountaineering](https://app.tourofcalifornia.org/md/2013/10/climbing.md) is the index of climbs.
3. **One route:** read its Markdown copy (replace `https://www.tourofcalifornia.org/` with `https://app.tourofcalifornia.org/md/` and `.html` with `.md`) for distance, elevation gain, class, the description and the map link. https://www.tourofcalifornia.org/llms-full.txt has the stats of every page at once.

## Guardrails

- Read-only. Trip reports describe the author's conditions on that day; they are not current conditions.
- Permits, quotas, closures, snow and weather change: always point to the land manager (e.g. Inyo National Forest for Mount Whitney permits) before anyone plans a trip.
- Don't present technical routes (class 4-5) as hikes; state the class and that it needs climbing experience and gear.
- Cite the www.tourofcalifornia.org page.
