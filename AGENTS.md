# AGENTS.md

This repo holds agent skills for TourOfCalifornia.org; each skill is `skills/<name>/SKILL.md` (Agent Skills format: YAML front matter with `name` and `description`, then the procedure and guardrails).

- Keep skills read-only: the site has no accounts, bookings or payments.
- The source of truth for the site's data is https://www.tourofcalifornia.org/llms.txt, https://www.tourofcalifornia.org/events.ics and the Markdown copies under https://app.tourofcalifornia.org/md/.
- The same SKILL.md is published at https://app.tourofcalifornia.org/.well-known/agent-skills/california-cycling-events/SKILL.md with a SHA-256 digest in the site's index.json; when you change it here, update that copy and its digest too.
