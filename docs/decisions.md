# Decisions

Outranks the PRD where they differ.

## D-001 · 2026-09-21 · Reuse at session 0

`reuse-scan.py find` for anchor / run sheet / call sheet / cascade / conflict /
turnover / dependency. **No donor for the cue engine** — the PRD's "Knotwork
scheduler" does not exist on disk, and event-toolkit's logistics package only
labels a run-of-show section. Lifted from **groundwork**: `src/clock.ts`,
`src/money.ts`, `src/db.ts` + `prisma.config.ts` (cloud-DB guard),
test harness `resetDb`, vitest config, script layout, `vercel.json`
ignoreCommand. Groundwork governs those if the two diverge.

## D-002 · 2026-09-21 · Time is minute-of-day on a local date

Sessions and cues store `day` (Postgres `date`) + `startMin`/`endMin`. A show
runs on the venue's wall clock; instants would let a server timezone or DST
move a cue. Sessions end by midnight (check constraint) — a gala past 00:00
is a known ceiling, not yet a requirement.

## D-003 · 2026-09-21 · Stale is derived, not flagged

The PRD says agenda changes "flag downstream artifacts stale". Instead of a
flag column that every write must remember to set, each derived artifact
stores the agenda version it was built from; stale = behind the current
version. Nothing can forget to set it.

## D-004 · 2026-09-21 · Turnover is strike + reset, per room

Two integer columns on `Room`. A gap of exactly strike + reset passes.
Speaker conflicts are overlap only — back-to-back in different rooms is
allowed; walking time between rooms is the producer's call.

## D-005 · 2026-09-21 · Model per item

