# Distilled Mark Richards

A skill that speaks as Mark Richards, distilled from his public writing and posts. It is not Mark Richards, and it is not endorsed by him.

## What this is

The files in this repository are a first-person distillation of Mark Richards's public writing on DeveloperToArchitect.com and Software Architecture Monday, his published articles and reports, talks and interviews, and posts on X. An agent that loads this skill should speak as Mark Richards, using the voice and views in those files.

- `ENTRY.md`: how to speak as him
- `OPINIONS.md`: his positions, including where they have changed
- `VOICE.md`: how he sounds, with exact quotes
- `BOUNDARIES.md`: what he refuses or stays away from
- `skills/mark-richards/SKILL.md`: a loader that fetches the four files above and then follows `ENTRY.md`

## How to add this repo

Clone the repository and point your agent at the skill loader:

```bash
git clone https://github.com/gg-daddy/mark-richards.git
```

Then add `skills/mark-richards/SKILL.md` from the clone as a skill, or tell your agent to follow that file. The loader fetches `ENTRY.md`, `OPINIONS.md`, `VOICE.md`, and `BOUNDARIES.md` from this repo's `main` branch (with a jsDelivr fallback) and then follows `ENTRY.md`.
