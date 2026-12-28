# Rule 132 — A Smaller Context Never Costs Coherence

**Status: approved. Governed.**

**Article ID.** `smaller-context-never-costs-coherence`

#### The problem in one paragraph

Instar keeps finding ways to make what a session loads smaller: folding long conversations into summaries, giving
scheduled jobs shorter start-up instructions, trimming hook output, routing a decision to a model reached through a
door (an access route: a subscription CLI, a metered API, another provider) that adds less built-in context. Each such
change carried its own protections, and no single rule bound all of them, so a future one would be protected only if
its author remembered to be. This article is that rule. ("Harness" below means the program that runs the model:
Claude Code, Codex, and so on.)

#### What this article can and cannot guarantee

No reduction below what the content actually holds is lossless, and finite trials cannot prove a negative.
What this article guarantees is narrower and enforceable: **no reduction goes live without measured evidence on
the work it will do, every reduction keeps being checked, and when evidence fails, is missing or goes stale, the
full context comes back on its own.** The original is never deleted, so any loss is recoverable.

**Rule.** Any change that makes what a session loads or keeps smaller (folding a long conversation into summaries,
shortening the instructions a job starts with, trimming a hook's output, dropping memory from a prompt,
compacting, routing a decision to an access route that loads less built-in context, or any future way of doing the
same) is a **context reduction**. Every context reduction carries
these obligations; saving tokens discharges none of them.

1. **Shown before live, against controls.** The reduction runs in shadow beside the full context on
   representative work, with its coverage, its critical cases and its acceptable bounds declared before
   scoring. Checks run three arms: no context, reduced, full. Arms are compared case by case (paired), never only by overall pass rate. A check the no-context arm passes as reliably as the full context, over repeated trials, is not
   counted as evidence that the reduction kept anything, but all three outcomes are kept, so a reduction that
   makes the session worse than having no context at all is still caught. Results are compared with a full-versus-full repeat (the
   noise floor); a difference inside the noise is reported as "not distinguishable", never as "no loss"; a reduction qualifies only
   when the uncertainty interval rules out a loss larger than its declared acceptable bound.
   Where recorded real work exists, representative work includes it, replayed with the exact inputs the model saw;
   authored cases (including rare critical ones) supplement recorded cases and never replace them. Cases used to design
   or tune a reduction are not used to qualify it. A case the full context itself fails is reported on its own and
   counts as neither kept nor lost. Each reference answer records its source. By default a real outcome outranks an operator
   correction, which outranks agreement between independent model families; where they conflict (a task that
   succeeded by breaking an operator instruction), the reviewer records which evidence answers the question being
   scored. A case with a machine-verifiable outcome needs no model judge; where a model does judge, it is never the
   only judge of its own family when a second family is available, and otherwise the evidence says so. Cases the judges dispute are kept and reported, never silently dropped, because disagreement
   gathers in exactly the hard, context-dependent cases a reduction is most likely to break.
   Critical cases (rare exceptions, changed instructions, old promises, safety) are scored on their own, and any
   critical case the full context reliably passes and the reduction fails, over repeated paired trials, blocks going live. Checks are written from the original before the reduction exists and are
   graded against the original, never against a summary of it. How much evidence is enough is a judgment over
   coverage and uncertainty within this floor.
2. **A measured net saving.** The saving is measured as total tokens through a completed task, reduced versus
   full, on the same work: start-up, lookups, checks, shadow runs, retries and fallbacks all count. Where cost is the
   point, it is the real cost through the access route actually used (subscription subsidy, metered price, and the
   built-in context that route adds), not a list price. An estimate
   is labelled as one and never justifies going live. A reduction with no measured net saving is retired, unless it measurably buys something else the reviewer can name (for example, letting a required passage fit the model at all).
3. **Checked while live, on outcomes.** A sample of live work is compared with the full context on what the
   session actually did, not only on what it loaded, for as long as the reduction is in use. Each reduction declares how often it is checked; a check that is overdue, or a sampler that has stopped, counts as unmeasurable under obligation 4.
