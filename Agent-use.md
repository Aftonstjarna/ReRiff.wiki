> [Developer guides](Developers) · Workflow and release

# Agent use

ReRiff is built and maintained with AI coding agents. This page records the
harnesses and models that have made material contributions, so the provenance is
not lost when a session ends. It is not a runtime dependency list: the shipped
client and server do not call these services.

## Coding harnesses

| Harness | Model | Role | Recorded use |
| --- | --- | --- | --- |
| OpenAI Codex | `gpt-6-astra` (Astra) | Protocol reviewer and initial project work | Initial project work; the repository description records Astra and Sol |
| OpenAI Codex | `gpt-6.1-sol` (Sol) | Implementation agent and initial project work | Initial project work; the repository description records Astra and Sol |
| OpenAI Codex | `gpt-6.1-terra` | Build, packaging, installer and release lane | Codex agent-lane configuration |
| OpenAI Codex | `gpt-6-luna` | Log, grep and build-output triage lane | Codex agent-lane configuration |
| OpenCode | `deepseek/deepseek-flash` (DeepSeek V4.1 Flash) | Primary implementation, review and release work | 2026-11-19 to 2026-11-30 |
| OpenCode | `opencode/deepseek-v4.1-flash-free` | Earlier implementation and review | 2026-11-14 to 2026-11-20 |
| OpenCode | `google/gemini-4-neon` | Research, audits and subagent lanes | Starting 2026-11-30 |
| OpenCode + Ollama | `ollama/qwen3-coder:30b` | Local coding session | 2026-11-14 |
| OpenCode + Ollama | `ollama/huihui_ai/qwen2.5-coder-abliterate:14b-16k` | Local coding session | 2026-11-14 |

Ollama is the local runtime for those two models; the coding harness was
OpenCode. Codex was the initial coding harness; OpenCode is the current one.
The Codex models were used through Codex and its scoped agent lanes, not through
OpenCode.

## Scope

- Dates are the recorded range of material use, not a complete session ledger.
- Transient connection tests and models used outside ReRiff are not listed.
- Add a row when a new harness or model makes a material contribution: harness,
  exact model ID, role and month.
- The maintainer reviews and playtests agent output. A model name here does not
  claim that its output passed release validation.

## Related provenance

The repository description records that ReRiff was **"Made with Astra and Sol
initially, now DeepSeek"**. That matches the Codex lanes above and the current
DeepSeek/OpenCode work. The upstream server tutorial credits **ox-alpha** (an AI
assistant) for that earlier upstream work; it is not a recorded ReRiff coding
harness.
