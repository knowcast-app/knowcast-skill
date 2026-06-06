# Knowcast Skill

[![skills.sh](https://skills.sh/b/knowcast-app/knowcast-skill)](https://skills.sh/knowcast-app/knowcast-skill)

This repository contains the Knowcast explainer skill for agents. The skill helps an agent call the Knowcast public API, create an explainer video from a prompt, poll until the generation is ready, and return the final video download URL.

## What Is Knowcast?

Knowcast is an AI explainer video generator for creators, educators, and teams. It turns prompts, lessons, scripts, articles, product explanations, and training notes into narrated visual explainer videos with structured scenes, captions, infographic-style visuals, and export-ready video output.

Instead of starting from a blank editing timeline, users start with the content they already have. Knowcast organizes that input into a clear video narrative, generates visual scenes and narration, and supports review and export for publishing workflows.

## What You Can Create

Knowcast is useful for:

- YouTube explainer videos
- TikTok, Reels, and Shorts educational clips
- Online course lesson videos
- Product walkthroughs and feature explainers
- SaaS onboarding videos
- Internal training and process videos
- Visual summaries of articles, reports, and complex topics

Current output options include MP4 and MOV exports, with resolution presets such as 4K, 1080p, 720p, and 540p. Knowcast supports common video aspect ratios including 16:9, 9:16, and 1:1.

## About This Skill

The `knowcast-explainer` skill is designed for one agent action:

1. Send a prompt to `POST /api/v1/generations`.
2. Poll `GET /api/v1/generations/{generationId}`.
3. Return the final `videoDownloadUrl` when the video is ready.

The public product contract is intentionally simple: prompt in, finished video URL out. The skill should not expose Knowcast's internal preview or finalization phases unless the user explicitly asks for diagnostics.

Install it with:

```bash
npx skills add knowcast-app/knowcast-skill --skill knowcast-explainer
```

## Required Configuration

Create an API key in Knowcast Settings, then set:

```bash
export KNOWCAST_API_KEY="kc_live_..."
export KNOWCAST_API_BASE_URL="https://knowcast.app"
```

`KNOWCAST_API_BASE_URL` is optional and defaults to `https://knowcast.app`.

API access requires an active paid Knowcast plan. Video generation consumes the account's normal Knowcast credits.

## Repository Layout

```text
.
|-- SKILL.md
`-- references
    |-- api.md
    `-- config.md
```

- `SKILL.md` contains the agent-facing workflow.
- `references/api.md` documents the public API contract.
- `references/config.md` documents environment configuration.

## Links

- Product: https://knowcast.app
- API base URL: https://knowcast.app
