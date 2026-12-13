# TourOfCalifornia.org agent skills

Agent skills for [TourOfCalifornia.org](https://www.tourofcalifornia.org/), a guide to organized cycling events and bicycle, hiking and mountain biking routes in California by Bernd Straehle.

| Skill | Use it when |
|---|---|
| [california-cycling-events](skills/california-cycling-events/SKILL.md) | Someone asks which California rides (gran fondos, centuries, double centuries) happen in a month or region, or how hard a ride or climb is |

Install: `npx skills add bstraehle/tourofcalifornia-skills`

The skills are read-only: they read the site's public `llms.txt`, calendar feed and Markdown copies of its pages. The site also publishes the skill at https://www.tourofcalifornia.org/.well-known/agent-skills/index.json.
