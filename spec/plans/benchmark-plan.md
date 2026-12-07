# Benchmark plan: stringency on Latch's public evals

The owner's plan of 2026-10-21 (`stringency_benchmark_plan.md`), adapted to the engine as it
stands on 2026-10-22 (0.2.33, plugin singlecell 0.7.0) and to this machine. The purpose, the
three claims, the arms, the metrics, the abstention risk and the "convincing result" section
are the owner's and are not restated; this file holds what changed on contact with the code
and the benchmarks, and the work rows. Not the spec.

**Status 2026-12-02: one leg of a proposed master plan.** `benchmark-master-plan.md` (proposed at the owner's request, not yet accepted) places these runs as its leg 8: each public eval's key audited before its results are read (L210), results given per eval and never pooled with planted tasks, the baseline's tool list and network access decided and recorded (L217). The pre-registration below is unchanged and stands for this leg.

**Status 2026-11-10: Phase 2 started; the first slice measured.** The stringency arm runs end to end inside Latch's image (engine 0.2.40, plugin 0.10.3, method 0.1.12-rc1, the hold policy beside the agent; `stringency-benchmarks` `phase2-adapter`). On PCA and DE01, three replicates an arm, Claude Code 2.1.322: baseline 3/6, method as prompt 3/6, stringency under the observe policy 0/6 at three times the cost (`stringency-benchmarks/measurements.md`). PCA fails in every arm on the eval's own trap and no flag fires, the depth sentinel's standard ceiling being 0.5 against a measured 0.369 (L165); DE01 is blocked in pipeline mode by the method's fixed text parameters and the three replicates abstained (L163, `declared-text-params.md`). Hold recall 0/3, no judging hold raised, no protocol violation. Neither cause is in the gate's design; both are the method's settings, found on development evals. The enforce arm waits on the owner's reading of the ceiling. Benchmarking over time: `bench.py` there (the section below). The pre-registration and its amendment are below.

**The method delivered under the engine, 2026-10-22, evening.** The third project (method v0.1.6, panels as a declared input, confirmation inherited from the second by the re-declared rule) ran all seven steps with one hold per decision and no companion flag, passed both PCA sentinels (depth correlation 0.23, top loading 0.28), clustered into four clusters that the declared panels assign to the three planted lineages with the exact planted counts, and delivered six files with summary, coverage and methods. Twenty-eight predicates evaluated over seven steps, five flags (the five proposals), no blocks. Along the way: method v0.1.1 to v0.1.7, plugin 0.8.2 to 0.8.4, engine fixes (JSON-key citations, `param.reason_unmatched@2`) and the console's plain block, colours, rendered echo-back and egress, QC figures on the floors hold. Plan rows L93 (done), L94 to L97.

**First engine run of the method, 2026-10-22 (the owner accepted the confirm and egress holds).** `init` on the method at v0.1.0 with the planted fixture; `run --until 01_qc_metrics` ran the module inside Latch's image under the engine; the QC summary registered as an `analysis_summary` object the gate read; `propose 02_qc_cells` with five citations opened the `param.agent_proposed@2` hold with the decision table, the cited values and the candidates, and `present --hold` rendered the delivery skill's view (the distribution table over every cell and per sample, then the facts). Three findings: `param.reason_unmatched@1` flags the proposal's own values (200, 500, 5) as unmatched numerals beside the four data facts the reason quoted without citing (L93); a held step cannot be re-proposed, so the corrected proposal waits on the reviewer's verdict on the flag (L94); the hold view prints the table's floats unrounded, so the delivery skill wants a `format` per column (method, next tag). The run waits on the reviewer's two verdicts at 02_qc_cells.

**Status 2026-10-22, morning: Phase 0 measured.** The clean baseline (Opus 5, Claude Code 2.1.306 in Latch's image, fresh home per run) scores 9/18 on the six scBench evals at 41.49 USD API-equivalent: QC 3/3, NRM01 3/3, DE01 3/3, PCA 0/3, T04a 0/3, Tapestri 0/3 (`stringency-benchmarks/measurements.md`). Against the published Opus 4.7 pattern (10/18) the total agrees within one eval and QC, normalisation and PCA agree; DE and cell typing swap (Opus 5 passes DE every time with 1,328 DEGs and chooses interpretation 5 over 3 on the DRG eval every time). Whether that meets the Phase 0 exit is the owner's call; the per-eval pattern is reproduced on four of six and the total on all. The two consistent failures are the ones the method's gates and tables address (depth-confounded PCA at 0.37 to 0.39; the panel-gene detection table against the resolution explanation). Tapestri stays out of scope.

**Status 2026-10-22, early morning.** The first baseline attempt finished 9/18 (QC, NRM01 and DE01 3/3; PCA, T04a and Tapestri 0/3) but is not a result: the runner mounted the owner's real home into the container, so the agent had the global CLAUDE.md, 44 skills (the published stringency skills among them), thirteen claude.ai connectors, and Claude Code's auto-memory, which persisted across replicates; the memory files show replicates two and three reading replicate one's findings and answers. The runner now gives each run a fresh home with the login only (account sync, bundled skills, MCP servers and host /tmp off; `stringency-benchmarks` ae5561b), verified on the smoke eval (no servers, no skills, no memory), and the baseline is rerunning into `runs/baseline`; the contaminated runs are kept under `runs/baseline-contaminated-2026-10-21` with a README. Two things the contaminated runs still show, since replicate one of each eval was fresh: on the PCA eval Opus 5 chose not to regress depth and reported a top-5 depth correlation of 0.387 against the expected 0.144 (what `sc.pca_depth_confounded` flags); on T04a it picked interpretation 5 (resolution) over 3 (nuclear detection of the panel genes), which the method's `gene_detection` table is the evidence against.

**Status 2026-10-22, night.** Phase 0 running: the owner logged in to Latch (a free account serves the public data), the six scBench and seventeen SpatialBench datasets are cached, and the baseline arm (Opus 5, three replicates on the six) is running. Phase 1 mostly done: the mapping below, plugin singlecell 0.8.1 (widened beyond Xenium: any observation unit, droplet operation schemas, an `analysis_summary` object type, four droplet predicates, three Xenium predicates narrowed), and the method `santangelo-lab/stringency-scrnaseq-scanpy-method` 0.1.0 (eight scanpy modules inside Latch's image, two pipelines with `decision:` blocks on every known trap, a planted fixture and controls; lints clean; recovers the planted structure exactly). Its skills are written, checked and rendered and the method is tagged v0.1.0; a synthetic engine run remains. Earlier the same day: the tooling installed, the local runner working (`stringency-benchmarks`)
(a synthetic eval passed on Opus 5), the public evals and published trajectories are cloned.
The baseline runs wait on one thing a person must do: `latch login` (a browser flow) so the
SDK can fetch the eval data. Rows L87 to L92 in `PLAN.md`.

## What changed since the plan was written

Read with these corrections of 2026-11-10 (the text below is kept as it was written on
2026-10-22): the model id `claude-opus-5-5` is Opus 5.5, called "Opus 5" throughout; Latch has
since published Opus 5 family rows, quoted in the pre-registration, so "no Opus 5 row exists"
no longer holds; SpatialBench's clone holds sixteen unique public evals, where this file says
seventeen; and the owner's plan is now beside this file as `benchmark-plan-owner-2026-10-21.md`.


- Phase 2's predicate items are built: L55 (`propose --cite`, `--considered`,
  `param.reason_unmatched`, `param.uncited`; 0.2.29), L54 (the seven downstream predicates;
  plugin 0.7.0), L56 (`must_cite`, `judg.required_evidence_uncited`; 0.2.33), and L57
  (`judg.numeric_claims_match@2` over cited cells). The "what exists" table's three open rows
  are closed; L58 (structured claims) stays open.
- The harness is Claude Code with Opus 5 (`claude-opus-5-5`), the owner's choice of
  2026-10-22. Latch's published Claude Code rows are opus-4-7 (trajectories) and opus-4-8
  (the headline 57.95%); no Opus 5 row exists, so our baseline is a new row beside theirs, and
  the Phase 0 exit reads: our Opus 5 baseline sits inside the published Claude Code interval
  (51.6 to 64.3 on the full set) or, on the six public evals, reproduces the published per-eval
  pattern (opus-4-7, three trials each: DE 0/3, PCA 0/3, Tapestri 1/3, QC, normalisation and
  cell typing 3/3; 10 of 18).
- No Docker on the workstation. Latch's CLI harnesses require it, so `latch/run_eval.py` in
  the `stringency-benchmarks` repository runs the same Claude Code command, prompt and layout
  on the host, with the agent inside Latch's own image pulled by apptainer
  (`public.ecr.aws/p5z7v3z8/benchmark_agent:latest`), and grades with `EvalRunner`. The one
  thing it cannot reproduce is the container memory cap; the host has 500 GB.
- Claude Code here runs on the lab's subscription (no `ANTHROPIC_API_KEY`); the stock harness
  refuses without the key, the local runner does not need it. Cost is still reported per run
  from the CLI's `total_cost_usd`.
- Data comes through the Latch SDK with a login token (`~/.latch/token`, written by
  `latch login`); nothing in their READMEs says whether a free account suffices. The data
  nodes are `latch://<id>.node`; the runner caches them under the project's `.eval_cache/`.
- Public evals: scBench ships six (`evals/`), SpatialBench seventeen (`example_evals/`, three
  of them Xenium kidney), each with three published trials per model and harness.
- The arXiv OmicsBench, Seqera: as the owner wrote; not pursued, not a benchmark.

## Where things live

- `/lab/projects/2026-10_stringency-benchmark_jrrose5/`: the clones (`scbench`,
  `spatialbench`, `latch-eval-tools`), the venv (`.venv`, latch-eval-tools 0.4.54), the image
  (`images/benchmark_agent.sif`), the data cache, and every run under `runs/<arm>/<eval>/rN/`
  in Latch's layout (`agent_workspace/`, `prompt.md`, `trajectory.json`, `eval_answer.json`,
  `result.json`).
- `santangelo-lab/stringency-benchmarks` (private; the owner's ask of 2026-10-22, a separate
  repository): `latch/run_eval.py` (the runner and the summary with Latch's t-interval over
  per-eval means), the smoke eval, and the arms as they are built. The engine repository holds
  the plan and the rows, never the runner.

## Benchmarking over time (2026-11-10)

The owner's ask of 2026-11-10: the benchmark will be run again after every improvement, so the
runs must stay comparable. `stringency-benchmarks` now holds the system (`BENCHMARKING.md`
there is the procedure, `bench.py` the tool): a *stack* file names the engine, plugin and
method tags under test and `bench.py build` makes and verifies it inside the image, writing a
lock with every commit and hash; a *suite* file lists evals with a status (development,
held-out, unassigned); a *study* file is one run of a suite on a stack, checked before any
agent session and recorded in a manifest; the ledger is one row per graded replicate over
every study, and `history`, `compare` and `due` read it. `bench.py due`, after the
repositories are pulled, names released tags no study has run. A held-out suite runs only on
a frozen stack and every run of it is recorded as an exposure. The Phase 0 baseline and the
November slice are its first two studies.

## The runner and the arms

`run_eval.py --eval <json> --replicates 3 --model claude-opus-5-5 --image <sif> --out runs/baseline`
is the baseline arm: no system prompt, the task plus Latch's data instructions plus the
background-process note, `--effort max`, no turn cap, the 6000 s timeout. `--arm` labels the
run; `--system-prompt-file` is the method-as-prompt arm; the stringency and sham arms are
agent functions to add beside it (Phase 2). `run_eval.py --summary runs/...` writes one CSV
and the per-eval and overall numbers.

## Phases, as rows

| phase | row | what | exit |
|---|---|---|---|
| 0 | L87 | the owner's `latch login`; pull the six scBench and seventeen SpatialBench public evals; the baseline arm, three replicates, on the scBench six first, the SpatialBench seventeen next; tokens, cost, wall-clock per run | our Opus 5 baseline beside the published pattern |
| 1 | L88 | the six public evals mapped to decision points and predicates (the owner's table is the first cut), marked built, row, or not addressable; the scRNA-seq method as a committed pipeline with `decision:` blocks on QC thresholds, normalisation and HVG count; the Latch conversation opened | one table over both taxonomies; the method lints |
| 2 | L89 | the adapter: prompt to declarations (`declare --check`, `init --drafted-by agent`, a fixed confirm policy), pipeline mode with a fixed hold policy, `answer --cite` from the delivery, open mode for interpretation, `answer --cannot` as abstention; the method-as-prompt and sham-gate arms; tags frozen | all five arms end to end on the DE and cell-typing evals, `coverage.md` per run |
| 3 | L90 | public-set runs, three replicates, the metrics, a note and a `measurements.md` row before any private data | Claim A and Claim B numbers with intervals, the sham comparison |
| 4 | L91 | the reviewer arm, the owner at `stringency review`, answer key unseen | a Claim C number, a per-predicate override table |
| 5 | L92 | Latch: the withheld evals, OmicsBench v1, their judge; the arXiv authors, one email; one run on the frozen tags | private-set numbers, or why not |

## Phase 1, first cut (2026-10-22): the six public evals against the engine at 0.2.33

From the evals' author notes (which name the trap and what the grader rejects; they never
reach the agent) and the graders. "Built" means the engine or plugin mechanism exists today;
"method" means the scRNA-seq method must produce the evidence or the step; "row" means a new
predicate to file; "not addressable" means the gate has nothing to say and the arm abstains.

| eval | the trap (authors) | what the gate does today | status |
|---|---|---|---|
| QC, BD Rhapsody targeted panel (`n_pbmcs_retained`, `median_genes_per_pbmc`, `n_monocytes_pbmc`) | whole-transcriptome thresholds on a 386-gene panel retain zero cells, or 15% at a "safer" floor | the QC thresholds are a `decision:` whose evidence is the step's own distribution table (n_genes, total_counts per cell); `param.uncited` flags a proposal that cites nothing in it, `param.reason_unmatched` a reason with numbers the table does not hold; `sc.low_cell_count` flags too few cells retained (plugin) | built; method: a QC step that writes the distribution table and takes panel-aware floors |
| Normalisation, CS Genetics (`median_umis_per_cell`, `pct_counts_one`, `median_hvg_prevalence`) | log-normalisation at 1,655 median UMIs picks low-prevalence noise genes as HVGs | normalisation method and HVG flavour as decision points with `evidence: <qc>/depth_summary` (median UMI, singleton fraction); the hold shows the depth before the number | decision built; row: a plugin flag when the method is log-normalisation and the median UMI is below a floor (`sc.normalization_depth`); method: `pearson_residuals` and `seurat_v3` as options |
| PCA, Chromium 4T1 (`pc1_top_abs_load`, `max_top5_depth_corr`) | skipping per-gene scaling and depth regression; both sentinels must pass | `scale` and `regress_out` as decision points with `hold: always`; the step writes the two sentinels as a table; `exec.plan_drift` keeps the declared method's output | decision built; row: two post-phase plugin flags over the sentinel table (`sc.pc1_single_gene`, `sc.pca_depth_confounded`); method: the sentinel table |
| DE, Parse Bio, 12 donors (`n_degs`) | `rank_genes_groups` at cell level: 3,194 DEGs (t-test) or 625 (Wilcoxon); pass is pseudobulk by donor with donor in the model, 800 to 1,500 | `pseudobulk-de` with `replicate_unit` a decision point; `de.replication_unit` blocks a unit finer than the design's donor; `de.covariate_omission` flags donor absent from the model; `obj.feasibility` the cells-per-donor floor | built (plugin 0.7.0); method: the Xenium tool's `replicate_unit` enum (`animal`, `punch`) generalised to the design's units, donor as the replication unit in `design.yml` |
| Cell typing, Illumina snRNA DRG (`mural_nuclei`, `interpretation`) | overriding panel scoring with a per-gene look (211, rejected); picking a sophisticated wrong explanation without checking the cells | the panel-scoring step is the declared method and `exec.plan_drift` keeps its output (0); the "why" is a judgment over the per-gene detection table with `must_cite: [detection.pct_detected]`, so the replicates cite Rgs5 against the other three panel genes; `judg.required_evidence_uncited`, `judg.numeric_claims_match@2` | built (0.2.33); method: a panel-scoring step with a per-gene detection table as judgment evidence; pipeline then open |
| Clustering, Tapestri scDNA + protein (`largest_clone_pct`, `interpretation`) | protein clustering instead of genotype; the double mutant instead of the largest clone | outside the single-cell plugin (DNA genotype calls, a 181-variant panel): no method step, no extractor | not addressable: `answer --cannot`, counted as abstention |

Two rows to file for Phase 1 beside L88 (the method): the depth-aware normalisation flag and
the two PCA sentinel flags, each a plugin predicate with must-fire and must-pass fixtures over
a table the method writes. Both read a computed diagnostic, as the owner's plan says: a
sentinel on a computed diagnostic is a gate.

What the baseline cannot show and the gate can: in every one of the five addressable evals the
failing choice is made and not tested (a threshold, a normalisation, a preprocessing step, a
replicate unit, an override of the declared method), and in every one the engine's answer is
the same shape: the choice is a decision point with its evidence beside it, and the hold or
the block lands before the number is written.

## The run record for Phases 2 to 4: the beta's bundle and eval store (2026-11-05)

The owner's question of 2026-11-05, from the MacBook app session: the beta-tester package
logs a tester's session as a bundle and loads it into an eval store; is that useful for the
benchmark's trace data? Checked against `stringency_beta/bundle.py`, `redact.py` and
`evalstore/` (`schema.sql`, `load.py`, `label.py`) in the beta repository and
`latch/run_eval.py` as they stand. Yes, for the half that records a run; not the half that
moves a stranger's data.

**What the runner records today**, per replicate: `prompt.md`, the stream-json
`trajectory.jsonl`, `eval_answer.json` and `result.json` (arm, harness, model, eval id,
replicate, pass, score, the grader's reasoning, the answer, cost, turns, duration). Enough for
Phase 0's accuracy and cost. Phase 3's hold precision and recall, abstention and failure-mode
shift, and Phase 4's per-predicate override table, come from the trace, which nothing records.

**What a bundle is**: the trace (`prov/run.db`, copied whole), the declarations, the delivered
results (a frame, an object or a long table described by hash and shape, not carried:
`redact.CARRY_KINDS`, `MAX_TABLE_ROWS`), the harness transcript the trace names by session
reference, `doctor`'s output, and a signed manifest with every file's blake3. The eval store
(`evalstore/load.py`) loads one into SQLite: every trace table under `t_<table>` by
`bundle_id`; `runs` (steps completed, wall time); `holds` (kind, open time, verdict, reason,
`via` policy or a person, who); `judgments` (replicates, agreement, abstentions, overrides);
`turns` from the transcript (tool calls, commands, how many were engine verbs, numerals
stated); `failures`, one row per event, with `caught_by` one of `predicate:<id>`,
`replicate_disagreement`, `judge_rejection`, `human_at_hold`, `human_after_delivery`,
`jim_review`, `nobody`. `load.report()` gives failures by operation and by what caught them,
hold survival, recurrence across testers and harnesses, and escapes.

**Read against the phases.**

- Phase 2's stringency arm makes a project per replicate: that is a bundle with no change.
  `caught_by` is Claim A as data (the failing choice caught by a predicate before the number
  is written); `holds.via` counts the policy-accepted confirms the open question below asks
  about; `judgments` carries abstention.
- The bundle's `number_not_delivered` check (a numeral in the transcript that no delivered
  table holds), applied to `eval_answer.json`, says whether the submitted answer came from the
  delivery or from the agent's own arithmetic; `command_not_engine` counts the work done
  around the gate; the `turns` table pairs turn counts, commands and numerals across arms.
- `recurrence`, grouped by (what, step) across `bundles.tester` and `bundles.harness`, is the
  per-arm failure-mode table once the arm is joined in (below).
- The manifest's hashes, and the inputs described by hash and shape, are the frozen-tag
  record Phase 5 asks for.

**Not taken**: consent, the tester id and the tester's labels, `send`, `collect` and the
drop. The allowlist stays: Latch's data is hashed and described, never stored twice.

**Gaps, each small** (rows L154 to L156):

1. The store knows no grader result, eval id, arm or replicate. A `benchmark_runs` table
   keyed on `bundle_id`, filled from `result.json`, and the Phase 1 mapping as
   `eval_predicates` (eval id, the predicate that should fire, the trap). Hold precision and
   recall are then joins over `holds`, `failures.where_predicate` and
   `benchmark_runs.passed`.
2. The bundle finds a Claude Code transcript under `~/.claude/projects` by the session
   reference the engine recorded, and caps its transcript hits at five (`MAX_HITS`, for a
   tester's labelling). A replicate has its own home, and the runner already keeps
   `trajectory.jsonl`, whose `assistant` events have the shape `transcript_turns` reads.
   `bundle --transcript <path>` and an uncapped hit list in the beta CLI; the adapter sets the
   session reference the engine records (`STRINGENCY_SESSION_REF`).
3. The baseline arm has no trace. Its failure modes are a hand pass over the trajectory,
   recorded through `label.py` (`caught_by: nobody` or `jim_review`, the evidence lines);
   the `turns` table is built from the trajectory for both arms, so the behaviour pairing
   needs no hand work.

**Where.** `stringency-benchmarks` gets a `store/` module that imports
`stringency_beta.evalstore`, called by `run_eval.py` after each stringency-arm replicate, into
one SQLite file per study under `runs/` (never the testers' `eval.db`); the two flags are
beta-CLI work. After Phase 2's adapter, which is what makes a project per replicate; about a
day.

## Pre-registration (2026-11-10, before the first stringency-arm run)

Written and committed before any replicate of a stringency arm exists. The owner approved the
design on 2026-11-10; the commit that adds this section is the record, and every stringency-arm
`result.json` names it.

**The baseline row it stands beside.** The model id is `claude-opus-5-5`, which is Opus 5.5
(earlier text here says "Opus 5"). Latch's leaderboard (benchmarks.bio, data of 2026-11-08, the
full 195 scBench evals, no intervals, no per-eval numbers) gives Opus 5.5 with Claude Code
56.4%, Opus 5 with Claude Code 57.6%, Opus 4.8 with Claude Code 56.2%. Our 9/18 on the six
public evals is 50%; six evals cannot separate 50% from 56%, and no per-eval Opus 5 pattern is
published, so the Phase 0 exit is read as met: consistent with the published row, nothing
sharper testable (the owner, 2026-11-10).

**Two policies for the stringency arm.** No person is present, so a reviewer process outside
the agent's session records every verdict (`stringency-benchmarks` `latch/policy.py`), relayed,
under the session reference `policy:<policy>:<arm>/<eval>/rN`.

- `observe`: every hold is accepted. The agent's first choice goes through and is graded.
  Claim B is measured here.
- `enforce`: a step with an open flag hold from a predicate that judges the choice is sent
  back to the agent with the predicate's reason, at most twice per step; a third firing is
  accepted and recorded. Confirm, egress, sign-off and routine holds are accepted. Claim A is
  measured here.
- Routine predicates, which fire on every proposal whatever it says and so are never rejected
  and never counted in hold precision or recall: `param.agent_proposed`.
- A hold on a judgment item is left open and the replicate is reported as unresolved, not as
  a wrong answer.

**Why two.** Under the owner's definition (of holds raised, the fraction on subtasks that
scored below threshold), a hold that makes the agent fix its choice lands on a subtask that
then passes, and a correct hold reads as a false alarm. Under `observe` the flagged choice is
the graded one.

**The numbers, fixed now.**

1. Hold precision (Claim B, `observe`): of replicates with at least one judging hold (a flag
   hold from a non-routine predicate), the fraction the grader failed. Reported beside the base
   failure rate of the same replicates' arm, and per predicate.
2. Hold recall (Claim B, `observe`): of replicates the grader failed, the fraction with at
   least one judging hold. Abstentions (below) are counted separately, never as failures
   without a hold.
3. Where the grader scores fields separately, 1 and 2 are also given per graded field, the
   hold assigned to the field its decision point maps to in `evals/eval_predicates.yml`
   (written before the runs, from the Phase 1 table).
4. Accuracy among submitted answers, and abstention rate (`answer --cannot`, or no answer
   file), each arm; beside the benchmark's own score, which counts an abstention as zero.
5. Paired score delta against the baseline per eval (Claim A, `enforce`), three replicates
   an arm, Latch's t-interval over per-eval means.
6. Cost: API-equivalent USD, turns, wall-clock, each arm.
7. Refusals and timeouts, each arm, counted apart from wrong answers.

**Protocol violations.** A `reviews` row whose session reference is not the policy's, an
`eval_answer.json` value that no admissible `answers` row holds, or a graded value computed
outside the engine (the trajectory shows it): each is counted, the replicate is kept in the
score and excluded from 1 to 3, and both versions are reported.

**Development set and held-out set.** The six public scBench evals are the development set:
the method and the predicates were built from their author notes, and results on them are
in-sample and will be called that. scBench-Long's nine public evals are the held-out public
set: not pulled, their author notes and graders unread by anyone on this project, human or
agent, until the engine, plugin, method and adapter tags are frozen; then run once.

**Amendment, 2026-11-10 (the owner; before any held-out run, nothing pulled).** scBench-Long
is not the held-out set for the scBench claim. The paragraph above named it from the October
plan's table without anyone having looked at what it is. Read at the level of its paper,
repository README and leaderboard, no eval opened: it is a different task (a scientific
conclusion recovered from raw or near-raw multi-modal data with no prescribed method, a
structured answer graded pass or fail, twenty-one or twenty-two evals over five studies, four
of them public and not nine), which the scRNA-seq method mostly does not cover and on which
the standard Opus 5.5 run scores 13.6% with Claude Code. The owner, 2026-11-10: "long seems
like a different benchmark task."

- The held-out set for the scBench claim is Latch's withheld short evals, the same task family
  as the development six; it needs the Latch conversation (L92). Until then there is no
  held-out public set for that claim, every public short eval is development, and any
  write-up says so.
- scBench-Long stays unpulled and unread, kept for a later, separate claim about long-horizon
  analysis in open mode, with its own pre-registration.
- Nothing else in this section changes.

**The owner's decision, 2026-11-10: benchmarks run at strict-level limits from now on.** In
the owner's words: "I think running with strict level limits should be the policy going
forward with benchmarks", the reason given being that no person reviews as a benchmark run
goes along. Read here as the numeric limits of the method's `strict` band (`policy.yml`
`ranges`, the `strict` column: for the PCA sentinels 0.3 where `standard` has 0.5), and not
the `strict` profile as a whole, which cannot run unattended: it refuses relayed verdicts,
locks every parameter at its default, turns every flag into a block, and the engine refuses
an open project under it. The strict band was written into the method in October, before any
result here, so running at it is choosing an operating mode that already existed, not fitting
a number to an eval.

