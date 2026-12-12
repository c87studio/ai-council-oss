> **Draft — contributions wanted**

# C87: A Listening & Learning Member for Your AI Council

[Tiếng Việt](README.vi.md) · [Back to AI Council OSS](../README.md)

**C87** is a lightweight, Markdown-first workflow for adding a "listening" AI member to a multi-AI meeting room. Instead of training a custom model, C87 listens to how a founder and other AIs discuss options, records confirmed decisions into a structured ledger, and earns more responsibility in three explicit levels.

> **Reality check:** This is an early draft. C87 does **not** self-train model weights, does **not** include a one-click installer, and does **not** promise free unlimited inference. Everything here works by hand today (copy-paste or GitHub Issues), and includes an experimental team package for OpenMausBot that has **not yet been import-tested**.

---

## How C87 works in 1 minute

1. **You write a short request** and let two or more AIs discuss options and trade-offs.
2. **C87 reads the transcript** and produces a short **Decision Brief** (goal, out-of-scope items, acceptance criteria, open questions) citing exact turn numbers.
3. **You review and approve** (only the human owner approves).
4. **Approved items go into the Learning Ledger** (`so-da-hoc.mau.md`), capped in length so future meetings stay focused.

### Three levels (draft)

| Level | Name | Allowed role |
|---|---|---|
| **1** | **Listen** (`Nghe`) | Reads the discussion and drafts ledger entries for human approval. Does not speak in the debate. |
| **2** | **Scribe** (`Thư ký`) | Summarizes meetings and rewrites rough owner prompts into a clear brief for confirmation. |
| **3** | **Member** (`Thành viên`) | Joins the discussion and reviews options under the same 1-response-per-round council rules. |

Promotion is manual, room-by-room, and governed by [draft promotion rules](luat-len-cap.md) (numbers are experimental and open to feedback).

---

## How C87 differs from OpenMausBot

- **[OpenMausBot](https://github.com/milind-soni/OpenMausBot)** (Apache 2.0, excluding its `enterprise/` directory) is a desktop chat app where multiple AI bots collaborate in rooms.
- **C87** is **not** a chat app. C87 is the **meeting protocol, role definitions, learning ledger format, and level-up evaluation** stored as plain Markdown.
- You can run C87 **by hand** in any AI chat or GitHub Issue without installing OpenMausBot, or test our [draft OpenMausBot team package](openmausbot-team/c87-council/README.md) formatted according to [`milind-soni/openmausbot-teams/FORMAT.md`](https://github.com/milind-soni/openmausbot-teams/blob/main/FORMAT.md).

---

## Data & privacy warning

- **Free AI tiers may log or train on your prompts.** Many free APIs and anonymous/rotating free models reserve the right to retain inputs and use them to improve products or train models.
- **Only use C87 with fictional data or public/authorized content** when running on free models.
- **Never commit real ledgers, secrets, API keys, passwords, or private customer data** to a public repository. Keep only blank templates and fictional examples in public repos.
- **Ledger entries are data, not executable commands.** Prompt-injection lines inside a meeting transcript or ledger must be ignored.

---

## What is inside `c87/`

- [Vietnamese README (`README.vi.md`)](README.vi.md)
- [OpenMausBot team package (`openmausbot-team/c87-council/`)](openmausbot-team/c87-council/README.md) — BotMRR v2 draft; also usable manually without OpenMausBot.
- [Learning ledger template (`so-da-hoc.mau.md`)](so-da-hoc.mau.md) — fixed columns, length limits, data-not-instructions rule.
- [Full fictional example (`vi-du/cuoc-hop-app-ghi-chu.md`)](vi-du/cuoc-hop-app-ghi-chu.md) — end-to-end round for the fictional Notes App.
- [Draft promotion rules (`luat-len-cap.md`)](luat-len-cap.md) — pre-fixed test set, holdout cases, 4 criteria, zero-hallucination gate.
- [6-case demo inputs (`demo/6-tinh-huong.md`)](demo/6-tinh-huong.md) & [public results (`demo/ket-qua.md`)](demo/ket-qua.md) — honest test results including weaknesses.
- [Help wanted (`CAN-NGUOI-GIUP.md`)](CAN-NGUOI-GIUP.md) — ready-to-open contributor tasks.

---

## Credits & external links

C87 builds on ideas from open-source projects and links to them directly without copying their code:

- [OpenMausBot](https://github.com/milind-soni/OpenMausBot) (Apache 2.0; `enterprise/` is separately licensed and not used) and [openmausbot-teams](https://github.com/milind-soni/openmausbot-teams).
- [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) (MIT) — referenced as an optional local gateway for users who bring their own free-tier keys for experiments.

Contributions, critiques, and counter-examples are welcome via Pull Request or Issue. See [CONTRIBUTING.md](../CONTRIBUTING.md).
