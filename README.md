# Interhuman AI API

[![Documentation](https://img.shields.io/badge/docs-interhuman.ai-6366f1?style=flat-square)](https://docs.interhuman.ai/getting-started/introduction)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/Unb76E64Ct)

**Social intelligence API for AI products** — detect engagement, hesitation, frustration, and [10 social signals](https://docs.interhuman.ai/explanations/social-signals) from video, audio, and text in temporal alignment.

This repository is the **public issue tracker** for the [Interhuman Signals API](https://www.interhuman.ai/). Use it to report bugs, request features, give feedback on Inter-2 signal quality, and discuss API behavior. API implementation and SDK source code live elsewhere; this repo is for community feedback and support triage.

**Learn more:** [Product overview](https://www.interhuman.ai/) · [API documentation](https://docs.interhuman.ai/)

## What you can build

The Inter-2 models power applications that respond to _how_ people communicate, not just _what_ they say:

- Sales coaching and meeting copilots
- AI tutoring and communication training
- User research and AI interviews
- Healthcare support and virtual assistants

Three models are available:

- **Inter-2** (`inter-2`) reads video: picture and sound together.
- **Inter-2 Audio** (`inter-2-audio`) reads audio-only recordings.
- **Inter-2 Deep** (`inter-2-deep`) reads video like Inter-2 and adds its reasoning for every window. It runs on upload jobs only.

Submit a recording with `POST /v2/upload/analyze` and fetch the result from `GET /v2/upload/jobs/{job_id}`, or send one continuous WebM or fragmented-MP4 stream over `WS /v2/stream/analyze`. Results come in fixed-length windows, each with its detected `signals` and an `engagement_status`, plus optional `conversation_quality`, so your application can act on them.

Authenticate server-side with an API key (`Authorization: Bearer`). In browsers and other clients that can't hold a secret, use short-lived [client tokens](https://docs.interhuman.ai/api-reference/client-tokens). See [Authentication](https://docs.interhuman.ai/api-reference/authentication).

The first-party SDKs wrap both routes: [`@interhumanai/sdk`](https://docs.interhuman.ai/sdk-reference/typescript-sdk) for TypeScript and [`interhumanai`](https://docs.interhuman.ai/sdk-reference/python-sdk) for Python.

> **Note:** V1 upload and stream are deprecated and retire on 2027-01-31. See [Migrate to v2](https://docs.interhuman.ai/api-reference/migrate-v1-to-v2).

## Get started

1. **Get an API key** — [Create an account and generate keys](https://docs.interhuman.ai/how-to/get-api-key) on the [platform](https://platform.interhuman.ai/).
2. **Run your first analysis** — Follow the [Video Analysis quickstart](https://docs.interhuman.ai/getting-started/video-upload-quickstart).
3. **Explore the API** — See the [API reference](https://docs.interhuman.ai/api-reference/overview) and [error handling guide](https://docs.interhuman.ai/api-reference/error-handling).

## Agent skills

Interhuman publishes [Agent Skills](https://docs.interhuman.ai/how-to/agent-skills) so coding agents can call the API with your key. Install from the dedicated skills repository:

```bash
npx skills add InterhumanAI/skills
```

Available skills: `interhuman-post-processing` (v2 upload job) and `interhuman-stream-analyze` (v2 WebSocket stream). Both prefer the first-party SDKs. See [`skills/README.md`](./skills/README.md) for install options and the recommended workflow. Source: [github.com/InterhumanAI/skills](https://github.com/InterhumanAI/skills).

## Reporting issues

We welcome bug reports, feature requests, documentation feedback, and Inter-2 signal-quality reports.

| Type | How to report |
|------|----------------|
| API bug or unexpected behavior | [Open a bug report](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=bug_report.yml) |
| Feature or API enhancement | [Open a feature request](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=feature_request.yml) |
| Documentation gap or error | [Open a docs issue](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=documentation.yml) |
| Signal detection feedback (Inter-2 models) | [Open a signal feedback report](https://github.com/InterhumanAI/interhuman-ai-api/issues/new?template=signal_feedback.yml) |

When reporting API errors, include `error_id` and `correlation_id` from the response when available. See [CONTRIBUTING.md](./CONTRIBUTING.md) for details.

**Do not** paste API keys, raw video of identifiable people, or other sensitive data in public issues.

For account-specific or urgent issues, email [support@interhuman.ai](mailto:support@interhuman.ai). See [Get Support](https://docs.interhuman.ai/how-to/get-support).

## Community

- [Discord](https://discord.gg/Unb76E64Ct) — integration help and builder discussion
- [Community forum](https://community.interhuman.ai/)
- [Changelog](https://docs.interhuman.ai/updates/changelog) — product updates

## Security

If you believe you have found a security vulnerability, please read [SECURITY.md](./SECURITY.md) before opening a public issue.

## License

This repository contains community templates and documentation. Interhuman API usage is subject to the [Terms & Conditions](https://www.interhuman.ai/terms) and [Privacy Policy](https://www.interhuman.ai/privacy) on [interhuman.ai](https://www.interhuman.ai/).
