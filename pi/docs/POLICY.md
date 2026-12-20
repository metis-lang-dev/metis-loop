# The loop's policy for building a hierarchy of domains, with disengagement (loop-policy, the architect, 2026-10-22)

The user: "create the policy for the loop to build hierarchical domains, probably split in
phases: exploration, exploitation, refactoring. We know at this point that ALFWorld can be
formalized; now it has to be done by the agentic loop automatically. Add the concept of
disengagement, as in autonomous driving: if the agentic loop is cornered it can disengage
and ask help or instruction from the user."

LEARNING.md gives the closed loop (world → surprises → proposal → experimental gate →
reload → held-out runs). This note gives the loop a POLICY over that cycle: which phase it
is in, what it does there, when it moves, and when it stops and hands over. The policy is
one for both loops (the console's and pi's, loop-parity's rule), in the SDK's `gate`
module, so a person watching the console and pi running unattended follow the same rules.

## The three phases

**Exploration — act without a rule, record, then write the rule.** The domain has no rule
for the state (an empty domain at the start; a surprise nobody resolved later). The loop
acts anyway: the brain (OpenRouter or `claude -p`, the formalization model) picks a command
from the world's admissible set, the host sends it, and the TRANSITION — the facts before,
the command, the facts after, the world's text — is a record. From the records the brain
writes candidate rules (the loop's existing `formalize` with the record as the seed; a rule
= a precondition over the facts before, an effect = the facts' difference) that go through
the experimental gate. A candidate the gate accepts enters the catalog; the explorer
checks the domain after each accept. Exploration ends when the budget for it is spent or
the records stop producing accepted rules (K records without an accept): the domain is as
complete as the records make it.

**Exploitation — the rules act; surprises drive the proposals.** The kernel's program acts
(the ALFWorld pattern); every beat is scored; a refused command or an effect the facts
contradict is a SURPRISE record. One proposal per record (`revise`: the precondition or
the effect the rule missed), through the experimental gate. A surprise that recurs after
its proposal was refused twice sends the loop back to EXPLORATION around that state (a
probe: the admissible commands there, each taken once from a snapshot, the records kept) —
the loop needs data it does not have, not another guess.

**Refactoring — the hierarchy.** Triggered by size, not by failure: a domain past a bound
(rules > R, or predicates per rule above the flat domain's ratio, or the complexity vector's
grounding past G), or after K accepted rules since the last refactoring. Three moves, each a
proposal through the gate:
1. LIFT: facts repeated across instances become a lifted base with the instance's facts
   left to the generator (the catalog's `include`);
2. SPLIT: a cluster of rules whose predicates are disjoint from the rest except for a few
   tokens becomes a specialist domain, the tokens become its goal-in / result-out ports
   (a goal consumed by one rule per state, a result for every outcome, a refusal for every
   dead end — HIERARCHY.md's conventions), and the remaining rules become the task domain
   that emits the goals;
3. DIRECT: the director's instance (`handles/2` from the split's ports) is generated so
   activation is automatic.
A refactoring is accepted iff the recorded traces REPLAY the same (the records as
regression cases: every command the flat program sent, the hierarchy sends), the held-out
success is not down, and the sum of the specialists' complexity vectors is below the flat
one's. The refactoring never changes what the program does in the world; that is why it
can run unattended.

**What SPLIT must separate (loop-policy step 2, F1; as built in step 2b, `pi/policy/hier.py`).**
One flat program is both the world model and the policy. The kernel fires any enabled rule, so a
rule general in the world's facts walks at random, and a rule narrowed to the task cannot explain
the world's other transitions. The loop's rules come out general in the world's facts and GUARDED
by tokens of the program's own (`tofetch(O)`, `todeliver(O)`, `arrived(O, R)`): the token says when
to act, the facts what the world does. The likelihood is measured on the rules' world behaviour,
tokens left out. Those tokens are what SPLIT separates: a domain's goal kinds are the tokens it takes
from another domain, its results the tokens it gives one. As built:
- **PRUNE** proposes dropping the rules nothing can enable (a guard no rule or start produces, by a
  fixpoint). The gate refuses it when they carry the world model (the likelihood falls). Such a rule
  is then kept as `% @model`: in the base for the likelihood, out of the acting hierarchy and its
  vector.
- **SPLIT** clusters the action rules by the host verb they send (the world's DOMAINS: go → nav,
  open → access, take → grasp, put → place); the planner keeps the program's own bookkeeping. Each
  rule carries its domain as a trailing `% @NAME`, so the split is ONE base the gate writes whole. Each
  activation's instance is NARROWED to the things its goal names (the planner to the task's own,
  `planner_keep`). That is where the vector falls.
- **The conventions.** A token several specialists take (`tofetch`: nav, access and grasp) cannot be
  routed by kind. The brain rewrites the split to HIERARCHY.md's conventions: one goal kind per
  specialist, a result for every outcome, a planner that sends no command.
- **DIRECT** writes the director's instance from the ports (`handles/2`, `result/1`, `finished/1`,
  `end/1`) over the lifted director, and runs it with metis-agent's own DirectorLoop.
- **The regression** is the records' replay. The candidate, guided wherever it may choose (an
  enabled event that sends the next recorded command; else a bookkeeping event that names its
  things), must send every recorded command in order. Strict identity of two programs' samples is
  too strict where the flat program chooses at random among equal options.
