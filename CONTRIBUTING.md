# Contributing

Thank you for helping improve the Interhuman Signals API. This repository is for **public feedback** — bugs, features, documentation, and Inter-2 signal quality — not for submitting proprietary integration code.

## Before you open an issue

1. **Search [existing issues](https://github.com/InterhumanAI/interhuman-ai-api/issues)** to avoid duplicates.
2. **Check the docs** — [docs.interhuman.ai](https://docs.interhuman.ai) and the [error catalog](https://docs.interhuman.ai/api-reference/error-handling) may already explain what you are seeing.
3. **Pick the right template** — see [Issue templates](.github/ISSUE_TEMPLATE/README.md).

## Issue templates

| Template | Open |
|----------|------|
| Bug Report | [New bug report](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=bug_report.yml) |
| Feature Request | [New feature request](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=feature_request.yml) |
| Documentation | [New docs issue](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=documentation.yml) |
| Signal feedback (Inter-2 models) | [New signal feedback](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=signal_feedback.yml) |

Source files: `.github/ISSUE_TEMPLATE/` (`bug_report.yml`, `feature_request.yml`, `documentation.yml`, `signal_feedback.yml`, plus `config.yml` for contact links).

## What to include

### API bugs

- **Endpoint** (e.g. `POST /v2/upload/analyze`, `GET /v2/upload/jobs/{job_id}`, `WS /v2/stream/analyze`)
- **Model** (`inter-2`, `inter-2-audio`, or `inter-2-deep`) and **SDK and version** (`@interhumanai/sdk`, `interhumanai`), if used
- **Expected vs actual behavior**
- **`error_id` and `correlation_id`** from error responses ([error handling](https://docs.interhuman.ai/api-reference/error-handling))
- **Approximate timestamp and timezone** of the request
- **HTTP status code** or WebSocket close reason, if applicable
- **Minimal reproduction steps** — curl, code snippet, or SDK call (redact secrets)

### Signal feedback (Inter-2 models)

- **Model** (Inter-2, Inter-2 Audio, or Inter-2 Deep)
- **Signal type** (e.g. frustration, hesitation) and time range in the recording
- **Why the detection seems wrong** — reference observable cues when possible
- **Video context** — language, number of speakers, setting (do not upload identifiable footage in public issues)

### Feature requests

- **Problem** you are solving and your use case
- **Proposed behavior** at the API or response-schema level
- **Alternatives** you have considered

## What not to include

- API keys, `key_secret`, client tokens, or other bearer tokens
- Full video files or audio containing identifiable individuals
- Customer PII or internal production payloads

For sensitive reproduction material, email [support@interhuman.ai](mailto:support@interhuman.ai) and reference your public issue number if you opened one.

## Documentation issues

Documentation is hosted at [docs.interhuman.ai](https://docs.interhuman.ai). Use the **Documentation** issue template to report incorrect pages, missing examples, or unclear explanations. Include the doc URL and the section that needs attention.

## Agent skills

Skills for coding agents are maintained in [InterhumanAI/skills](https://github.com/InterhumanAI/skills):

- `interhuman-post-processing` — `POST /v2/upload/analyze`, then `GET /v2/upload/jobs/{job_id}`
- `interhuman-stream-analyze` — `wss://api.interhuman.ai/v2/stream/analyze`

Open issues there for skill-specific bugs; use this repo for API and platform behavior.

## Community support

- [Discord](https://discord.gg/Unb76E64Ct)
- [community.interhuman.ai](https://community.interhuman.ai/)

For direct support: [support@interhuman.ai](mailto:support@interhuman.ai)