Phase 1 runs on `opusplan` (Shane's pick): Opus plans the engines, Sonnet
builds.

## D-006 · 2026-09-21 · Cue times derive; only anchors are stored

A cue is fixed (`day` + `startMin`) or anchored to a session or cue edge plus
an offset, with an optional end-by anchor for slack. No derived time is ever
written, so nothing can drift from its anchor. The run sheet pins the agenda
version it resolves against (`Event.runSheetVersion`, one pin per event — the
agenda is versioned per event). A change is `rebase` and/or cue edits; preview
is the same transaction rolled back, and commit refuses on any problem or if
it would move anything other than what the preview showed. So the stored
graph is always clean against its pin, and a rebase that compresses a cue has
to land together with the edit that fixes it.

Compression is modelled as end-by (fixed duration, deadline, slack), not as a
stretchable cue between two anchors. Add a min-duration stretch cue if
producers ask for "cocktails fill the gap".

## D-007 · 2026-09-21 · The public snapshot carries session ids

Cues anchor to sessions as published, so `PublicSession` gained an opaque
`id`. It is a cuid and reveals nothing; it was added to the projection
deliberately, as the projection's own comment requires.

## D-008 · 2026-09-21 · Call-sheet audiences are roles; cues are tagged

Shane's pick. Each event has named `CallRole`s ("Florist", "A1 Audio") that carry
report-to text, and cues are tagged to them many-to-many (`CueRole`). A role's
sheet is exactly its tagged cues, projected to label, room, day and times.
A table rather than a tag array on the cue, because a typo would otherwise
invent a role, and report-to needs somewhere to live. A role rather than a
person, because people are S-5's staffing model.

- **Call time** is the day's first cue, so it cascades. To call a role
  earlier, add a load-in cue.
- **Speakers get no sheet yet.** The published snapshot names speakers but has
  no ids. That comes with the speaker portal (P0-3).
- **No PDF route.** Issues and PDFs exist as functions. Tokenised delivery is
  P1-3, and an unauthenticated per-role URL would be its own disclosure.
- **PDF** uses the house renderer lifted from rental business (pdf-lib, tagged,
  Helvetica/WinAnsi). A label outside WinAnsi, such as an emoji, fails to render.

## D-009 · 2026-09-21 · A call sheet is stale by content, not by version number

Each issue records the agenda version its run sheet was pinned to. A sheet is
**stale** when the run sheet is behind the agenda (nothing can be trusted
until the rebase) or when its projection no longer matches the last issue.
Strictly comparing version numbers would flag the florist's sheet forever
after a keynote move that never touched it, and re-issuing it to clear the
flag breaks "re-issue exactly the affected sheets". Issuing is refused while
the run sheet is stale, and an unchanged sheet is never re-issued.

## D-010 · 2026-09-21 · The running offset derives from an append-only GO log

Shane's pick. The stage manager calls GO on a run-sheet row, which appends a
`LiveMark` (row, room, planned start, actual minute from the clock). Nothing
stores an offset. Per room, for today only, the offset is the latest GO's
actual minus planned start. Once the next row is overdue, it rises to now
minus that row's planned start, so a cue that has not gone yet is at least
that late. Projected time is planned + offset for every row after the current
one. No cue is ever written, so live mode cannot move the run sheet or the
call sheets built from it.

- **A wrong GO is corrected by the next GO**, because the latest one wins. The
  log keeps both, which is the planned-vs-actual record P1-5 needs.
- **Offsets are per room**, because tracks run independently. The offset does
  not propagate across rooms or through anchors, and slack does not absorb it.
  Add absorption if SMs ask for "lunch soaks up the overrun".
- **No auth on GO.** The app has no users yet. Day-of roles arrive with S-5
  staffing, and GO should be gated to the SM there.

## D-011 · 2026-09-21 · GO is gated to the room's stage manager by assignment, not by login

Closes D-010's "no auth on GO". A GO names who called it (`LiveMark.staffId`),
and `markGo` refuses anyone without a `stage_manager` assignment for this
event, today, on that room or event-wide (a null room is a show caller over
every room). The check is on the day, not the shift window, so a GO a few
minutes past a shift's end is not refused mid-show.

- **This is not authentication.** The app still has no users. `?as=` on the
  live page picks who is calling from today's on-duty stage managers, and GO
  shows only in that person's rooms. The gate is structural: no code path
  logs a GO for someone who is not on duty for the room. A login binds the
  identity when the app gets users, and the check stays the same.
- **Capacity belongs to the person, across events** (Groundwork's crew-day
  cap). Overlaps and minutes past `maxMinutesPerDay` are refused and named.
  There is no override. Groundwork logs capacity overrides, and one gets added
  here if producers ask to book someone past their cap on purpose.

## D-012 · 2026-09-21 · Phase 2 items run bureau before pipeline, against the PRD's own numbering

The PRD lists P0-3 (pipeline) before P0-4 (bureau), but the pipeline's
tokenized portal is per-speaker and its distribution builder must check
consent before packaging an asset — both need the bureau's `Speaker`
lifecycle/consent fields to already exist. Phase 2 is scoped as S-7 (bureau:
lifecycle, profile/AV/honorarium, rehearsal slots, consent flags as a gate
function with its own no-path unit test) → S-8 (portal, versioning,
validation rules) → S-9 (lock, override, distribution builder — calls S-7's
gate) → S-10 (chase dashboard, unifying both) → S-11 (gate: e2e + demo).

This keeps CLAUDE.md's hard rule #6 ("no code path distributes an unreleased
asset") true from the moment distribution exists, rather than bolted on
after S-9 ships. It also matches the Build Notes' TDD order — conflict
engine → cascade → validation rules → consent no-path test — since the
*fixture* proving the gate holds end-to-end lands with S-9, even though the
gate function itself is written and unit-tested in S-7.

## D-013 · 2026-09-22 · A rehearsal is a session; its conflicts block publish like any other

`src/agenda/conflicts.ts` already anticipated this (P0-1's docstring). A
rehearsal is a `Session` with `isRehearsal: true` — same room/turnover/speaker
conflict checks, same draft-is-free-to-conflict rule. `loadGrid` returns every
session, rehearsals included, so `detectConflicts` sees the whole picture and
a double-booked rehearsal blocks publish, named like any other conflict. The
only change at publish is the public snapshot: `publishAgenda` filters
`isRehearsal` sessions out of what it writes to `AgendaVersion.snapshot`, so
rehearsals never reach the public agenda, call sheets, or (per D-006) a cue
anchor that survives a rebase. One rule ("a clean grid publishes"), not two.

## D-014 · 2026-09-22 · Speaker lifecycle: guarded transitions plus a logged step-back; consent is a filter

Shane's pick, for S-7. `advance()` moves one step at a time and is refused,
naming the reason, unless the step's guard is satisfied (`contracted` needs
an honorarium and a signed contract; `content_complete` needs a bio;
`rehearsed` needs a rehearsal session booked; `showed` needs a real agenda
session; `released` needs consent *recorded*, not that every flag is yes). A
producer's correction is a separate function, `revert()`: it goes backwards
only, requires a reason, and does not re-run the guards — the correction is
what fixes a wrong one, so it cannot be blocked by the guard it is fixing.
Every move, forward or back, appends to `SpeakerTransition` (append-only,
like `AgendaVersion` and `LiveMark`); there is no `by` column yet — the app
still has no users, same as D-011's GO log before staffing existed.

`src/bureau/consent.ts` gates hard rule 6 as a **filter**, matching
`projectCallSheet`'s shape (D-008): callers get back only what may release,
plus why each held-back item was held. `consentRecordedAt == null` withholds
every asset kind regardless of the three flags — an unanswered speaker is not
a "no", but it is not a "yes" either, and the gate treats it as neither.

## D-015 · 2026-09-22 · Content turn-in: real file inspection with honest gaps; a validated deck gates content_complete

Shane's picks, for S-8.

**Facts come from the file, not the uploader.** A pure extractor reads what it
can with no new dependency: byte size and sniffed type for everything; PDF
page aspect ratio and embedded fonts via pdf-lib (already installed); PNG/JPEG
pixel dimensions from header bytes; MP4/MOV codec from the sample-description
box. A rule whose fact could not be read (PPTX fonts, brand-template fit)
returns **needs review** — never a pass. A version's validation is
failed > needs review > passed; only *passed* counts as validated.

**Rules are data, per event**, keyed to a deliverable kind; the evaluator is a
pure function over (facts, rules), and every failure carries its own
plain-language fix. Results are stored per version, append-only, so S-9's
re-validation on override is a new run beside the old one, not an overwrite.

**`content_complete` now needs a bio and a latest deck version that passed
validation** (D-014's guard, tightened). S-9 tightens it once more, to
"approved and locked", when lock exists — deliberately two edits rather than
leaving the guard meaningless for an item.

Defaults taken without asking (reversible): file bytes live in Postgres
(`bytea`) with a stored SHA-256 — local, transactional, and S-9's checksummed
manifest reads the hash rather than re-hashing; portal tokens are random,
stored only as a SHA-256 hash, one per speaker and one per sponsor, revocable
by reissue; comments have an author side (producer/submitter) and no `by`,
same as D-014.

**Addendum (S-8 build).** The brand-template `manual` check is seeded on
sponsor banners, not decks. `manual` always returns *needs review*, and only
*passed* validates a deck, so on decks it would make `content_complete`
unreachable until S-9's approval exists. S-9 can move it back once an
approval resolves a review. Also: with several deck deliverables, the guard
requires *every* deck's latest version to have passed, not just the most
recent upload.

## D-016 · 2026-09-22 · Show-file lock, override, and two kinds of package

Shane's picks, for S-9.

**Lock is an append-only pointer, not a flag on a version.** `ShowFileLock`
rows say which version of a deliverable is the show file; the latest row wins.
The first is an *approve* (latest version only, refused if its validation
failed — an approval resolves *needs review*); every later one is an
*override*, which needs a reason and re-runs the event's current rules as a
new `ValidationRun` beside the old ones. **A failed re-validation refuses the
override** (Shane's pick): the lock stays where it was and the run stays in
the log with its fix list. A late upload through the portal is accepted as a
new version as before; it just does not become the show file until a producer
overrides. Versions were already immutable (S-8), so "locked files are
immutable" means the pointer cannot move without a logged override.

**`content_complete` now needs every deck approved and locked** (D-015's
guard, tightened as promised). Because approval resolves a review, the
brand-template `manual` rule moves back onto decks (D-015 addendum reversed).

**Playback is not distribution (Shane's pick: both, split by package).** A
*room* package is the playback set for one room: every locked deck and video
owned by the speakers of that room's published sessions, in agenda running
order, with a named gap for each one not locked yet. It has no consent check:
it plays a presenter's own deck in their own session, and gating it on
"distribute deck" would pull the deck from its own talk. An *attendees*
package is the post-show deck bundle, and every entry goes through
`releasable(…, 'deck')`: a withheld speaker's deck is not in the manifest at
all, and the reason is shown to the producer only. That is where hard rule 6
lives, and its no-path sweep test lands with it (D-012's fixture). This
corrects D-012's assumption that the room builder was the gate.

**A package is stale by content, like a call sheet (D-009).** Each build is an
append-only `DistributionPackage` with its manifest, a SHA-256 over the
manifest's canonical JSON, and the agenda version it was built from. Stale
means the manifest built now would have a different checksum. So an agenda
change that does not touch a room leaves its package current, and nothing can
clear the flag except a rebuild that makes the stored checksum match again. An
unchanged package is never rebuilt. Rebuild is a producer's button, not
automatic (the backlog's wording): the stale flag is the signal, and an
automatic rebuild would hide what changed.

**Running order comes from the published snapshot.** Sessions, their order and
their speakers are read from the latest `AgendaVersion`, so a draft speaker
swap does not reach a package until it is published. For that, `PublicSession`
gains `speakerIds`: opaque cuids like D-007's session ids, added to the
projection deliberately. This closes D-008's "the snapshot has no speaker ids".
Snapshots published before this carry none and contribute nothing to a
package; republish to fill them. Sponsor deliverables have no room, so they are
in neither package yet.

## D-017 · 2026-09-23 · Deadlines derive from the agenda; the cadence is a unique key

Shane's picks were not needed here — these follow from rules already set, and
are recorded because each had a tempting wrong answer.

**A deadline is never stored.** It is the owner's first call minus the lead
time for that kind: `addDays(callDay, -leadDays)`, computed on read
(`src/chase/chase.ts`). "First call" is the owner's earliest session, rehearsal
included — which is what makes the validation/rehearsal lead the PRD asks for
fall out for free, since a rehearsal *is* a session (D-013). So moving a
speaker's session moves their deadline with it, and there is no stored date to
go stale. This is D-003's rule applied to turn-in, and the alternative — a
`dueAt` column set when a deliverable is created — is exactly the silent drift
the project exists to avoid.

**Lead time is data, per event and kind** (`DeadlinePolicy`), like
`ValidationRule`. A kind with no policy shows **"no lead time set"** rather
than falling back to a constant: a fabricated deadline is worse than an
absent one, because a producer would chase against it. A second source of
truth in code was the tempting shortcut; there is one source.

**The reminder cadence is a unique key, not scheduling logic.** Steps are days
before due — 14, 7, 3, 0, −3, −7 — and `Reminder` is unique on
`(deliverableId, step)`. A step therefore cannot be sent twice however often
the producer clicks, with no dedupe code and no lock. `cadenceStep(daysLeft)`
returns the *most urgent step reached*, so **a skipped step never fires
retroactively**: a board opened for the first time a week late sends one
reminder, not the four it "missed". The alternative — replaying every missed
step — would deliver a burst of stale mail to someone who is already behind.

**The outbox row is the send.** There is no mail transport behind it,
deliberately: what a producer needs is proof it went out and when, and the
row is append-only (trigger) so it is kept exactly as sent. The body is
rendered once, at send time, and stored — never re-rendered later against a
deadline that has since moved.

**The chase board can only chase a deliverable that exists.** No phantom rows
are synthesised for a speaker who was never asked for a deck. That pushed a
change into the seed instead: every booked speaker gets a `Session deck`
deliverable, so the ones behind are overdue rows on the worklist rather than
invisible. A speaker with nothing on the board is a producer who has not asked
yet — which the bureau's missing-item flags say directly.

**Missing-item flags are the guards' own messages.** `missingItems()` in
`src/bureau/bureau.ts` is a superset of `contentMissing()` rather than a
parallel list, and the "next step blocked" line is `nextStepBlocked()` — the
same table `advance()` enforces. The board cannot disagree with the lifecycle
about whether a deck is approved, because it is not forming its own opinion.

## D-018 · 2026-09-23 · Phases 3–4 run the budget sink first; P1s are ranked by what they reuse

**Phase 3 is S-12 budget → S-13 attrition → S-14 RFP → S-15 gate.** The PRD
lists attrition and RFP first and calls the budget "spine", but three later
features post money into it: accepted attrition exposure, RFP awards, and
contingency cost deltas. Building the ledger first means each of those writes
a real committed line from its first day. Otherwise all three would need
retrofitting, which is what D-012 avoided for consent. Vendor compliance goes
with the budget because the vendor record is what an award lands on, and an
award to a vendor whose COI has lapsed should be flagged when it happens.

Attrition comes before RFP because it is the smaller surface and its money
link is one line (an accepted exposure), so S-13 proves the sink before S-14
leans on it hard. Registration headcount rides with RFP (S-14) and not with
the budget: per-head catering lines are the only thing in scope that reads
it.

**Phase 4 is S-16 plans → S-17 execution → S-18 venue profiles → S-19
capstone.** Contingency splits the way the pipeline did (D-012): the data and
the decide-by cue first, then execution through the existing cascade, with
the rain-call fixture landing in S-17. Venue profiles are the last of P0-8.
They sit in Phase 4 because load-in and load-out slots are run-sheet cues,
and the capstone should run with every P0 in place.

**The P1s come after the capstone and are ranked by reuse.** The PRD asks for
"P1 in ranked order" without giving a ranking. The order here is: P1-5
reconciliation (the GO log from D-010 already holds the actual times), P1-3
vendor portal (the token pattern from S-8 plus compliance from S-12), P1-1
crew rules (rules-as-data, as in validation), P1-6 client approvals, P1-7
dietary rollups (needs S-14's registration), P1-4 cross-event conflicts (the
crew model already counts capacity across events, so part of it exists), and
P1-2 attendee distribution last, because it needs an attendee delivery channel
and attendee-facing features are a non-goal. This is a default, not a verdict.
Re-rank it at S-19 if the capstone shows a different gap.

## D-019 · 2026-09-23 · Compliance nags get a sibling outbox; a budget line is what asks for papers

Settles the open question S-10 left for S-12. Shane's picks were not needed.
Each of these follows from a rule already set, and each is recorded because
it had a tempting wrong answer.

**`ComplianceReminder` is a sibling of `Reminder`, not a generalization of
it.** Generalizing would have meant nullable foreign keys (deliverable *or*
vendor), a check that exactly one is set, and a migration of rows that are
append-only by trigger. Two narrow tables keep real foreign keys and share
the only thing actually common to them, the cadence: `cadenceStep()` and
`WARN_DAYS` are imported from `src/chase/chase.ts`, not copied. An outbox
that covers every kind of reminder can be a `UNION` view later if a page ever
needs one. None does yet.

**The cadence key includes the due day.** `ComplianceReminder` is unique on
`(eventId, vendorId, kind, dueOn, step)`. A renewal that still lapses before
the show moves the due day, so its nags start a fresh cadence with no reset
code. The same key also makes each nag per event, which is right, because
the due day depends on the event's dates.

**A vendor needs papers for an event because it has a budget line on that
event.** Nothing else puts a vendor on the worklist, so a vendor Showcall
has never paid is never nagged. Vendors and their documents are house-wide,
like `Staff`: one COI on file covers every event it spans.

**Due days derive, as in D-017.** A missing document is due on the event's
first day. A COI that lapses before the event's *last* day is due on its own
expiry date. "In force through the last show day" counts as covered. A W-9
has no expiry, and a COI must have one. Both rules are a check constraint as
well as a refusal. Documents are append-only: a renewal is a new row, and the
latest one received is the one in force.

**Budget lines are working state; history is the snapshots.** Actuals arrive
as invoices do, and a change order moves a commitment, so a line is
editable. Every figure it ever held that mattered was frozen into an
append-only `BudgetSnapshot`, and the view shows drift against the latest
snapshot. An append-only line ledger (every change a new row) was the
alternative. It would make the view re-derive current state on every read,
to answer a question the snapshots already answer. Lines cannot go negative
(check constraint). A credit is its own line, not a sign flip hidden inside a
total.

**Dollars are parsed to cents without a float.** `parseCents()` splits the
typed string on the decimal point and does integer arithmetic. `"12.345"` is
refused by name, not rounded.

## D-020 · 2026-09-23 · Attrition: thresholds net, decisions execute exactly what was framed

Shane's pick, for S-13: **a later threshold nets what earlier ones already
put on the budget.** Each threshold shows its full shortfall. An accept posts
only the part not yet accepted, so the budget carries the worst shortfall
accepted and never the sum. The alternatives were independent penalties,
which double-count the same unsold room-nights, and billing only the final
threshold, which turns earlier dates into review dates. The rest follows
from rules already set:

**Nothing is stored that can be derived.** Pickup, projection, shortfall and
the release count are computed on read from the contract nights, the
reservations (each dated `bookedOn`) and the decision log (`assess()`, pure).
A passed threshold is judged as of its own date. Bookings and releases after
that date do not rewrite it.

**The projection is the average pace so far,** carried to the threshold or
the cutoff, whichever comes first, and rounded down. "80%" rounds the
requirement up. Both roundings lean toward raising the alert. An alert means
an open shortfall inside `ALERT_DAYS = 14`. Beyond that window it is a
*watch*. The alert shows on the rooms page and does not go to the outbox:
its audience is the producer, not a vendor.

**The release it asks for is exact.** The count is `contracted −
floor(100 × (projected + accepted) / percent)`, the smallest release that
clears the open shortfall, and a fixture proves that one fewer does not.
Releases come off the emptiest nights first. A release is a logged decision
(`AttritionDecision` plus per-night `BlockRelease` rows, both append-only)
and never an edit to the contracted nights.

**A decision carries the figure the producer saw.** It is refused if the
numbers have moved since the page was rendered. Nobody signs off on an amount
they did not see. An accept posts a `travel` line against the hotel (a
`Vendor`) in the same transaction as the decision, through `addLine(…, tx)`,
and a check constraint ties every accept to its line. Every write locks the
block row, because inventory and netting are both read-then-write.

**The cutoff returns unsold rooms to the hotel.** After it, nothing books and
nothing releases, and attrition is still owed on the contracted block,
because that is how the contracts read. Speaker, staff and VIP rooms are
reservations like any other. They link their person (check constraint) and
count toward pickup.

Not done: cancellations (a reservation is deleted by hand for now, so a past
threshold's pickup can shift), caps on how much can be released, partial
releases (a producer releases the exact count or accepts), and paying for
the rooms themselves on a master bill.

## D-021 · 2026-09-23 · RFP normalization: a base price, three answers per line, and an award that records rather than refuses

For S-14. None of these needed Shane's pick. Each follows from a rule already
set, or is the default that is cheapest to reverse.

**A quote is a base price plus answers.** The base is flat or per head, and
it covers every line answered `included`. An `extra` line adds unit ×
quantity. An `excluded` line is a gap, and the total leaves it out. This
matches how the proposals read ("$72 per person, all-inclusive — service staff
additional"), so entering one is transcription rather than arithmetic. Per-line
prices for included items were the alternative. Vendors do not state them, so
they would have been invented.

**Every line must be answered.** A quote cannot be entered with a line left
blank. A vendor who stayed silent on an item is recorded as `excluded` until
they say otherwise. This removes an "unanswered" state from the matrix, and
with it the question of whether silence means included.

**Quantities derive.** A `per_head` line's quantity is the registration total,
summed across attendee types and read at compare time. An `each` line's
quantity is set on the RFP. A `flat` line's quantity is one. Nothing is stored
that can go stale when registration moves.

**"Lowest complete" skips any quote with a gap.** The cheapest quote on paper
is often cheap because it leaves something out. The matrix highlights both the
gap row and the excluded cell.

**The schema is data, and an RFP copies it.** Editing `LineSchema` never
rewrites an RFP that is already out to vendors. RFP lines cannot be added
after creation, so every quote on an RFP answers the same list.

**The award follows D-020's rule.** It carries the total the producer saw, and
it is refused if that total has moved (a headcount change, a revised quote).
The budget commitment and the `Contract` are written in one transaction
through `addLine(…, tx)`, and each row is unique on the RFP, the quote and the
budget line. After the award the RFP is closed: no quotes, no quantity edits.

**Lapsed papers and gaps are recorded, not refused.** The award stores what
`papersOutstanding()` said at that moment (the same rule the compliance
worklist uses; `standing()` is shared) and the quote's gaps. Refusing would
block a producer from signing the only caterer available. What D-018 asked for
was that the award be *flagged*. Once the vendor has a budget line, it joins
the compliance worklist on its own (D-019).

**The contract status only moves forward:** awarded → sent → signed.

Not done: a headcount change after the award does not move the commitment.
Per-head guarantee adjustments are change orders (`updateLine`). Also not
done: per-attendee-type quantities (catering for sales reps but not guests),
percentage lines (service charge, gratuity), and attaching the vendor's PDF.

## D-022 · 2026-09-23 · Contingency plans: the decide-by is a cue, escalation is keyed by the deadline

No picks were needed from Shane for S-16. Each choice follows from a rule
already set, and is recorded because each one had a tempting wrong answer.

**The decide-by is a run-sheet cue, not a timestamp column.** A plan owns
exactly one cue (`decideByCueId`, unique), labelled `Decide: <title>`, zero
minutes long, fixed or anchored like any other (D-006). So "call it 7 hours
before the reception" moves with the reception, and the PRD's "decide-by
times enter the run sheet as cues" is literally true: the cue is in the run
sheet, and the live console shows it. The plan and its cue are written in one
transaction (`insertCue(tx, …)`), and a decide-by that breaks the run sheet
is refused with the plan. The cue is tagged to no role, so it never reaches a
call sheet (hard rule 7).

**State is derived on read; the only write is the escalation outbox.**
`open` → `due` inside `WARN_MIN = 60` → `overdue` at the decide-by →
`decided` once a `ContingencyDecision` exists. The escalation's unique key is
`(planId, day, minute)`, meaning the deadline itself. One deadline escalates
once however often the sweep runs, and a decide-by that moves later owes a
fresh escalation at its new time. This is the same move as the chase cadence
(D-017) and compliance (D-019). It goes to the owner and every producer on
the event, deduplicated.

**The sweep is a route for a scheduler, not a side effect of a page.**
`/api/cron/escalate` runs `escalateAll`, and `vercel.json` schedules it each
minute. Nothing is deployed, so locally the dashboard state is exact but the
outbox row appears only when the sweep runs (the seed runs it once, and so
could a `curl`). Writing on page render was the tempting shortcut. D-017 kept
send out of GETs on purpose.

**A branch is data in the cascade's own shape.** `cueEdits` is `CueEdit[]`
plus an optional `roomId`, because a rain call is a room move. The cascade
does not take `roomId` yet, and `diffTimings` does not see a room change. S-17
adds both, since an unseen room move would slip past the preview-equals-commit
check. Cue and room references are checked at creation. Whether the variant
still applies cleanly is S-17's preview, at execution time, against the sheet
as it is then.

**A cost delta is non-negative (check constraint).** It posts as a committed
line through `addLine` (D-018), and lines cannot be negative. A branch that
saves money, such as cancelling a tent, is not expressible yet. Add it as a
change to an existing line if a producer asks.

**A decision is one per plan, of that plan's own branch** (composite foreign
key), and append-only. S-16 creates the table so that "unmade" is a real
query. S-17 writes it.

Not done: creating plans from the UI (the seed and `createPlan` only), and
branches that change the agenda. "Hold the keynote 10 minutes" is a publish,
not a cue edit, so a branch cannot express it.

## D-023 · 2026-09-23 · Executing a branch: one transaction, the preview is the contract

No picks were needed from Shane for S-17. Each choice follows from D-006 (the
cascade is the only writer of the run sheet) and D-022.

**The cascade learned rooms before it learned branches.** `CueEdit` takes
`roomId` (checked against the event), and every timing now carries its room
name, so `diffTimings` reports a move whose only change is the room. Without
this, the rain branch's room move would have passed a preview that showed
nothing. As a side effect, a rebase that moves a session to another room now
shows up in its preview too.

**The decision, the cue edits and the cost line are one transaction.**
`commitCascade` takes an `also(tx, result)` hook that runs after the
preview-equals-commit check, under the event lock. A refusal there undoes the
cascade. The decision row stores the cascade exactly as committed (`moved`)
and the budget line it posted (`budgetLineId`, unique). A second caller finds
the decision under the lock and is refused.

**Call sheets re-issue after the commit, not inside it.** `issueCallSheets`
reads the committed run sheet and issues only the roles whose projection
changed. A stale run sheet (agenda published past it) refuses to issue: the
call still stands, and the sheets show stale. The re-issue is stamped with
the decision's own instant, which is how the decision log names the sheets
without a join table.

**Vendor notices go out with the decision.** The decision row is the send
record for the taken branch's notices (branches cannot be edited), so there is
no separate outbox. Add one when a notice has to be delivered somewhere real.

**The branch not taken is archived by staying where it is.** Branches are
never edited or deleted once a decision references the plan (restrict FKs),
so the plan shows both, marked taken or not taken.

**The execute form carries the preview.** The `expected` cascade goes in a
hidden field. If the sheet changed since the preview, the commit refuses
(`CascadeChanged`) and nothing is written: no decision and no budget line.

## D-024 · 2026-09-23 · Venue profiles: house facts the cascade checks

No picks were needed from Shane for S-18. Each choice follows from D-006 (the
cascade is the only writer of the run sheet) and D-023.

**The profile is split by what it describes.** `Venue` holds building-wide
facts: dock bays, dock hours, the longest truck the dock takes, wifi, and the
union house's minimum call. What a space can take (ceiling, rigging points and
their rated load, house power) is on `Room`, because a rain call moves a cue
between rooms and the check has to follow it. A null ceiling means open air.

**A load slot is a cue plus its needs.** `LoadSlot` hangs off a cue, the same
way a contingency plan hangs off its decide-by. Its time is never stored. The
seeded AV load-out is anchored to the reception, so the rain call pushes it 30
minutes, and the preview shows that.

**Venue rules are cascade problems, not a separate check.** `resolveAt` adds
`venueProblems` (`src/venue/rules.ts`) to the cue graph's problems. So a
change that pushes a load-out past dock close, overfills the dock, or moves a
rig into a room that cannot hang it is refused by the same invariant as a
compression. This covers edits, rebases, contingency branches and inserts.
`insertCue` takes an `attach` hook, so the slot row exists before the check
runs.

**Profile edits re-check what is planned.** `saveVenue` and `setRoomSpec`
re-run the check on every event they touch, inside the edit's transaction.
An edit that would break a planned slot is refused, and the refusal names the
slot. A profile can never silently disagree with the load plan.

**The minimum call bills, it does not refuse.** A one-hour florals load-in at
a union house is legal; it is billed as four hours. The load plan shows the
billed length. Overtime and meal penalties are S-22 (P1-1).

Not done: two events sharing one venue's dock on the same day are each checked
alone (a `ponytail:` comment marks it). Anchored slots are planned from the
seed and `planLoad` only; the page plans fixed-time slots. Room specs are
edited through `setRoomSpec`, not the page.

**Rebase from the page (Shane's pick, S-18).** The full e2e sweep showed that
the S-17 rain spec only passed when run alone. Earlier in the sequence the
keynote story publishes v2, and nothing in the app could rebase the run sheet,
so the rain call's re-issue was refused as stale. Shane chose a rebase control
over weakening the spec. The live page's stale warning now carries **Rebase and
re-issue call sheets**. It previews and commits the rebase through the cascade
in one action, refused whole on any problem (venue problems included). Then it
re-issues the sheets the rebase changed, so the next change re-issues only its
own sheets. CI runs no e2e, so the full sweep on a production build is the
gate at each item, not a subset of specs.

## D-025 · 2026-09-23 · Reconciliation: slip from the GO log, attrition nets to the worst shortfall, the close is a freeze the database holds

Shane picked S-20 ahead of project closure, so the brief and the posts will
cover the P1 scope. Nothing else in this entry needed his call.

**Planned vs. actual reads the GO log and stores nothing.** A row's actual
time is its latest GO, because a later GO corrects an earlier one (D-010).
Planned is the `plannedMin` stamped when GO was called, not the row's time
today. A rebase or a rain call after the fact does not make an on-time cue
look late. *Added* is a row's slip minus the slip of the previous called row
in the room, so the report names the cue where the delay came from, not only
how late the day ended. A GO on a row the run sheet has since dropped still
happened, so it stays in the report. Limit: a mistaken GO on a row that is
never GO'd again stays in the record as an actual time. The log cannot tell a
wrong GO from a right one.

**Final attrition reuses `assess()`.** After the last threshold, each one is
judged as of its own date. The hotel is owed the worst shortfall × rate, not
the sum, the same netting as D-020. A positive gap (owed − accepted) blocks
the close, and the fix is the existing accept on the rooms page, so no second
path posts attrition. A negative gap means an accept was made on a projection
that later bookings beat. That is over-accrual: it is shown and does not
block. The hotel's invoice is the actual, and the producer can adjust the
line's committed figure.

**The close is a final snapshot (`BudgetSnapshot.final`, one per event by a
partial unique index).** Once it exists, a trigger refuses every insert,
update or delete on the event's budget lines. The module refuses first with a
`BudgetRefused` in words, and the trigger backstops any path the module does
not cover. The close takes `FOR UPDATE` on the event row, and the trigger
takes `FOR SHARE`, so a line write that races the close waits for it and is
then refused. The close is refused, with every blocker named, while the show
is not over, while a committed line has no actual ("awaiting invoice", and a
cancelled line gets its committed set to $0), while a threshold has not
passed, or while attrition is owed but not posted. It carries the actual total
the producer saw and is refused if that total has moved.

Not done: reopening a closed budget (there is no path to reopen by design;
correcting a mistake would be a new event-level decision), per-crew overtime
in the reconciliation (S-22), and client sign-off on the close (S-23).

## D-026 · 2026-09-23 · Crew portal: a link per call role, receipt per issue, COI waits for a producer

Shane's picks, all three as recommended.

**The link belongs to a `CallRole`** ("Florist", "A1 Audio"), not to a
house-wide `Vendor`. A role can carry an optional vendor. If it does, its
portal also takes that vendor's COI. Crew roles see only their sheet and the
receipt button. The page shows the role's **latest stored issue**, not the
live projection, so the recipient sees exactly what was sent, and the changes
listed are measured against the issue before it.

**Receipt is per issue** (`CallSheetReceipt`, append-only, one per issue).
`callSheetStatus` gains `awaitingReceipt`: the latest issue has no receipt.
This is the "re-issue flag" that the PRD says a receipt clears. Staleness
(D-009) is a separate thing and is still cleared only by issuing. A re-issue
raises the flag again. Confirming an older issue is refused, because it is not
the sheet the recipient should be working from. A second confirmation is a
no-op (`ON CONFLICT DO NOTHING`), so a double-click cannot write twice.

**A portal COI is a pending `CoiSubmission`** until a producer opens the file
and accepts it on the budget page, entering the expiry printed on the paper.
The accept records the `ComplianceDoc`, dated the day of the upload, in the
same transaction. A link is not an identity: anyone who holds it could upload,
so an upload alone never clears the compliance gate. A trigger keeps the
submission append-only, except that `docId` can be set once, from null.

**SEC-04 and SEC-05 fixed with it, for both portals.** Issuing a link returns
the raw token as server-action state (`app/issue-link.tsx`), so it is never
put in a URL. A link dies **seven days after its event's last day**, in the
event's timezone. That is derived from the event at check time, not stored in
a `portalTokenExpiresAt` column as the audit suggested: a stored date would
drift when the event moves, and the one rule covers every portal. An expired
link returns the same 404 as a bad one, and writes through it are refused.
`/portal/*` sends `Cache-Control: no-store`, `Referrer-Policy: no-referrer`
and `X-Robots-Tag: noindex, nofollow`.

Not done: rejecting a submission (a bad upload stays pending until a better
one is accepted), W-9 upload, a PDF download on the portal, and per-token rate
limits (SEC-07).

## D-027 · 2026-09-23 · Crew work rules: a call role's call to wrap, warnings with a price, never a refusal

No call needed from Shane; the defaults below are recorded so they are not
re-opened.

**The shift is a call role's, read from its cues.** A role is on the clock
from its first tagged cue to its last on each day — the call and wrap its
sheet prints. NEXT.md suggested S-5's `Assignment`, but an assignment is a
fixed window the run sheet never moves, so no run-sheet edit could trip a rule
on it; its daily cap is already refused by `assign` (S-5).

**Rules are one `CrewRules` row per event**: straight-time day, meal limit,
the gap that counts as a meal, and the penalty per started step. A database
check keeps every limit and step positive. No row, no warnings. Edited in the
seed, not the page, as room specs are (D-024).

**Warnings, not problems.** A producer may choose to pay a penalty, so the
cascade returns `warnings` beside `problems` and never refuses on them. Each
carries `isNew`: the change caused it, as opposed to a warning the sheet
already had. A meal penalty is priced in cents; overtime is in minutes,
because no crew rate exists to price it. The branch preview and the call-sheet
page show them; the crew portal does not (it shows stored issues only).

Not done: per-crew overtime in reconciliation (would need rates and the GO
log's actual wrap), turnaround between days, and an escalating penalty scale.
A gap between cues is treated as paid time (a split call), so a long gap still
counts toward the day.

## D-028 · 2026-09-23 · Client approval: an approved baseline, unapproved spend blocks the close, lines never wait

Shane's pick, as recommended: the approved-baseline option, not pending change
orders.

**The client approves a snapshot, not a change.** The producer sends a
snapshot (`BudgetSnapshot.forClient`), and the client approves or declines it
through a link (`Event.clientTokenHash`, the same token and expiry rules as
D-026). The answer is a `BudgetApproval`: one per snapshot, append-only by
trigger. A decline must say why and every answer must carry a typed name
(check constraints). Only the latest sent snapshot can be answered. The same
answer twice does nothing, and the opposite answer is refused. The latest
approved snapshot is the baseline. A decline leaves the earlier baseline in
place.

**Lines never wait on the client.** Pending change orders were the
alternative. Under them, attrition accepts, RFP awards and a show-day rain
call would all need a pending path, and a rain call would wait on a client's
inbox. Instead, spend posts as it always has. Billable spend above the
baseline is *unapproved*, and the close (D-025) is refused while any of it
remains, with each line named. The client is billed only what they approved.

**Unapproved is per line, at exposure.** A line's exposure is
`max(committed, actual)` if it is billable, and $0 if it is house cost. Each
line is compared with its own figure in the baseline, so moving money out of
one line into a new one still counts as a change the client has not seen. A
decrease never needs approval. With no baseline, every billable cent is
unapproved.

**The client sees a projection.** Their page shows billable lines only
(category, description and amount), plus what they last approved for each.
It never shows vendors, house lines or actuals broken out.

Not done: "scope" here means budget lines. Agenda changes do not go to the
client. There is no email to the client (the link is shown once, as with every
portal), and there is no per-line approve/decline, because the answer covers
the whole snapshot.

## D-029 · 2026-09-23 · Dietary and accessibility: attendee records, a counts-only projection, a fixed list of needs

**Shane picked attendee records over counts-only storage.** Registration was
only a headcount per attendee type. The options were to store needs as counts
(names never enter the database), to store anonymous responses, or to store
attendees with names and emails and project counts from them. Shane chose the
third: the producer sees who needs what, and catering sees `rollup` in
`src/rfp/needs.ts`. Its shape is asserted by sweep, the same way call sheets
are (hard rule 7).

**Needs come from a fixed list, never free text.** A "notes" field is how a
name reaches the caterer ("Dana's nut allergy"). Every label in a rollup is a
row of `Need`, and an attendee references needs by id.

**Counts are event-wide, never split by attendee type.** Two VIPs and "VIP:
wheelchair 1" identifies a person. Catering gets exact counts, because a
suppressed count of 1 is a vegan with no meal. The page also says how many
registered people have no record, so an unknown is not read as a zero.

**The caterer sees it only through a portal role whose vendor holds this
event's catering contract** (D-026 link rules). Every other role gets null.

**Records and headcount are separate on purpose.** `Registration.registered`
still drives per-head pricing (D-021). Attendee records are whoever has come
across from registration so far, and the gap is shown rather than reconciled.

Not done: importing a registration export, editing or removing an attendee,
per-meal counts (breakfast vs gala), and a Knotwork shared module (Knotwork
does not exist on disk, D-001).

## D-030 · 2026-09-23 · Portfolio calendar: overlaps refused in real time, a short turnaround between events is a warning

**Shane picked overlap plus turnaround** over overlaps only and over a
per-venue travel matrix.

**Shifts are compared as instants, each event in its own timezone.** Before
this change, `assign` compared minute-of-day across events as if every event
shared one wall clock. A Chicago shift from 13:00 to 17:00 and a Los Angeles
shift from 10:00 to 13:00 (12:00 to 15:00 Chicago time) were both accepted,
and back-to-back cross-timezone shifts were refused. `instantOf`
(`src/time.ts`) converts a venue wall clock to an instant. `assign` now looks
at the day before and after too, because a shift late in Los Angeles
overlaps one after midnight in Chicago.

**Turnaround is a warning, never a refusal (as in D-027).** A person moving
between two different events with less than `MIN_REST_MIN` (10h) of rest is
flagged on `/calendar` and on both events' staff pages. The rest counts real
time, so a 23:00 CT wrap before a 6:00 PT call is 9h, not 7h. Two shifts on
the same event are a split call and never raise a turnaround.

**One constant, not a travel matrix.** Different events are treated as
different venues. A crew member who is local to both venues gets a warning
they can ignore.

Not done: the daily cap still counts the venue-calendar day, so a
cross-timezone day can run a few hours over (a rolling 24h would fix that);
travel time per venue pair; and a month-grid view (the calendar is a
by-date list).

## D-031 · 2026-09-23 · Post-show distribution: session recordings under both flags, a link per attendee, consent re-checked on every download

**Shane picked session recordings gated on both flags** over "publish video"
alone and over decks and speaker videos only. Production uploads a recording
per published session (`SessionRecording`, append-only; the highest number
ships). A recording that reaches attendees is a published video of the
session, so it needs "record session" *and* "publish video", from **every**
speaker on the session. One holdout on a panel withholds the recording, and a
session with no speakers is withheld because nobody can consent for it.
`releasable` now takes the owners and the kind per item (`withheldAll`).
Speakers' locked videos join the attendee package under "publish video".
Recordings stay out of room packages: playback happens before the show.

**Shane picked a link per attendee** over one shared link. Links are issued
in bulk to attendees who have none (existing links are left alone), and can
be reissued or revoked one by one. Every download is logged against the
attendee (`RecapDownload`). A recap link lives 90 days after the show, not
the crew portal's 7, because it is used after the show by definition.

**What a link serves is the last *built* package intersected with the
manifest built *now*.** The built package is what the producer sent. The
current manifest has just passed the consent gate. A speaker who withdraws
consent after the build is gone from every recap page and every download at
once, without waiting for a rebuild. A newly released asset, on the other
hand, waits for the producer's rebuild, as D-016's stale flag intends. The
download route resolves the file through the same intersection, so no URL
serves a file that is not on the page. Hard rule 6 now holds at both build
time and serve time.

Not done: sending the links (there is no email seam; the producer copies
them), per-session recording validation rules, and streaming large
recordings (bytes still live in Postgres under the 25 MB ceiling, SEC-07).

## D-032 · 2026-09-24 · Deployed demo at showcall.labintelligence.co behind a shared password

**Shane's picks: a shared demo password, portals behind it too, deploy
before closure.** `proxy.ts` requires HTTP Basic against
`DEMO_ACCESS_PASSWORD` (any username, compared in constant time) on every
route: pages, server actions, file routes and portals. It follows
rent.labintelligence.co (rental D-257). On Vercel, a missing password fails
closed with a 503. Off Vercel (dev, e2e) there is no gate. The cron path is
the only exemption, because it carries its own `CRON_SECRET`. Putting the
portals behind the password keeps SEC-07's unthrottled upload off the open
internet. SEC-01 proper (users, a guard on each action) stays open: anyone
with the password is a producer.

**The production database holds the demo on purpose.** It is Neon project
`showcall` (us-east-2), migrated and seeded from a laptop with
`SHOWCALL_ALLOW_CLOUD_DB=1` typed on purpose. The runtime carries the same
flag. Synthetic data only, as everywhere in this repo.

**The deployed cron runs hourly, not every minute (D-022).** A per-minute
call keeps a free-plan Neon compute awake around the clock, which is more
than the free allowance. Escalations land within the hour instead of within
the minute.

Known ceiling: Vercel caps a request body at 4.5 MB, so uploads above that
fail on the deployed site even though the app allows 25 MB.

## D-033 · 2026-09-29 · Vercel auto-deploy off (cost review, every project)

`vercel.json` sets `git.deploymentEnabled: false`; a `main-manual` Deploy Hook
(`https://api.vercel.com/v1/integrations/deploy/prj_xycSSZBV4ODv8EMOOjkAHb78v5p6/I2h6ZIAYAw`,
POST to deploy `main`) replaces push-to-deploy. Build minutes were 98%+ of Vercel usage
account-wide, run-rate over the $20 Pro allocation. A push no longer deploys — trigger
the hook deliberately. **Restore:** delete the `git` key in `vercel.json`; trigger is
this project needing continuous preview/prod again.

## D-034 · 2026-10-07 · Escalation cron hourly to daily, and the database unpinned from 1 CU (Neon cost)

Shane chose this from a Neon usage review: the organisation was at $16.32 of $20 a week
into October. This project's share was 13.7 compute hours, all from the hourly cron
waking a database fixed at 1 CU for five minutes each time. Baseline to check against:
about 2.1 compute hours a day before the change.

- `vercel.json`: `/api/cron/escalate` runs `0 14 * * *`. **Restore:** `0 * * * *`, when the
  demo has to show an escalation within the hour, or the project takes real users.
- Neon endpoint `ep-calm-wind-b5bnk5tv`: minimum 0.25 CU, maximum still 1. **Restore:**
  minimum 1, if cold queries are too slow in a demo.

Takes effect on the next production deployment (D-033: the `main-manual` hook).

## D-035 · 2026-10-19 · Showcall Live is a follow-on in this repo, under the same hard rules

Build log 11c ("Showcall Live — Real-Time Run Sheet") was split out when Showcall shipped.
It lives in this repo, on the event that already exists, and does not start a new project.
The PRD is `docs/live/prd-showcall-live.md`. The research and the options table are in
`docs/live/brief.md`. The tasks are in `docs/live/phase-1-tasks.md`, and the backlog
items are S-27 to S-31. All seven hard rules apply unchanged. Live adds no new rule, only
new places where the old ones must hold: rule 7's sweep now covers stream frames, and
rule 5's lock now covers the push path. D-036 to D-047 are kickoff defaults. Shane can
overturn any of them at the plan gate. After that they are settled like any other
decision.

## D-036 · 2026-10-19 · Postgres is the only truth; the channel carries what the server read from it

Nothing on the live channel is authoritative. A frame is the server's projection of
Postgres at a change sequence (D-037). A client never writes state back over the
channel. Writes stay server actions: the row editor, GO, issue, approve and override.
Each runs its existing checks and transaction. So the transport (O-1) can change without
moving a rule, and a lost or forged frame can at worst show something stale, never change
anything.

## D-037 · 2026-10-19 · One change sequence per show, bumped by trigger in commit order

`Event.changeSeq` (Int, default 0) and `ShowChange` (eventId, seq, txid, kinds[], actor,
at), the latter append-only by trigger and unique on `(eventId, seq)` and
`(eventId, txid)`. AFTER triggers on every table a live view reads call one function,
`bump_show_change(eventId, kind)`. The tables are `Cue`, `CueRole`, `LiveMark`,
`CallSheetIssue`, `CallSheetReceipt`, `AgendaVersion`, `ShowFileLock`, `ContentVersion`,
and `Event.runSheetVersion` on change. The first call in a transaction bumps
`changeSeq` with `UPDATE … RETURNING`, which takes the event row lock, and inserts the
`ShowChange` row. Later calls in the same transaction only append their kind. So:

- **Seq order is commit order, with no gaps.** The row lock is held to commit, so seq
  N+1 cannot commit before N. A Postgres `SEQUENCE` or a timestamp was the tempting
  alternative. Both hand out numbers before commit, and a reader that sees 12 committed
  while 11 is still in flight skips 11 for good.
- **Nothing can forget to bump.** This is the D-003 move again: a trigger, not a call each
  writer must remember. A cascade, a contingency branch, a venue edit's re-check, a GO
  and a portal upload all bump without code changes.
- **One seq per transaction, not per row.** A cascade that moves 14 cues is one change.

Lock order stays acyclic. The cascade takes only the event row. Lock writes take the
deliverable row and then, through the trigger, the event row. Nothing takes them the other
way round. `issueCallSheets` and `markGo` gain a transaction so their trigger runs inside
it (this closes `callsheet.ts`'s `ponytail:` comment).

## D-038 · 2026-10-19 · A frame is a whole projection at a seq, never a delta

Each frame is `id: <seq>` plus the subscriber's whole projection, read together with the
seq in one `REPEATABLE READ` transaction. The client keeps the highest seq it holds and
drops any frame at or below it. That gives:

- **No duplication.** Applying the same state twice is a no-op, and a stale frame is ignored.
- **No loss.** Every frame carries everything, so a skipped frame costs nothing. On
  reconnect the server compares `Last-Event-ID` with the current seq and sends the
  projection at once if it is behind.
- **"While you were away" comes from the log, on producer views only** (the `runsheet`
  and `live` streams; producer call sheets ride on `runsheet`). It is the `ShowChange` rows in `(Last-Event-ID, seq]`: actor, kinds, time. Crew views get none.
  Their client diffs the sheet it held against the new one, and both are its own
  projection, so nothing foreign can appear.

Deltas were the alternative. They are smaller on the wire but need gap detection, replay
and ordered apply, which is a second state machine to get right. At demo scale a run sheet
is a few dozen rows.

## D-039 · 2026-10-19 · Two edits to one row: reject and refresh on a row revision

Shane's call at the plan gate (O-2); this is the default. `Cue.rev` (Int, default 0) is
bumped by every write to the row. The row editor posts the `rev` it loaded. The commit
runs inside `commitCascade`'s transaction, under the event lock. It is refused with
`RowChanged(current, by, at)` when the row's `rev` has moved. The form keeps the refused
values next to the current ones, and re-preview is one click. The existing
preview-equals-commit check (`CascadeChanged`, D-023) still applies on top. An edit to
another row that moves what you previewed is refused the same way, so what lands is
always what someone saw.

**Not last-writer-wins per field.** LWW on `offsetMin` would land a cascade nobody
previewed, and on a show a second person moving the same cue is a communication failure
worth surfacing ("standing by, it moved"). LWW is reconsidered only for label-only edits,
which cascade nothing (O-2). A rebase moves derived times without writing a cue row. It is
not a row conflict. The cascade check catches it.

## D-040 · 2026-10-19 · Filtering and locks are enforced per subscriber, at send time, by the existing projections

Each open stream is one subscriber with one projection function, chosen by the endpoint
and never by a client parameter:

| Endpoint | Credential | Projection |
|---|---|---|
| `/api/live/:eventId/runsheet` | demo password (D-032) | `loadRunSheet` + `callSheetStatus` |
| `/api/live/:eventId/live` | demo password | `liveShow(eventId, clock)` |
| `/api/live/call/:token` | portal token, re-checked every poll | `resolveCrewPortal(token, clock)` |

No channel is shared between audiences, and the client never names the role it wants.
**A crew stream sends a frame only when its own projection changed.** It compares a hash of
the projection, not the seq, so another role's edit, issue or receipt sends it nothing.
That hides the content and also the timing of other roles' activity. Its `id:` is still the
seq, and on reconnect it always gets the current projection, which is cheap. A crew stream
re-resolves its token on every poll. A reissued or expired link closes the
stream within one poll, and a reconnect is a 404 like the page (D-026). Hard rule 7's
sweep is extended to frames: every role, every frame, no foreign cue id, label or room.
Producer streams are protected only by the demo password. That is SEC-01, stated
rather than solved.

## D-041 · 2026-10-19 · Crew see issued sheets live, never drafts

Shane's call (O-3); this is the default. The crew portal stays "exactly what was sent"
(D-026): its stream sends the latest issue, so a re-issue appears without reload. A cue
edit that has not been issued does not reach crew. It reaches producers, who see NEEDS
RE-ISSUE flip live on the call-sheets page. This keeps D-009 intact ("re-issue exactly
the affected sheets"), and receipts keep meaning "I have this issue". The option for show
day, kept open in O-3: a "commit and issue changed sheets" tick on the row editor, off by
default. It puts both in one action, and the issue is still its own transaction after the
cascade commits (as D-023 does).

## D-042 · 2026-10-19 · Show-file locks on the channel: read the pointer at send, never write it

Frames that show content state (producer content and packages views) read the latest
`ShowFileLock` when they are built. A speaker's post-lock upload bumps the seq (D-037).
Producers then see "v8 uploaded, show file still v7" live. No view shows v8 as the show
file until a producer's override lands. No live endpoint writes `ShowFileLock`, and a test
greps `src/live/**` and `app/api/live/**` for it. The speaker content portal gets no
stream in phase 1. A speaker learning live that their deck was approved is not on the card.

## D-043 · 2026-10-19 · Transport default: SSE from a route handler, polling the change seq

Shane's call (O-1); this is the default, chosen against the Vercel limits read on
2026-10-19 (`docs/live/brief.md` §3–5). Each stream is a Node route handler returning a
`ReadableStream`. It reads `changeSeq` every `LIVE_POLL_MS` (1000) and sends a frame when
the seq moves (or on the minute, D-046). It closes itself at `LIVE_MAX_MS` (280 s), under
the 300 s default that works on every plan. The browser's `EventSource` reconnects with
`Last-Event-ID`.

- **Why:** no new dependency or vendor. It runs the same under `next start`, so the e2e
  gate covers it. Filtering stays in the projections hard rule 7 already tests.
  `Last-Event-ID` is catch-up for free.
- **Trade-off accepted:** latency is about one poll (1–2 s), and the database takes one
  cheap query per second per open stream.
- **Hidden tabs disconnect.** On `visibilitychange` the client closes the stream and
  reopens it when shown. An open stream holds a function instance (about $0.0106 per
  GB-hour) and keeps Neon above zero. A tab forgotten overnight would undo D-034.
- **Not LISTEN/NOTIFY.** On Neon it needs a direct connection and dies at scale-to-zero.
- **A poll holds no connection.** Each poll is a short query that returns its pooled
  connection. Only `buildFrame` opens a brief `RepeatableRead` transaction. Ten open
  streams must not exhaust `connection_limit=10`.
- **Test hooks are off in production.** A forced drop for the reconnect e2e is honoured only
  when `LIVE_TEST_HOOKS=1`. That is set in `.env.test` and never in Vercel, and a unit
  test asserts the hook is inert when the variable is unset.
- **Seam:** the stream reads through one `LiveSource` (`waitForChange(eventId, afterSeq,
  signal)`), so O-1 → C replaces only that function.

## D-044 · 2026-10-19 · "Editing as" names the actor; it is not authentication

The change log records an actor. The row editor and the call-sheets page carry an
"Editing as" picker: staff with a `producer` or `stage_manager` assignment on this event
(today, or any day before the show). The server action re-checks the assignment, as
`markGo` does (D-011), and passes the name to the trigger with
`set_config('showcall.actor', …, true)`. An edit with no valid actor is refused. Anyone
with the demo password can pick any name, so this is attribution, not identity. SEC-01
stays open, and nothing in live claims otherwise.

## D-045 · 2026-10-19 · A run-sheet row editor is in scope

Today no producer path edits a single cue (cues change only by rebase, contingency branch
or seed), so the card's "two people editing the same row" has nothing to edit. The new
`/events/:id/runsheet` lists rows. Each cue row has a form for label, duration, offset,
and fixed day and start, or anchor and edge. It previews through `previewCascade` and
commits through `commitCascade` with `expected` and the row's `rev`. Session rows are
read-only there: they move by agenda publish and rebase. Adding, deleting and re-tagging
cues stay out of phase 1.

## D-046 · 2026-10-19 · The live-mode stream also sends on the minute

Projected times in live mode move with the clock once a row is overdue, with nothing
written (D-010). The `/live` stream therefore also sends a frame when
`localNow(clock.now()).min` rolls over, stamped with the current seq. Clients treat an
equal seq from a minute frame as a replace, not a drop. The clock is the injected one, so
tests drive the rollover with `fixedClock`.

## D-047 · 2026-10-19 · No template change; the stream is a foundation candidate after it is measured

Showcall is not a saas-foundation clone (D-001), so nothing template-owned exists here and
nothing in saas-foundation changes for live. If S-31 measures the stream as sound,
propose `src/live/stream.ts` (poll loop, `Last-Event-ID` resume, hidden-tab and max-life
close) to saas-foundation's backlog as a `realtime` module. That proposal is made there,
not in this repo.

## D-048 · 2026-10-19 · Live phase 1 build notes: log time, first connect, kinds

Three things the kit left open, settled while building S-27 to S-29 on the defaults:

- **`ShowChange.at` is database time** (`now()`, the transaction's start). A trigger cannot
  see the injected clock (hard rule 3 covers application code). No rule reads `at`; it is
  shown as "when" in `RowChanged` and in the "while you were away" list, in venue time.
- **The first connect carries `?since=<seq>`.** `EventSource` sends `Last-Event-ID` only on
  its own reconnects, and the page has already rendered the frame at seq N server-side, so
  the client opens with `?since=N`. The header wins when both are present. `since` names a
  seq, not an audience: the route test allows exactly `since` and the hook `dropAfter`.
- **`bump_show_change(event_id, VARIADIC kinds)`.** A cue write records `cue` and `cue:<id>`,
  so `RowChanged` can name who last wrote the row (D-039). Kinds are de-duplicated per row.

If L1.0 (b) finds `EventSource` re-prompts behind HTTP Basic, the fallback is the same-origin
`fetch` reader and is recorded as D-049; nothing above changes.

## Open — Showcall Live, need Shane's call (defaults are in force until changed)

| # | Question | Default in force | Why it is open |
|---|---|---|---|
| O-1 | Transport | **A: SSE + Postgres seq poll** (D-043). Alternatives: B Vercel WebSockets (beta) + Redis; C Ably poke-only (`{seq}` only, clients pull); D Cloudflare Durable Object per show. | A trades 1–2 s latency and one query per second per view for no new vendor and full local test parity. C is the upgrade if latency or view count ever matters. B waits on the beta and local parity. D fits server-side filtering badly. Options table: brief §5. |
| O-2 | Conflict granularity | **Reject-and-refresh per row** on `Cue.rev` (D-039) | LWW per field could be allowed for label-only edits, since they cascade nothing |
| O-3 | Crew on a show-day change | **Issued sheets only**; the "commit and issue" tick on the editor is **off by default** (D-041) | A stage manager may want the tick on by default on show days |
| O-4 | Poll interval and stream life | `LIVE_POLL_MS` 1000, `LIVE_MAX_MS` 280 000, `maxDuration` 300 | 800 s on Pro means fewer reconnects but holds instances longer. 500 ms halves latency and doubles queries. |
| O-5 | Neon while a view is open | **Accept** compute awake while any stream is open. Hidden tabs disconnect. | Measured in S-31 against D-034's baseline. If over, raise the poll to 2 s or move to C. |
| O-6 | Who may edit a row | **Producer or stage manager assigned to the event**, by "Editing as" (D-044) | Could be producers only, or anyone with the password |
| O-7 | Model per item | **Opus** for S-27 (triggers, seq) and S-29 (stream, catch-up); Sonnet for S-28's UI and S-30's tests, per D-005's split | Shane's pick, as D-005 was |

**Confirmed 2026-10-19 by Shane:** O-1 to O-7 all keep their defaults (A: SSE + seq poll;
reject-and-refresh per row; issued sheets only, tick off; 1000 ms / 280 000 ms / 300 s;
Neon awake while a stream is open; producer or SM assigned to the event; Opus for S-27/S-29,
Sonnet for S-28/S-30). O-4 and O-5 are revisited with the S-31 measurements.

## D-049 · 2026-10-20 · L2.1 outage: the `main-manual` hook does not migrate; fix and restore note

Triggering the `main-manual` deploy hook (D-033) for the merged `main` (phase 1, S-27 to
S-30) shipped code that reads `Event.changeSeq` before that column existed on the
production Neon database — the hook builds and deploys the app only, it does not run
`prisma migrate deploy`. Every page 500'd from 14:22 to 19:19 CDT (`P2022 ColumnNotFound`,
confirmed via `vercel logs`). Fixed by applying the two pending migrations
(`20261019120000_show_change_log`, `20261019130000_cue_rev`, both additive, no
drops/truncates) directly against Neon with `SHOWCALL_ALLOW_CLOUD_DB=1`. Confirmed back at
200 afterward.

**Restore / standing rule:** before triggering `main-manual` for any change that adds a
migration, run `SHOWCALL_ALLOW_CLOUD_DB=1 DATABASE_URL=<neon direct url> npx prisma migrate
status` against production first (or just run `migrate deploy`, since it is a no-op when
there is nothing pending) — the hook order is **migrate, then deploy**, never the reverse.
No migration pending this cycle means this step is a no-op, not something to skip checking.

## D-050 · 2026-10-20 · Production reseeded for L2.2; "Editing as" needs the venue clock inside the event's dates

The production demo event was still dated 2026-09-24/25 (last seeded D-032). `seed.ts`
computes day 1 as today at seed time, so once the real calendar moved past the event,
nobody was ever "assigned today" (D-044) and `/runsheet`'s "Editing as" nav always read "no
producer or stage manager is assigned today" — live editing could not be exercised on the
deployed site at all, independent of S-31. Fixed by reseeding production
(`SHOWCALL_ALLOW_CLOUD_DB=1 npx tsx prisma/seed.ts`, which wipes first by design): the
Northwind Leadership Summit is now 2026-10-20/21. L2.2 ran immediately after and is
recorded in WRITEUP.md.

**Standing implication:** the deployed demo's "today" drifts out from under it on a normal
calendar, with no error or alarm — it just quietly stops being demoable as a live app. A
demo close to a real audience date should reseed production first; there is no scheduled
reseed.

## D-051 · 2026-10-21 · O-4 and O-5 confirmed on their defaults (S-31 measurements)

Shane confirmed both from the L2.2–L2.4 numbers (WRITEUP.md): deployed latency p50
1553 ms / max 2770 ms (target ≤ 2 s / ≤ 3 s), Neon ~27 min compute for the one-hour
three-view demo (against D-034's prior ~2.1 compute-hours/day baseline), Vercel $0.055 for
the whole test day. Nothing was close enough to a target to justify tuning.

- **O-4:** `LIVE_POLL_MS` 1000, `LIVE_MAX_MS` 280 000, `maxDuration` 300 — unchanged.
- **O-5:** Neon staying awake while a stream is open — accepted, unchanged.

Backlog S-30 and S-31 ✅ (phase 2 gate closed).

## D-052 · 2026-10-26 · ESLint added; date-axis bans enforce hard rule 3 (owner decision, 2026-10-26)

Showcall had no linter. Owner decision: add ESLint modelled on the house repos. Added
`eslint` ^9.39.5 and `eslint-config-next` ^16.3.6 (saas-foundation's specifiers; the lock
resolves 16.4.3, alongside `next` 16.4.0) — the only dependency change. `eslint.config.mjs`
is saas-foundation's shape (Next core-web-vitals + typescript) plus bookable's
axis-crossing bans, adapted to CLAUDE.md hard rule 3. `npm run lint` runs in the CI `ci`
job before typecheck.

- **Banned everywhere except `src/time.ts` and `src/clock.ts`:** bare `new Date()` and
  `Date.now()` (take now from the injected clock); `new Date('YYYY-MM-DD…')` string literals
  with no `Z`/offset; `Date.parse`; local-time `get/set{Hours,Minutes,…,FullYear,Day}`;
  `getTimezoneOffset`; `toISOString().slice(0, 10)`.
- **Deliberately narrower than bookable:** `new Date(x)` with a non-literal argument stays
  allowed (showcall copies instants and builds them from epoch-ms in ~30 places, all of
  which would need a rewrite, not a lint fix), and `toISOString().slice(0, 16) + ' UTC'`
  stays allowed (an honest UTC stamp of an instant). The UTC-midnight `getUTC*` accessors
  are not banned; `src/time.ts` itself is built on `Date.UTC`.
- **`_`-prefixed names** are ignored by `no-unused-vars` (the repo destructures to drop).
- **Real-logic findings kept as-is behind a one-line suppression**, each naming why:
  the budget-closed day in `src/reconcile/reconcile.ts` and `app/events/[eventId]/reconcile/page.tsx`
  prints `takenAt`'s UTC day rather than the venue's (open for the owner: switch to
  `localNow(takenAt, timeZone).day`); two `Date.now()` in `e2e/live.spec.ts` that measure real
  wall latency; three React-compiler findings in the live stream and the row editor
  (`react-hooks/refs` ×1, `react-hooks/set-state-in-effect` ×2) whose fix is a restructure
  of D-039/D-048 code, not lint.
- **`cues.ts` `dayMin` moved from `Date.parse(d)` to `toDbDate(d).getTime()`**; a test in
  `src/time.test.ts` checks the two are equal on all 1827 days of 2024–2028.
- **Not caught by a syntax rule and left for the owner:** `app/events/[eventId]/speakers/page.tsx`
  stores the contract-signed date input with `new Date(signed)` (a date-only string, so UTC
  midnight; it round-trips, but it is a calendar day stored on a `timestamp` column).

## D-053 · 2026-10-26 · The budget-closed date is the venue's calendar day (owner decision, 2026-10-26)

Resolves the first item D-052 left open. "The budget was closed on …" (a close blocker in
`src/reconcile/reconcile.ts`) and "Closed … as snapshot N" (`app/events/[eventId]/reconcile/page.tsx`)
printed `takenAt.toISOString().slice(0, 10)`: the UTC day of the close instant. Owner
decision: it is the **venue's** calendar day. `blockers()` now derives
`closedOn = localNow(takenAt, event.timezone).day` once (hard rule 3, through `src/time.ts`),
`reconciliation()` returns it, and the page prints it. Both lint suppressions are gone.

- **Test** (`src/reconcile/reconcile.test.ts`): a close at 20:00 CDT on Oct 20
  (`2026-10-21T01:00:00Z`) reads Oct 20 for an `America/Chicago` event, and a close at 05:00
  on Oct 21 in `Pacific/Kiritimati` (`2026-10-20T15:00:00Z`) reads Oct 21 — both on the far
  side of UTC midnight from the venue, in opposite directions; the test asserts that premise
  (UTC day ≠ venue day) too. Run under `TZ=America/Chicago`, `UTC` and `Pacific/Kiritimati`.
- The stored instant is unchanged; only what it is read as.

## D-054 · 2026-10-26 · The contract-signed date is stored as a calendar-day string (owner decision, 2026-10-26)

Resolves the second item D-052 left open. The speakers form stored its `<input type="date">`
with `new Date(signed)` on a `TIMESTAMP(3)` column (`Speaker.contractSignedAt`) and read it
back as the UTC day. Owner decision: a calendar day is stored as the repo's `LocalDate`
string — `'YYYY-MM-DD'` in a `CHAR(10)` column, **never `@db.Date`** and never a timestamp.

- **Column:** `contractSignedAt TIMESTAMP(3)` → **`contractSignedOn CHAR(10)`**, renamed so
  the name says which axis it is on (`…On` is a day everywhere else in the schema). A CHECK
  (`Speaker_contractSignedOn_day`) holds the shape and a round trip through `date`, so
  `'2026-8-15'` and `'2026-02-30'` are refused by the database as well as by the module.
- **Migration** `20261026120000_contract_signed_on` (hand-written): add, convert, drop the
  old column, add the CHECK.
- **Conversion rule:** each existing timestamp becomes **the date part of the stored value,
  as stored** — `to_char("contractSignedAt", 'YYYY-MM-DD')`. Why that is the day it was
  entered as: the only writer stored `new Date('YYYY-MM-DD')` (UTC midnight of the typed
  day; the seed wrote the same shape), Prisma writes a `TIMESTAMP(3)` as its UTC wall time,
  and the page read it back as that UTC day. `to_char` on a `timestamp without time zone`
  does no zone conversion, so the session `TimeZone` cannot move it.
- **Readers/writers updated:** `src/bureau/bureau.ts` (`GuardCtx`, `ProfileInput`, the
  `contracted` guard and the missing list; `setProfile` refuses a non-day with
  `SpeakerRefused`), `src/chase/chase.ts`, the speakers page (the form posts the day string
  straight through; no `new Date`), `prisma/seed.ts`, and two tests. `src/time.ts` gains
  `localDate(s)`, the validator (pure string + UTC-midnight arithmetic).
- **Tests** (`src/bureau/contract-signed.test.ts`, 9): round trip of five days (the year's
  edges and both US DST days) checking both the Prisma read and the raw column; clear to
  null; refusal in the module and past it by the CHECK; the conversion premise (Prisma
  writes UTC midnight as `00:00:00` on the sibling `consentRecordedAt` column); and the real
  migration file run against a scratch schema under session `TimeZone` Kiritimati, UTC and
  Chicago, converting four timestamps and a null to the expected days. Run under
  `TZ=Pacific/Kiritimati` and `TZ=UTC` (and Chicago). One e2e spec saves a new day through
  the form and reads it back after reload.
- **Not changed:** the schema's other calendar days are still `@db.Date` with
  `toDbDate`/`fromDbDate` (20 columns). They were not in this decision; moving them would
  be its own migration and its own owner call.

## D-055 · 2026-10-26 · The narrower date ban stays (owner decision, 2026-10-26)

Owner decision: keep D-052's narrower rule — `new Date(x)` with a non-literal argument
stays allowed; only string literals with no `Z`/offset, `Date.parse`, bare `new Date()`,
local-time accessors, `getTimezoneOffset` and `toISOString().slice(0, 10)` are banned.
Why: showcall is a shipped project; the ~32 `new Date(x)` call sites (D-052's count) copy
instants or build them from epoch-ms and none is known to be wrong; banning the form
would force a rewrite of each for no found defect. The two real axis-crossings the lint
pass surfaced are fixed instead (D-053, D-054). A future `new Date(dayString)` is the
case the narrower rule cannot see — review catches it, as it caught the speakers form.

## D-056 · 2026-12-14 · Accepted risk: no user accounts, sessions or per-action guards (owner decision, 2026-12-08)

Shane accepts the half of SEC-01 that D-032 left open. showcall has no user
accounts, no sessions, no second factor and no guard inside each page, server
action or file route. The one control is D-032's shared password, which
`proxy.ts` checks on every route, server actions and portals included. Anyone
with the password can act as any producer or stage manager; the live page's
`?as=` picks a name and is not authentication.

Why: showcall is a demo with synthetic data only and one audience, whoever is
given the password. Per-user auth is a new subsystem with no user to serve here.

Revisit if real event data goes in, a second team uses it, or someone needs to
see less than everything. The fix then is the saas-foundation session kit with
a guard at the top of every action, page and file route, and a test that every
`'use server'` export calls it.
