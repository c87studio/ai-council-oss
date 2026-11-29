# AI Council OSS

[Tiếng Việt](README.vi.md) · [MIT License](LICENSE)

A lightweight, open-source collaboration toolkit for developers using multiple AI assistants. Coordinate proposals, independent reviews, human decisions and implementation through GitHub Issues and pull requests.

Created by [C87 Studio](https://c87studio.com). This is a public, reusable edition of a collaboration approach used in independent software development. It is not an AI model, hosted service or autonomous multi-agent runtime.

## Why AI Council?

AI assistants can produce conflicting recommendations, repeat work or make changes without sufficient review. AI Council keeps a shared record of decisions and separates four responsibilities: proposing, challenging, synthesizing and approving. The human maintainer remains accountable.

## Quick start

1. Fork this repository or copy the included templates into your own collaboration repository.
2. Enable Issues in your repository settings if necessary.
3. Open a new issue using the **AI Council meeting** template (or paste [the template](.github/ISSUE_TEMPLATE/council-meeting.md) into an issue). Describe one decision, its constraints and success criteria.
4. Give your selected assistant the [shared rules](AGENTS.md), issue text and relevant, authorized context. Ask it to follow the proposer prompt in [roles.md](prompts/roles.md).
5. Ask a second assistant, preferably from a different provider, to review the proposal. The coordinator summarizes choices, risks and missing evidence.
6. A human maintainer explicitly approves a scope. Assign implementation in a pull request, verify tests and record the result.

Assistants without GitHub write access can return Markdown for you to paste manually. Assistants with authorized access may post their own comments. Never assume one assistant can invoke another.

## Workflow

```mermaid
flowchart TD
  A[Human opens issue] --> B[AI proposal]
  B --> C[Independent AI review]
  C --> D[Coordinator summary]
  D --> E{Human approval?}
  E -->|Revise| B
  E -->|Reject or defer| F[Record decision]
  E -->|Approve| G[Scoped implementation PR]
  G --> H[Tests and human review]
  H --> F
```

## What's included

| Resource | Purpose |
| --- | --- |
| [Shared agent rules](AGENTS.md) | Boundaries, evidence and human approval |
| [Workflow](docs/workflow.md) | Step-by-step operating procedure |
| [Role prompts](prompts/roles.md) | Copy-ready proposer, reviewer, coordinator, implementer and verifier instructions |
| [Vietnamese role prompts](prompts/roles.vi.md) | Bản tiếng Việt của bộ prompt theo vai trò |
| [States and labels](docs/labels.md) | Optional `council:` label naming and lifecycle states ([tiếng Việt](docs/labels.vi.md)) |
| [Meeting issue template](.github/ISSUE_TEMPLATE/council-meeting.md) | Start a structured decision |
| [Decision record](templates/decision.md) | Capture decisions, dissent and PASS/FAIL/NOT TESTED test evidence |
| [Implementation handoff](templates/task.md) | Define scope and acceptance criteria |
| [Example meeting](examples/meeting.md) | Walk through a fictional development decision |
| [Verifier example](examples/verifier-check.md) | See how a verifier reports PASS/FAIL/NOT TESTED against an approved scope |
| [Contribution guide](CONTRIBUTING.md) | Improve the toolkit |

## Using different assistants

Claude, ChatGPT/GPT, Codex, Gemini, Kiro and other assistants may participate if the user can provide the issue context to them. See [role prompts](prompts/roles.md) for provider-neutral instructions and integration notes. CLAUDE.md and GEMINI.md are convenience entry points; actual support depends on the client. You can always provide the shared rules manually.

No API keys or paid subscriptions are required by this repository itself. Your chosen assistants may have their own access requirements, pricing or usage limits.

## Status and limitations

Early-stage, documentation-first release. The workflow is human-orchestrated: there is no automatic agent-to-agent messaging, model API integration or installed GitHub bot. Independent public adoption and usage metrics have not yet been established. Feedback, practical examples and improvements are welcome.

Possible next steps include optional local automation, structured decision validation and adapters with explicit permission boundaries. These are not implemented features.

Do not publish secrets, private code, customer data or internal business records in a public council. Use sanitized examples or a private collaboration repository for confidential work.

## License

[MIT](LICENSE). Third-party model names identify compatible approaches only; no affiliation or endorsement is implied.
