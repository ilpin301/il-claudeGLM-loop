---
name: il-glm-review
description: A standalone adversarial PLAN-review loop where Claude Code (planner and sole implementer) and GLM-5.4 (read-only critic) tag-team an implementation plan before any code is written. Use this when you ALREADY have a plan or a clear idea and just want the cross-model stress-test — no requirements interview first. Claude drafts/loads the plan into PLAN.md, GLM reviews it read-only (headless `claude -p` pointed at z.ai) and returns VERDICT:APPROVED or VERDICT:REVISE under a severity gate, Claude revises and re-submits to the SAME GLM session (context preserved) until APPROVED or a configurable MAX_ROUNDS cap is hit. Human approves the converged plan before code. Use when the user says "/il-glm-review", "glm review my plan", "have GLM review my plan", "argue this plan with GLM", "adversarial plan review", "make Claude and GLM argue over the plan", or is about to build something high-stakes (auth, schema, concurrency, migrations, payments) and wants a second-model sanity check on the PLAN before implementation. For a guided requirements interview BEFORE the review, use /il-claudeGLM-loop instead. NOT for reviewing already-written CODE and NOT for trivial changes.
---

# il-glm-review — Adversarial Plan-Review Loop

_Rewrite of `codex-review` from [claudex-loop](https://github.com/chaseai-yt/claudex-loop) by Chase AI (MIT), with OpenAI Codex replaced by GLM-5.4. See `THIRD-PARTY-NOTICES.md`._

Two models, one plan, a bounded argument. **Claude is the planner, builder and orchestrator. GLM-5.4 is a read-only plan critic that also gives a blind opinion on the approach before the plan**; it can read the repo and the plan but cannot touch a single file. In the review they communicate strictly through `PLAN.md` + a GLM session that persists across rounds; the blind opinion is a separate session. The human enters at exactly two points: kickoff and final sign-off (plus a void approval, if the plan changed after sign-off).

This is a **deliberate, high-stakes tool** — reach for it on auth, data models, concurrency, migrations, payments, anything expensive to get wrong. Skip it for obvious/cheap work.

## Prerequisites (verify once, fast)

- Claude Code CLI installed (`claude --version`) — it is the harness that runs the GLM reviewer.
- **POSIX shell required.** Env-var prefixes, `/tmp`, `< /dev/null` — Git Bash (Windows), macOS, or Linux. Not cmd, not PowerShell.
- z.ai API key on a GLM Coding plan, exported as `ZAI_API_KEY` (never hardcoded). Endpoint `https://api.z.ai/api/anthropic`, model `glm-5.4`.
- **Preflight, every run:** `[ -n "$ZAI_API_KEY" ]` or hard stop, then the direct ping in the Round 1 block (~3 s): `200` = key and endpoint fine, anything else = stop and surface the code. Cheap, fails fast. (The `ANTHROPIC_MODEL="glm-5.4"` pin works as is and needs no alias mapping — keep it pinned, dropping it risks a silent fallthrough to Claude.)
- **Cross-provider note:** run your MAIN session as normal Claude (Anthropic). If the whole session runs under GLM, both sides are GLM and the cross-model check is gone.
- **Echo before the first GLM call** (blind or Round 1): model (`glm-5.4`), endpoint, `claude --version`. If the user objects, stop before burning a round.
- On auth/model/endpoint error, surface `$ERR` — do NOT silently retry.
- **Objective identity proof (verified on the gate run):** the response JSON carries `modelUsage` keyed by the model that actually served the request — a real GLM round shows `{"glm-5.4": {...}}`. Assert that key rather than asking the session to describe itself; models misidentify themselves, and a read-only reviewer has no Bash to echo its own env.
- **The stderr line `[claude-code:unrecognized_model] {"model":"glm-5.4","query_source":"sdk"}` is a benign warning (verified).** It is printed on EVERY call, including fully successful ones (a successful ping returned "pong" with `modelUsage` `{"glm-5.4"}` and still printed it). It is NOT a bad-key signature — never diagnose from it, or from a hang. Bad key / wrong endpoint is diagnosed only by the direct ping (non-200).
- **Empty output after a timeout = "cap too short OR stalled", not "bad key".** A real plan review is slow: a re-review of a mid-size plan plus one 480-line script took 760 s wall / 43 turns / 42 read-only tool calls, and the old 600 s cap killed that same review with exit 124. Use the stream file (see Round 1) to tell "still working" from "stalled".
- **Safe mode:** `--safe-mode` turns off CLAUDE.md, skills, plugins, hooks and MCP, so no hooks or plugins run in the headless GLM session; the review prompt must name whatever project rules the reviewer needs.
- **Quota:** before the first GLM call and after the last run `python F:/____IL_CPP/Claude_Usage/get_zai.py` (prints `5h%|week%|5h reset|week reset`) and report the difference. If the script is absent, skip silently.
- Optional shortcut: a `glm` launcher on PATH that already exports `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL` can replace the `ANTHROPIC_*= ... claude` prefix.

## Tunable variables (read from skill args, else default)

| Var | Default | Meaning |
|-----|---------|---------|
| `MAX_ROUNDS` | `5` | Hard cap on review rounds. The loop ALWAYS terminates here; only the user can grant one extra round. |
| `PLAN_FILE` | `PLAN.md` | Where the evolving plan lives (repo root). |
| `LOG_FILE` | `PLAN-REVIEW-LOG.md` | Append-only transcript of the argument. The artifact. |
| `TIMEOUT_MS` | `1200000` | Ceiling per headless call (shell `timeout 1200`). Real reviews run 10+ min; raise further for large repos rather than calling a slow review a failure. |
| `blind` | `on` | Blind first opinion before Claude drafts the plan; `off` skips it. |

If invoked with e.g. `rounds=3`, use that for `MAX_ROUNDS`. Echo the resolved values before starting.

## Flow

### Step 0 — Kickoff (human gate #1)

The invocation is the kickoff. Confirm scope in one line: what is being planned. If the user gave no task, ask for it (one question). Then proceed — no round-by-round approvals; the human gate is at the end.

### Blind first opinion (before Step 1, unless `blind=off`)

Runs **before Claude drafts the plan**; the Round 1 block it refers to is in Step 2.

One separate read-only GLM call, made with the problem only, so GLM forms its view before it sees yours. It is advice, not a verdict. Run it even when the user brought an existing plan; skip it only with `blind=off`. It does not count towards `MAX_ROUNDS`.

**The blind prompt** must contain neither Claude's plan nor any hint of Claude's preferred approach (state settled points as requirements, without your recommendation or reasoning; decisions the user locked by accepting all of Claude's remaining recommendations go in as open questions, not as settled requirements). Put neutral facts from the research brief and this session's decision records in the prompt and forbid those files; older decision records stay readable as constraints:

> Give an independent first opinion on how to approach a task, before you see any plan. Goal: <...>. Constraints: <...>. Requirements settled with the user: <...>. Relevant files to read: <...>. You are read-only: you may Read/Grep/Glob but cannot edit or run anything. Scope: read only the files this task needs; do NOT Grep/Glob over large data or store directories; do NOT read `.env` or any secret/credential file — everything you read is sent to z.ai. Find code with Grep first; read files over 500 lines only by line range (offset/limit). Safe mode does not load CLAUDE.md, so first read these sections: <CLAUDE.md files and sections, or "none">. Do NOT read or search <PLAN_FILE, LOG_FILE, the user's own plan file, the research brief, any decision record written in this session — resolved paths of those that exist; drop this sentence if none do>. Answer in prose and write no code: your recommended approach, the main alternatives and why you rejected them, and the top risks. Then give `## Coverage` (files and line ranges you actually read) and `## Limits` (what you could not check or only assumed, or the word `none`). Give no verdict line.

**Before the call:** read the relevant code and settle your approach, stated in a short chat note; it does not go in the log or plan until GLM has finished.

**The call:** use the Round 1 block exactly — same environment pins, flags, preflight, background launch, timeout, output handling and `modelUsage` check. Only two things differ: the prompt (`$BLIND_PROMPT` instead of `$REVIEW_PROMPT`, filled the same way) and its own stamped output files (`/tmp/glm-blind.$STAMP.jsonl` and `.err`, echoed the same way). On `error_max_turns`, ask it to finish the opinion, still with no verdict. If the call fails, stop and tell the user. Never resume this session for a review round: Round 1 starts fresh.

**Afterwards:**
1. Always list the tool calls of every blind-session stream (command under "Coverage and limits") and log every file claimed in its Coverage but never opened. If GLM read or searched a forbidden file, or a Grep/Glob result exposed one, log the opinion as **not blind**.
2. Compare: agreements, differences, what you adopted or rejected and why. Check GLM's claims against the real files. Never change a requirement the user settled without asking them.
3. Start this run's header in `LOG_FILE` (see below), then append under `## Blind opinion` GLM's reply (with its Coverage and Limits) and your comparison.

### Step 1 — Claude plans

Do real planning from the approach settled before the blind call (with `blind=off`, read the relevant code first), surfacing decisions and tradeoffs. Then write `PLAN_FILE`:

```markdown
# Plan: <task>
_Round 0 — initial draft by Claude_

## Goal
<one paragraph>

## Approach
<numbered steps, concrete>

## Key decisions & tradeoffs
<the contestable choices — name them explicitly so GLM has something to bite>

## Risks / open questions
<what you're unsure about>

## Out of scope
<bounds>
```

Start this run's header in `LOG_FILE`, unless the blind opinion step already did. Each run gets a new dated task header: append to an existing file, never delete or overwrite it; only hashes under the current header count.
```markdown
# Plan Review Log: <task> — <YYYY-MM-DD HH:MM>
MAX_ROUNDS=<n>.
```

Show the user the plan inline and say you're sending it to GLM for adversarial review.

### Step 2 — The loop

Maintain `ROUND` (start 1) and `SESSION_ID` (empty until round 1 returns; never the blind session's id).

**The review prompt** sent each round:

> You are an adversarial reviewer for an implementation plan. Be skeptical and specific — your job is to find what breaks, not to be agreeable. Read the plan at `<PLAN_FILE>` and any repo files you need (you are read-only: you may Read/Grep/Glob but cannot edit or run anything). Identify concrete flaws: security holes, race conditions, missing edge cases, schema conflicts, wrong assumptions, observability gaps, simpler alternatives. For each, give a one-line fix. Tag every finding `[HIGH]` (would break in production, cause data loss or a security hole, or block the core goal), `[MED]` (a real problem worth fixing but not a blocker), or `[LOW]` (nice-to-have / polish). Do NOT modify any files. Approval is severity-gated, not perfection-gated. Before the verdict line give two sections: `## Coverage` (the files and line ranges you actually read, and the plan sections you checked) and `## Limits` (what you could not check or only assumed, or the word `none`). End your reply with EXACTLY one line: `VERDICT: REVISE` if any `[HIGH]` finding remains, otherwise `VERDICT: APPROVED`. When you approve, still list any remaining `[MED]`/`[LOW]` items as non-blocking follow-ups — but do NOT withhold approval for them. Scope: read only the files this plan needs (name them for GLM in the prompt); do NOT Grep/Glob over large data or store directories; do NOT read `.env` or any secret/credential file — everything you read is sent to z.ai. Find code with Grep first; read files over 500 lines only by line range (offset/limit). Safe mode does not load CLAUDE.md, so first read these sections: <Claude names the CLAUDE.md files and sections here, or "none">.

**Round 1** (creates a fresh session, never the blind one). Before launching this and every later round, log the plan hash (see "Plan hash" below). Fill every prompt (review, blind, every resume) from a quoted heredoc in the same Bash call as the launch, because backticks inside double quotes are executed; write the resolved `PLAN_FILE`/`LOG_FILE` paths into it. Claude Code's Bash tool caps foreground calls at 600000 ms, so run this call with `run_in_background: true` — the harness notifies on exit; do not poll.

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

Read `$OUT` — the literal path echoed above, never a recomputed `$STAMP`. It is a `.jsonl` stream; the final line with `"type":"result"` carries `session_id` (→ `SESSION_ID`), `result` (the critique, ending with the VERDICT line), `is_error`, `num_turns`, `duration_ms`, `modelUsage`. Extract with a short python json loop, e.g. `python -c "import json,sys; r=[x for x in map(json.loads,filter(str.strip,open(sys.argv[1]))) if x.get('type')=='result'][-1]; print(r['session_id'],r.get('subtype'),r['is_error'],r['num_turns'],list(r['modelUsage'])); print(r.get('result',''))" "$(cygpath -w "$OUT")"`. A `result` line with `subtype` `error_max_turns` is not a failed run: resume its `session_id` (same session, same flags), asking GLM to finish the review and give the verdict. No `result` line, or any other `.is_error` true → print `$ERR` and the tail of `$OUT`, STOP, tell the user. Exit 124 = cap hit, not proof of a bad key. No blind retry.

> **Mid-run progress (only if a stall is suspected, not as polling):** the stream is written live — count `"type":"tool_use"` blocks in the `type=="assistant"` lines; `system`/`thinking_tokens` lines show the session is alive.
>
> `2>"$ERR"` instead of `/dev/null` keeps the error text. It always contains the benign `unrecognized_model` warning — ignore that line. `< /dev/null` gives immediate stdin EOF so nothing blocks under a non-interactive driver.
>
> **Timeout guard:** every call runs under shell `timeout 1200` (`TIMEOUT_MS`; `gtimeout` on macOS). Because the Bash tool's foreground cap is 600000 ms, always launch with `run_in_background: true` and wait for the exit notification. If the cap trips, treat it as a failed run — stop, don't retry blind.
>
> **Windows path gotcha:** Git Bash `/tmp` is `C:\Users\<user>\AppData\Local\Temp`. Windows-native tools (python, node) can't open it as `/tmp` — use `cygpath -w` or the Windows path when reading these files outside bash.

**Rounds 2..MAX** (resume the SAME session — GLM remembers its earlier critiques, won't re-litigate settled points):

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

**Re-read `session_id` from every round's final `"type":"result"` line and resume that id next round.** `--resume` can fork and return a new id; pinning round 1's id would silently drop all intermediate findings — the exact session memory this loop exists for.

**Read-only guarantee:** in headless `-p` mode any tool absent from `--allowedTools` is auto-denied — there is no interactive approver to say yes. Whitelisting only `Read Grep Glob` makes GLM read-only by construction, round 1 and every resume alike. (The Codex original needed a separate `-c sandbox_mode` on resume; this port does not.)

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

**Each round, after GLM returns:**
1. Append the full critique under this round's `## Round <n> — GLM` heading in `LOG_FILE`. Recompute the plan hash; on a mismatch the verdict does not count: still weigh its findings as under `REVISE`, skip step 2, increment the round and go to step 3.
2. Grep the last line for the verdict. If it is not one of the two exact verdicts, resume once asking for the verdict line only (same flags, new stamped files, re-read `session_id`); still missing: the round is not approved, treat it as `REVISE`.
   - `VERDICT: APPROVED` → log the approved hash, break, go to Step 3 (converged). Copy any `[MED]`/`[LOW]` items into `LOG_FILE` under `### Non-blocking follow-ups`.
   - `VERDICT: REVISE` → Claude reads the critique, decides **what's actually worth acting on** (Claude has final say — GLM advises, it does not command). Revise `PLAN_FILE`. Append `### Claude's response` + what changed, what was rejected, why. Increment `ROUND`.
3. If `ROUND > MAX_ROUNDS` → break to Step 3 (no approval left).

### Step 3 — Resolution (human gate #2)

**If APPROVED:** present the final `PLAN_FILE`, a 3-bullet summary of what the argument improved, the round count and the short hash (first 12 characters of the approved one). State the limits to the user: GLM's `Limits`, any `coverage unknown`, and files claimed but never opened. An approval with important files unread is reported as **partial coverage**. Ask: *"Plan survived N rounds of GLM. Claude implements it now, or stop here?"* On a yes, log the `accepted:` line, then code. **No code is written during the loop.** Immediately before building, recompute the plan hash and compare (see "Plan hash"). Claude implements directly; GLM has no build role.

**If `MAX_ROUNDS` is used up without a valid approval:** do NOT fake convergence. List each unresolved point + Claude's counter-position, state the limits here too, and offer the three choices under "No approval left". A flagged disagreement beats a false "approved."

## Hard rules

- GLM is a read-only plan critic that also gives a blind opinion on the approach before the plan (user decision 2026-12-22) — it never writes, edits or builds code and never reviews code or diffs; Claude implements every change (user rule 2026-09-29).
- GLM is read-only on EVERY call — `--allowedTools "Read Grep Glob"`: blind opinion, round 1 and every resume. It never writes.
- Never run with an empty `ZAI_API_KEY`, and never skip the preflight ping — fail fast on anything but a 200.
- Scope the reviewer in the prompt: name the files it needs, forbid Grep/Glob over large data/store directories, forbid reading `.env`/secret files — anything GLM reads is sent to z.ai.
- Re-read `session_id` each round; never pin round 1's id for the whole loop.
- Capture stamped temp paths once and echo them; each orchestrator step is a new shell where `$$` differs.
- The loop ALWAYS terminates at `MAX_ROUNDS`, plus only the extra rounds the user explicitly grants.
- Claude is final arbiter on every REVISE — incorporate good critiques, reject bad ones *with a logged reason*.
- Code only after human gate #2, and only on the plan hash in the last `accepted:` log line.
- `LOG_FILE` is the deliverable — keep the whole argument.

## What NOT to do

- Don't use this to review existing code — this is a plan-review loop.
- Don't run the main session under GLM — both sides GLM defeats the point.
- Don't skip the log — the argument transcript is the most valuable artifact.
- Don't let GLM edit files. Read-only, always.
- Don't `2>/dev/null` — you throw away the only failure diagnostic.
