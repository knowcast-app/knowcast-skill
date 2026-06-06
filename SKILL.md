---
name: knowcast-explainer
description: Generate a Knowcast explainer video from a prompt and return the final downloadable video URL. Use when a user wants an explainer video generated through the Knowcast public API in one agent action.
---

# Knowcast Explainer

Use this skill to turn a prompt into a finished Knowcast explainer video. The public product contract is one-stage: prompt in, final video download URL out. Do not expose Knowcast's internal preview/finalize phases to the user.

## Required Configuration

- `KNOWCAST_API_KEY`: a key created in Knowcast Settings -> API.
- `KNOWCAST_API_BASE_URL`: optional. Defaults to `https://knowcast.app`.

## Workflow

1. Create a generation with `POST /api/v1/generations`.
2. Poll `GET /api/v1/generations/{generationId}` until `status` is `ready` or `failed`.
3. Return only the final result URL to the user unless they ask for diagnostics.

Use a stable `Idempotency-Key` per user request so retries do not create duplicate videos.

## Request Shape

```json
{
	"prompt": "Explain how invoice factoring works for a small business owner.",
	"aspectRatio": "16:9",
	"voice": "Rachel",
	"durationMinutes": 2,
	"format": "mp4",
	"resolutionPreset": "1080p"
}
```

## Shell Example

```bash
BASE_URL="${KNOWCAST_API_BASE_URL:-https://knowcast.app}"
IDEMPOTENCY_KEY="$(uuidgen)"

CREATE_RESPONSE="$(
	curl -sS -X POST "$BASE_URL/api/v1/generations" \
		-H "Authorization: Bearer $KNOWCAST_API_KEY" \
		-H "Content-Type: application/json" \
		-H "Idempotency-Key: $IDEMPOTENCY_KEY" \
		-d '{"prompt":"Explain photosynthesis to a high school student.","format":"mp4","resolutionPreset":"1080p"}'
)"

GENERATION_ID="$(printf '%s' "$CREATE_RESPONSE" | jq -r '.generationId')"

while true; do
	STATUS_RESPONSE="$(
		curl -sS "$BASE_URL/api/v1/generations/$GENERATION_ID" \
			-H "Authorization: Bearer $KNOWCAST_API_KEY"
	)"
	STATUS="$(printf '%s' "$STATUS_RESPONSE" | jq -r '.status')"
	if [ "$STATUS" = "ready" ]; then
		printf '%s\n' "$STATUS_RESPONSE" | jq -r '.result.videoDownloadUrl'
		break
	fi
	if [ "$STATUS" = "failed" ]; then
		printf '%s\n' "$STATUS_RESPONSE" | jq -r '.error.message'
		exit 1
	fi
	sleep 10
done
```

## Output Policy

When successful, respond with the video download URL. Keep generation IDs and polling details out of the user-facing answer unless the user asks for them.

See `references/api.md` for the exact HTTP contract.