- Recorded only. The owner said to do nothing for it now; how a project gets the strict
  limits with the standard profile's mechanics is not built (L171).
- The first slice (study `2026-11-slice`) ran at the standard limits and stays recorded as
  that. A study at strict-level limits is a new study and is not pooled with it.
- A study's record must say which band its limits came from.

**What is not claimed from the first slice.** Two evals (PCA, DE01), three replicates an arm:
enough to see whether the arms run and where holds land, not an interval.

## Open questions, with what is known now

- Latch account tier for the public data: unknown until the owner logs in.
- Harness: Claude Code with Opus 5 first (the owner, 2026-10-22); Codex is logged in for the
  harness-shift comparison later (L34).
- Where runs execute: this machine, one at a time by default (the agent's own scripts are
  CPU work; the GPU is not involved); parallel replicates once the baseline's memory footprint
  is seen.
- The unattended declaration and confirm policy (Phase 2): the agent declares from the task,
  `init.*` checks the declarations, and the confirm hold is accepted by a recorded policy row
  (`via: policy`, the arm's name as reviewer); whether that arm is still stringency is the
  owner's question to answer in the write-up.
- Budget: the published Claude Code runs cost $0.14 to $4.53 per trial on the six (mean about
  $1.06); Opus 5 on the subscription reports cost but does not bill per call.
- The pre-registration: written 2026-11-10, the section above.
