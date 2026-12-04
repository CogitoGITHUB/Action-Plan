# Video Production

## Purpose

This directory defines SUBNET's video production system.

Video production is organized around two primary production formats:

1. Long-form video.
2. Live video.

Short-form videos are not an independent production category. They are derived exclusively from existing long-form videos and are managed inside the long-form production system.

## Production Architecture

### 1. Long-Form

`1.LONG-FORM/`

Owns original recorded and produced video publications, including their concepts, research, scripts, recording, editing, post-production and approved masters.

It also owns the production and management of short-form derivatives extracted from its approved long-form videos.

### 2. Live

`2.LIVE/`

Owns real-time video production, including streaming, broadcasts, live discussions, demonstrations and interactive sessions.

## Shared Video Documentation

- `video-production-system.md` — Defines the shared architecture and responsibilities of video production.
- `video-production-workflow.md` — Defines the common video production lifecycle.
- `video-visual-language.md` — Defines shared visual principles for framing, composition, camera movement and continuity.
- `video-editing-and-post-production.md` — Defines the shared editing and post-production discipline.
- `video-sound-and-audio-integration.md` — Defines how sound is recorded, edited and integrated into video.
- `video-graphics-and-motion.md` — Defines titles, overlays, motion graphics and other graphic elements.
- `video-review-and-delivery.md` — Defines video-specific review and preparation before delivery or publication.

## Non-Negotiable Short-Form Rule

Every short-form video must originate from an existing long-form video.

Short-form content must never be independently conceived, scripted, recorded or produced as a standalone publication.

A short-form output must:

- Have an identifiable long-form source.
- Be extracted from that source.
- Preserve the meaning and relevant context of the source.
- Be adapted for its intended destination.
- Remain traceable to its source publication.

Short-form production is therefore a derivative workflow inside `1.LONG-FORM/`, not a parallel production category.

## Relationship with Other Production Categories

- Stories owns narrative development and structure.
- Text content owns standalone written publications.
- Static visuals owns independent still-image compositions.
- Audio owns audio-first production.
- Presentations and documents owns structured presentations and formal documents.

Video owns moving-image production and its associated workflows.

## Shared Production Standards

Video production uses the shared infrastructure in `../11.PRODUCTION-STANDARDS/`, including workflow, brand consistency, asset management, templates, technical specifications, quality control, delivery and preservation.

## Instructions for AI Assistants

1. Read this README before working on video production.
2. Read `video-production-system.md` before proposing structural changes.
3. Read the relevant production-category README before working on long-form or live video.
4. Never create an independent short-form production category.
5. Never propose standalone short-form concepts or recording workflows.
6. Require an identifiable long-form source for every short-form derivative.
7. Preserve the relationship between source videos and their derivatives.
8. Keep shared requirements in the shared video documentation or production standards.
9. Update this index when the architecture or documentation changes.
