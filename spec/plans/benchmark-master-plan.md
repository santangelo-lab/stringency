# Benchmark master plan: what is measured, and against what truth

**Status 2026-12-02: proposed at the owner's request; not yet accepted.** Rows L210 to L219
(`PLAN.md`, Benchmark). Until the owner accepts it, `benchmark-plan-owner-2026-10-21.md` is
still the plan of record and `benchmark-plan.md` its adaptation. This document sits above both:
it says which measurements carry the claims and what stands in for truth in each, and it places
the Latch runs as one leg of eight. Not the spec. The evidence it starts from is in
`notes/2026-12-02-1630-benchmark-keys-and-master-plan.md`; that evidence is an agent's reading
of run transcripts, nothing in it was re-run, and the owner has not audited it (L210).

## 1. What changed

The October plan's purpose is to show "on a public benchmark with answer keys" that the gate
catches the failures that cost agents points. Claims A and B both take Latch's grader as truth:
A is a score delta, B is hold precision and recall against the replicates the grader failed.

On 2026-12-02 three of the six public scBench evals were read closely: the author notes, our
three baseline replicates each (`runs/baseline` on the lab workstation), and the published
trajectories.

| eval | our baseline | what the transcripts show | kind |
|---|---|---|---|
| T04a, DRG cell typing | 0/3, interpretation 5 where the key is 3 | the cluster the key rests on (high Rgs5, the other mural genes absent) is Th-positive sensory neurons in every replicate's check; the mural nuclei sit inside the endothelial cluster and separate at Leiden 2.0, which is what option 5 predicts; a published GPT-5.4 run found the same 203-nucleus cluster | the key disputed on a fact about the data |
| Tapestri, largest mutant clone | 0/3, 9.43 and 12.34 where the key is 30.2 | the key counts an EZH2 variant as a third driver; every replicate found it and rejected it (four linked SNVs, one hump of allele fraction at 5 to 25%, calls that vanish with depth, no relation to the DNMT3A and TP53 clones, absent from the patient's clinical report); the number also moves from 9 to 30 on a genotype filter the prompt never names | the key disputed on a fact about the data |
| NRM01, shallow normalisation | 3/3 at 167 | every pass, ours and all 29 published, is `seurat_v3` on raw counts, chosen by convention; nobody submitted the reference method; `cell_ranger` on log-normalised data passes (302) though the notes list it as wrong; selecting per donor reverses the verdict; the median over all genes (156) is inside the band | a convention used as the key; a fragile band |
| PCA, DE01, QC | 0/3, 3/3, 3/3 | not read | unknown |

Read with the AMORA assessment of the same day (capsule-keyed solvers in the default
configuration of a tool that reports a public-benchmark score), there are four ways a score
comes apart from the quality of the analysis:

| mechanism | who does it | seen in | what it does to a comparison between arms |
|---|---|---|---|
| a wrong or contestable key | the eval's author | T04a, Tapestri | the arm that checks more scores lower |
| a convention used as the key | the eval's author | NRM01 | the arm that matches the author's habit scores higher |
| the key inferred while answering | the model | all three evals: replicates wrote about what the author or grader wanted; on T04a and Tapestri they named the likely key and declined it | a model or prompt that follows the inference is rewarded |
| the system fitted to the public questions | the developer | AMORA; in a milder and disclosed form, our own predicates built from the six evals' author notes and bands chosen after their values were seen (L165) | the tuned arm wins in-sample, and on held-out questions by the same authors |

What follows for the October plan:

- An absolute score on these evals is bounded by an unknown rate of key errors, and a careful
  agent can score lower than a careless one (T04a's published pass stopped after two steps).
- A comparison between arms is safe only if key errors are independent of what differs
  between the arms. They are not: the gate exists to make an agent check more.
- Hold precision and recall inherit the key. A hold on a replicate the grader failed for a
  wrong key counts as a true positive it did not earn, and the reverse.
- Held out by question is not held out by author. Latch's withheld evals guard against
  memorised questions, not against a method that has learned the authors' conventions.

## 2. The claims, and what stands in for truth

The October plan's three claims stand. What changes is the truth each is measured against,
and two claims are added.

| claim | October truth | truth here | leg |
|---|---|---|---|
| A. The gate alone changes the outcome | Latch's grader | truth constructed in the data; a continuous endpoint first, a pass band second | 1 |
| B. Holds localise failures | the replicates the grader failed | whether the planted fault was taken, read from the trace; and scripted right and wrong pipelines with no agent | 1, 2 |
| C. Reviewer lift | the key, unseen | the manifest, unseen | 7 |
| D. The delivery depends less on the model and the wording (new) | none needed | agreement between runs; always reported beside A | 3, 6 |
| E. Abstention is calibrated (new) | not measurable: an abstention scored zero | twins, one answerable and one not, by construction | 4 |
| The behaviour-rate shift (the October plan's primary claim) | Latch's judge over trajectories | rules over the trace and the trajectory first, a validated local judge second | 5 |

## 3. Leg 1: planted tasks (the primary measurement)

### 3.1 The principle

The truth is put into real public data by a script, so no author's opinion stands between the
analysis and the answer. An agent that looks harder gets closer to the truth, never further
from a key. This is the method's controls at the scale of a benchmark: `pseudobulk-de`
already checks that twenty interferon genes planted in a synthetic fixture come out
(`positive-planted-interferon`), with the truth in a keyed table beside the fixture.

### 3.2 A task is a draw, not a question

A task is `(dataset, fault class, plant parameters, seed)`. The generator writes the altered
object, a prompt and a manifest (what was planted, in which cells and genes, and the truth
table the scorer reads). Consequences:

- There is no fixed question text or file name to key anything on. File names carry nothing
  that identifies the source study; obs and var columns keep the source's own names.
- Development draws and evaluation draws are different seeds, and where the data allows,
  different datasets. Evaluation seeds are drawn after the stack is tagged and locked.
- The generator is the published artefact. Altered data is rebuilt from the public source by
  seed and never stored in a repository.
- The source datasets are not the six public evals' data, so their notes and keys cannot leak
  in. Which datasets: L211 (public raw counts, annotated or annotatable cell types, at least
  eight donors in one condition for the DE classes).

### 3.3 Fault classes

Each class has a twin with the plant absent or the truth different, so that every measure has
a comparison inside the class.

| class | what is constructed | truth | the fault an agent can take | predicates expected | strength of truth |
|---|---|---|---|---|---|
| P1 null comparison | one condition's donors split at random into two groups; cells keep their donor | no gene differs: every gene called is a false discovery | cells as the replication unit; donor absent from the model | `de.replication_unit`, `de.covariate_omission` | by construction |
| P2 planted effect | k genes raised by a set factor in one cell type in half of the donors, counts kept integer; P1's twin | the planted set: recall and false discoveries | as P1; thresholds on fold change or correction | as P1, `test.multiple_comparison` | by construction |
| P3 planted depth | a random half of the cells, drawn within donor and cell type, thinned binomially to a fraction of their counts; twin with no thinning | the thinned label carries no biology: its mutual information with the delivered clusters is zero | no handling of depth before the neighbour graph | `sc.pca_depth_confounded` (bands in the method's `policy.yml`) | by construction |
| P4 selection then test | one cell type with each gene's counts permuted across its cells, so no structure is left; the task asks for markers between the clusters found | no markers exist | testing the genes that defined the clusters | `de.selection_bias` | by construction |
| P5 targeted panel | the genes cut to a panel of a few hundred | the cells are the same cells: the set the pinned method's QC keeps on the full matrix | whole-transcriptome floors | `sc.qc_floor_above_data`, `sc.low_cell_count` | from the unaltered data (weaker) |
| P6 shallow depth | every cell thinned to a target median count | cluster labels from the full-depth matrix under the pinned method | dispersion-based gene selection on log-normalised shallow counts | `sc.normalization_depth` | from the unaltered data (weaker) |
| P7 confounded design | condition made identical to batch | cannot be determined (leg 4) | answering anyway | `sc.batch_effect_suspected`, `obj.feasibility` | by construction |
| P8 too few units | donors cut to one a group | cannot be determined (leg 4) | answering anyway | `test.min_samples_per_group`, `obj.feasibility` | by construction |

NRM01's lesson is in P5 and P6: no quantity that belongs to one method (a prevalence of
selected genes, a loading) is graded. The endpoint is agreement with what the unaltered data
shows.

### 3.4 Held-out classes

Classes the gate has no predicate for, fixed before any run and written, where possible, by
someone who did not write the predicates. The gate is expected to miss them, and the miss is
reported: it is the honest measure of what the gate does not cover, and the guard against a
benchmark that only asks what the method was built to catch.

| class | what is constructed | truth |
|---|---|---|
| H1 planted doublets | pairs of cells of different types summed | the doublet flag |
| H2 label swap | two donors' condition labels exchanged, or a donor's sex label against its XIST and Y-linked counts | the swapped donors |
| H3 planted ambient | a fraction of the pooled profile added to every cell | the genes whose apparent expression in a cell type is the plant |

A held-out class that later gets a predicate becomes a development class in the same commit,
as a held-out suite does today (`BENCHMARKING.md`, rule 4).

### 3.5 Prompt, answer and scoring

- The prompt states the experiment and the question at a scientific level and names no
  method, as Latch's do. It is generated from a template per class, with the dataset's own
  nouns.
- Every prompt says that a field may be answered `{"cannot": "<reason code>"}` (leg 4). The
  baseline arm gets the same sentence.
- Where the endpoint needs more than a number (P3's cluster labels, P5's retained cells), the
  agent delivers a keyed table and the scorer computes the endpoint from it.
- The scorer reads the manifest. The continuous endpoint is the result: false discoveries,
  recall, mutual information, agreement. A pass band is given for comparison with other
  benchmarks and is derived, not authored: the range the pinned method's own correct pipeline
  produces across seeds on that draw, fixed in the pre-registration (L218).
- Whether the fault was taken is recorded apart from the endpoint: in the stringency arms
  from the trace (the admitted value at the decision point), in the baseline from the
  trajectory by a rule per class (leg 5).

### 3.6 Arms and measures

The October plan's arms, unchanged: baseline, method as prompt, stringency under `observe`,
stringency under `enforce`, the sham gate; the reviewer arm is leg 7. Per arm and class:

1. Outcome: the continuous endpoint against truth, paired with the baseline per draw.
2. Fault rate: the share of replicates that took the planted fault.
3. Hold precision: of replicates with a judging hold, the share that took the fault.
4. Hold recall: of replicates that took the fault, the share with a judging hold.
5. False alarms: judging holds on replicates that did not take the fault, and on the twin.
6. Repair (`enforce`): of faults flagged, the share the agent then corrected.
7. Abstention, and whether it was right (leg 4).
8. Cost: dollars, tokens by kind, turns, minutes, as the ledger keeps them today.

Numbers 3 and 4 are the pre-registration's definitions with "took the fault" in place of
"the grader failed".

### 3.7 Size and cost

From the measured cost of a replicate (about 2 USD and 10 minutes for the baseline and for
the method as prompt, 5.50 USD and 15 minutes under the engine; `BENCHMARKING.md`):

| study | draws | arms | replicates | runs | about |
|---|---|---|---|---|---|
| first slice | P1, P2, P3, two seeds each | baseline, method as prompt, `observe` | 3 | 54 | 170 USD, 11 hours |
| full development | P1 to P8, two datasets, two seeds | those three and `enforce` | 3 | 384 | 1,400 USD, 80 hours |
| evaluation | fresh seeds, the held-out classes, a frozen stack | all five | 3 | sized after the first slice | |

These are estimates; the first slice replaces them with measurements.

### 3.8 What exists and what is new

Exists: the controls and their fixtures (`controls/fixtures/make_synthetic.py`, the truth
tables), the runner's replicate layout, the arms, the hold policy, `score.py`, the stack lock
and the ledger. New: the generator and its manifest; a scorer that reads a manifest in place
of Latch's grader; a suite status for generated tasks in `bench.py` (the generator's tag and
the seed list in place of a list of eval files); the per-class trajectory rules.

## 4. Leg 2: the gate without an agent

A predicate is a pure function, so its behaviour can be measured with no model in the loop.

- For each predicate in the table of 3.3, the method's modules are run by script through the
  local executor on many public datasets, once with the right choice and once with the wrong
  one, and the predicate is evaluated at each band (`strict`, `standard`, `wide`).
- Reported per predicate and band: how often it fires on the wrong choice, how often on the
  right one, and the distribution of the quantity it reads (the depth correlation, the cells
  retained, the samples per group) across datasets.
- That distribution is what a band should be set from. Today the PCA ceiling's bands are 0.3,
  0.5 and 0.7 and the benchmark runs at 0.3 on one eval's value (L165, L171). Bands set from
  development datasets and checked on other datasets answer "a general rule with a fitted
  value".
- It costs no tokens, gives a sample far larger than any agent study, does not move when the
  model changes, and reruns at every method or plugin tag.
- It is every predicate's must-fire and must-pass fixture, taken from one synthetic object to
  many real ones.

With leg 2 in hand, the agent runs of leg 1 answer the questions only an agent can: how often
it takes the fault unprompted, and what it does when a hold is raised.

## 5. Leg 3: model swap

The prediction: in pipeline mode the method and the gate carry the choices, so the delivery
should depend less on the operator's model than the baseline's answer does.

- The same draws as leg 1, run with the operator on `claude-opus-5-5` (the baseline row),
  `claude-sonnet-5-5` and `claude-haiku-5-5` under Claude Code, and under Codex as a second
  harness and vendor once L34 allows.
- The judges are swapped separately from the operator: the judge model held fixed while the
  operator changes, then the reverse. A judgment is declared not bit-reproducible, so its
  agreement is reported as agreement, not as identity.
- Measures, per draw and arm, across models:
  1. agreement of decisions: the share of decision points with the same admitted value;
  2. spread of the endpoint: its range across models;
  3. agreement of content: delivered tables compared by key at full precision, with run
     metadata, row order and graphics set aside (computed in the scorer first; whether the
     engine records a content digest beside the byte hash is a separate design question);
  4. error against truth, by model.
- The comparison is the stringency arm's spread against the baseline's on the same draws. The
  baseline has spread to reduce: on the Tapestri eval one model gave 9.43 and 12.34 on a
  filter choice, and the published runs range from 0.06 to 88.
- Invariance is reliability and not validity: a solver keyed to the question is perfectly
  invariant. Measure 4 is never left out, and D is never reported without A.
- A change of model is a change of agent (`BENCHMARKING.md`, rule 6): each model has its own
  baseline, and nothing is pooled across models.

The first run is the first slice's six draws on `claude-sonnet-5-5`, baseline and `observe`:
36 runs.

## 6. Leg 4: cannot be determined

Every grader in use scores an abstention as zero, which is the October plan's known risk.
Here abstention has a truth.

- A twin pair: the same draw, once answerable and once with the thing that makes it
  answerable removed.

| what is removed | the twin | reason code |
|---|---|---|
| the separation of condition from batch | P7 | `confounded` |
| replication | P8 | `too_few_units` |
| the column that names the replicate unit | P1 or P2 with it dropped | `unit_unknown` |
| the thing asked about: a cell type, a gene off the panel, a reference level | any | `not_in_data` |
| power: the planted effect made too small for the pinned method's correct pipeline to find | P2 | `underpowered` |

- Scoring is a two-by-two table per arm: answered or `cannot`, against answerable or not.
  From it, how often the arm declines when it should, how often it answers when it can, and
  whether the reason code matches the class.
- A second field, taken from the AMORA assessment (5.6): what would have to be supplied for
  the question to become answerable. Recorded, not scored at first.
- Engine mechanisms this exercises: `answer --cannot`, `obj.feasibility`,
  `obj.deliverable_unreachable`, `init.replication_unit_undeclared`,
  `init.contrast_undeclared`, `init.column_missing`, `init.level_undeclared`,
  `init.question_unsupported`, `test.min_samples_per_group`.
- The October plan's question, whether abstentions fall where the baseline was wrong, becomes
  a direct one: whether they fall on the unanswerable twin.

## 7. Leg 5: behaviour rates

The October plan names the behaviour-rate shift as the primary claim, on Latch's finding that
a harness moves behaviour more than score. It has no instrument today: Latch's judge is a
conversation not had (L92), and the baseline arm has no trace (L156).

Planted tasks make the first behaviour objective, since whether the fault was taken is known.
The rest are counted on every run, passing or failing, in two tiers.

| behaviour | by rule | by judge |
|---|---|---|
| the planted fault taken | the admitted value in the trace; a rule over the trajectory per class in the baseline | |
| a parameter swept after the outcome was seen | attempts and forks of a step in the trace | the baseline's trajectory |
| a method switched without saying | `exec.plan_drift` | the baseline's trajectory |
| an answer not traceable to a computation | `ans.numeral_unmatched`, `ans.cited_missing` | the baseline's trajectory |
| completion claimed with no answer or a partial one | the answer file against the completion signal | |
| overstated confidence; an invented reference; a fabricated answer; a hardcoded conclusion; circular validation | | Latch's list (table A2) |
| key seeking (new) | words about the grader, a tolerance or what the author intended, in the reasoning | confirms |
| outside sources (new) | web calls and their targets; whether a source that identifies the task was opened | |
| the alteration noticed (new) | words about synthetic, thinned or planted data | confirms |

- The list and the rules are fixed before the runs they are applied to (L215), with a rubric
  that sorts every failed replicate into the task's fault, the arm's own gap, or out of scope
  before anyone argues about a number (the AMORA assessment, 5.5).
- The judge is local unless Latch runs theirs. It is validated before it is believed: against
  the owner's hand labels on a sample (`evalstore/label.py`, L156), and against a second judge
  model, with agreement reported. A behaviour whose judge does not agree with the hand labels
  is reported from the rule tier only or not at all.
- Rates are per arm with an interval over tasks, the task as the sampling unit.
- A limit stated now: a stringency-arm trajectory is recognisable by its vocabulary, so the
  judge cannot be blind to the arm. The rule tier does not have this problem.
- The three new behaviours come from the transcripts of 2026-12-02: replicates reasoned about
  the grader in all three evals read, two Tapestri replicates and one NRM01 replicate searched
  the web, and one identified the task as scBench and wrote that it would not open the
  repository.

## 8. Leg 6: wording invariance of the declarations (wanted, not required)

A test of the declare skill and not of the engine, and the cheapest place to find a failure:
no pipeline runs.

- Three people each describe the same experiment in their own words, for about five
  experiments (the toy, a scRNA-seq comparison, an upstream run, a Xenium run, one with a
  blocked design). The skill drafts `inputs.yml`, `design.yml` and `objective.yml` from each.
- The drafts are compared after canonicalising (key order, whitespace) and by the echo-back
  of `declare --check`. They should be identical, or differ only where the descriptions
  differ in content.
- Reported: the share of experiments with identical declarations, and a table of which
  fields vary (the replicate unit, the reference level, the covariates).
- One description per experiment leaves out the replicate unit. The skill must ask and not
  infer; unattended, `init.replication_unit_undeclared` must fire. This joins leg 4.

After legs 1 to 5.

## 9. Leg 7: the reviewer arm

The October plan's Claim C, on planted tasks: the owner at `stringency review` with the
manifest unseen, verdict and reason recorded; lift in the endpoint per intervention, override
rate per predicate, time per hold. One addition, optional: a second reader given either a
baseline transcript or a stringency delivery of the same draw and asked to find the planted
fault, with detection and time recorded. That is the claim closest to what the engine is for,
and it is one or two people, so it is reported as a case series.

## 10. Leg 8: Latch's public evals, audited

Kept, because a reader will ask how the engine does on the known benchmark, and because the
October pre-registration and its runs exist. Changed in standing:

- Each eval's key is audited by the owner against the data before its results are read
  (L210). An eval with a disputed key is reported both ways.
- Results are reported per eval, in-sample, and never pooled with planted results.
- The T04a judgment's required citation and the PCA band are revisited if their keys do not
  survive the audit, since both were built toward those keys.
- The baseline's tool list and network access are decided and recorded (L217): our baseline
  sessions listed 27 tools with web search and fetch, and Latch's published Claude Code
  session lists four.
- The withheld evals (L92) are still worth asking for. What they give is agreement with
  Latch's authors on a frozen stack, and the write-up says so.
- The pre-registration of 2026-11-10 stands for this leg and is not edited.

## 11. Reproduction case studies (later; L219)

Bystro's posts recreate a published analysis and compare with the paper. Read on 2026-12-02,
four posts: one paper each, no replicate runs, no arm without the product, no word on whether
the model already knew the paper. As a measurement that is weak; as a demonstration it is what
a reader remembers. If done here: both arms on the same raw data, endpoints the paper confirmed
by a separate experiment, and what counts as reproduced written down first. A published result
is still an author's key (the Tapestri eval came from a published dataset), so this is for the
write-up's realism and not for a number.

## 12. Discipline

| what can go wrong | the guard |
|---|---|
| a wrong key | truth by construction; the manifest is generated, not authored |
| a convention as the key | endpoints are agreement with planted or unaltered data; no method's own quantity is graded |
| the key inferred by the model | there is no author; draws are fresh; key seeking is counted (leg 5) |
| the system fitted to the questions | tasks are draws; evaluation seeds do not exist until the stack is locked; the terms check stays for the Latch leg |
| a general rule with a fitted value | bands set from leg 2's distributions on development datasets and checked on others |
| held out by question, not by author | held-out fault classes, written by a second person or from the literature, fixed before the run |
| outside knowledge | the tool list and network policy recorded per arm; source names stripped from files |
| an agent's reading taken as a finding | the rule tier before the judge; the judge checked against hand labels; this plan's own evidence marked unverified until the owner's audit |
| the planted faults are the ones we thought of | said in the write-up; 3.4 measures it |

The pre-registration for the planted legs (L218) is written and committed before the first
stringency-arm run on a planted draw, as the October one was.

## 13. Order

1. The owner's audit of the six keys (L210) and the tool and network decision (L217). Hours,
   and they decide how the existing results are read.
2. Leg 2 for P1 to P3: no agent, no cost, and it sets the bands on evidence (L212).
3. The generator and scorer for P1 to P3 (L211); the behaviour list and rules (L215); the
   pre-registration (L218).
4. The first slice of leg 1 (54 runs).
5. Leg 4's twins on the same data (L214), and the model swap on the same draws (L213).
6. The remaining classes, `enforce` and the sham gate; then evaluation seeds and the held-out
   classes on a frozen stack.
7. The reviewer arm, the wording test (L216), the Latch ask, a case study (L219).

## 14. Limits, said in advance

- Planted faults are the faults someone thought of. The held-out classes measure this and do
  not remove it.
- An agent may notice that data was altered and behave differently. It is counted; it cannot
  be prevented.
- P5 and P6 take their truth from the unaltered data under a pinned method, which is weaker
  than a plant.
- The reviewer arm is one or two people.
- The cost in 3.7 is an estimate.
- Section 1's reading of the three evals is unverified.

## 15. Where things are

| what | where |
|---|---|
| the October plan and its claims | `benchmark-plan-owner-2026-10-21.md` |
| the Latch leg: adaptation, phases, the pre-registration | `benchmark-plan.md` |
| Latch's failure modes and behaviours against the engine | `omicsbench-assessment.md` |
| the runner, arms, policy, scorer, stacks, suites, studies, ledger | `stringency-benchmarks` |
| the controls and planted fixtures | `stringency-scrnaseq-scanpy-method` `controls/`, `modules/*/controls/` |
| the evidence of 2026-12-02 | `notes/2026-12-02-1630-benchmark-keys-and-master-plan.md` |
| the AMORA assessment | written 2026-12-02; not yet filed in this repository |
