# Interhuman Agent Skills

Agent Skills let AI coding assistants (Cursor, Claude Code, and others) call Interhuman API workflows with your API key.

**Canonical source:** [github.com/InterhumanAI/skills](https://github.com/InterhumanAI/skills)  
**Documentation:** [Agent Skills guide](https://docs.interhuman.ai/how-to/agent-skills)  
**Directory listing:** [skills.sh/interhumanai/skills](https://skills.sh/interhumanai/skills)

This `interhuman-ai-api` repository does not duplicate skill implementations. Install skills from the skills repository above.

## Install

```bash
npx skills add InterhumanAI/skills
```

Or from the full URL:

```bash
npx skills add https://github.com/InterhumanAI/skills
```

### Common options

List available skills without installing:

```bash
npx skills add InterhumanAI/skills --list
```

Install a specific skill:

```bash
npx skills add InterhumanAI/skills --skill interhuman-post-processing
npx skills add InterhumanAI/skills --skill interhuman-stream-analyze
```

Install all skills:

```bash
npx skills add InterhumanAI/skills --skill '*'
```

Install globally for Cursor:

```bash
npx skills add InterhumanAI/skills -g -a cursor -y
```

## Available skills

| Skill | Description |
|-------|-------------|
| `interhuman-post-processing` | Analyze a pre-recorded video (with audio) using Inter-2 and the v2 upload job: `POST /v2/upload/analyze`, then `GET /v2/upload/jobs/{job_id}` |
| `interhuman-stream-analyze` | Analyze live video using Inter-2 over the v2 WebSocket `wss://api.interhuman.ai/v2/stream/analyze` |

Both skills prefer the first-party SDKs, [`@interhumanai/sdk`](https://docs.interhuman.ai/sdk-reference/typescript-sdk) (TypeScript) and [`interhumanai`](https://docs.interhuman.ai/sdk-reference/python-sdk) (Python), and return the API's JSON without modification.

## Recommended workflow

1. Set your API key: `export API_KEY="YOUR_API_KEY"`
2. Use `interhuman-post-processing` for uploaded video files.
3. Use `interhuman-stream-analyze` for live or segmented stream analysis.
4. Parse the returned JSON in your application layer.

### Authentication

```http
Authorization: Bearer YOUR_API_KEY
```

Keep API keys on the server. For browser clients, mint a short-lived [client token](https://docs.interhuman.ai/api-reference/client-tokens) server-side.

### Upload analyze essentials

- `POST /v2/upload/analyze` with `multipart/form-data` and required field `file`; it returns a job
- Poll `GET /v2/upload/jobs/{job_id}` until the job finishes
- The skills use `inter-2`. The API also offers `inter-2-audio` (audio-only) and `inter-2-deep` (video, with reasoning per window; upload jobs only)
- The completed job's `result` holds `duration_seconds`, `window_seconds` and `windows[]`, each window with its `signals` and `engagement_status`; a whole-file `signals` list and `conversation_quality` are included when requested via `include[]`
- Full reference: [Upload analyze](https://docs.interhuman.ai/api-reference/upload-analyze) and [Upload jobs](https://docs.interhuman.ai/api-reference/upload-jobs)

### Stream analyze essentials

- WebSocket URL: `wss://api.interhuman.ai/v2/stream/analyze`
- Auth: `Authorization: Bearer YOUR_API_KEY`, or the `access_token` subprotocol where headers can't be set
- With the SDKs, select the v2 API version explicitly
- Stream errors use the same `error_id` / `correlation_id` format. See [error handling](https://docs.interhuman.ai/api-reference/error-handling)
- Full reference: [Stream analyze](https://docs.interhuman.ai/api-reference/stream-analyze)

## Issues

- **API behavior, errors, features** → [interhuman-ai-api issues](https://github.com/InterhumanAI/interhuman-ai-api/issues)
- **Skill packaging or agent integration** → [InterhumanAI/skills issues](https://github.com/InterhumanAI/skills/issues)
