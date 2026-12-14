> [Home](Home) · [Development and Decomp](Home#development-and-decomp) · Agent Use

# Agent use and provenance

Transparent ledger of AI coding harnesses and models that have made material contributions to ReRiff, sister repositories, and reverse-engineering research. This is provenance documentation, not a runtime dependency list; shipped client and server builds never call external AI services.

| At a Glance | Details |
| --- | --- |
| **Category** | [Development and Decomp](Home#development-and-decomp) |
| **Applies To** | `ReRiff`, `RiffRacer-Customs`, `RiffRacerDecomp`, `ReRiff-DAT`, and wiki research |
| **Verification Policy** | Maintainer reviews, builds, and playtests agent output before release |
| **Status** | Current provenance log |

**Contents:** [Recorded coding harnesses](#recorded-coding-harnesses) · [Recording scope and conventions](#recording-scope-and-conventions) · [Related provenance](#related-provenance) · [See also](#see-also)

---

## Recorded coding harnesses

| Harness | Model | Role | Recorded Use |
| --- | --- | --- | --- |
| OpenAI Codex | `gpt-6-astra` (Astra) | Protocol review and early implementation | Initial project work |
| OpenAI Codex | `gpt-6.1-sol` (Sol) | Implementation agent and early architecture | Initial project work |
| OpenAI Codex | `gpt-6.1-terra` | Build, packaging, installer, and release workflows | Scoped agent lane |
| OpenAI Codex | `gpt-6-luna` | Log triage, search, and build diagnostics | Scoped agent lane |
| OpenCode | `deepseek/deepseek-flash` (DeepSeek V4.1 Flash) | Primary implementation, code review, and releases | `2026-11-19` to `2026-11-30` |
| OpenCode | `opencode/deepseek-v4.1-flash-free` | Earlier implementation and code review | `2026-11-14` to `2026-11-20` |
| OpenCode | `google/gemini-4-neon` | Reverse-engineering research, audits, and subagents | Starting `2026-11-30` |
| OpenCode + Ollama | `ollama/qwen3-coder:30b` | Local coding session | `2026-11-14` |
| OpenCode + Ollama | `ollama/huihui_ai/qwen2.5-coder-abliterate:14b-16k` | Local coding session | `2026-11-14` |

---

## Recording scope and conventions

- Recorded ranges track material contributions across development sessions, excluding transient connection checks or unrelated projects.
- Add a row with harness, exact model ID, role, and date when a new coding model makes a substantial contribution.
- Listing a model does not constitute a validation claim; release readiness is established solely by automated tests and maintainer playtesting.

---

## Related provenance

- Early ReRiff client/protocol architecture was built with **Astra** and **Sol** before transitioning to **DeepSeek** under OpenCode and **Gemini** research/subagent tooling.
- Upstream server history documented in [Multiplayer, singleplayer, and upstream](Research-Multiplayer-Singleplayer-and-Upstream) additionally credits **ox-alpha** for initial upstream backend reconstruction work.

---

## See also

- [Contributor guide](Developers)
- [Project memory](Project-memory)
- [Original-game decompilation](Developer-Decomp)