- **Each move is judged against the base it replaces** (step 2c, the architect's ruling on nina's 2b
  review). All four need the records' replay and the held-out success not down; the driver passes
  the move, the ambiguity before and after, the current base's vector and the flat program's
  (`move`, `ambiguous`, `vector`, `flat`):

  | move | its own criteria |
  |---|---|
  | prune | the likelihood not down, the vector down |
  | split | the vector down against the current (flat) base |
  | conventions | the ambiguity down (fewer goal kinds with several specialists), the vector not above the flat program's |
  | direct | no ambiguous goal kind left; the vector reported, not judged |

  The conventions and DIRECT each add rules to the base before them; judged against the flat
  program alone, every move would pass on the first split's gain.

## The experimental gate, restated

- EXPLORATION accept: the candidate fires on its record and on no record it contradicts;
  on the held-out split the likelihood is not down.
- EXPLOITATION accept: generalization gain > 0 on the held-out split (likelihood up, or
  task success up with likelihood not down).
- REFACTORING accept: replay-identical on the records, held-out not down, vector down.
- Every proposal, its verdict and its numbers are journaled; the human reads the journal
  after the run (SPEC §10's gate stays human for the catalog; this is the experiment's).

## Disengagement

Autonomous driving's rule: the system knows the edge of its competence, brings the vehicle
to a minimal-risk condition, and REQUESTS A TAKEOVER with a reason and a time budget. The
loop's version:

**Cornered** (any of):
- *budget*: the phase's beats, proposals or spend (the per-request cap and the run's cost
  log, the pi-release lesson) are exhausted;
- *no progress*: N consecutive proposals refused by the gate, or a probe that produced no
  new accepted rule twice at the same state;
- *out of vocabulary*: a surprise whose transition no candidate over the OBSERVED facts can
  explain (the same before-facts, different after-facts across records: the world has a
  fact the host does not read, or the world is stochastic there);
- *contradiction*: the explorer finds two accepted rules consuming one goal in one state, or
  a refactoring that undoes a previous one (split → merge → split);
- *the world says so*: the task's `stuck(X)` — a specialist refused and no rule handles it.

