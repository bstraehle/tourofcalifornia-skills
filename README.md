# TourOfCalifornia.org agent skills

Agent skills for [TourOfCalifornia.org](https://www.tourofcalifornia.org/), a guide to organized cycling events and road cycling, mountain biking, hiking, and climbing routes in California by Bernd Straehle.

| Skill | Use it when |
|---|---|
| [california-cycling-events](skills/california-cycling-events/SKILL.md) | Someone asks which California rides (gran fondos, centuries, double centuries) happen in a month or region, how hard a ride or climb is, or how to train for one |
| [california-bike-climbs](skills/california-bike-climbs/SKILL.md) | Someone asks for the hardest climbs in a region, how a climb is rated, or which rides include it |
| [california-hiking-mountaineering](skills/california-hiking-mountaineering/SKILL.md) | Someone asks about a California peak or route (fourteeners, technical climbs, hikes) and its difficulty |

Install: `npx skills add bstraehle/tourofcalifornia-skills`

The skills are read-only: they read the site's public `llms.txt`, calendar feed and Markdown copies of its pages. The site also publishes the skill at https://www.tourofcalifornia.org/.well-known/agent-skills/index.json.
