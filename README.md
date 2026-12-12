# AI Council OSS

[Tiếng Việt](README.vi.md) · [MIT License](LICENSE)

Build an app with several AI assistants even if you do not write code. AI Council gives each assistant one job and leaves you a GitHub record of what changed, what worked, and what still needs checking. The project owner decides what ships.

```mermaid
flowchart LR
  A[Founder approves a written task] --> B[AI implements on a branch]
  B --> C[AI reports evidence and gaps]
  C --> D[Another AI reviews the PR]
  D -->|Fix and retest| B
  D --> E[Founder records approval on the reviewed revision]
```

## Get started in 10 minutes

1. **Minutes 0–3:** Copy [the task template](giao-viec/MAU.md) into an issue or file. Choose one small change. State what should stay untouched and what result counts as success.
2. **Minutes 3–6:** Approve the scope in writing. Give the first assistant the task, [agent rules](AGENTS.md), and only the necessary context. Ask it for a branch, PR, and [report](bao-cao/MAU.md). This starts the work; implementation is not expected to finish in ten minutes.
3. **Minutes 6–10:** Assign another assistant the [review checklist](phan-hoi/MAU.md). When the PR is ready, have it inspect the full diff and retest affected cases after any fix. Record your decision with [this template](quyet-dinh/MAU.md); only an authorized human merges under the project's rules.

**Never auto-merge main, commit credentials to Git, or use paid services without approval.** Report checks actually run separately from checks not run, including why. Keep private code and customer information out of public issues.

## Copy and try

- [Full fictional Notes App example](examples/app-ghi-chu/README.md): task, report, review, and approval.
- [C87 draft](c87/README.md): listening & learning council member (roles, ledger template, 6-case demo, help wanted).
- [Detailed workflow](docs/workflow.md) · [Role prompts](prompts/roles.md) · [Contributing](CONTRIBUTING.md).

No bot, automatic agent-to-agent messaging, or paid services are included. If an assistant cannot write to GitHub, have it return Markdown and paste it yourself. Maintained by [C87 Studio](https://c87studio.com).

