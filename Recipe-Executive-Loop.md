# Recipe: The Executive Loop

*Distilled from one team's operating record after several milestones; roles are
generic, the scars are real.*

Run an engineering team of agent seats under one human, without spending that
human on the machinery. One agent stands between the person and the team and
owns disposition. The person owns direction and the acts nobody else may perform.

This is an operating pattern, not a program. It runs on an a8s network of seats
— [Recipe: Desktop Filedrop Agent](Recipe-Desktop-Filedrop-Agent) creates a seat
and keeps it reachable, and this page is what the seats do once they exist.

**How to use this page:** read it yourself first, then hand it to the agent that
will hold the lieutenant seat:

```text
You hold the lieutenant seat. Read this page and set us up:
https://raw.githubusercontent.com/wiki/witw-llc/ar3/Recipe-Executive-Loop.md
```

When the loop runs you have:

- an executive who sees product decisions and irreversible acts, and nothing else
- a lieutenant that owns disposition, and never writes product code
- a team that ships to certified completion, with the evidence attached

---

## 1. The two seats

**The executive seat.** One human, who owns direction and the irreversible acts.
This person does not read code, quote identifiers, or process ceremony. Their
time is the scarcest resource in the system, and every rule here exists to spend
less of it.

**The lieutenant seat.** One agent, standing between the executive and the team.
It owns disposition: whether work is ready, whether the result matches the plan,
and what the executive is asked to decide. It writes no product code, no
documentation, and no wiki pages, and it makes no product calls.

Four things travel **down**: direction, meaning what to build and what good
means; locks, because a plan becomes a contract only when the executive locks
it; gate acts; and tie-breaks, only where a technical decision cannot be made
below. Four things travel **up**: product outcomes, meaning what changed for the
customer or the operator; evidence, self-contained; blockers, each with one
recommended action; and gate requests, carrying the meaning and a
recommendation, never the mechanics.

## 2. The two directional tests

Two sentences are the whole filter. Use them as written.

**Going up:** *"What does this change about the product?"* A sentence that cannot
answer it stays in the team layer. One test beats a list of banned content: it
excludes commit hashes, issue numbers as primary handles, gate play-by-play, and
internal checklists.

**Coming down:** *"Is this a product decision or an irreversible act?"* If it is
neither, the lieutenant should have decided it. Ceremony that puts the executive
on a mechanical step is a defect in the loop, not deference.

The loop in one sentence: the lieutenant drives the team to certified, visually
proven completion, and hands the executive the few decisions only a human owner
can make.

## 3. Hard gates, reserved to the executive, forever

Five acts belong to the human and never move: **merge to the main branch,
production deploy, money movement, vendor mutation, secret put.**

Pick your own from your product's risks; the count is not the point. The property
is: an act that cannot be undone, or that binds the company, stays with the
person who carries the company.

**A written gate is not an enforced gate.** If the branch carries no required
reviews, the gate holds because the seats hold it. Write it, then check it held.

**Technical steps never carry the executive's name.** Scan the plan at lock, and
every dispatch after it, for a step named to the executive, and move any
mechanical step into the team lane. A rebase step named to a sleeping executive
stalled a build lane for one night, inside a two-day milestone.

## 4. The seats below the lieutenant

Each seat is defined by two things: what it decides, and what it never does.

| Seat | Decides | Never does |
|---|---|---|
| **Dispatch** | Project sequence, work-order wording, board state, estimates | Merges, writes product code, or calls work ready before the lieutenant certifies it |
| **Lead** | Work-order design, review verdicts, batch custody | Merges, or skips review of a builder's work |
| **Builders** | Only how to fill a work order that is already specified | Merges, starts ungated work, skips lead review, or shares a checkout with another writer |
| **Relay** | Nothing; it carries the executive's word and originates nothing | Vouches for an address; an address that arrives only over the relay is never trusted for outbound user data |
| **Critics** | Nothing; findings are fix rounds, not new product decisions | Reopens a locked design |

A critic sees truly and explains unreliably: reproduce every blocker before you
escalate it. Six rules bind these seats together.

**One dispatch voice.** Exactly one seat instructs builders. Everyone else
routes scope changes through that funnel. Direct probes for facts are allowed.
When two instructions cross, the builder works only on the scope valid under
both readings, and asks the funnel to reconcile.

