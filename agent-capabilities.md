# Agent Capabilities

Living reference for known model strengths and weaknesses. Claude reads this before routing decisions.
Updated after any delegation that produces surprising results (better or worse than expected).

**Last checked:** 2026-12-19

---

## Gemini 4 Neon (via Antigravity CLI)

**Invocation:** `agy --sandbox --model gemini-4-neon-high -p "[prompt]" </dev/null` (also `-low`, `-medium`, `-xhigh`)

**Strong at:**
- Long-context analysis (1M tokens)
- Cross-file and cross-repository analysis, research synthesis across large corpora
- Adversarial plan review (different training = genuinely different blind spots)

**Weak at (carried over from Gemini 2.5 Pro, UNVERIFIED on Neon):**
- Precise multi-step code edits requiring strict format adherence
- Long stateful tool-use chains
- Tasks requiring deep knowledge of local config/settings

**Notes:** Default Gemini choice. `agy` 1.6.1 replaced the `gemini` CLI, which rejected this account and was uninstalled 2026-12-19. `agy` writes files without asking in its default mode, so tell it not to when you want analysis only. Gemini models share one quota pool: check `agy usage`.

**Last updated:** 2026-12-19

---

## Gemini 4 Hydrogen (via Antigravity CLI)

**Invocation:** `agy --sandbox --model gemini-4-hydrogen-low -p "[prompt]" </dev/null` (also `-medium`, `-high`, `-xhigh`)

**Use for:** summarization, extraction, classification, and other low-stakes subtasks.

**Notes:** Answered a test prompt 2026-12-19; quality on real tasks is UNVERIFIED. Gemini Carbon is also listed by `agy models` for harder reasoning, untested.

**Last updated:** 2026-12-19

---

## GPT-5.6 Terra (via Codex CLI) — Codex default

**Invocation:** `codex exec --skip-git-repo-check --sandbox read-only -m gpt-5.6-terra "[prompt]" </dev/null`

**Strong at:**
- General code reasoning and review
- Adversarial second opinions (different training distribution than both Claude and Gemini)
- Isolated/sandboxed code execution
- **Image generation with accurate text:** 2026-10-10, 10/10 party-invite images rendered ~70 words of copy with zero text errors. ~1 min each; 4 parallel runs fine. That was on `gpt-6-astra`; UNVERIFIED on Terra and the free plan. See agent-router SKILL.md for the template

**Weak at:**
- Very long context (smaller window than Gemini)
- Tasks requiring deep tool-use orchestration

**Account limits:** the ChatGPT login is on the free plan (checked 2026-12-19). Rejected: `gpt-6-astra`, `gpt-6-sol`, `gpt-6-terra`, `gpt-5.6-sol`, `gpt-4o`, `o3`. Recheck after any plan change: `jq -r '.models[].slug' ~/.codex/models_cache.json`.

**Last updated:** 2026-12-19

---

## GPT-6 Luna (via Codex CLI)

**Invocation:** `codex exec --skip-git-repo-check --sandbox read-only -m gpt-6-luna "[prompt]" </dev/null`

**Use for:** fast, cheap, easier tasks. `gpt-5.6-luna` also works.

**Last updated:** 2026-12-19

---

## Update Protocol

After any delegation, if the result was notably better or worse than expected:
- Claude proposes an update inline: *"Gemini Neon struggled with X here — want me to note that?"*
- User approves (or edits), Claude writes it to this file
- Manual edits always welcome — this doc is yours to shape
