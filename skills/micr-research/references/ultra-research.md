# Ultra research

Start this workflow only when the user explicitly asks for **Ultra research**. A long deadline, a quoted phrase, a comparison of research modes, or a provider's `--mode ultra` does not activate it. For a request to check a hosted job alone, use [Existing runs](deep-research.md#existing-runs).

Begin directly with Ultra research before forming an answer or running Deep research. Do not start from a Deep research draft. Apply the [Deep research evidence rules](deep-research.md#starting-deep-research) and [source routes](../SKILL.md) throughout. A hosted report can enter as raw leads, never as a finished or verified answer. The coordinator owns the run directory, the budget, and the final delivery. Check [resource limits](#when-resources-are-limited) before dispatch.

## Set up the isolated run directory

Resolve ambiguous subjects before dispatch: overloaded names, unspecified versions or editions, overlapping scopes, implicit time windows, or undefined units and denominators. Ask one focused clarifying question when interactive and ambiguity materially changes the answer; otherwise state assumptions clearly and continue.

Classify the brief's **topology** (`Multi-part`, `Single-thesis`, or `Emergency`) and write `brief.md` inside a fresh run directory outside the project (or inside the allowed working directory when constrained):

```text
brief.md     Verbatim user question, resolved assumptions, topology, permitted & specialist routes, explicit caps, stop limits
manifest.md  Preservation Manifest: every user requirement plus unique verified facts, dates, tables, and URLs across workers
draft.md     The unified working report (edited surgically in place, never regenerated from memory)
redteam.md   Fresh Red-Team primary audit, surgical fix tickets, gap tickets, and consolidation tickets
state.md     Coordinator telemetry: topology, budget/clock, closed dead routes, pending hosted job IDs
workers/     Parallel researcher outputs and targeted gap-patch snippets
```

**Always include the exact verbatim user question inside `brief.md`.** Never paraphrase away specific constraints, metrics, time windows, or output requirements. Never store secrets or raw transcripts.

If the user imposed a tight total source cap (for example, `<= 24` documents across the whole run), add a neutral URL-indexed raw text folder `cache/` so workers can reuse already-fetched verbatim pages by exact URL without starving parallel discovery. Otherwise give each worker a generous independent source allowance.

## Dispatch, then rest

Every dispatch - discovery researchers, the Red-Team verifier, or targeted gap workers - follows the same three steps:

1. **Dispatch** every worker of the step at once, each with its full assignment, output path, and generous return time in that first message.
2. **Rest.** End your turn immediately with one line naming what is running. The host wakes you with a completion notice for each worker (in OpenCode, `<background-result ... state="completed">`). If the host has a blocking wait instead, use that. The coordinator's own file checks, calculations, merges, and edits all belong after the notices. If you wake while some workers are still running, reply with one line naming who is outstanding and make no tool call.
3. **Collect** once every worker of the step has a completion notice. Only then read outputs, edit files, or dispatch the next step.

The completion notice is the only sign that a worker has stopped. Until it arrives, a missing or unchanged file is normal: workers often write their output near the end. Anything you send a running worker, even a status question, interrupts its assignment and cuts its research short.

After the notice, repair only what is broken:

- **Notice received, output file missing or incomplete:** resume that worker once to write its file from the evidence it gathered, then rest.
- **Notice reports a failure, or twice the return time has passed without a notice:** dispatch one fresh replacement with the same assignment, then rest.
- **The replacement fails too:** record the missing role in `state.md` and continue with what exists.

## Step 1: Adaptive parallel discovery

Match worker topology to the brief instead of forcing every prompt into one shape. [Dispatch](#dispatch-then-rest) all Step 1 workers in parallel with clean, isolated contexts and no shared conclusions.

- **Multi-part or multi-domain brief** (3+ distinct sub-questions, domains, platforms, or technical subsystems): dispatch **3-5 parallel topical specialists** - each owning one deep slice and writing a complete, evidence-backed section file with inline primary URLs, exact figures/dates, and structured tables - **plus 1 cross-cutting generalist** covering the whole brief to investigate cross-part comparisons, synthesis frameworks, rival explanations, and blind spots between silos.
- **Single-thesis or tightly coupled brief** (one company, filing, legal case, historical needle, or 2-3 option comparison): dispatch **2 independent full-scope researchers** in parallel. Give **both** workers equal, complete brief scope and the same primary-source standards; vary only their starting search order or initial angle. Never handicap one worker as social-only or contrarian-only.
- **Emergency or immediate-harm brief** (acute medical emergency or active safety risk): dispatch **2 fast parallel full-scope researchers**, run Step 2 lossless merge preserving every emergency threshold, red flag, contact path, clinician question, and interim measure, check plain-language clarity, and deliver immediately (skip Step 3).

Apply these discovery rules across every worker:

- **Answer first, qualify second.** Where the user asks for a recommendation, ranking, TCO, or estimate and complete data is unavailable, commit to the best defensible conditional answer with explicit labeled assumptions and exact reversal conditions (what figure or fact would flip the decision). Never collapse a researched comparison into a hedged non-answer.
- **Execute before apologizing.** When a prompt asks for an exact calculation, dataset count, or open engine/tool evaluation that can be run locally with installed runtimes or public open packages within the user's constraints (Python math, local CLI/WASM, etc.), execute it directly instead of only documenting unavailable third-party APIs.
- **Source hygiene.** Use primary originals (official docs, filings, statutes, peer-reviewed studies, specifications, clinical guidelines) as primary proof. Use Reddit, X, and GitHub issues strictly for practitioner friction, real-world failure anecdotes, and live leads - never cite forums or social threads as primary evidence for hardware latency/power specs, statutory rules, financial figures, or medical thresholds. Skip social routes for pure statutory, academic, archival, or primary-filing briefs.

## Step 2: Lossless additive merge

Never discard a parallel researcher's work through winner-takes-all selection. Preserve every verified unique finding in `draft.md` without bolting duplicate sections together.

- **Multi-part topology:** Build `draft.md` directly from the specialist section files and the cross-cutting generalist's comparative framework. Write `manifest.md` listing every sub-question from `brief.md` plus every unique verified fact, exact date (day/month/year), figure, threshold, calculation, table, named framework/doctrine, and primary URL across all workers.
- **Full-scope peer topology:**
  1. Read the verbatim user question and both full drafts completely.
  2. Select the draft that answers more of the user's question with stronger concrete specifics, structured tables, and clearer decisions as the **spine** (never prefer a timid, over-hedged draft merely because it makes fewer claims). Copy the spine file directly to `draft.md`, stripping any internal title prefix (such as `Candidate Report:`).
  3. Write `manifest.md` containing: (a) every sub-question and requirement in the verbatim user question, (b) a numbered **Donor Delta Checklist** of every substantive unique item in the other draft that is absent or thinner in the spine (exact dates, figures, thresholds, TCO/math totals, named scholars/frameworks/doctrines, platform-specific workflows, regulatory rules, practical tips, tables, counter-evidence, and primary URLs), and (c) direct factual/numerical contradictions resolved toward the stronger primary source or flagged for Step 3 verification.
  4. **Surgically graft** every numbered Donor Delta item **in place** into `draft.md` (do not regenerate the whole file from memory).

Enforce these structure rules during the merge:

- **Fold, never bolt.** Integrate donor rows, scenarios, tariffs, or studies directly into the **single canonical table or section** covering that topic. Never append `"Alternative X model"`, `"Additional Y evidence"`, or parallel donor tables alongside the spine's equivalent section.
- **One opening verdict, zero trailing recaps.** Open with a concise `## Bottom line` (or `## Executive summary`) stating the direct answer and headline numbers before supporting analysis. Put each detailed argument, calculation, and table **once** in its canonical body section. Delete trailing recap chapters (`Final answer`, `Reconciliation summary`, `Comparative judgment`, `Evidence classification`) that restate earlier sections.
- **Preserve tables as tables.** Never compress financial metrics, product/platform specifications, or multi-option comparisons into continuous narrative paragraphs.
- **Calibrate explanations to the reader.** Do not define basic domain terms for expert prompts (e.g., defining mAP or INT8 for a senior ML engineer, or progressive disclosure for a UX lead); do explain technical/medical terms simply for lay or patient readers.

## Step 3: Fresh Red-Team audit and targeted gap patching

Skip Step 3 only for emergencies or when a user-set time/budget limit leaves no room.

[Dispatch](#dispatch-then-rest) **one fresh Red-Team verifier** who did none of Step 1 or Step 2, giving it ONLY `brief.md` (with the verbatim user question and limits) and `draft.md`. The verifier does **not** veto, score, or rewrite `draft.md`. It writes a compact `redteam.md` with exactly three bounded sections:

1. **Primary-source and math spot audit (top 5-8 load-bearing claims):** Re-open primary originals and repeat decisive calculations (or run permitted local executable checks) for the claims, dates, formulas, and table numbers that most affect the answer. Emit exact **surgical find-and-replace fixes** for confirmed errors. If a page is paywalled or unreachable, supply a brief inline qualification - never delete a sourced claim or hedge away a supported recommendation.
2. **High-impact user gap tickets (0-4 max):** Compare every sentence of the verbatim user question against `draft.md`. Open tickets ONLY for unanswered sub-questions, missing domain-standard specifics, unresolved material contradictions, or over-hedged non-answers where feasible checks can supply a concrete answer or conditional recommendation. Ignore peripheral side quests and unreachable private records.
3. **Consolidation and hygiene tickets (zero-loss):** Flag concrete defects only:
   - Restated conclusions, overlapping subsections, bolted duplicate models/tables, or trailing recap sections (name the exact sections to merge into one canonical home while preserving every unique fact, exact date, number, table, and URL).
   - Financial, numeric, or comparative data buried in prose that belongs in a structured Markdown table.
   - Missing answer-first opening, audience-mismatched definitions, or forum/Reddit/social links cited as primary technical, legal, financial, or medical evidence.

**Targeted micro-lookups:** If `redteam.md` opens 1-4 feasible gap tickets, [dispatch](#dispatch-then-rest) **1-2 narrow gap workers** in parallel (short return time, scoped strictly to those numbered tickets). Each returns a compact verified **patch block** with inline primary URLs - never a full-report rewrite.

## Step 4: Surgical in-place patch, retention gate, and delivery

Apply all verified Red-Team corrections, micro-lookup patch blocks, and consolidation edits **in place** to `draft.md`. Never regenerate the entire report from scratch.

Run a fast **Retention and Quality Gate** on `draft.md` before final delivery:

- **Question coverage:** Every sub-question and concrete requirement in the verbatim user question is answered directly (no hedged non-answers; explicit conditional recommendations and reversal conditions where uncertainty remains).
- **Manifest retention:** Every numbered item in `manifest.md` survived intact - exact dates (day/month/year), thresholds, figures, structured tables, and primary URLs.
- **Presentation and citation hygiene:** Opens with key findings/direct answer; financial and specification comparisons appear in structured tables; no duplicated tables, overlapping subsections, or trailing recap chapters; no Reddit/forum URLs used as primary technical/legal/medical proof; no internal process narration (`draft`, `manifest`, `Red-Team`, `specialist`, `Ultra`).
- **Explicit output caps:** Treat any user-specified word, character, bullet, or structure cap as a hard limit. Trim repetition and filler first; never drop decisive specifics, exact dates, or structured tables.

Deliver `draft.md` following [Deliver](deep-research.md#deliver), stating unresolved gaps, stopping limits, and any hosted job IDs or result paths.

## Minimum duration and budget control

Track one wall clock and one spend, call, and source ceiling in `state.md`, reserving capacity for Step 3 and Step 4. Count concurrent wall time once and follow [hosted job limits](deep-research.md#hosted-research) before any billable call.

For a user-requested [minimum duration](deep-research.md#starting-deep-research), after Step 4 completes, continue pursuing genuinely useful, in-scope primary verification or deeper gap-closure tickets patched in place until the minimum window or genuine evidence saturation is reached. Never pad with repeated searches or regenerate the whole report.

On resume after interruption, read `state.md`, `manifest.md`, and `draft.md` (if present), [reconcile pending jobs](deep-research.md#recover-before-replacing), and continue from the next unfinished step.

## When resources are limited

- **One worker slot:** Run two independent full-scope Step 1 passes sequentially -> run Step 2 lossless merge -> run Step 3 Red-Team audit and targeted gap patches -> Step 4 delivery.
- **No delegation permitted** (the user or host forbids it; a slow worker does not qualify): Produce an initial complete `draft.md`, run a separate targeted discovery pass from an independent angle to capture missing facts and counter-evidence in `manifest.md`, graft in place, run a brief-first Red-Team self-audit with primary spot-checks and consolidation, and disclose which independent roles were missing.
- **Tight total source cap:** Do not fragment a small cap (e.g., `<= 24` total sources) across many workers. Use 2 full-scope peers sharing the neutral URL `cache/` and reserve opens for Step 3 primary spot-checks and top gap tickets.
- **No durable storage outside the project:** Keep compact state in session and disclose limited resumability. Never claim independence, persistence, or verification that did not occur. If a missing capability was required by the user, report the blocker.
