# Aesthetic Video Workflow

An open, agent-friendly workflow for AI video generation that treats
aesthetics as a live control loop instead of a fixed style template.

Most AI-video prompt guides freeze one look into a template. This project
does the opposite: every production sets its own visual anchor, passes a
five-point quality floor, and records the maintainer's taste judgments so
the next production starts smarter.

## What's inside

- `docs/aesthetic-live-workflow.md` — the three-gate aesthetic loop:
  per-project visual anchor card, five baseline vetoes (proportion,
  silhouette, hierarchy, light, color), pairwise candidate elimination,
  and a layered taste profile (hard allergies / learned preferences /
  per-project deviations).
- `docs/cinematic-language.md` — shot language reference: feeling first,
  then camera position, one primary camera move per shot with start /
  direction / speed / stop point, light and composition, effect rise and
  fall, and an empty-words rejection checklist.
- `docs/camera-lighting-shot-table.md` — camera, lighting and per-shot
  stage tables used during production and review.
- `docs/video-style-choice.md` — the pre-production selection gate:
  style, characters, background, platform, duration/aspect, prompt
  language and reference mounts are confirmed before generation starts,
  so credits are never burned on an unapproved direction.

## Why

AI video models are strong at rendering and weak at taste. A fixed
template makes every output look the same; no process makes quality a
coin flip. This workflow keeps the floor high with vetoes, raises the
ceiling with pairwise selection, and lets a human maintainer's recorded
judgments compound across projects.

## Status

Actively maintained and used in real productions (short-form AI fight
scenes, tokusatsu-style clips, music-video segments). Issues and pull
requests welcome.

## License

MIT
