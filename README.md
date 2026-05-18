# Interhuman AI API

[![Documentation](https://img.shields.io/badge/docs-interhuman.ai-6366f1?style=flat-square)](https://docs.interhuman.ai/getting-started/introduction)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/Unb76E64Ct)

**Social intelligence API for AI products** — detect engagement, hesitation, frustration, and [12 social signals](https://docs.interhuman.ai/explanations/social-signals) from video, audio, and text in temporal alignment.

This repository is the **public issue tracker** for the [Interhuman Signals API](https://www.interhuman.ai/). Use it to report bugs, request features, give feedback on Inter-1 signal quality, and discuss API behavior. API implementation and SDK source code live elsewhere; this repo is for community feedback and support triage.

**Learn more:** [Product overview](https://www.interhuman.ai/) · [API documentation](https://docs.interhuman.ai/)

## What you can build

Inter-1 powers applications that respond to _how_ people communicate, not just _what_ they say:

- Sales coaching and meeting copilots
- AI tutoring and communication training
- User research and AI interviews
- Healthcare support and virtual assistants

Upload a video via `POST /v1/upload/analyze`, or stream segments over WebSocket, and receive structured `signals`, `engagement_state`, and optional `conversation_quality` outputs your application can act on.

## Get started

1. **Get an API key** — [Create an account and generate keys](https://docs.interhuman.ai/how-to/get-api-key) on the [platform](https://platform.interhuman.ai/).
2. **Run your first analysis** — Follow the [Video Analysis quickstart](https://docs.interhuman.ai/getting-started/video-upload-quickstart).
3. **Explore the API** — See the [API reference](https://docs.interhuman.ai/api-reference/overview) and [error handling guide](https://docs.interhuman.ai/api-reference/error-handling).

## Agent skills

Interhuman publishes [Agent Skills](https://docs.interhuman.ai/how-to/agent-skills) so coding agents can call the API with your key. Install from the dedicated skills repository:

```bash
npx skills add InterhumanAI/skills
```

Available skills: `interhuman-post-processing` (upload) and `interhuman-stream-analyze` (WebSocket stream). See [`skills/README.md`](./skills/README.md) for install options and the recommended workflow. Source: [github.com/InterhumanAI/skills](https://github.com/InterhumanAI/skills).

## Reporting issues

We welcome bug reports, feature requests, documentation feedback, and Inter-1 signal-quality reports.

| Type | How to report |
|------|----------------|
| API bug or unexpected behavior | [Open a bug report](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=bug_report.yml) |
| Feature or API enhancement | [Open a feature request](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=feature_request.yml) |
| Documentation gap or error | [Open a docs issue](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=documentation.yml) |
| Signal detection feedback (Inter-1) | [Open a signal feedback report](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=signal_feedback.yml) |

When reporting API errors, include `error_id` and `correlation_id` from the response when available. See [CONTRIBUTING.md](./CONTRIBUTING.md) for details.

**Do not** paste API keys, raw video of identifiable people, or other sensitive data in public issues.

For account-specific or urgent issues, email [support@interhuman.ai](mailto:support@interhuman.ai). See [Get Support](https://docs.interhuman.ai/how-to/get-support).

## Community

- [Discord](https://discord.gg/Unb76E64Ct) — integration help and builder discussion
- [Community forum](https://community.interhuman.ai/)
- [Changelog](https://docs.interhuman.ai/changelog) — product updates

## Security

If you believe you have found a security vulnerability, please read [SECURITY.md](./SECURITY.md) before opening a public issue.

## License

This repository contains community templates and documentation. Interhuman API usage is subject to the [Terms & Conditions](https://www.interhuman.ai/terms) and [Privacy Policy](https://www.interhuman.ai/privacy) on [interhuman.ai](https://www.interhuman.ai/).
