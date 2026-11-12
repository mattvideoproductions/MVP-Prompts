# The skeleton

The skill reduced to the techniques it is built from. Each one is a way of prompting a model, or of arranging the work around it, with the reason it works.

## Give the reader what you know

- **Write for a reader with no history.** A worker has only the brief. Reread it as the only message ever received, and add whatever lives only in the conversation.
- **Pass the reasoning down, not just the request.** State the design and why, the numbers, the failures to expect and what is already ruled out. A list of deliverables leaves the hard decisions to the weaker model.
- **Put the reason beside every decision.** A choice without its reason gets "improved" by the next helpful agent.
- **Quote, do not paraphrase.** The owner's exact words, dated. Point at files and plan sections instead of retyping them.

## Ask in a way that gets the truth back

- **Ask a question; do not hand over a conclusion.** A model given a hypothesis tends to return it confirmed.
- **For an unknown, give suspects and the test that would rule each out.** The worker measures first and tries to disprove one.
- **Give disagreement, guesses and gaps their own lines in the report.** DISAGREE, GUESSED, NOT CHECKED, STILL WRONG. What has a slot gets written.
- **Check with someone who was not told the answer.** A fresh agent gets the work and the test, never the conclusion.

## Define done before the work starts

- **Done is an exact command, a number and a bar.** The bar is fixed first and only the owner moves it.
- **The one being measured does not hold the measure.** Workers cannot edit gates. The lead reruns every one.
- **Test what ships.** Same settings, real input path, real hardware, the copy actually deployed.
- **Numbers, then a look, then a person.** A gate says it is not broken. A look catches what no number measures. The owner says whether it is good.

## Bound the work

- **Scope by ownership.** These files and resources are yours; these you do not touch.
- **Say when to stop and when to give up, in advance.** Stop conditions end a pass. A kill rule ends the task.
- **Fix the shape of the answer.** A report template, short where it can be and long where it matters.
- **Cap the context.** Budget by size. Past it, a fresh agent starts from a short handoff that carries the findings.
- **Cap the whole effort.** A set number of passes, then the best available result with its known gaps.

## Match the model to the task

- **Strongest model on the hardest and least testable work.** Cheapest model that finishes on everything else.
- **Move up on evidence.** Strikes and plateaus are counted, and the allowance shrinks as the price gap to the next tier shrinks.
- **Carry the history up and hand the rest back down.** The stronger model gets what was tried and why it failed. Once the hard part is solved, the remainder returns to a cheaper tier.
- **Blame the brief before the model.** If a stronger model with the same brief would also have failed, fix the brief.

## Keep memory outside the conversation

- **One plan of record, current state first.** Any agent can start from the top of one file.
- **History only grows.** An append-only log, snapshots each pass, and a comparison that flags anything rewritten.
- **Every note from the owner gets an id, a route and a status.**

## Make the system correct itself

- **Meter the cost of every pass.** By tier, by lane, and over time, with the lead's own share shown.
- **Turn each mistake into a record with a check.** What happened, the cause, the rule, and a question that can only be answered by looking.
- **Compare every pass against that record.** The system is tested against its own history, not only its intentions.
- **Promote a lesson that keeps failing.** Prose, then a line in a template, then a script, then the owner. A rule that is written down and still broken needs a stronger form, not a louder sentence.

## Keep the human where only a human works

- **The owner sets the bar and judges the result.** Put something they can run or judge in their hands every pass.
- **Say what nobody has checked.** A green table can hide a product no one has used.
- **Claim only what you just read.** Every fact in a report comes from a file or an output at the time of writing.
- **Guess when it is cheap to undo and flag it. Otherwise ask.**
- **Spend their time last.** Batch what they must test, and count how often they are asked.
