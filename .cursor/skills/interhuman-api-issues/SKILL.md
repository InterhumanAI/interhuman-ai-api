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
| Error handling | https://docs.interhuman.ai/api-reference/error-handling |
| OpenAPI | https://docs.interhuman.ai/openapi.json |
| Agent skills | https://github.com/InterhumanAI/skills |
| Support | support@interhuman.ai |

## Issue templates

Direct users to the right GitHub template:

- **Bug** — API errors, unexpected responses, integration failures
- **Feature** — new endpoints, fields, or capabilities
- **Documentation** — docs.interhuman.ai corrections
- **Signal feedback** — Inter-1 detection quality (no video uploads in issues)

## Error responses

Structured errors include:

```json
{
  "error_id": "ih2001",
  "correlation_id": "uuid",
  "link": "https://docs.interhuman.ai/api-reference/error-handling#...",
  "message": "Human-readable explanation"
}
```

Always ask for `error_id`, `correlation_id`, endpoint, and timestamp when helping debug. Never ask users to paste API keys in public issues.

## Primary endpoints

**Upload:** `POST /v1/upload/analyze` — multipart `file`, optional `include[]` for conversation quality. Response includes `signals`, `engagement_state`, and optional `conversation_quality`.

**Stream:** `wss://api.interhuman.ai/v1/stream/analyze` — binary video segments (min 3s, max 32 MB each), optional JSON session config. Server emits envelopes such as `signal.detected`, `engagement.updated`, `conversation_quality.updated`, `error`. Realtime errors use `ih6001`–`ih6006` codes.

## Agent skills

Skills live in [InterhumanAI/skills](https://github.com/InterhumanAI/skills):

- `interhuman-post-processing` — upload analyze
- `interhuman-stream-analyze` — WebSocket stream analyze

```bash
npx skills add InterhumanAI/skills --skill interhuman-stream-analyze
```

Skill bugs → skills repo; API behavior → this repo.

## Security

Security vulnerabilities → email support@interhuman.ai with `[Security]` in the subject (see SECURITY.md). Do not open public issues for security reports.
