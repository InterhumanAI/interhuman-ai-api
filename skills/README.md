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

## Using the API

The skills follow the Interhuman API documentation. For authentication, upload jobs, streaming and error handling, see [docs.interhuman.ai](https://docs.interhuman.ai):

- [Authentication](https://docs.interhuman.ai/api-reference/authentication) and [client tokens](https://docs.interhuman.ai/api-reference/client-tokens) for browser clients
- [Upload analyze](https://docs.interhuman.ai/api-reference/upload-analyze) and [Upload jobs](https://docs.interhuman.ai/api-reference/upload-jobs)
- [Stream analyze](https://docs.interhuman.ai/api-reference/stream-analyze)
- [Error handling](https://docs.interhuman.ai/api-reference/error-handling)

## Issues

- **API behavior, errors, features** → [interhuman-ai-api issues](https://github.com/InterhumanAI/interhuman-ai-api/issues)
- **Skill packaging or agent integration** → [InterhumanAI/skills issues](https://github.com/InterhumanAI/skills/issues)