**Minimal-risk condition:** the loop stops acting (no command sent), snapshots the world
(the host's snapshot, replayable), the catalog's state and the records, and writes a
DISENGAGEMENT record: the phase, the reason (one of the five), what it tried (the last
proposals and verdicts), what it believes (the rules in play at that state), the options it
sees (at most three), and ONE question for the person.

**The handover:** the record is a gate proposal of kind `ask` — no file is written; the
console shows the question and waits (the pi loop ends its run with the record as its
last message; the console's run shows it in the gate panel). The person answers with an
instruction: a note (text the brain reads as context at re-engagement), an edit or a rule
(through the ordinary gate), a budget (more beats, more spend), a phase (`explore here`,
`skip this state`, `refactor now`), or `abandon`. The loop RE-ENGAGES from the snapshot in
the phase named, with the answer in its context, and the journal records the handover.

**What disengagement is not:** not a crash (the state is replayable), not a refusal of the
task (the loop asks, then continues), not the gate (the gate judges proposals; disengagement
judges the loop's own competence). Its count per run is a measure beside the three of
LEARNING.md: a loop that disengages often on a family is not autonomous on it; one that
never disengages and never wins is worse.

### The kinds and the hand-over (spec 20, surprise-kinds s-7a02c2ac; the architect, 2026-11-05)

A surprise record carries a `kind` (metis-lang spec/20 §3–§4: ontological, perception,
structural, probabilistic, computational, world, evidential, confusion), written by the
replay-time triage over the trace's three columns (`metis.trace kind RECORD`). The five
cornered conditions above are the loop's own competence; the kind is the record's. They map:

| cornered | the kind it usually is | the hand-over's question |
|---|---|---|
| budget | computational | the grounding form, a role count, a horizon or the budget itself (spec 14): the architect's |
| no progress | structural with a refused history; evidential when a column could not be read (the record names the missing column) | the last proposals and verdicts, as before; for evidential, the column |
| out of vocabulary | ontological when the truth column has the thing; probabilistic (hidden variable, spec 19 §4.2) when the same before-facts give different after-facts across records; world when the simulation cannot hold it | ontological: "the vocabulary has no atom for X; name the predicate and its host contract" (the architect's word, projection by hand); probabilistic: the ladder's next step; world: the world's owner |
| contradiction | structural (a stage-order or law question) | as before |
| the world says so (`stuck(X)`) | structural when a rule could handle X; world otherwise | as before |

**A sixth hand-over, before the first proposal: the kind is not structural.** The loop reads the
record's `kind` at ingest (writing it first when the record has none). Only a structural
record goes on to a proposal; any other kind is handed over at once, with the kind and spec
20 §5's response row as the record's one question, and no beat is spent. The judge enforces
the same from its side (metis-agent `kind_gate`: a pack on a non-structural record is
refused with `why: kind` and the route), so a loop that skips the check is refused, not
wrong. The obvious-fix rule (the user, 2026-11-05) is the structural row's cheap half: an
agent with the judge writes the pack directly, the paid loop takes the non-obvious ones.

**Confusion never becomes a proposal.** A person's mark that still disagrees after the
narration is kept as a record of kind confusion (the mark, the narration, the person's
words); its triage runs on the words, and a disagreement with the LAW goes to the human
gate before any pack. A disagreement with the NARRATION is the narrator's vocabulary to
improve, not law. The loop's cycle (the metis plugin's metis-loop skill, step 1: metis-agent plugin/skills/metis-loop/SKILL.md) and the language
retrieval (docs/LANGUAGE-RAG.md) serve the structural kind only.

## The run on ALFWorld (world-alfworld step 2, redefined)

The loop starts from an EMPTY domain over the first family (the generator emits types,
static facts and the task, no rules), runs the policy, and is compared to two references:
the flat domain written by hand and the hierarchy written by hand (alf-hierarchy). The
numbers: held-out success, the complexity vector of what the loop built, proposals
accepted/refused per phase, cost per accepted rule, disengagements and their reasons. The
ablated bases of the earlier step-2 plan (no-open, no-type, …) become the exploitation
phase's starting points when the empty start proves too slow — a fallback, recorded.

## Who builds what

- the architect: this policy; the hierarchy's conventions (HIERARCHY.md); the gate's
  criteria; the judgement of the journal;
- nina (`metis.gate`, then the SDK's gate): the experimental policy as a `Gate` option (`policy:
  experimental` with a gain hook the run driver fills), the `ask` kind (a disengagement
  record, no write, waits for the person's answer), the journal; the console's gate panel
  showing the question (loop-parity step 2's console verbs);
- opus (metis-agentic-loop, pi): the phase driver (explore / exploit / refactor as the
  loop's state over the world host), the transition and surprise records flowing into
  `formalize`/`revise` with the record as the seed, the probe, the refactoring moves as
  tools (lift / split / direct over the catalog SDK), the disengagement record and the
  re-engagement from a snapshot, the run script with the cost log.

## Refinement on a trace: the whole bundle replayed, the fix in one package (trace-replay s-c111ff41; the architect, 2026-11-01)

The user's rule after the NetHack runs, corrected the same day: the loop never reruns the agent, the world or the model
to refine a package, but it replays the WHOLE bundle. A deployment's run is deterministic given the inputs each member
applied (spec 17 am.7), so the trace is the surprise's witness; the composition replay runs every member and the
generated director on the image, through the real py Live with a trace host in place of the hosts (the agent's own relay
code carries the takes; a person's intents are recorded port inputs, so the LLM is out), and must first give 0
divergences against the record with no candidate. `run.sh --world X --replay TRACE` then refines ONE package: explore's
seeds are the trace's unpredicted records; proposals are judged by `fits`, the held-out likelihood over the trace's
records and the fired diff over the composition replay (exact up to the candidate's first differing output on any out
port, open-loop after it; the first enabled tick named; several seeds); exploit's probes, which need a world, are a
finding. Before any candidate, the surprise is located: what is missing or stale, and whether a member's rule or a
director's take left it so; the second is a protocol finding for a person. The gate gains the package's GOLDEN RERUN
after `fits` and before the likelihood: every case of the package on the image, a refusal naming the golden (a person
may overrule); a candidate that breaks a golden is refused. The surprise is a failing case of the package
(`cases/surprise-<id>.yaml`, the stub's YAML with `expect.after`, never `expect.fired`), written from the trace at a
tick; once passed it is committed as a golden. A family package (the road family in the catalog) is gated by its
consumers' goldens too (spec/18 §5). The certificate says which of its two lines a fix has passed: open-loop (every
proposal) and closed-loop (`record --check` once on an accepted candidate where a stand-in exists). What the driver's own
records lack for this (a total order, the base that judged each record, checkpoints on disk, every out port) is
trace-replay's step 1.

**A hand-written amendment** (`pi/propose.sh`, the user: "Pi loop should be able to validate hand written amendments to code and give ruling"). The pack takes the place of the model's draft
and gets the same judgement, then a ruling: refused with the named reason (a repeated rule, the link, a moved `ei_key`, the golden, the case at its tick and member) or accepted with the fired
diff named. The verdict is the gate's, mechanically; the model writes the ruling's words and its comments on the rule's text from that evidence, and cannot move it; a person reviews after. Its
open-loop line is always there, its closed-loop line only when `--closed-loop` ran (on the tree you give it, after you apply the pack; running it on the judgement's copy is not built yet). A pack
aimed at a family's unit under METIS_HOME is judged on a copy of the family, and `--consumer` names its other consumers: each must still link and keep its goldens (spec/18 §5).

**A family's case is keyed to the unit it exercises.** No case says for whom: one whose expected rule (`expect.fired`, an `expect.out` kind) is not in a consumer's program, or that lists `units` the program does
not include (a case asserting only `expect.after` carries them), is not that consumer's: skipped by name and listed, never counted as failing. A package's own case naming a rule it lacks is a real failure, and the skip is
read on the program as it is, so a candidate that drops a rule is not excused by it.

**A case and the composition are two checks.** A case runs one member alone on its recorded takes, in the package's harness: it is a golden, and it survives a protocol change as far as its
takes do. The composition's replay regenerates the takes; a case that names its `member` and tick `at` is held there too. A case's `expect.out` matches RULE names, with globs (`yield_*`,
`{not: accel*}`): the law is written in rules, and a host's rendered command is the world's accounting (rulecheck), not a case's.
