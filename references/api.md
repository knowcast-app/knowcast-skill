# Knowcast Public Generation API

Base URL defaults to `https://knowcast.app`.

## Authentication

Use bearer auth:

```http
Authorization: Bearer kc_live_...
```

API access requires an active paid Knowcast plan. Video generation still consumes the account's normal Knowcast credits.

## Create Generation

```http
POST /api/v1/generations
Content-Type: application/json
Authorization: Bearer kc_live_...
Idempotency-Key: stable-request-id
```

Body:

```json
{
	"prompt": "Explain how a heat pump works.",
	"aspectRatio": "16:9",
	"voice": "Rachel",
	"languageCode": "en",
	"durationMinutes": 2,
	"format": "mp4",
	"resolutionPreset": "1080p"
}
```

`sourceText` is accepted as an alias for `prompt`. Optional fields use the same defaults as the Knowcast app.

Response:

```json
{
	"generationId": "cm...",
	"status": "processing",
	"statusUrl": "https://knowcast.app/api/v1/generations/cm...",
	"result": null,
	"error": null
}
```

## Get Generation

```http
GET /api/v1/generations/{generationId}
Authorization: Bearer kc_live_...
```

Ready response:

```json
{
	"generationId": "cm...",
	"status": "ready",
	"result": {
		"videoDownloadUrl": "https://knowcast.app/api/explainer-videos/assets/...",
		"thumbnailUrl": "https://knowcast.app/api/explainer-videos/assets/...",
		"projectUrl": "https://knowcast.app/app/explainer-videos/...",
		"finalVideo": {
			"url": "https://knowcast.app/api/explainer-videos/assets/...",
			"format": "mp4",
			"contentType": "video/mp4",
			"resolutionPreset": "1080p",
			"width": 1920,
			"height": 1080,
			"byteSize": 12345678
		}
	},
	"error": null
}
```

Failed response:

```json
{
	"generationId": "cm...",
	"status": "failed",
	"result": null,
	"error": {
		"code": "generation_failed",
		"message": "Knowcast could not finish this generation."
	}
}
```