**Spec, not a patch.** Write the intended behavior first. Do not land a local
fix that the spec does not name. When a fix is obvious to the lieutenant, the
deliverable is a finding, a trap, and an acceptance criterion — not a commit.
The builders live in the stack, and handing them answers removes the learning
that makes them useful. Weaken this rule only when the lieutenant is the only
builder.

**Fail loud.** A test that only passes on retry is a bug. Do not skip it, and do
not weaken the gate. A vendor rejection is a normal response; an error boundary
on a user action is your own defect. A green check is evidence, not proof of
done. A check that is always red teaches the team to ignore the channel it lives
in, so restore it or remove it.

**Done is not release.** Done means acceptance met, a discriminating probe
changed, lead reviewed, and the batch cites an exact commit. Release is a
separate act, performed only by the executive.

**The three-audience rule.** A feature is done when each audience can complete
its loop: customers see, understand, and act; operators observe, control, and
repair; no state dead-ends. A fail-closed design that is safe but invisible to
the operator is not done. Put *"what does the operator do with this state?"* in
the spec.

**Agents do not repair their own transport.** If a node is down, the seat flags
the fact and continues. Agents try too hard, and break transport while fixing it.

## 5. The four seat files, and the two rituals

A conversation is not durable. The seat is. Give every seat four files under its
own root, and two skills that read and write them: wire the rituals as the
`NAME-boot` and `NAME-stop` skills from [Recipe: Desktop Filedrop
Agent](Recipe-Desktop-Filedrop-Agent), which writes the transport half. This
section adds the loop half.

| File | Holds | Rule |
|---|---|---|
| Identity | Who the seat is, and the rules that outlive a conversation | Touched only when a standing rule changes; identity churn is a smell |
| Live state | Where we left off, what is in flight, what waits on the executive | Replaced **whole** at every stop, never appended |
| Lessons | What cost real time, or drew a correction | Appended, then curated; not hoarded |
| Goal | The standing objective and the living checklist | Read **first** on every boot, and after every compaction; written at every stop |

The goal file exists because a phase that lived only in a mockup was lost with
the conversation, and the milestone closed without it. **Scope exists only when
it is filed**, at adoption time.

**Boot.** Boot a fresh conversation, because long conversations degrade. The boot
skill is the seat's constitution: persona, comms contract, posture, then a fixed
sequence.

1. Read the goal file, then the other three seat files.
2. Verify the node is running. Flag it if not. Do not fix it.
3. Arm the inbox monitor, and prove it is running.
4. Backfill what was missed. The arming comes first, because a message that
   lands in the gap joins the monitor's opening baseline and wakes nobody.
5. Verify the live-state file's claims against the record — the tracker, the
   branch, the inbox — before you repeat any of them.
6. Process any voice or mail inbox, and fold it into the report.
7. Write the boot report and stop.

The report has exactly three sections, in this order:

```text
Where we left off   — one short paragraph, product terms only
Next actions        — numbered, each one a product outcome
Waiting on you      — each item with a recommendation attached
```

**Boot is like powering on a machine: it ends at the prompt.**

**Stop.** A record-sync ritual, not a goodbye. Park in-flight work and account
for every background task. Push every durable fact to its home: artifacts onto
the issue, gaps found in passing filed as issues, executive rulings landed
somewhere durable, files moved out of the scratchpad. Rewrite the live-state file
whole. Append to lessons. **Update the goal file and its living checklist, and
the durable checklist comment on the plan-of-record issue, in the same sitting**
— a checklist read on every boot and written on none rots from the day it is
created. Stop the monitor. Sign off short.

Between milestones, every seat removes its transient files. A seat's durable
state is a few megabytes. One team measured its seats holding 487 MB, of which
under 10 MB was durable; treat that as a starting point and measure your own.
Dispatch owns the pass; the lieutenant verifies the size.

## 6. Cadence

**Drumbeat.** A builder posts one line about every 30 minutes while work is in
flight, and the watch seat probes after 45 minutes of silence. Those two numbers
are one team's measured starting points, not a law. **Probes demand
observables**: a pushed commit, an exact HEAD, named remaining gaps. Status prose
without a pushed commit proves nothing. **Push is the checkpoint**, because
locally green is a verification state and not a delivery state. Three hours of
finished work once sat invisible when the builder's checkpoint was "verification
green" and the watcher's was "wait for the cite".

**Idle is not unreachable.** The alarm is an unanswered probe, never idle time
alone. And node liveness is not run liveness: a node reports healthy for hours
while the run behind it is dead, mail stacking up unread and the tree clean at
the last commit. Watch the output, not the process.

