---
name: interhuman-api-issues
description: >-
  Help users report Interhuman Signals API issues, interpret API errors, and
  find docs. Use when working in interhuman-ai-api, filing GitHub issues,
  debugging Interhuman API responses, or explaining error_id / correlation_id.
---

# Interhuman API issues

This repository is the **public issue tracker** for the Interhuman Signals API — not the API implementation.

## Quick links

| Resource | URL |
|----------|-----|
| Docs index | https://docs.interhuman.ai/llms.txt |
| Introduction | https://docs.interhuman.ai/getting-started/introduction |
| Upload quickstart | https://docs.interhuman.ai/getting-started/video-upload-quickstart |
| API overview | https://docs.interhuman.ai/api-reference/overview |
| Upload analyze | https://docs.interhuman.ai/api-reference/upload-analyze |
| Upload jobs | https://docs.interhuman.ai/api-reference/upload-jobs |
| Stream analyze | https://docs.interhuman.ai/api-reference/stream-analyze |
| Authentication | https://docs.interhuman.ai/api-reference/authentication |
| Client tokens | https://docs.interhuman.ai/api-reference/client-tokens |
| Error handling | https://docs.interhuman.ai/api-reference/error-handling |
| TypeScript SDK | https://docs.interhuman.ai/sdk-reference/typescript-sdk |
| Python SDK | https://docs.interhuman.ai/sdk-reference/python-sdk |
| OpenAPI (upload) | https://docs.interhuman.ai/api-reference/openapi.yaml |
| AsyncAPI (stream) | https://docs.interhuman.ai/api-reference/asyncapi.yaml |
| Agent skills | https://github.com/InterhumanAI/skills |
| Support | support@interhuman.ai |

## Models

Three Inter-2 models are available:

- **Inter-2** (`inter-2`) reads video: picture and sound together. It is the default on both the stream and upload jobs when a request names no model.
- **Inter-2 Audio** (`inter-2-audio`) reads audio-only recordings.
- **Inter-2 Deep** (`inter-2-deep`) reads video like Inter-2 and adds its reasoning for every window. It runs on upload jobs only, not on the stream.

## Issue templates

Direct users to the right GitHub template:

- **Bug** — API errors, unexpected responses, integration failures
- **Feature** — new endpoints, fields, or capabilities
- **Documentation** — docs.interhuman.ai corrections
- **Signal feedback** — detection quality from the Inter-2 models (no video uploads in issues)

The Bug and Signal feedback templates ask which model was used: Inter-2, Inter-2 Audio or Inter-2 Deep. Ask the user for it, and for the SDK and its version if they used one.

## Error responses

HTTP errors carry these fields:

```json
{
  "error_id": "ih2002",
  "correlation_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "link": "https://docs.interhuman.ai/api-reference/error-handling#ih2002-missing-credentials",
  "message": "Human-readable explanation"
}
```

On the stream, errors arrive as an `error` envelope with the code in `data.code` and the session's `correlation_id`. A refusal at connect arrives after the handshake, as an error envelope and a close code, whether the client sends the credential as a header or as the `access_token` subprotocol: close code `4001` for a credential that fails (invalid, expired, or revoked), `4029` for too many failed credentials from one address (`ih3001`), and `4003` for a missing scope (`ih2003`). The close reason carries the envelope's message.

Always ask for `error_id`, `correlation_id`, endpoint, model, and timestamp when helping debug. For a failed upload job, ask for the `job_id` and the job's `error`. An `inter-2-deep` job can complete while one of its sections (such as `result.transcript`) has `status: "failed"` with its own `error`, so ask about each section the user requested. Never ask users to paste API keys or client tokens in public issues.

## Primary endpoints

**Upload:** `POST /v2/upload/analyze` — multipart `file`, optional `model` (`inter-2` when left out), optional `include[]`. It answers `202` with a job (or `200` with the finished job when `wait_seconds` is set). Read the job with `GET /v2/upload/jobs/{job_id}` until its `status` is `completed` or `failed`. A completed job's `result` holds `windows[]`, each with its `signals` and `engagement_status`, plus a whole-file `signals` list and `conversation_quality` when requested via `include[]`.

**Stream:** `WS /v2/stream/analyze` (`wss://api.interhuman.ai/v2/stream/analyze`) — one continuous WebM or fragmented-MP4 stream (or raw PCM for `inter-2-audio` once the session config declares `audio_format`). Name the model with the `model` query parameter or in a JSON session config sent before the first media frame. Server emits envelopes such as `session.ready`, `signal.detected`, `engagement.updated`, `conversation_quality.updated`, `session.ended`, and `error`. Stream session errors use `ih6001`–`ih6011`; see error handling for each.

> **Note:** V1 upload and stream are deprecated and retire on 2027-01-31. Point users still on them to [Migrate to v2](https://docs.interhuman.ai/api-reference/migrate-v1-to-v2).

## Agent skills

Skills live in [InterhumanAI/skills](https://github.com/InterhumanAI/skills):

- `interhuman-post-processing` — v2 upload job (`POST /v2/upload/analyze`, then `GET /v2/upload/jobs/{job_id}`)
- `interhuman-stream-analyze` — v2 WebSocket stream (`WS /v2/stream/analyze`)

Both prefer the first-party SDKs, `@interhumanai/sdk` (TypeScript) and `interhumanai` (Python).

```bash
npx skills add InterhumanAI/skills --skill interhuman-stream-analyze
```

Skill bugs → skills repo; API behavior → this repo.

## Security

Security vulnerabilities → email support@interhuman.ai with `[Security]` in the subject (see SECURITY.md). Do not open public issues for security reports.
