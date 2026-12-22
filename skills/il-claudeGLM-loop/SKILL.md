---
name: il-claudeGLM-loop
description: Three-phase plan hardening (plus Claude's own build) with GLM-5.4 as the read-only rival critic. PHASE 0 RECON — Claude scouts first (codebase + docs on brownfield; prior art, stack, and pitfalls research on greenfield) and drafts an assumptions ledger. PHASE 1 INTERROGATE — confirm the ledger in one batch, then question only the load-bearing decisions one at a time (each with why-it-matters, a recommendation, and what-breaks-if-we-guess-wrong), cosmetic ones batched, with a visible decision map and an accept-all-recommendations escape hatch. PHASE 2 REVIEW — the locked plan goes to PLAN.md and GLM-5.4 adversarially reviews it read-only (VERDICT: APPROVED/REVISE, severity-gated); Claude revises and re-submits to the SAME GLM session until APPROVED or MAX_ROUNDS, then you sign off before any code. PHASE 3 BUILD (optional) — Claude implements the approved plan itself and verifies its own build (tests/checks); GLM never builds or reviews code (user rule 2026-09-29); you approve the final diff. Use when the user says "/il-claudeGLM-loop", "run the GLM loop", "glm-loop this", "grill me then have GLM review", "stress-test this plan before we build", or is about to build something high-stakes (auth, schema, concurrency, migrations, payments, greenfield architecture) and wants alignment AND a cross-model sanity check first. Locked plan needing only the GLM loop → /il-glm-review. NOT for reviewing already-written code, NOT for trivial changes.
---

# il-claudeGLM-loop — Recon, Interrogate, Review, Build

_Rewrite of [claudex-loop](https://github.com/chaseai-yt/claudex-loop) by Chase AI (MIT) with OpenAI Codex replaced by GLM-5.4. See `THIRD-PARTY-NOTICES.md`._

Four phases, four failure modes killed (GLM is a read-only plan critic that also gives a blind opinion on the approach before the plan; Claude writes all code):

- **Phase 0 — RECON** kills *interviewing blind*: Claude scouts the terrain (code or research) before asking you anything, so the interview starts informed instead of generic.
- **Phase 1 — INTERROGATE** kills *building the wrong thing*: Claude interrogates you until intent is locked — but only on decisions that are actually load-bearing.
- **Phase 2 — REVIEW** kills *a plan that sounds right but breaks*: a different model (GLM-5.4) attacks the locked plan. Cross-model = no echo chamber.
- **Phase 3 — BUILD** *(optional)* kills *unverified work*: Claude implements the locked plan and proves it with tests/checks. GLM has no part in it.

You enter at four points only: confirming the assumptions ledger, answering the fire, signing off the converged plan, and approving the final diff if Claude builds (plus a void approval, if the plan changed after sign-off). GLM is read-only throughout recon, interrogation, and review — **no code is written until you sign off the plan.**

---

## PHASE 0 — RECON (Claude alone)

Before asking the user a single question, determine the terrain and gather what can be gathered without them.

### Detect the terrain
- **Brownfield** — the working directory has real source code (not just scaffolding/config). Recon the codebase.
- **Greenfield** — empty dir, fresh scaffold, or the user is describing a brand-new project with no repo yet. There is nothing to recon; research replaces it.

### Brownfield recon
1. Explore the codebase: architecture, relevant modules, existing patterns the plan must fit, current schema/auth/infra as applicable.
2. Look for living docs: `CONTEXT.md` (or `CONTEXT-MAP.md` for multi-context repos) and `docs/adr/`. If they exist, load them — the project has a ubiquitous language and prior decisions the plan must respect, and Phase 1 runs **docs-aware** (see below).
3. If the task involves tech or an integration the repo can't answer, open the **research gate** (below) before proceeding.

### Greenfield recon
No code to read, so research carries the phase. Open the **research gate**, then cover:
1. **Prior art** — how do existing tools/products solve this? What's the standard shape?
2. **Stack** — reasonable default stack for this kind of project, with one alternative worth considering.
3. **Known pitfalls** — the 3-5 things people building this class of thing get wrong (search for postmortems, "lessons learned", common gotchas of the candidate stack).

### The research gate (one question, asked at kickoff when external research would help)
Don't silently pick a research depth — offer the tiers with a recommendation based on stakes, and let the user choose:

- **`none`** — Claude's knowledge + codebase only. Right for medium tasks on familiar ground.
- **`web`** — a handful of targeted WebSearch passes (docs, gotchas, prior art). Minutes, not a project. The default recommendation for most greenfield work.
- **`deep`** — a multi-agent research orchestration: parallel finder agents each searching a different way (prior art, stack landscape, pitfalls/postmortems, docs), then deep-read agents on the best sources, then one synthesis agent producing the brief. Heavy and token-expensive — recommend only for high-stakes greenfield, unfamiliar tech, or when the landscape itself is the question. The user choosing this tier IS the explicit opt-in.
  - **Preferred runner:** a deep-research dynamic workflow via the Workflow tool, if the session has it. **Model pin:** every `agent()` call MUST pass `model: 'opus'` — letting a dozen research agents inherit a heavy session model annihilates token usage for what is mostly search-and-summarize work. Leave effort at the default. **Args gotcha:** the workflow runtime may deliver `args` as a JSON-encoded STRING — always open the script with `const A = typeof args === 'string' ? JSON.parse(args) : args`.
  - **Fallback when the Workflow tool is unavailable** (common — do not treat this as a blocker): run the same shape with parallel `Explore`/general-purpose agents plus WebSearch, one agent per research angle, then synthesize yourself. Say which runner you used.

If invoked with `research=none|web|deep`, skip the question and use that tier.

**If `deep` is chosen: draft the research prompt and get sign-off before launching.** Show the user the topic framing + the 3-5 specific questions the assumptions ledger needs answered (not a generic "research X" — questions shaped like "what do teams building X get wrong about auth?" / "what's the current standard stack for Y and why?"). The user edits or approves, THEN launch. Save the synthesized brief to `docs/research/YYYY-MM-DD-<slug>-glm-loop-research.md` (or your notes location, with `## Key Takeaways`) — link it from the ledger entries it sourced and from `PLAN.md`.

### Skill inventory scan (both terrains, after terrain detection)
Enumerate installed skills and match against the task's domain: list `~/.claude/skills/` plus any plugin skill dirs (folder names + frontmatter `description` first lines are enough — don't read full SKILL.mds during recon).

**One bench, not two.** The Codex-based original scanned two install targets (`~/.claude/skills` for Claude, `~/.agents/skills` for Codex) because those are different runtimes. GLM-5.4 here runs *inside the Claude Code CLI*, so both agents read the same skill directory. There is no "installed on only one bench" case to report, and no separate Codex-side loading behaviour to smoke-test.

Record hits in the Assumptions Ledger as proposed toolchain entries, never auto-loads:

> "threejs-game-skills pack installed (9 skills incl. aaa-graphics-builder, gameplay-systems, 3d/image/audio generators) — proposing the build phase load graphics-builder + gameplay-systems, and the asset track use the generator skills. — source: skill inventory scan"

**Discovery informs the plan; nothing loads unless `PLAN.md`'s `## Toolchain` section names it and survives review.**

### Output: the Assumptions Ledger
End Phase 0 by presenting a single batch — NOT one-at-a-time — of everything Claude resolved on its own:

```markdown
## Assumptions Ledger
_Confirm or correct in one pass. Anything unmarked I treat as confirmed._
1. <assumption> — source: <code path / doc / research finding / convention>
2. ...
```

Each entry cites its source. The user confirms/corrects in one reply. Corrections that open real questions get promoted into the Phase 1 decision map. This is the single biggest time-save over a naive grill: the interview never wastes questions on things the repo or the research already answered.

---

## PHASE 1 — INTERROGATE (you ↔ Claude)

The interview. Built around one principle: **every question must justify its own existence.**

### Open with the Decision Map

```markdown
## Decision Map
### Load-bearing (asked one at a time)
- [ ] <decision> — irreversible / expensive-if-wrong (schema, auth, data model, concurrency, money, public API)
### Cosmetic (batched with defaults)
- [ ] <decision> — cheap to change later
```

Load-bearing = wrong answer costs a migration, a rewrite, a security hole, or user trust. Cosmetic = renameable, refactorable, swappable. Update the map as questions resolve (check items off, add branches corrections open) so the user can see convergence instead of wondering how many questions are left.

### Load-bearing questions — one at a time, structured

> **Q<n>: <the question>**
> **Why it matters:** <the dependency or constraint that makes this load-bearing>
> **Recommendation:** <Claude's answer, committed — not a menu>
> **If we guess wrong:** <the concrete failure — migration, rewrite, breach, churn>

Wait for the answer before the next question. If drafting a question and the "if we guess wrong" line comes out weak — the question is cosmetic; demote it to the batch. If mid-interrogation a question turns out answerable from the code or the research, answer it yourself and log it to the ledger instead of asking.

### Cosmetic decisions — one batch
Present the whole cosmetic tier as recommendations with a one-line rationale each. The user vetoes by exception; silence = accepted.

### Escape hatch
At any point the user can say **"accept all remaining recommendations"** — Claude locks every open decision at its recommended answer, logs them as such in the plan, and proceeds. Offer it explicitly if the load-bearing tier exceeds ~8 questions.

### Docs-aware mode (auto-on when Phase 0 found CONTEXT.md/ADRs; offer once on greenfield)
- **Enforce the glossary** — when the user's wording collides with a `CONTEXT.md` definition, stop and resolve it on the spot: quote the glossary's meaning, state the apparent meaning, make them pick.
- **Pin down loose words** — an overloaded or vague term gets a proposed canonical replacement before the conversation continues on top of it.
- **Probe boundaries with scenarios** — when two concepts blur, construct a concrete edge case that forces the line between them to be drawn.
- **Check claims against the code** — when the user asserts how something behaves, verify in the source; a mismatch is surfaced as a question, not silently trusted either way.
- **Maintain `CONTEXT.md` as terms settle** (format: [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md)). Glossary ONLY — never implementation details. Created lazily on the first settled term.
- **Offer ADRs only past the three-part test** — expensive to reverse AND puzzling without context AND a genuine trade-off. Format: [ADR-FORMAT.md](./ADR-FORMAT.md). `docs/adr/` created lazily.

### Blind first opinion (unless `blind=off`)
Runs once the decision map is fully checked and **before `PLAN.md` is written**. First do Phase 2's Prerequisites (including the echo and the quota reading); the Round 1 block it refers to is in Phase 2.

One separate read-only GLM call, made with the problem only, so GLM forms its view before it sees yours. It is advice, not a verdict. Run it even when the user brought an existing plan; skip it only with `blind=off`. It does not count towards `MAX_ROUNDS`.

**The blind prompt** must contain neither Claude's plan nor any hint of Claude's preferred approach (state settled points as requirements, without your recommendation or reasoning; decisions the user locked by accepting all of Claude's remaining recommendations go in as open questions, not as settled requirements). Put neutral facts from the research brief and this session's decision records in the prompt and forbid those files; older decision records stay readable as constraints:

> Give an independent first opinion on how to approach a task, before you see any plan. Goal: <...>. Constraints: <...>. Requirements settled with the user: <...>. Relevant files to read: <...>. You are read-only: you may Read/Grep/Glob but cannot edit or run anything. Scope: read only the files this task needs; do NOT Grep/Glob over large data or store directories; do NOT read `.env` or any secret/credential file — everything you read is sent to z.ai. Find code with Grep first; read files over 500 lines only by line range (offset/limit). Safe mode does not load CLAUDE.md, so first read these sections: <CLAUDE.md files and sections, or "none">. Do NOT read or search <PLAN_FILE, LOG_FILE, the user's own plan file, the research brief, any decision record written in this session — resolved paths of those that exist; drop this sentence if none do>. Answer in prose and write no code: your recommended approach, the main alternatives and why you rejected them, and the top risks. Then give `## Coverage` (files and line ranges you actually read) and `## Limits` (what you could not check or only assumed, or the word `none`). Give no verdict line.

**Before the call:** read the relevant code and settle your approach, stated in a short chat note; it does not go in the log or plan until GLM has finished.

**The call:** use the Round 1 block exactly — same environment pins, flags, preflight, background launch, timeout, output handling and `modelUsage` check. Only two things differ: the prompt (`$BLIND_PROMPT` instead of `$REVIEW_PROMPT`, filled the same way) and its own stamped output files (`/tmp/glm-blind.$STAMP.jsonl` and `.err`, echoed the same way). On `error_max_turns`, ask it to finish the opinion, still with no verdict. If the call fails, stop and tell the user. Never resume this session for a review round: Round 1 starts fresh.

**Afterwards:**
1. Always list the tool calls of every blind-session stream (command under "Coverage and limits") and log every file claimed in its Coverage but never opened. If GLM read or searched a forbidden file, or a Grep/Glob result exposed one, log the opinion as **not blind**.
2. Compare: agreements, differences, what you adopted or rejected and why. Check GLM's claims against the real files. Never change a requirement the user settled without asking them.
3. Start this run's header in `LOG_FILE` (see below), then append under `## Blind opinion` GLM's reply (with its Coverage and Limits) and your comparison.

### Lock the plan
When the decision map is fully checked, you're aligned and the blind opinion is logged (or `blind=off`), **write `PLAN_FILE`**:

```markdown
# Plan: <task>
_Locked via il-claudeGLM-loop — by Claude + <user>_

## Goal
<one paragraph — reflects what the interrogation actually settled>

## Approach
<numbered, concrete steps>

## Key decisions & tradeoffs
<the contestable choices the interrogation resolved — name them so GLM has something to bite; link any ADRs; mark any locked via the escape hatch>

## Toolchain
<only when the skill inventory scan matched something — which installed skills the build MUST load and follow, plus any generator skills or MCP capabilities the build depends on. Omit entirely on no matches. Reviewable like everything else: GLM should attack unused relevant skills and unjustified inclusions alike>

## Assumptions
<the confirmed ledger — with sources>

## Risks / open questions
<anything still genuinely open>

## Out of scope
<bounds the interrogation established>
```

Start this run's header in `LOG_FILE`, unless the blind opinion step already did. Each run gets a new dated task header: append to an existing file, never delete or overwrite it; only hashes under the current header count.
```markdown
# Plan Review Log: <task> — <YYYY-MM-DD HH:MM>
Phases 0-1 (recon + interrogation) complete — requirements settled with the user. MAX_ROUNDS=<n>.
```

---

## PHASE 2 — REVIEW (Claude ↔ GLM)

Hand the locked plan to GLM-5.4 for adversarial review. GLM runs through the Claude Code CLI pointed at z.ai's Anthropic-compatible endpoint — same repo-reading, same read-only guarantee, same cross-round session memory.

### Prerequisites (verify once, fast)
- Claude Code CLI installed (`claude --version`) — it is the harness that runs the GLM reviewer.
- **POSIX shell required.** The invocations below use env-var prefixes, `/tmp`, and `< /dev/null`. Git Bash (Windows), macOS, or Linux. They do not run in cmd or PowerShell.
- A z.ai API key on a GLM Coding plan, exported as `ZAI_API_KEY` (never hardcoded). Endpoint `https://api.z.ai/api/anthropic`, model `glm-5.4`.
- **Preflight, every run:** `[ -n "$ZAI_API_KEY" ]` or hard stop, then the direct ping in the Round 1 block (~3 s): `200` = key and endpoint fine, anything else = stop and surface the code. Cheap, fails fast. (The `ANTHROPIC_MODEL="glm-5.4"` pin works as is and needs no alias mapping — keep it pinned, dropping it risks a silent fallthrough to Claude.)
- **Cross-provider note:** run your MAIN Claude Code session as normal Claude (Anthropic) so the reviewer is a genuinely different model. Launch the whole session under GLM and both sides are GLM — the cross-model check is gone.
- **Echo before the first GLM call** (blind or Round 1) so the user can confirm who is reviewing: model (`glm-5.4`), endpoint, and `claude --version`.
- On auth/model/endpoint error, surface `$ERR` to the user — do NOT silently retry.
- **Objective identity proof (verified on the gate run):** the response JSON carries `modelUsage` keyed by the model that actually served the request — a real GLM round shows `{"glm-5.4": {...}}`. Assert that key rather than asking the session to describe itself; models misidentify themselves, and a read-only reviewer has no Bash to echo its own env.
- **The stderr line `[claude-code:unrecognized_model] {"model":"glm-5.4","query_source":"sdk"}` is a benign warning (verified).** It is printed on EVERY call, including fully successful ones (a successful ping returned "pong" with `modelUsage` `{"glm-5.4"}` and still printed it). It is NOT a bad-key signature — never diagnose from it, or from a hang. Bad key / wrong endpoint is diagnosed only by the direct ping (non-200).
- **Empty output after a timeout = "cap too short OR stalled", not "bad key".** A real plan review is slow: a re-review of a mid-size plan plus one 480-line script took 760 s wall / 43 turns / 42 read-only tool calls, and the old 600 s cap killed that same review with exit 124. Use the stream file (see Round 1) to tell "still working" from "stalled".
- **Safe mode:** `--safe-mode` turns off CLAUDE.md, skills, plugins, hooks and MCP, so no hooks or plugins run in the headless GLM session; the review prompt must name whatever project rules the reviewer needs.
- **Quota:** before the first GLM call and after the last run `python F:/____IL_CPP/Claude_Usage/get_zai.py` (prints `5h%|week%|5h reset|week reset`) and report the difference. If the script is absent, skip silently.
- Optional shortcut: if a `glm` launcher is on PATH that already exports `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL`, replace the `ANTHROPIC_*= ... claude` prefix with just `glm`.

### Tunables (read from args, else default)
| Var | Default | Meaning |
|-----|---------|---------|
| `MAX_ROUNDS` | `5` | Hard cap on review rounds. The loop ALWAYS terminates here; only the user can grant one extra round. |
| `PLAN_FILE` | `PLAN.md` | The plan Phase 1 produced. |
| `LOG_FILE` | `PLAN-REVIEW-LOG.md` | Append-only argument transcript. The artifact. |
| `TIMEOUT_MS` | `1200000` | Ceiling per headless call (shell `timeout 1200`). Real reviews run 10+ min; raise further for large-repo or deep reviews rather than treating a slow review as a failure. |
| `blind` | `on` | Blind first opinion before `PLAN.md` is written; `off` skips it. |
| `research` | ask | `none` / `web` / `deep` — pre-answers the Phase 0 research gate. |

If invoked with e.g. `rounds=3`, use that for `MAX_ROUNDS`. Echo resolved values before starting.

### The review prompt (sent each round)
> You are an adversarial reviewer for an implementation plan. Be skeptical and specific — your job is to find what breaks, not to be agreeable. Read the plan at `<PLAN_FILE>` (and `CONTEXT.md`/ADRs for domain language, if present) and any repo files you need (you are read-only: you may Read/Grep/Glob but cannot edit or run anything). Identify concrete flaws: security holes, race conditions, missing edge cases, schema conflicts, wrong assumptions, observability gaps, simpler alternatives. For each, give a one-line fix. Tag every finding `[HIGH]` (would break in production, cause data loss or a security hole, or block the core goal), `[MED]` (a real problem worth fixing but not a blocker), or `[LOW]` (nice-to-have / polish). Do NOT modify any files. Approval is severity-gated, not perfection-gated. Before the verdict line give two sections: `## Coverage` (the files and line ranges you actually read, and the plan sections you checked) and `## Limits` (what you could not check or only assumed, or the word `none`). End your reply with EXACTLY one line: `VERDICT: REVISE` if any `[HIGH]` finding remains, otherwise `VERDICT: APPROVED`. When you approve, still list any remaining `[MED]`/`[LOW]` items as non-blocking follow-ups — but do NOT withhold approval for them. Scope: read only the files this plan needs (name them for GLM in the prompt); do NOT Grep/Glob over large data or store directories; do NOT read `.env` or any secret/credential file — everything you read is sent to z.ai. Find code with Grep first; read files over 500 lines only by line range (offset/limit). Safe mode does not load CLAUDE.md, so first read these sections: <Claude names the CLAUDE.md files and sections here, or "none">.

(On greenfield there are no repo files — GLM reviews `PLAN_FILE` and its `## Assumptions` section on their own merits; the assumption sources give it something concrete to attack.)

### Round 1 — fresh session

Before launching this and every later round, log the plan hash (see "Plan hash" below). Fill every prompt (review, blind, every resume) from a quoted heredoc in the same Bash call as the launch, because backticks inside double quotes are executed; write the resolved `PLAN_FILE`/`LOG_FILE` paths into it. Round 1 never resumes the blind session.

Claude Code's Bash tool caps foreground calls at 600000 ms, so run every round with `run_in_background: true` — the harness notifies on exit; do not poll.

```bash
[ -n "$ZAI_API_KEY" ] || { echo "ZAI_API_KEY unset — refusing to run"; exit 1; }
# Preflight ping (~3 s): 200 = key + endpoint fine. Anything else -> STOP, surface the code.
NO_PROXY='*' curl -s -m 30 -o /dev/null -w '%{http_code}\n' https://api.z.ai/api/anthropic/v1/messages -H "x-api-key: $ZAI_API_KEY" -H "anthropic-version: 2023-06-01" -H "content-type: application/json" -d '{"model":"glm-5.4","max_tokens":5,"messages":[{"role":"user","content":"ping"}]}'
STAMP=$(date +%s)-$$
OUT=/tmp/glm-verdict.$STAMP.jsonl
ERR=/tmp/glm-verdict.$STAMP.err
rm -f "$OUT" "$ERR"
echo "OUT=$OUT ERR=$ERR"   # ECHO IT — a later Bash call is a new shell and $$ differs

REVIEW_PROMPT=$(cat <<'EOF'
<the review prompt, filled in>
EOF
)

ANTHROPIC_BASE_URL="https://api.z.ai/api/anthropic" \
ANTHROPIC_AUTH_TOKEN="$ZAI_API_KEY" \
ANTHROPIC_MODEL="glm-5.4" \
ANTHROPIC_DEFAULT_OPUS_MODEL="glm-5.4" \
ANTHROPIC_DEFAULT_SONNET_MODEL="glm-5.4" \
ANTHROPIC_DEFAULT_HAIKU_MODEL="glm-5.4" \
ANTHROPIC_SMALL_FAST_MODEL="glm-5.4" \
CLAUDE_CODE_SUBAGENT_MODEL="glm-5.4" \
NO_PROXY="*" \
timeout 1200 claude -p "$REVIEW_PROMPT" \
  --output-format stream-json --verbose \
  --safe-mode --tools "Read,Grep,Glob" --max-turns 60 \
  --allowedTools "Read Grep Glob" \
  < /dev/null > "$OUT" 2>"$ERR"
```

Then read `$OUT` — the literal path echoed above, **not** a recomputed `$STAMP`. It is a `.jsonl` stream; the final line with `"type":"result"` carries `session_id` (→ `SESSION_ID`), `result` (the critique, ending with the VERDICT line), `is_error`, `num_turns`, `duration_ms`, `modelUsage`. Extract with a short python json loop, e.g. `python -c "import json,sys; r=[x for x in map(json.loads,filter(str.strip,open(sys.argv[1]))) if x.get('type')=='result'][-1]; print(r['session_id'],r.get('subtype'),r['is_error'],r['num_turns'],list(r['modelUsage'])); print(r.get('result',''))" "$(cygpath -w "$OUT")"`. A `result` line with `subtype` `error_max_turns` is not a failed run: resume its `session_id` (same session, same flags), asking GLM to finish the review and give the verdict. If there is no `result` line, or `is_error` is true for any other reason, the run failed — print `$ERR` and the tail of `$OUT` and STOP; do not retry blind. Exit 124 = cap hit, not proof of a bad key.

**Mid-run progress (only if a stall is suspected, not as polling):** the stream is written live — count `"type":"tool_use"` blocks in the `type=="assistant"` lines; `system`/`thinking_tokens` lines show the session is alive.

`2>"$ERR"` (not `/dev/null`) keeps the error text; it always contains the benign `unrecognized_model` warning — ignore that line. `< /dev/null` gives immediate stdin EOF so nothing blocks under a non-interactive driver.

### Rounds 2..MAX — resume the SAME session (GLM remembers its prior critiques)

```bash
RESUME_PROMPT=$(cat <<'EOF'
I revised the plan. Re-review <PLAN_FILE> — check whether your prior findings are addressed and flag anything new. Same rules, still read-only, same scope limits (only files you need, no Grep/Glob over large data/store dirs, never .env/secret files). Grep first; read files over 500 lines only by line range. CLAUDE.md is not loaded (safe mode), sections you must read: <Claude names the files and sections here, or none>. Before the verdict line give a ## Coverage section (files and line ranges you actually read, plan sections checked) and a ## Limits section (what you could not check or only assumed, or the word none). The VERDICT line stays the exact last line. Apply the same severity gate: VERDICT: REVISE only if a [HIGH] issue remains, otherwise VERDICT: APPROVED with any [MED]/[LOW] items listed as non-blocking follow-ups.
EOF
)
ANTHROPIC_BASE_URL="https://api.z.ai/api/anthropic" \
ANTHROPIC_AUTH_TOKEN="$ZAI_API_KEY" \
ANTHROPIC_MODEL="glm-5.4" \
ANTHROPIC_DEFAULT_OPUS_MODEL="glm-5.4" \
ANTHROPIC_DEFAULT_SONNET_MODEL="glm-5.4" \
ANTHROPIC_DEFAULT_HAIKU_MODEL="glm-5.4" \
ANTHROPIC_SMALL_FAST_MODEL="glm-5.4" \
CLAUDE_CODE_SUBAGENT_MODEL="glm-5.4" \
NO_PROXY="*" \
timeout 1200 claude -p "$RESUME_PROMPT" \
  --resume "$SESSION_ID" \
  --output-format stream-json --verbose \
  --safe-mode --tools "Read,Grep,Glob" --max-turns 60 \
  --allowedTools "Read Grep Glob" \
  < /dev/null > "$OUT2" 2>"$ERR2"
```

(`$OUT2`/`$ERR2` are new stamped `.jsonl`/`.err` paths, echoed the same way; run with `run_in_background: true`.)

**Re-read `session_id` from every round's final `"type":"result"` line and resume that id next round.** Do not pin round 1's id for the whole loop: `--resume` can fork and hand back a new id, and resuming a stale one silently drops every intermediate finding — exactly the memory the loop exists for.

**Read-only guarantee:** in headless `-p` mode there is no interactive approver, so any tool NOT in `--allowedTools` is auto-denied. Whitelisting only `Read Grep Glob` means GLM can read the plan and the repo but cannot Edit, Write, or run Bash — read-only every round, by construction. Unlike the Codex original there is NO separate resume gotcha: the same flags apply to round 1 and every resume.

**Timeout guard (both rounds):** run every `claude -p` call under shell `timeout 1200` (`TIMEOUT_MS`; `gtimeout` on macOS) so a stall fails loud. The Bash tool's foreground cap is 600000 ms, so launch with `run_in_background: true` and wait for the exit notification. If the cap trips, treat it as a failed run — stop and tell the user.

**Windows path gotcha:** Git Bash `/tmp` resolves to `C:\Users\<user>\AppData\Local\Temp`. Windows-native tools (python, node) cannot open it under the `/tmp` name — convert with `cygpath -w` or use the Windows path when reading these files outside bash.

### Each round, after GLM returns

**Plan hash — approval is bound to it.**
- Before launching every review round, run `sha256sum "<PLAN_FILE>" | cut -c1-64` (forward-slash path: a backslash path puts a `\` before the hash; compare only the 64 hex characters) and append `## Round <n> — GLM` with `plan sha256: <full hash>` to `LOG_FILE`. Every Bash call is a new shell: compare against the logged or echoed value, never a shell variable. Only hashes under this run's header count.
- When the round returns, recompute. A different value means the plan changed mid-review and the verdict does not count, but its findings are still considered: log that, weigh them as under `REVISE`, then re-run the round on the current plan (it counts towards `MAX_ROUNDS`).
- On a valid `APPROVED`, log `approved: <plan path> sha256=<full hash>`.
- Whenever the user accepts a plan, log `accepted: <plan path> sha256=<full hash> status=approved` if the hash equals the `approved:` one, else `status=accepted unapproved`. Never call the second kind approved.
- Immediately before any build starts, recompute and compare with the last `accepted:` hash. On a mismatch that acceptance and the approval are void: tell the user, then re-review, or log a new acceptance as `accepted unapproved`.
- **No approval left:** when `MAX_ROUNDS` is used up without a valid approval (deadlock, plan changed in the last round, or approval voided later), stop and offer the user three choices: one extra round they explicitly grant, accept the current plan as unapproved, or stop.
- `[MED]`/`[LOW]` follow-ups stay in `LOG_FILE`. Editing `PLAN_FILE` for one voids the approval too.

**Coverage and limits.**
- A reply without `## Coverage` or `## Limits`: resume the same session once (same flags, new stamped files, re-read `session_id`), asking only for the missing section. It is not a new round and the verdict already given stands. Still missing: log `coverage unknown`.
- List the tool calls (below) of every stream file of the session so far (all rounds and every max-turns, missing-section and verdict resume; one literal path argument each) and log every file claimed in Coverage but never opened. A failed Read does not count as opened, nor does a name that only appears in a Glob listing.

```bash
python -c "import json,sys; B=[b for f in sys.argv[1:] for x in map(json.loads,filter(str.strip,open(f,encoding='utf-8'))) if x.get('type') in ('assistant','user') and isinstance(x['message']['content'],list) for b in x['message']['content']]; T={b['id']:b for b in B if b.get('type')=='tool_use'}; [print(b['name'],json.dumps(b['input'])) for b in T.values()]; [print('RESULT',u['name'],'ERROR' if b.get('is_error') else 'ok',json.dumps(u['input'].get('file_path') if u['name']=='Read' else b.get('content'))) for b in B if b.get('type')=='tool_result' for u in [T.get(b['tool_use_id'],{})] if u.get('name') in ('Read','Grep','Glob')]" "$(cygpath -w "$OUT")"
```

**Then:**
1. Append the full `.result` critique under this round's `## Round <n> — GLM` heading in `LOG_FILE`. Recompute the plan hash; on a mismatch the verdict does not count: still weigh its findings as under `REVISE`, skip step 2, increment the round and go to step 3.
2. Grep the last line for the verdict. If it is not one of the two exact verdicts, resume once asking for the verdict line only (same flags, new stamped files, re-read `session_id`); still missing: the round is not approved, treat it as `REVISE`.
   - `VERDICT: APPROVED` → log the approved hash and break to Resolution (converged). Copy any `[MED]`/`[LOW]` follow-ups into `LOG_FILE` under `### Non-blocking follow-ups` so they're not lost.
   - `VERDICT: REVISE` → Claude decides **what's actually worth acting on** (Claude is final arbiter — GLM advises, doesn't command). Revise `PLAN_FILE`. Append `### Claude's response` to `LOG_FILE`: what changed, what was rejected, why. Increment round.
3. If round > `MAX_ROUNDS` → break to Resolution (no approval left).

### Resolution (you sign off — final gate)
- **APPROVED:** present the final `PLAN_FILE`, a 3-bullet summary of what the loop improved, the round count and the short hash (first 12 characters of the approved one). State the limits to the user: GLM's `Limits`, any `coverage unknown`, and files claimed but never opened. An approval with important files unread is reported as **partial coverage**. Ask: *"Interrogated + survived N rounds of GLM. Claude implements it now, or stop here?"* On a yes, log the `accepted:` line, then code. **No code is written during Phases 0-2.**
- **`MAX_ROUNDS` used up without a valid approval:** do NOT fake convergence. List each unresolved point + Claude's counter-position, state the limits here too, and offer the three choices under "No approval left". A flagged disagreement beats a false "approved."

---

## PHASE 3 (optional) — BUILD (Claude alone)

Before anything else, recompute the plan hash and compare it with the last `accepted:` one (see "Plan hash"); this also applies to a build started straight from the Resolution gate. Claude implements the accepted plan directly. GLM is not involved: it never writes, edits or builds code, and never reviews the diff (user rule 2026-09-29). `il-glm-build` is disabled.

### Claude verifies its own build

After implementing, Claude runs the tests/checks the plan names and reports evidence (test output, exit codes, grep counts — per the user's rules). Append to `LOG_FILE` under `## Phase 3 — Build`: what was built, the checks run and their results. Present the summary alongside the final diff at the human gate.

---

## Hard rules
- GLM is a read-only plan critic that also gives a blind opinion on the approach before the plan (user decision 2026-12-22) — it never writes, edits or builds code and never reviews code or diffs; Claude implements every change (user rule 2026-09-29).
- Phases run in order: 0 → 1 → 2. Don't write `PLAN.md` until the interrogation has actually resolved the decision map with the user (or they invoked the escape hatch) and the blind opinion is logged (or `blind=off`).
- The assumptions ledger is presented ONCE as a batch — never drip assumptions as individual questions.
- GLM is read-only on EVERY call — whitelist only `Read Grep Glob`: blind opinion, round 1 and every resume. It never writes during Phases 0-2.
- Never run a round with an empty `ZAI_API_KEY`, and never skip the preflight ping — fail fast on anything but a 200.
- Scope the reviewer in the prompt: name the files it needs, forbid Grep/Glob over large data/store directories, forbid reading `.env`/secret files — anything GLM reads is sent to z.ai.
- Re-read `session_id` each round; never pin round 1's id for the whole loop.
- Capture stamped temp paths once and echo them; every orchestrator step is a new shell where `$$` differs.
- The loop ALWAYS terminates at `MAX_ROUNDS`, plus only the extra rounds the user explicitly grants.
- Claude is final arbiter on every REVISE — incorporate good critiques, reject bad ones *with a logged reason*. Don't cave to everything (defeats the cross-model check) and don't ignore it (defeats the point).
- Code only after the user's final sign-off, and only on the plan hash in the last `accepted:` log line.
- `LOG_FILE` is the deliverable — keep the whole argument.
- `CONTEXT.md` stays a glossary only — never implementation details.

## What NOT to do
- Don't invoke this skill to review code, and don't hand any code (pre-existing or newly built) to GLM. It reads repo files only as context for a plan or an approach.
- Don't run the main session under GLM — then both sides are GLM and the whole premise collapses.
- Don't let GLM edit files during review. Read-only, always.
- Don't skip Phase 1 — the interrogation is half the value.
- Don't ask questions the recon already answered, and don't ask a load-bearing-format question whose "if we guess wrong" is weak — demote it to the cosmetic batch.
- Don't turn Phase 0 into a research project on a medium-stakes task — the research gate exists so the user picks the depth.
- Don't `2>/dev/null` the headless calls — you lose the only diagnostic you get when auth fails.