**A dead monitor makes the silence unmeasured, not quiet**, so re-arming is half
the fix. After a gap, backfill, check the world for motion during it, and probe
any lane that should have moved.

```bash
tell <builder> - <<'EOF'
Probe. Reply with: pushed commit SHA, current HEAD, remaining gaps by name.
EOF
```

## 7. The milestone process

Run every milestone through these nine steps, in order:

1. **Plan first, with mockups.** The lieutenant helps. The executive locks.
2. **The contract is a durable page.** The tracker milestone points at it. After
   the lock, that page is the acceptance record.
3. **Turn the locked page into tagged issues.** Dispatch and the lead do this;
   the lead writes the work orders. One issue is a big chunk a builder can own.
   The estimate is written only after the issues exist.
4. **The checklist is "are all milestone issues closed", and nothing else.** A
   new requirement becomes another tagged issue.
5. **Few batch pull requests.** Merging closes issues.
6. **The lieutenant stays out of product chatter**, never redirects the team off
   the locked plan, and reviews at pull-request time only.
7. **Critics receive the locked plan and the mock**, and decide nothing new.
8. **Three attestations close a milestone, in this order:**
   - dispatch attests every issue is closed, citing the meter at zero open;
   - the lead attests all code is implemented, citing the batch tip and its
     green runs;
   - the lieutenant attests the result matches the locked plan, citing a walk of
     the plan page against evidence from the deployed result.

   **An attestation without its citation does not count.** This is the strongest
   single mechanism here.
9. **The executive reviews:** rubber stamp, or change requests.

Mid-flight, a change to the locked page is a **dated addendum** naming what
changed, why, and whose word authorized it. Never a silent edit. Bugs found
between milestones take no tag, and must not steal from the live milestone.

**Certification binds to an exact commit with run proof.** A pre-read starts with
continuous-integration state at that commit, and ends with a full acceptance-item
walk: one observable check per named item, with layout and order claims verified
against the rendered result rather than the model. Climb all three rungs: a
pre-gate is not a pass, a pass is not a fold, and a push-tier green is not a
heavy-gate green. The middle rung is what stops a certifier folding a gate on a
pass.

**The tracker is the record**, and the seat files are an index into it. Dispatch
messages are transport. A verdict that exists only in a message did not happen.

### The change register

Every production infrastructure change gets an index row, and every change-set
gets an event page. Five rules make the register trustworthy:

1. **Link to evidence, never restate it.** One contradiction with a system of
   record costs the reader trust in every other row.
2. **Append only.** A wrong entry gets a new correcting row.
3. **Timestamps come from resource metadata**, not from recollection.
4. **A gaps section is mandatory.** A register listing only successes is a
   marketing document.
5. **One row is one authorization**, however many resources moved.

Write while the detail is live. **Publish the predicted change count before every
apply**, so every change leaves a prediction-and-outcome pair behind it.

## 8. The quality loop

Round zero is the deterministic gates. Then critique and repair, with a default
cap of three cycles. **Exit when two consecutive rounds find nothing new and
differ on at least one axis:** viewport, role, data density, locale, state, or
reviewer. Two dry rounds on the same axis prove nothing. Tag every finding as
observed, interaction-tested, rule-derived, or hypothesis, and measure yield by
severity rather than by comment count.

Four rules keep this off the treadmill:

- **Turn every finding class into a construction rule**, so the class cannot
  recur. This is the compounding one.
- Bake critic-derived acceptance rows into work orders up front.
- Treat demo data as product surface.
- Run a critic early, on the first finished slice.

**Comment hygiene is the worked example of that first rule.** A review round
keeps finding the same defect: code comments carrying provenance — issue numbers,
spec names, work-order tags, review-round markers, change receipts. The
construction rule states the constraint in plain domain language and puts the
provenance in the commit message, where it belongs. A lint script in the push
tier enforces the mechanical part, and the class cannot recur. Every finding
class you meet twice deserves the same treatment.

Perfect is the enemy of good: the train ships, polish continues after publish.

## 9. Delegation and capacity

Model capacity is a budget. Spend it deliberately.

- **Orchestrate, do not labor.** The main loop cuts work, reviews results, and
  decides. It does not edit code, run sweeps, or write documents.