4. **Falls back on its own.** A failed or unmeasurable check returns that session or job to the full context
   automatically and records it; "unknown" counts as a failure, never as a pass. Where the full context no
   longer fits the model, the fullest context that does is used (its size derived from the model's actual input budget, with the derivation recorded), keeping protected content and the newest material first (a later correction is never dropped while what it superseded is kept), with an in-band notice naming what was left out and from which end, the operator always gets a
   reply, and a decision that depends on the evidence that no longer fits is withheld rather than given.
5. **Evidence is bound to its reader.** Evidence records the model, the access route it was reached through (with its
   billing mode), the harness version, the effective instructions and tools, the version and age of the scenario set,
   and hashes of both the reduced context and the source it was reduced from. Evidence older than its declared limit
   is unmeasurable under obligation 4; the limit is derived from observed drift where drift can be measured, with its
   basis recorded beside it. A model change always returns the reduction to shadow until it requalifies; a harness or
   context change does so when it alters what the model sees or how it runs, a judgment the reviewer records
   with the verified difference.
6. **Originals survive, and what must stay exact stays exact.** No reduction deletes its source (an authorised erasure is the one exception, and it removes the derived copies too); every derived
   layer carries its source's hash. Safety rules, the agent's identity and a short inventory of what the session can do
   (so it knows what to look up) are present in full, word for word, in every reduced context, and so are the standing decisions and open promises that bear on the work, with
   the qualifiers and later changes needed to read them correctly. The operator's words are never summarised or
   reworded: the passages the work depends on stay quoted exactly (a passage may be selected, with a pointer to
   the whole and a note saying what was left out before and after it), and everything else stays retrievable word for word, where a source governs a decision, the reduced context marks it
   and the harness resolves it before the action is taken (a structural lookup, not a reminder to look). A reduced context stays readable by the operator:
   shorthand needs a key the operator can read, and private shorthand is not allowed however efficient.
7. **Additions earn their place too.** Anything added to always-loaded context shows a measured change in
   behaviour, or a reviewer records why the cases that would show it are too rare to sample; otherwise it is
   stored as retrievable instead. Safety rules, identity, anything the operator ordered loaded, and recovery cues for rare failures that cannot safely be
   reproduced (with the reason recorded) are exempt, and anything a session must know from its first message stays
   loaded and is re-injected after compaction: their authority, not a measurement, keeps them present. Always-loaded size is reported each
   release. A rule that only polices cuts is a ratchet toward bloat.

#### Evidence is produced by

The real-scenario benchmark (today: the decision quality meter's full local capture of real decisions, replayed
through INSTAR-Bench, judged by independent model families) produces the evidence these obligations require. The
obligations bind the evidence, not the tool: if the tool is replaced, goes stale or goes silent, obligation 4 applies.
A stage of the evidence pipeline that reports nothing is treated as failed, never as healthy, because four times
already a stage that could not run looked exactly like a quiet one. Full capture of real inputs stays on the machine
that recorded it for internal benchmarking; any outside or shared use is a separate, opt-in, anonymised feed.

**The tells that outrank all seven:** a reduction defended by how much it saves rather than by what it was shown
to keep; and a removal justified because the content is "predictable". Predictable is not unimportant: a safety
rule followed 99.9 percent of the time looks redundant on average and is decisive in the remaining case.
Predictability may suggest what to test; it never decides what can be dropped.

#### Grounding: what compression theory adds (operator-supplied source, 2026-11-21)

The operator asked (topic 141133, message 146887, verbatim: "I would like you to carefully process and review the transcript of the video below, as I think it has some fundamental insights that I would like to be fundamentally integrated into Instar in the constitution", with a link to 3Blue1Brown's "Compression is
Intelligence", part 3) for its insights to be integrated into the constitution. Reviewed by this session and,
at the operator's request, by Fable 5.2 and GPT 6.2 independently; all three converged on the same points:

- **Compression is relative to the reader.** A compact message means something only to the exact model decoding
  it. Hence obligation 5.
- **Count the decoder.** The Hutter Prize counts the decompressor's size, or the data could hide inside it. A
  token saving must count everything needed to finish the task. Hence obligation 2, and today's zero-saving lesson.
- **Information is surprise, but importance is not.** What the model would get wrong is what context most needs
  to carry; what it would predict can often be retrieved instead. But averages hide tails, so predictability
  never licenses removing what is binding. Hence the second tell.
- **The memorised-answer cheat.** A check the model passes from its own training says nothing about the
  summary. Hence the no-context arm.
- **Decoding errors are fluent and compound.** Any random number decodes to plausible text, and one wrong step
  corrupts everything after it. A fluent reduced session is not evidence; layers are graded against originals.
- **Smaller wins only at equal performance.** Fewer, deeper principles beat many memorised rules, but only once
  the uncertainty interval on the sampled work rules out a loss beyond the declared bound. Hence obligation 7 and outcome parity before size.

**Tree placement.** **CHILD of *Verify the State, Not Its Symbol*.** "The prompt is smaller and the session still answered" is a
symbol standing in for the state of the session still knowing what it needs. **SIBLING of *Never Silently Cut the Data a Decision Depends On*:** that article governs any bound on data a
judgment is made from, including a session's own prompt; this one adds what a deliberate, standing reduction
of a session's working context must show before and while it is used, and what it must never cut.

**Fails.** Closed, toward the full context (or the fullest that fits, disclosed). Where it cannot be established that
a reduced session keeps what it needs, the full context is used. The cost of failing closed is tokens, which
can be recovered; the cost of failing open is a session that is confidently wrong, which cannot. Failing
closed never means failing silent: the operator still gets a reply.

**Earned from.** 2026-11-21, topic 141133. Token efficiency was put first that afternoon (14:23, through a Chief of Staff relay
quoted as the operator's words but with no logged origin; see `priority-source`). Later the same day the
operator himself (message 146877, quoted in `requested-by`) asked for confirmation that the work could never cost coherence. The honest answer was that each
piece of context-reduction work carried its own protections, but no single rule bound every future
reduction. The same day also produced the counter-example: a claimed saving of about 10 thousand tokens per
session from trimming start-up output turned out to save nothing, because it was estimated rather than
measured. A reduction defended by savings it never measured is the failure this article prevents, in both
directions.

**Traces to the goal.** Coherence is the founding goal. A self-evolving agent under cost pressure will keep finding ways to load
less, and each one will look like pure gain because the loss is invisible at the moment of the cut. This
article makes the loss visible before the cut is kept, and makes the cheap path the safe one: a reduction
that cannot show it keeps coherence does not ship.
