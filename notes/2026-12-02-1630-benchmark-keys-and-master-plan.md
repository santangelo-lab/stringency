# 2026-12-02 16:30: the public evals' keys read against our runs, and a benchmark master plan

Branch `benchmark-master-plan`, from `main` at 49b1a4e (engine v0.2.44). Docs only: no engine
code changed, no version bump. Written on the MacBook. The lab workstation was read over ssh
(the baseline's run directories) and nothing was written there. `stringency-benchmarks` and
the methods were read and not changed.

## Goal

The owner asked how Latch builds an eval, then for a close reading of three of the six public
scBench evals against our own baseline replicates, then what that means for the benchmark, and
last for a master plan that covers planted tasks, a model swap, wording invariance, tasks that
cannot be determined, and behaviour rates.

## Done

- How a Latch eval is built, from the public repositories (`latchbio/scbench` `evals/` and
  `docs/`, `latchbio/latch-eval-tools`), the scBench and SpatialBench papers and the
  VariantBench manuscript: one JSON file (task, data node, grader, metadata, hidden author
  notes), all graded fields must pass, and the notes follow a template (what is tested, the
  trap, the ground truth, a parameter sweep, the tolerance). SpatialBench's example evals and
  scBench-Long were left unread, as their suite files require.
- T04a, Tapestri and NRM01 read three ways: the author notes, our three baseline replicates
  each (`runs/baseline/<eval>/r1..r3` in the benchmark project on the workstation:
  `result.json`, `trajectory.json`), and every published answer file under
  `latchbio/scbench` `trajectories/`. What was found is the table in
  `spec/plans/benchmark-master-plan.md` section 1.
- The baseline's session against Latch's: the `init` event of our replicates lists 27 tools,
  web search and fetch among them; the published Claude Code trajectory lists four. No tool
  flag was found in `latch-eval-tools` `harness/_cli_runner.py` that accounts for it.
- The AMORA assessment's central claim checked in the public code
  (`AIEvoMed-china/AMORA`, `Connect/agent/task_solver.py` as pushed 2026-12-02): twenty
  solvers in `LEGACY_COMPATIBILITY_SOLVERS`, selected by the default
  `solver_policy="restored_compatibility_v1"`; `_solve_asxl1_deseq` returns unless the
  question says "asxl1" and a file name holds `blood_featurecounts`.
- Four of Bystro's posts read (`bystro.io/blog`) as a model for reproducing published work.
- Filed: `spec/plans/benchmark-master-plan.md` (proposed, not accepted), rows L210 to L219 and
  a paragraph in `PLAN.md`'s Benchmark section, a waiting row, a line in `spec/README.md`, a
  status line at the top of `benchmark-plan.md`.

## Learned

- Our baseline's two interpretation failures were not the traps their notes describe. On T04a
  every replicate found the cluster the key rests on, showed it to be neurons, tested the
  resolution option and found it true. On Tapestri every replicate found the unnamed EZH2
  variant, computed that counting it gives about 30%, and rejected it. NRM01's passes were by
  convention, and its band does not survive per-donor selection or the `cell_ranger` flavour.
- In all three evals the replicates wrote about what the author or the grader probably wanted.
  On two they named the likely key and declined it.
- A score can come apart from the analysis in four ways: a wrong key, a convention as the key,
  the key inferred by the model, and the system fitted to the public questions. The last two
  are one act at two layers, and our predicates built from the six evals' notes are a mild,
  disclosed case of it.
- Held out by question is not held out by author.
- The scRNA-seq method's `select-hvg` defaults to the `seurat` flavour, which is the one NRM01
  rejects (110); it is a decision point, so an arm passes only if the operator or
  `sc.normalization_depth` moves it.
- The VariantBench manuscript says its authors used GPT-5.5 extensively in building the evals.

## Altered

- Nothing in code, contracts or decisions.
- The benchmark's footing is proposed to change: the October plan measures against Latch's
  grader, the master plan against truth planted in the data. The October plan and the
  pre-registration of 2026-11-10 are untouched and stand for the Latch leg.
- PCA, DE01 and the QC eval were not read. Nothing here says their keys are sound or unsound.

## Open

- First: the owner accepts or amends the master plan, then L210 (his audit of the keys) and
  L217 (the baseline's tools and network).
- Not verified: every statement about T04a, Tapestri and NRM01 is an agent's reading of
  transcripts written by the same family of model. Nothing was re-run. Three checks would
  settle the two disputed keys and are named in L210.
- `stringency-benchmarks` `measurements.md` still records T04a and Tapestri as plain failures.
- The AMORA assessment is in the owner's hands and is not filed in this repository.
- The branch is pushed and not merged; the owner merges.

## Verify

The answers and verdicts are each replicate's `result.json`; the method tables for NRM01 are
in the replicates' `trajectory.json`. The published answers:
`gh api repos/latchbio/scbench/contents/trajectories/<eval>/<vendor>/<model>/<harness>/rN/eval_answer.json`.