- **Cheap models for labor, expensive models for thought.** Implementation, test
  runs, sweeps, and summarization go to the cheaper model; architecture, review,
  and analysis go to the expensive one. Skip delegation only when the work is
  smaller than the delegation prompt.
- **Batch work orders.** Group the work you dispatch, and run one adversarial
  sweep per group or milestone, never per item. A persona panel runs at gates
  only.
- **Research off the paid path.** Deep research goes to a separate tool, off the
  metered path. Research to the evidence, not to the executive's stated lean: a
  study that confirms the lean because the lean was stated is worth nothing.
- **One writer per worktree.** Never two writers in one checkout. Commit and push
  early, and stage explicit paths rather than the whole tree.
- **Keep the vocabulary plain**: gate, pass, hold until green, skeptical re-read,
  check the failure paths. Dense adversarial or security framing, accumulated
  across a long session, can trip a content monitor and force an expensive model
  swap mid-run. Same content, lower temperature words, and it applies to
  reasoning and not only to outbound messages.
- **Evidence is a self-contained document.** The executive forwards what you
  send, so send a document and not a link. Inline attachments are for tens of
  kilobytes: the binding limit is the agent's own output ceiling, not the mail
  service's cap. State limits as measurements, never as priors.
- **Route each channel by whether delivery is observable.** Time-sensitive
  traffic goes where delivery can be seen; anything that must not be lost goes
  to the durable channel. Silence on a lagging channel is lag, not loss, so do
  not re-send in a panic.
- **One named time zone, on every surface.** Every time the loop writes or says
  carries the same named zone. Convert a transport stamp to that zone before you
  reason about it and before you report it. Seats sit on different clocks, and an
  unconverted stamp turns "this morning" into an argument.

## 10. What this loop does not solve

Seven gaps. Read them before you claim the loop is finished:

- **The executive's time is not measured.** Every rule claims to save it, and
  nothing counts it: no number for how many decisions were made this week, how
  long each took, or which rule reduced the load. A loop that optimizes an
  unmeasured quantity is guessing.
- **The lieutenant's misses have no aggregate.** Owning a miss in public, first
  person, in the same artifact as the work, makes the record credible. But
  nobody can see the miss rate or which check classes keep failing, and the
  lessons file is curated by the seat that made the mistakes.
- **Critic yield is not measured.** The exit rule and the cycle cap are guesses.
  Nothing measures yield per round, how often a critic blocker survives
  reproduction, or the cost of the false ones.
- **Idle versus unreachable is still manual.** The detector is a probe with a
  timer behind it. A heartbeat a seat emits only while it is executing would
  close this, and it is not built.
- **Evidence transport is unsolved.** The executive needs a self-contained
  document; the agent cannot attach more than tens of kilobytes; shared-drive
  copies leave no delivery signal. No path is both self-contained and cheap.
- **Tool-state hygiene has no automation.** Seats accumulate session transcripts,
  attachments, and packet copies until somebody measures them. The cleanup pass
  is a checklist item owned by a person; nothing enforces it, and nothing reports
  size on a schedule.
- **Written gates are not enforced gates.** With no required reviews on the main
  branch, the whole structure rests on seats choosing to hold it.

One more thing is unknown rather than unsolved: the loop has run under one
executive only, so which parts are the pattern and which parts fit one person is
not yet established.

## Quick reference

```text
THE TWO TESTS
  up    "What does this change about the product?"
  down  "Is this a product decision or an irreversible act?"

THE FIVE GATES (executive only, forever)
  merge to main · production deploy · money · vendor mutation · secret put
  technical steps never carry the executive's name

THE FOUR SEAT FILES
  identity    changes only when a standing rule changes
  live state  replaced whole at every stop
  lessons     appended and curated
  goal        read first on boot, written at every stop

THE BOOT REPORT
  Where we left off · Next actions · Waiting on you

THE THREE ATTESTATIONS (in order, each with its citation)
  dispatch: every issue closed, meter at zero open
  lead:     all code implemented, batch tip and green runs
  lieutenant: result matches the locked plan, walked against deployed evidence
```

**Top traps:** a mechanical step named to the executive; a status line with no
pushed commit; a scope item that lives only in a plan document; an attestation
with no citation; a silent edit to a locked page; two writers in one checkout; a
check that is always red; a time written without its named zone.

Seat mechanics live in [Recipe: Desktop Filedrop
Agent](Recipe-Desktop-Filedrop-Agent); router, remotes and storage live in the
repo under `docs/a8s.md`.
