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
| `interhuman-post-processing` | Analyze pre-recorded video files via `POST /v1/upload/analyze` |
| `interhuman-stream-analyze` | Analyze live or chunked video via WebSocket `wss://api.interhuman.ai/v1/stream/analyze` |

All skills are strict wrappers that return raw JSON from the Interhuman API.

## Recommended workflow

1. Set your API key: `export API_KEY="YOUR_API_KEY"`
2. Use `interhuman-post-processing` for uploaded video files.
3. Use `interhuman-stream-analyze` for realtime or segmented stream analysis.
4. Parse the returned JSON in your application layer.

### Authentication

```http
Authorization: Bearer YOUR_API_KEY
```

### Upload analyze essentials

- `multipart/form-data` with required field `file`
- Optional `include[]`: `conversation_quality_overall`, `conversation_quality_timeline`
- Response always includes `signals` and `engagement_state`
- `conversation_quality` is included when requested via `include[]`

### Stream analyze essentials

- WebSocket URL: `wss://api.interhuman.ai/v1/stream/analyze`
- Send binary video segments (min 3s, max 32 MB each) and optional JSON session config (`include`, `goal_dimensions`)
- Server emits typed envelopes: `signal.detected`, `engagement.updated`, `conversation_quality.updated`, `error`
- Auth: `Authorization: Bearer YOUR_API_KEY` or `Sec-WebSocket-Protocol: YOUR_API_KEY`
- Realtime errors use the same `error_id` / `correlation_id` format — see [error handling](https://docs.interhuman.ai/api-reference/error-handling) (e.g. `ih6001`–`ih6006`)

## Issues

- **API behavior, errors, features** → [interhuman-ai-api issues](https://github.com/InterhumanAI/interhuman-ai-api/issues)
- **Skill packaging or agent integration** → [InterhumanAI/skills issues](https://github.com/InterhumanAI/skills/issues)
