# DESIGN-SLICE2 — the author seam

**Design note only. No code in this commit. Base: `main` @ `1d72158` (slice 1, the stream core).**

This note is written to be refereed before any build brief is cut from it. It
argues a scope for slice 2, gives that scope demonstrable criteria with the
unattended test that would prove each one, names what slice 2 must not become,
and ends with the rulings slice 2 cannot make for itself.

---

## 0. The question slice 2 answers

Slice 1 built a runtime that works and a runtime that can only be used by
itself. Those are two different claims, and only the first is currently
provable.

The working part: an append-only transmission stream, patches as real
supervised child processes with their own heaps, copies across the seam, a
trigger-driven loop with no polling, per-patch active logs and ledger sides,
an unattended kill test, and playback as a positional diff. That is
`SLICE1-REPORT.md`, and its evidence stands.

The unusable part is structural and easy to miss because nothing in the repo
says so out loud. **The runtime spawns itself.** `nodes::sovereign` builds its
child as `Command::new(&self.exe).arg("patch").arg("--id")…`
(`src/nodes/sovereign.rs:125`), and the thing that child does is decided by a
function compiled into the runtime binary: `decide()` in
`src/nodes/patch.rs:125`. A manifest can only select among four
already-implemented behaviours — refuse, emit the declared intent, hold, or
re-emit a logged outcome. There is no seam an outside program can enter, so
"the patch" is not a thing anybody else can write.

That is fine for v0. The BUILD-BRIEF says "one patch is enough for v0", and
slice 1 honoured it. It is not fine as the *next* slice, because three of the
programme's standing commitments can only be demonstrated against a patch the
runtime did not write:

- **the boundary driver's no-privilege constraint** (BUILD-BRIEF criterion 4)
  is demonstrated today by the built-in patch, whose `decide()` contains no
  role branch at all. That proves the *receiver's* refusal path is role-blind.
  It does not prove the *runtime* confers no privilege by role, because in the
  built-in path the two are the same thing;
- **the seam's sovereignty claims** — that a patch holds its own state, that no
  process reaches into another, that a receiver may refuse — are claims about
  a contract. A contract nobody else can sign is not yet a contract;
- **the span-context and provenance chain** is minted by the runtime for its
  own built-in patch. Whether the chain survives an author who is not the
  runtime is exactly the untested part.

So "usable by something else" is the right question for slice 2, and this note
takes it seriously rather than by default.

### 0.1 What "usable by something else" means, made falsifiable

Slice 2 succeeds if and only if this sentence becomes true and is proved by an
unattended test:

> A program written by someone else, in a language the runtime does not know,
> can be enrolled as a patch; can receive envelopes, decide, and refuse; can
> keep its own durable log; can be killed and restarted without losing or
> duplicating anything; and the run it took part in remains verifiable from
> the run directory alone.

Every scope decision below is measured against that sentence. "Usable by
something else" is not read as "nicer CLI", "better operator reports", or
"integrates with chrono-flight" — those are examined and ruled out in §5.

---

## 1. Slice 1's seven gaps, one by one

Slice 1 closed with seven gaps (`SLICE1-REPORT.md` §"Gaps — precise"). Each
gets a ruling here: **slice 2**, **later**, or **never**, with the reason.

| # | Gap (slice 1's wording) | Ruling | Reason |
|---|---|---|---|
| 1 | Deadband not built (`seams/deadband` stub) | **Never in the runtime; the band is receiver-side.** Slice 2 reserves the vocabulary only. | The band is *receiver-held* per FOUNDATIONS-APPLICATION ("its band/yaw-time parameters are held log-side, in the receiver's own readings and calibration") and ARCHITECTURE ("ledger-side in effect"). A receiver-held band is not a runtime component. Slice 2's obligation is only to keep the outcome-intent vocabulary open and reserve `Hold`/`HoldWatch`/`Act` so a later slice can add them without breaking authors. The ruling on the middle behaviour is not ours — see Q1. |
| 2 | P5 payload-transfer agreement simplified (no pending→agreed lifecycle; agreement asserted post-hoc by the runtime's single-writer append) | **The lifecycle is later. The *contract* is slice 2.** | The negotiated lifecycle is beam-quilt gap 2 — this programme's own work, and a large one. But slice 2 admits foreign authors, and a foreign author must book a ledger side whose shape the runtime then checks. That shape is a contract, and contracts belong in the slice that first has a second party. Slice 2 publishes the ledger-side shape and the runtime's checkable subset of it; the pending→agreed *negotiation* stays later. |
| 3 | At-least-once delivery (unacked-mailbox window); exactly-once would need delivery acks booked on the stream | **Exactly-once is later. The *idempotence recipe* is slice 2 — and it is the centrepiece.** | At-least-once is correct under idempotent patches, and slice 1 proves the recipe works for the built-in one. Slice 2 must prove the same recipe works for a program the runtime did not write, or the SDK is a contract nobody can keep. Delivery acks booked on the stream are a stream-protocol change with no bearing on whether an outside author can be useful. |
| 4 | Restart policy is one-shape (fixed MaxR/MaxT; no escalation tree, no hot code swap) | **Later — except the one piece slice 2 cannot avoid: spawning a foreign program.** | The OTP pull is the per-process semantics; the escalation tree and hot code swap are optional later machinery. But third-party enrolment forces the supervisor to spawn an *arbitrary argv* instead of `<current_exe> patch …`, and that changes the supervision surface directly. That change is in scope (§3.B); the escalation tree is not. |
| 5 | Chronicle adaptation is positional, not mmap (no cycle-rolling; the retention seam where chrono-tensor downmix hooks in remains future work) | **Later — with a constraint on slice 2: pin the log format now.** | Cycle-rolling is a scale concern slice 1 does not have. But once the active-log shape is a published contract, rolling changes how a log is *stored*; the schema must therefore be versioned now so that rolling can arrive later without breaking every author. Slice 2 versions the log shape and adds a `kind` discriminator with room to grow (§3.A). |
| 6 | `verify`'s coverage check needs the input file (optional flag); recording the input digest into the run dir would close this | **Slice 2.** | It is the smallest item on the list and it is load-bearing for §0.1: the sentence says the run "remains verifiable from the run directory alone". Today it does not. An outside consumer — a patch author, an auditor, chrono-flight — cannot check a run it was not handed the original input for. |
| 7 | Single host, point-to-point; no lattice routing, no entrainment, no JEPA, no self-modification — all intentionally absent | **Never, for v0.** | All four are BUILD-BRIEF non-goals, and ARCHITECTURE's parked-vocabulary table parks the same items (lattice routing belongs to chrono-tensor/snapkit; the genome is parked as speculation). Nothing in slice 2 touches them. |

Two things to note about this table. First, **gap 1 and gap 4 are the only ones
where the ruling is not already determined by the texts**, and both of those
turn out to be *not slice 2's* — see Q1 for the deadband's status, and note
that the DJ's "pattern" residue (§3.C) is likewise not a slice-2 decision.
Second, the gaps slice 2 *does* take (2's contract half, 3's recipe, 6's
digest) are all "make a hidden contract visible and checkable" work, which is
consistent: the slice is about the seam, and the seam is made of contracts.

---

## 2. Scoping slice 2 — argued, not accepted

The BRIEF offers a candidate scope: the seam between the runtime and a real
patch author — a patch SDK/shape, the boundary-driver enrolment that must be
provably privilege-free, and span-context propagation end-to-end — and asks
for an argument for or against it. Here is the argument.

### 2.1 The case for it

**(a) It is the only scope that satisfies the BUILD-BRIEF's own criteria.**
Criterion 4 requires that a boundary-driver node "can be *demonstrated* to
have no privilege". Criterion 3 requires that killing "the patch process"
loses nothing. Both are currently demonstrated against a patch the runtime
wrote. A criterion that can only be demonstrated against the system's own
built-in component is, at best, a statement about that component.

**(b) It is where the programme's risk actually lives.** The hard parts of this
design are not the loop or the stream — slice 1 showed those are tractable.
The hard part is the *contract between independent parties*: a receiver that
may refuse, a sender that cannot command, a chain of provenance that survives
a process boundary, a log that is private truth for its owner. None of those
have been tested against an adversary, a stranger, or a second implementation.

**(c) It is the smallest thing that changes what the runtime *is*.** Nothing
about the loop, the stream, or the supervision semantics needs to change to
make a foreign patch work. What changes is the *admission surface* and the
*published contract*. That is a narrow change with a large consequence.

**(d) It makes the remaining open questions answerable.** The deadband, the
ledger's pending→agreed lifecycle, the exactly-once window, the DJ's pattern
selection — each of these is a question about what a patch *may* do, and each
is unanswerable until there is a second party to answer it. A slice that adds
the second party converts four open design problems into well-posed ones.

### 2.2 The case against — and what survives of it

**(a) "A patch SDK/shape" alone is a document, not a capability.** The
candidate lists the SDK and the boundary-driver enrolment and the span
propagation. But a published shape that no program can execute does not make
the runtime usable by anything else — it makes it *documented*. The runtime
must actually be able to admit and run a program it did not compile. **This is
the one addition this note makes to the candidate**: third-party enrolment
(§3.B) is in scope, because without it the SDK has no consumer and the
whole "author seam" is hypothetical.

**(b) "Span-context propagation end-to-end" is, on inspection, already
end-to-end — inside the stream.** The runtime mints the entire chain: the
ingest root from source content, each outcome's span from (trace, position,
sender), and the parent link at the single call site in `engine/loop.rs:224-225`.
`verify` checks trace continuity and the parent-span link at every position
(`engine/playback.rs:161-179`) and rejects a root that carries a parent.
Nothing is missing in the chain itself. What is missing is on the *author*
side and on the *authority* side:

- the patch's own book records `trace_id` and `trigger_pos` but **not the span
  it received** (`nodes/patch.rs:67-82`), so the chain is corroborated only
  within one file;
- `SpanContext::outcome` can construct a span with `parent_span_id: None`
  (`seams/envelope.rs:181`), so "only the runtime mints provenance" is a
  call-site convention rather than a type invariant — one careless caller
  breaks the chain silently.

So the honest framing of the candidate's third item is not "finish the
propagation" but "**make the span context reach the author, be booked by the
author, and be corroborated from two sides**" (§3.D).

**(c) The boundary-driver item is not a feature; it is a constraint re-proof
that slice 2 is obliged to do *because* slice 2 changes the enrolment
surface.** Two findings sharpen it:

- **Role-blindness already holds in the runtime, and it is stronger than the
  slice-1 test can show.** `ROLE_BOUNDARY` appears in exactly two places: the
  constant (`core/manifold.rs:53`) and the compiler's role validation
  (`engine/compiler.rs:22-26`). No code path branches on role. Slice 1's
  `boundary_driver_has_no_privilege` therefore demonstrates that the *built-in
  receiver* refuses a DJ identically to any other sender — true, and worth
  keeping — but it cannot demonstrate the *runtime's* role-blindness, because
  in that path the runtime and the receiver are the same code.
- **Two structural guarantees already exist and are stronger than the
  vocabulary rule.** (i) Every outcome answers exactly one delivered envelope:
  `causal_pos` is set unconditionally (`engine/loop.rs:235`) and `verify`
  enforces exactly-one-answer-per-routed-record and silence for unrouted ones.
  So *no node can speak without having received something* — a DJ can only
  act in response to an envelope it was actually delivered. (ii) The runtime
  applies no policy on a receiver's behalf: the receiver's own process
  decides accept-or-refuse. A DJ therefore cannot command, because the only
  thing it can do is emit, and whether that emission is taken is the
  receiver's own judgement.

Slice 2's boundary content is consequently: a compiler rule making
*amplify-only* structural (`role = boundary ⇒ emit_intent ∈ the amplify
family`); a role-blindness regression guard carried across the new third-party
path; and an honest statement of the one residue that cannot be enforced
(Q6).

**(d) One small addition, from gap 6.** The run dir must record the input
digest. It is the difference between "verifiable if you also hand me the input
file" and "verifiable", which is the premise of §0.1.

### 2.3 The ruling

**Slice 2 is the author seam: the published patch contract, the third-party
enrolment path that makes it executable, the boundary-driver constraint
re-proved under that path, the span context carried to and booked by the
author, and the run dir made self-verifying.** Five parts, each small, each
with a kill-test-grade test in §4.

Slice 2 is **not** the deadband, **not** the exactly-once window, **not** the
ledger's pending→agreed lifecycle, **not** the supervision escalation tree,
**not** the DJ's selection mechanism, and **not** a model-call activity type
(§5). None of those is blocked by a missing decision that slice 2 could make;
they are blocked by decisions that are not slice 2's to make, or by substrates
that do not exist yet.

### 2.4 Ruled out, with reasons

- **Chrono-flight integration.** Criterion 5 names chrono-flight as the
  playback target "or, until it exists, diffed against the recorded stream
  file". Chrono-flight is a separate repository, listed in the README's
  relation map as *the recorder*, and FOUNDATIONS-APPLICATION marks the
  Temporal platform as "not run". Slicing on a dependency we neither control
  nor can exercise is how slices die. The compliant reading of criterion 5 is
  already satisfied by slice 1's positional diff.
- **Model-call / activity records.** Tempting, because the model-driven patch
  is arguably the real user. But the runtime already behaves honestly with a
  non-deterministic patch: the stream records what happened, playback reports
  the first positional divergence, and no re-executability is claimed
  (chrono-flight's replay limit, enforced from the emitter side). Adding an
  `activity` record type before the log schema is settled means building the
  same thing twice. Slice 2 instead *reserves* the room (§3.A) so a later
  slice can add activities without a schema break.
- **Operator ergonomics, reporting, `core/trajectory` and `core/weigh` views.**
  These are genuinely wanted eventually and are none of them "usable by
  something else" in the sense of §0.1. They change no contract.
- **Multi-host, transport, lattice routing.** v0 non-goals; nothing in slice 2
  needs them.

---

## 3. The shape of slice 2

Five parts. Each states the decision, the reason, and the invariant it
establishes. Where a decision is genuinely open it is flagged and carried to
§6 rather than decided here.

### A. The author contract — published, versioned, checked at admission

**Decision.** Slice 2 publishes the patch contract as three artefacts:

1. `PATCH-SLICE2-SDK.md` — the prose contract: the lifecycle, the delivery
   protocol, the durability rules, the idempotence recipe, the exit-code
   contract, and an explicit list of what the runtime will and will not do to
   an author.
2. `sdk/manifest.schema.json`, `sdk/log.schema.json`,
   `sdk/ledger.schema.json` — machine-readable shapes, so an author in any
   language can generate or check a conforming file.
3. The compiler validates at admission and refuses with a diagnosis naming
   the offending field.

**Why not a Rust crate as the SDK.** The repo's rule is `serde` +
`serde_json` only, no external services, and a hand-rolled CLI parser was
preferred over a parser crate for exactly that reason. A published crate would
also bind authors to Rust, when the whole point of the slice is that the
runtime does not know the author's language. A JSON-lines protocol plus JSON
Schema plus environment variables is language-neutral and costs no dependency.
The schemas are published *for authors*; the compiler validates the fields it
cares about by hand, and a test asserts the Rust structs' serialised shape and
the schemas' field lists agree, so the two cannot drift silently.

**The four surfaces an author touches.**

1. **Admission (the manifest).** Today's fields — `id`, `role`, `triggers`,
   `policy.accept_senders`, `emit_intent`, `cost` — plus `sdk_version` and
   `exec` (§3.B). The manifest remains *the declaration*: what the runtime
   routes on and what the author is permitted to accept.

   **Strict at the door, lenient at the seam — deliberately.** The manifest is
   validated *strictly*: an unknown field is refused, because the declared
   `sdk_version` already says which fields exist and a typo
   (`emmit_intent`) should fail loudly rather than be silently defaulted. The
   delivery *protocol* is validated *leniently*: unknown fields are ignored,
   so a newer author may add fields without breaking an older runtime. The
   asymmetry is the point — admission is a controlled moment, and the delivery
   seam is a live conversation between two versions of a contract.
2. **Delivery (the protocol).** Today `RuntimeToPatch::Deliver { record }` in,
   `PatchToRuntime::Outcome { intent, payload, cost }` out
   (`nodes/patch.rs:41-58`). Two changes:

   - **Refusal becomes structural.** `Outcome` becomes tagged:
   `{"outcome":"accept","intent":…,"payload":…}` or
   `{"outcome":"refuse","reason":…}`. Today a refusal is an outcome whose
   intent happens to be the reserved string `"refuse"`; an author could emit
   that string by accident, or a future intent could collide with it. A tag
   makes the distinction unambiguous at the seam, which is where it matters.
   - **The handshake carries the contract version.** `Ready { id,
     sdk_version, log_len, ledger_len }`. The runtime refuses a patch whose
     declared version it does not support, rather than mis-reading it.
     Forward compatibility is preserved in the other direction: unknown
     *fields* are ignored (serde's default), so a newer author may add fields
     without breaking an older runtime.
3. **Durability (the author's own two files).** This is the contract slice 1
   kept hidden: `verify` *requires* the patch's active log and ledger side to
   match the stream (`engine/playback.rs:275-338`), but their shape is
   defined only in Rust structs. A foreign author cannot conform to a shape
   it cannot see. Slice 2 publishes it, and changes two things:

   - the wake entry gains the **received span id** (it currently records
     `trace_id` and `trigger_pos` only — `nodes/patch.rs:67-82`), which is
     what lets the chain be corroborated from the author's side (§3.D);
   - the log entry gains a **`kind` discriminator** (`wake` today;
     `activity` reserved for a later slice's model-call records), so later
     slices can add record kinds without breaking authors who validated
     strictly against v1. This is the shape that makes gap 5's future
     cycle-rolling and a later activity type non-breaking.
4. **Lifecycle and exit codes.** Unchanged from slice 1 (0 clean, 2 enrolment
   trouble, 3 protocol trouble), plus the restart rule: the runtime restarts
   a crashed patch under MaxR/MaxT and **re-delivers**.

**The idempotence recipe (the load-bearing part).** Slice 2 publishes it as
the contract's centre and then tests it against a foreign program:

> Book first, reply second. On delivery of an envelope whose
> `(trace_id, trigger_pos)` you have already booked, do not decide again:
> re-emit the booked outcome and mark the entry `redelivery: true`.

This is what makes at-least-once delivery safe, and it is what the kill test
exercises. Slice 1 proves the recipe for the built-in patch; slice 2 proves it
for a program the runtime did not write (§4.C6).

**Invariant established:** *the runtime's contract with an author is written
down, versioned, and checked at admission; a malformed or unsupported author
is refused with a diagnosis, at the door, not at the first envelope.*

### B. Third-party enrolment — the runtime can run a program it did not build

**Decision.** The manifest gains `exec: Option<Vec<String>>` — the argv of
the patch program. `None` means the built-in behaviour, so slice 1's tests
stay green and the built-in patch remains the reference implementation rather
than being deleted.

**Resolution and recording.** `argv[0]` is resolved *relative to the
manifest's own directory*, so a patch is a self-contained bundle (manifest +
program) rather than a path into somebody's `$PATH`. At admission the
compiler writes into the run dir's copy of the manifest: the **resolved**
absolute path and a **digest of the program file**. Consequences, stated
plainly: the run dir remains self-contained for *verification* (which needs
the manifest, the stream and the logs, not the program), but re-running a run
on another machine needs the program at the recorded path with the recorded
digest; and a program that rewrites *itself* after admission is **detected**
by the digest, not prevented. That is the honest form of "no
self-modification": the runtime adds no path by which a patch can rewrite a
manifest or the enrolment record, and tampering with a program is detectable
rather than impossible.

**Environment scoping (a sovereignty feature, not hygiene).** Slice 1's
children inherit the runtime's environment unchanged — the supervisor builds
the command and adds no `.env` calls at all (`src/nodes/sovereign.rs:125-137`).
Slice 2 replaces that with a **minimal, per-patch environment**, not the
parent's inherited one: `PATH`, the `CONTINUUM_*` variables (§ below), plus
only those named variables that the patch's *own* manifest asks for. The rule
is per-patch: a patch sees the keys its own manifest declares and nothing
else. This is what makes "no cross-patch channel" checkable rather than
aspirational, and it is the reason a foreign author can be enrolled without
the runtime handing out credentials by accident.

```
CONTINUUM_PATCH_ID        the patch's enrolled id
CONTINUUM_PATCH_DIR       patches/<id>/ inside the run dir — the author's own files
CONTINUUM_RUN_DIR         the run dir
CONTINUUM_PROTOCOL_VERSION  the protocol version the runtime speaks
```

**Trust boundary, named.** A manifest with an `exec` is arbitrary code
execution chosen by whoever wrote the manifest. Slice 2 has **no
authorisation model** — no signatures, no allowlist — and says so in the SDK
document rather than implying otherwise. The trust boundary is the operator
who runs the runtime. (Q4 asks whether that is acceptable; Q5 asks whether
the absence of OS-level isolation is.)

**What the runtime does *not* promise, stated in the SDK document.** The
runtime's sovereignty claim today is "no shared memory" — and that is all it
is. A third-party program runs with the same UID as the runtime and can, in
principle, read any file in the run dir, including another patch's active log.
Slice 2 therefore *narrows the claim to what is true and testable*: the
runtime hands no patch a **roster** — no directory of the fleet, no path to
another patch's files, and no identity of any patch beyond the sender and
receiver of the crossing it was actually delivered (a receiver must know who
sent it to judge it; it need not know who else exists); the runtime reads no
patch's log in order to make a decision (already true — the `run` path never
opens a patch's log or ledger, only `verify` does, and that is a separate
tool reading them after the fact); envelopes are copied across the seam; and each
patch's environment is scoped to its own manifest. The residual — the
filesystem — is named as a residual, with the remedy (per-patch UID, mount
namespace, or a container) deferred and priced (Q5).

The no-roster property is worth stating on its own, because it bears on the
boundary driver: a patch cannot even *enumerate* the fleet. The only legal
observation channel is the stream — what crossed, to whom — which is why the
DJ's "pattern the fleet already exhibits" must be defined over stream-visible
activity (§3.C).

**Invariant established:** *a foreign program can be enrolled, run, killed and
restarted; and the runtime's cross-patch channel surface is empty and
checkable.*

### C. The boundary driver — re-proved under the new path, and sharpened

**Decision.** Three things, in increasing strength:

1. **Compiler rule (new).** `role = boundary ⇒ emit_intent ∈ the amplify
   family`. This is the *amplify-only* half of the constraint made
   structural rather than documentary. It costs one validation rule and it
   closes the loophole where a manifest declares `role: "boundary"` and then
   emits an intent that reads as an instruction.
2. **Role-blindness guard (new as a guard, already true as a fact).** Every
   runtime-derived property of an enrolled patch — routing, acceptance
   policy, declared cost, argv, environment, delivery timeout, supervision
   budget — is asserted identical for manifests that differ only in `role`.
   Today `ROLE_BOUNDARY` is read in exactly two places and neither is a
   behaviour (`core/manifold.rs:53`, `engine/compiler.rs:22-26`); the guard
   makes that a property rather than an accident.
3. **The structural guarantees, stated.** Every outcome answers exactly one
   delivered envelope, and the runtime never interprets an envelope on a
   sender's behalf — the receiver's own process decides. Together these mean
   the DJ cannot command: it can emit, and what happens next is the
   receiver's judgement, with refusal booked like any other refusal. Slice 1
   demonstrated this with the built-in patch; slice 2 demonstrates it with a
   foreign patch, twice, differing only in `role`.

**The residue, named.** What cannot be enforced is "may only amplify a
*pattern the fleet already exhibits*". The runtime can enforce the vocabulary
and the causal tie; it cannot evaluate "pattern", because nothing in the
texts defines it, and — this is the interesting part — because under
sovereignty the DJ is not permitted to read the fleet's state at all. Its only
legal observation channel is the stream, i.e. what crossed. So the selection
problem is not merely undefined, it is *sovereignty-constrained*: any future
selection rule must be defined over stream-visible activity, and therefore
cannot see a patch's interior. BUILD-BRIEF explicitly declines to build the
selection algorithm for v0; slice 2 declines it too, and records the
constraint so a later slice starts from it rather than rediscovering it.
(Q6 asks whether the vocabulary rule is the whole of v0's obligation.)

**Invariant established:** *the DJ's constraint is structural to the extent it
can be, and what remains is written down as a residue rather than papered
over.*

### D. Span context — reach the author, be booked by the author, be minted only by the runtime

**Decision.** Three changes, each small:

1. **Author-visible.** The delivered envelope already carries the full
   provenance (`trace_id`, `span_id`, `parent_span_id`) inside the record
   (`seams/envelope.rs:96-121`). Slice 2 *publishes* that fact in the SDK
   contract rather than leaving authors to discover it.
2. **Author-booked.** The wake entry gains the received `span_id`
   (`nodes/patch.rs:67-82`). The patch's book then corroborates the chain
   from its own side, which is what P4 means by "first-class truth *for it*":
   the patch's record of what it saw should include what it saw of the
   provenance, not only the trace and the position. `verify` then checks the
   stream's parent-span link *against the author's book* — two sides, rather
   than one file checking itself.
3. **Runtime-only minting, structurally.** `SpanContext::outcome` currently
   returns `parent_span_id: None` (`seams/envelope.rs:181`) and the single
   call site patches it in afterwards (`engine/loop.rs:224-225`). That is a
   convention, not an invariant. Slice 2 changes the constructor to take the
   parent's span id, so a parentless outcome span is unrepresentable, and the
   outcome message gains no provenance field at all — an author has nothing to
   forge. If an author puts a `provenance` key in its outcome, the runtime
   ignores it (and the SDK says so).

**Invariant established:** *the provenance chain is minted by the runtime
alone, is visible to and booked by the author, and is corroborated from two
sides rather than self-consistent in one file.*

### E. The run dir made self-verifying (gap 6)

**Decision.** At admission the runtime writes `run-dir/enrolment.json`: the
input file's **digest and event count**, and the digest of each enrolled
manifest and each enrolled program. `verify --run-dir D` — with **no
`--input` flag** — then proves input coverage (every source event ingested
exactly once, and no event past the input) from the run dir alone, and
detects a tampered or substituted input.

**Invariant established:** *the run directory is a self-contained, checkable
artefact — the thing an outside consumer actually receives.*

---

## 4. Criteria, and the unattended test that proves each

Slice 1's shape: demonstrable criteria, each with the test that proves it,
and one kill test at the centre. Slice 2 keeps that shape. The centrepiece is
**C6**, the kill-test analogue: slice 1's kill test proved the runtime's
durability contract against its own patch; slice 2's proves it against a
patch the runtime did not write.

Every test below is unattended and runs under `cargo test`. Where a test needs
a foreign program, the program is a **reference third-party patch** shipped in
the repo (`examples/`), deliberately *not* linked into the runtime's crates
— it is an independent program that speaks the published protocol, exactly
like an outside author would. It is written in a different language from the
runtime to make the language-neutrality claim real rather than decorative; if
the second language is not available on a given machine, the test that
depends on it must **fail loudly with a clear message** rather than silently
skip, since it carries a criterion. (The criterion that actually depends on
the second language is C1's "the contract is language-neutral"; C2–C8 use the
reference patch and are hermetic.)

| # | Criterion | Test | What it proves |
|---|---|---|---|
| **C1** | The author contract is published, versioned, and enforced at admission. | `sdk_contract_is_published_versioned_and_enforced` | The three schema files parse and their field lists match the Rust structs' serialised shapes (no drift). A manifest declaring an unsupported `sdk_version` is refused at admission with a message naming the field and the supported version. A manifest with an unknown field, a missing `triggers`, or an empty `accept_senders` is refused with a diagnosis naming the field — not a panic, not a silent default. |
| **C2** | A foreign program can be enrolled and decide. | `third_party_patch_enrols_decides_and_is_recorded` | A reference third-party patch, enrolled via `exec`, receives a delivered envelope and answers with an intent the runtime has never seen. The runtime routes that answer by its own routing table, appends it exactly once, and `verify` passes. The runtime never interprets the envelope's meaning — the answer is the foreign program's. |
| **C3** | The runtime owns cost and provenance; the author owns neither. | `runtime_owns_declared_cost_and_provenance` | The outcome record's cost equals the **manifest's** declared cost even when the author's reply claims a different number (the author's number is ignored). A reply containing a `provenance`/`trace_id`/`span_id` key does not alter the record's trace or span. The routing applied to the author's emission comes from the manifests, not from the author. |
| **C4** | The boundary driver has no privilege, under the third-party path. | `boundary_driver_has_no_privilege_over_third_party_patches` | Two reference patches, identical but for `role` (`patch` vs `boundary`), are treated identically by the runtime: same routing, same acceptance, same declared cost, **same argv, same environment, same timeout, same supervision budget**. A boundary-role manifest whose `emit_intent` is outside the amplify family is refused at admission. Both DJ and ordinary-sender envelopes are refused by a strict receiver identically (same intent, same zero cost, same terminal routing, both booked `refused`). |
| **C5** | The span context reaches the author, is booked by the author, and is minted only by the runtime. | `span_context_reaches_author_is_booked_and_is_runtime_minted` | The delivered envelope carries trace/span/parent; the author's wake entry records the received `span_id`; `verify` corroborates the stream's parent-span chain against the author's book and fails if the two disagree; a root record carries no parent; an outcome reply containing a `provenance`/`trace_id`/`span_id` key does not alter the record's provenance (the author has no field in which to forge it). The minting authority is a compile-time property of `SpanContext::outcome`'s signature, which requires the parent's span id — checked by review rather than by a runtime test. |
| **C6** | **Kill-test analogue:** a foreign patch killed mid-run loses nothing, duplicates nothing, and converges. | `third_party_patch_kill_resume_converges` | SIGKILL the reference third-party patch mid-delivery, then SIGKILL the runtime, then restart on the same run dir. Asserts: the resumed stream is **playback-identical to a clean reference run**, event for event; the third-party patch's own log is a **byte prefix** of its post-restart log; the pre-kill stream prefix is unchanged; every wake entry states whether it was a redelivery; `verify` passes with no findings. This is the criterion that proves the *published idempotence recipe is sufficient* — i.e. that an outside author can keep the contract. |
| **C7** | The run dir is self-verifying. | `run_dir_verifies_without_the_input_file` | `verify --run-dir D` with **no `--input`** passes and still proves input coverage, using the recorded digest and event count. A run dir whose recorded input digest does not match the file it names is reported as a finding. A truncated input (fewer events than recorded) is reported as a coverage finding, not as success. |
| **C8** | The runtime's cross-patch channel surface is empty. | `runtime_grants_no_cross_patch_channel` | The delivered envelope names only the sender and receiver of that crossing — a patch receives **no roster** of the fleet and no path to another patch's files. The argv and environment contain no sibling patch's path and no sibling's declared variable (a variable declared only in patch A's manifest is absent from patch B's environment). The `run` path never parses a patch's own files: a run completes correctly when a patch's log is corrupted mid-flight, and the corruption is reported separately by `verify`, which reads those files on purpose. |

**Notes on the shape.**

- **C6 is the kill-test analogue** and it is deliberately harsher than slice
  1's: slice 1 killed the runtime's own patch, whose idempotence is
  implemented by the runtime's own code. C6 kills a program that implements
  the recipe *from the published contract alone*. If C6 passes, the SDK's
  central instruction is sufficient; if it fails, the SDK is a contract
  nobody can keep, and that is exactly the failure slice 2 exists to catch.
- **C3 and C5 are the two claims slice 1 could not make.** C3 because the
  built-in patch never had the opportunity to misreport a cost; C5 because
  the built-in patch's book is written by the same code that mints the spans.
- **C8 is deliberately scoped to the runtime.** It asserts what the runtime
  does not do, not what an author's program does (§3.B, Q5).
- **Every criterion has a negative twin** — the same test flipped to assert
  the failure is detected (a tampered cost, a broken span link, a
  non-conforming book). Slice 1 set this precedent with
  `playback_detects_tampering`; a criterion that cannot fail is not a
  criterion.
- **Slice 1's tests must still pass unchanged.** Slice 2 is additive: the
  built-in patch path stays as the reference implementation, so the built-in
  kill test, the boundary-driver test and the playback tests continue to hold
  as regression guards. The one that changes is the boundary-driver test's
  *scope*: it keeps its claim (the receiver refuses a DJ like any other
  sender) and gains C4's stronger claim (the runtime confers no privilege by
  role, over foreign patches too).

---

## 5. What slice 2 must not become

Each item names the text that forbids it, and the concrete consequence for
this slice.

1. **No self-modification.** (BUILD-BRIEF non-goal.) Concretely: the runtime
   enrols once; the run dir's manifest copy is the truth; the runtime adds no
   path by which a patch can rewrite a manifest, the enrolment record, or
   another patch's files. A program that rewrites *its own source* is
   detectable via the recorded digest, not preventable — prevention is
   OS-level isolation (Q5).
2. **No genome mutation loop, no self-evolving code.** (BUILD-BRIEF
   non-goal; ARCHITECTURE's parked-vocabulary table.) Third-party enrolment
   makes it *tempting* — a runtime that runs arbitrary programs looks like a
   runtime that could host an evolutionary loop. It must not: enrolment is a
   human-declared manifest, not a mutation-and-selection loop, and nothing in
   slice 2 selects, breeds, or rewrites code.
3. **No lattice routing, no multi-host, no transport.** (BUILD-BRIEF
   non-goals.) Point-to-point on one host stays.
4. **No entrainment requirement, no cadence pulses.** (BUILD-BRIEF
   non-goal.) Triggers alone remain sufficient; slice 2 adds nothing that
   polls or schedules on a timer.
5. **No JEPA, no latent-vector seams.** (BUILD-BRIEF non-goal.) Crossings stay
   typed envelopes; `body` stays opaque to the runtime.
6. **No boundary-driver intelligence.** (BUILD-BRIEF non-goal.) The
   resonance-selection algorithm stays unbuilt; slice 2 builds the *constraint*
   and names the residue (§3.C), nothing more.
7. **No deadband implementation, and no ruling on its middle behaviour.**
   (BUILD-BRIEF open item: "Casey's ruling, pending; build the band with the
   middle behaviour behind one switch".) Slice 2 builds **no band
   arithmetic**. Its only obligation is to keep the outcome-intent vocabulary
   open and to reserve `Hold`/`HoldWatch`/`Act` so that a later slice can
   introduce them without breaking authors. Slice 2 does not decide where the
   band lives or what its middle behaviour is (Q1).
8. **No exactly-once delivery.** At-least-once stands; delivery
   acknowledgements booked on the stream are later work (gap 3).
9. **No negotiated pending→agreed ledger lifecycle.** Slice 2 publishes the
   ledger-side *shape* and the runtime's checkable subset of it; the
   negotiation protocol is later (gap 2).
10. **No model-call activity type, and no re-executability claim.**
    Slice 2 reserves the `kind` discriminator in the log schema and adds
    nothing else. The runtime continues to claim playback plus positionally
    checkable re-derivation, never deterministic re-execution of
    model-driven decisions (chrono-flight's replay limit, enforced from the
    emitter side).
11. **No OS-level sandboxing of author programs.** Stated as a residual in
    §3.B and priced as Q5; not silently assumed either way.
12. **No new dependencies, no external services.** The repo's rule is
    `serde` + `serde_json` only. The SDK is JSON + JSON Schema + environment
    variables precisely so it costs no crate: no JSON-Schema validator, no
    WASM runtime, no IPC framework.
13. **No clock, no randomness, no pid in any record.** Positions remain the
    only ordering; provenance ids remain pure functions of content and
    position (`seams/envelope.rs:152-183`). A foreign author must not be able
    to introduce wall-time into the stream — the SDK says so, and the
    compiler/verify enforce it on the runtime's side.
14. **No trajectory-only state, no "optimising away" stored state.** (The
    standing ruling in ARCHITECTURE.) Slice 2 adds a program digest to the
    enrolment record; it does not add a second store of patch state.
15. **No second, competing truth about a patch.** The runtime's index
    (`core/manifold`) stays a derived index over the enrolled manifests; the
    author's log stays the author's own. Slice 2 must not create a runtime
    side-copy of an author's state — with the single exception of the
    enrolment record (manifests and program digests), which is a record of
    *admission*, not of the patch's readings.

### 5.1 One small defect found while reading, for slice 2 to fix

`core/manifold.rs:107-115` defines `source_sender()`, which maps an empty
channel to the `ingest` well-known sender — and it is **never called**. The
ingest record's sender is the source event's channel verbatim
(`seams/envelope.rs:137`), so a source event with an empty `channel` yields
sender `""`, which matches no manifest trigger on `"ingest"` and is silently
unrouted. One-line fix, one-line test; it sits in the ingest path slice 2
already touches for the input digest.

---

## 6. Open questions for the author

These are genuine rulings, not implementation details. Each is stated with
what turns on it. **Nothing here is decided in this note, and nothing here is
decided by whoever builds slice 2.**

### Q1 — Is the deadband receiver-side or runtime-side, and is its ruling pending?

The repo's texts do not agree, and the disagreement is load-bearing.
BUILD-BRIEF says the middle behaviour is "Casey's ruling, **pending**; build
the band with the middle behaviour behind one switch" — which reads as though
a runtime-side band is expected to exist. FOUNDATIONS-APPLICATION says the
deadband semantics are **RULED** (the autopilot mechanism: Hold inside the
band, HoldWatch within yaw-time, Act beyond), and ARCHITECTURE maps the band
to "the receiver's own readings and calibration" — receiver-held, log-side.
A receiver-held band is not a runtime component, and there is no switch for a
runtime to hold.

**What turns on it.** If the band is receiver-side (the foundation's
reading), slice 2's whole obligation is to reserve the outcome vocabulary and
leave the rest to a later slice — and the "switch" belongs in the author's
process, not in the runtime. If the band is runtime-side, the runtime would be
*judging on a receiver's behalf*, which contradicts the receiver-side-judgement
invariant slice 2 establishes (§3.C) and the "no component that can instruct a
patch" rule in BUILD-BRIEF; the design would have to change materially — the
runtime would expose a consulted band service the receiver may ignore, and the
band's parameters would need a home the receiver can see but the runtime
cannot silently override. **Decide before any slice that mentions
Hold/HoldWatch/Act.** (Note also that the ruling's *status* — pending vs
ruled — differs between the two documents, and slice 1's gap list inherits the
pending version; this note takes no position on that status.)

### Q2 — Is declared cost a per-patch constant, or a per-outcome value within a declared bound?

`verify` currently requires every outcome's cost to equal the manifest's
constant (`engine/playback.rs:122-141`), and the outcome's cost comes from the
author's reply (`engine/loop.rs:236`). BUILD-BRIEF criterion 2 says the
outcome carries "**A's declared cost**", which reads as the manifest's — and
slice 2 acts on that reading (C3). But a model-driven author will want a cost
that varies with the work done.

**What turns on it.** If cost stays constant, the SDK's cost field is one
number per manifest, `verify` keeps its current check, and C3 stands as
written. If cost may vary per outcome, the manifest must declare a *policy*
(or a bound), the author must state the cost in its outcome, the runtime must
book the stated cost within the bound, and `verify` must check against the
bound rather than a constant — which changes C3 from "the runtime stamps the
manifest's cost" to "the runtime stamps the author's cost, checked against a
declared bound". Slice 2 implements the constant case and flags the bound as
the later change, unless the ruling says otherwise now.

### Q3 — Is the runtime's checking of an author's book a gate, or a report?

`verify` currently *requires* the patch's own log and ledger to match the
stream (`engine/playback.rs:275-338`). For a built-in patch that is
unremarkable. For a foreign author it means the runtime reads the author's
private state — which cuts against P4's "first-class truth *for it*", and the
SDK cannot simultaneously say "your log is your business" and "your log must
match ours or the run is invalid".

**What turns on it.** If it is a **gate**, the SDK must specify the checkable
subset precisely, and a non-conforming author makes the run invalid — a hard
failure that can kill a run that otherwise succeeded, which is a real risk
against foreign authors. If it is a **report**, a non-conforming book is a
finding but the run stands, and the runtime's guarantee weakens to "the
stream is self-consistent; the books are corroborating evidence". This note
proposes the gate, because BUILD-BRIEF criterion 3 is about not losing patch
log entries — but the choice between a gate and a report is a statement about
how far the runtime may reach into another party's state, and that is the
author's to make.

### Q4 — Is a third-party program trusted at enrolment?

An `exec` manifest is arbitrary code execution, chosen by whoever writes the
manifest. Slice 2 has no authorisation model: no signatures, no allowlist, no
capability token.

**What turns on it.** If enrolment is **trusted** (the operator running the
runtime is the trust boundary), slice 2 may proceed as designed, and the SDK
document must say plainly that enrolment is a trust decision — the runtime
confers no privilege, but it *executes what it is given*. If enrolment must
be **authorised**, slice 2 needs a signing story (a manifest digest signed by
a key the runtime trusts, or an operator allowlist), which is a materially
larger slice — and if it cannot be built now, third-party enrolment would have
to be deferred, leaving slice 2 with the SDK contract alone and §0.1
unachieved. The non-goal in §5 item 2 (no genome loop) is also easier to honour
with a trust statement than without one.

### Q5 — Must the runtime isolate author programs before third-party enrolment counts as "usable"?

The runtime's sovereignty claim is "no shared memory". It is **not** "no
shared filesystem": a third-party program with the same UID can read any file
in the run dir, including another patch's active log. Slice 2 can narrow the
claim to what is true and testable (C8: no cross-patch path, identity, or
credential is handed over; the runtime reads no patch's log to decide) and can
make tampering *detectable* via recorded digests — but it cannot prevent it.

**What turns on it.** If the programme requires isolation as a precondition
(per-patch UID, mount namespace, or a container), slice 2 must implement it:
a platform-specific, substantially larger slice, and possibly one that pushes
third-party enrolment out of slice 2 entirely, leaving the SDK contract as
slice 2's whole content and §0.1 unmet. If the programme accepts the residual
— an explicit, documented statement that enrolment is a trust boundary and
that the runtime's guarantees are about its *own* behaviour, not about a
hostile author — slice 2 proceeds as designed and the residual is stated in
the SDK document and in the README, where a later reader will find it. **This
is the question most likely to change slice 2's size by an order of
magnitude.**

### Q6 — Is "amplify-only" a vocabulary restriction, or a semantic one?

The BUILD-BRIEF's DJ constraint has two halves: *never command* (enforceable,
and enforced structurally in §3.C) and *only amplify a pattern the fleet
already exhibits* (not evaluable — nothing defines "pattern", and under
sovereignty the DJ cannot read the fleet's state, so any future definition
must be over stream-visible activity).

**What turns on it.** If the vocabulary restriction is accepted as the whole
of v0's obligation, C4 is complete as specified and the residue is a later
slice's problem. If the obligation is semantic, then C4's compiler rule is a
**partial** discharge and the criterion must be worded as partial, with the
residue stated in the criterion rather than in a note — and the programme
would have to say what "pattern" means over the stream before any slice
could claim the DJ constraint is met.

### Q7 — Should the reference third-party patch ship as a second language, and does the contract's language-neutrality need a test?

The contract's claim is that an author in any language can conform. The
reference patch proves the *protocol* is implementable outside the runtime;
a second language proves the *contract* is language-neutral in practice.
Writing it in a second language means the test suite needs that interpreter
present, which weakens "unattended, hermetic" unless absence is a hard
failure — and a hard failure on a missing interpreter makes the suite
environment-sensitive.

**What turns on it.** If the second-language reference patch is mandatory,
slice 2 takes a dependency on an interpreter's presence and the failure mode
is decided here: skip-with-message (weakens the criterion) or fail-loudly
(environment-sensitive). If it is optional, the language-neutrality claim
rests on the *format* (JSON Schema, JSON-lines, environment variables) and on
the reference patch, and the criterion should be worded to match — "the
contract is language-neutral by format, and one non-runtime implementation is
shipped and tested" — rather than overclaiming a second language's test
coverage.

---

## 7. What slice 2 would leave on the table

Named, so the next slice's author does not have to re-derive them, and so the
referee can see what is being deferred rather than forgotten.

- **The deadband**, wherever it is ruled to live (Q1). Slice 2 leaves the
  seam ready for it: the outcome vocabulary is open, `Hold`/`HoldWatch`/`Act`
  are reserved, and the runtime never judges on a receiver's behalf.
- **Exactly-once delivery** (gap 3): acknowledgements booked on the stream.
- **The negotiated ledger lifecycle** (gap 2): pending→agreed, two-sided
  negotiation rather than the runtime's post-hoc assertion.
- **Cycle-rolling logs** (gap 5): the schema is versioned so this can land
  later without breaking authors.
- **The supervision escalation tree** and OTP hot code swap (gap 4).
- **The DJ's selection rule** (Q6), which under sovereignty must be defined
  over stream-visible activity.
- **Model-call activity records**, which the log schema's `kind` discriminator
  reserves room for.
- **The filesystem isolation residual** (Q5).
- **`core/trajectory` and `core/weigh`** — derived views over logs that slice 1
  already produces. They are wanted, and they are not slice 2.

---

## 8. What a build brief cut from this note would have to produce

Not a build brief — a checklist of the artefacts this note obliges, so the
referee can see the shape of the slice and so nothing is quietly dropped.

1. `PATCH-SLICE2-SDK.md` — the prose contract (lifecycle, protocol,
   durability, idempotence recipe, exit codes, the promise list and the
   non-promise list, the trust boundary).
2. `sdk/manifest.schema.json`, `sdk/log.schema.json`,
   `sdk/ledger.schema.json` — machine-readable shapes, with the drift test
   against the Rust structs (C1).
3. Manifest: `sdk_version`, `exec`; the resolved program path and program
   digest recorded at admission; the boundary amplify-vocabulary rule; the
   `source_sender` fix (§5.1).
4. Protocol v2: tagged `Outcome` (accept/refuse), versioned handshake,
   per-patch minimal environment, foreign-argv spawning.
5. Log shape: `kind` discriminator, received `span_id`; the runtime's
   checkable subset of the author's book (C5, Q3).
6. `run-dir/enrolment.json`: input digest and event count, manifest digests,
   program digests (C7).
7. `SpanContext::outcome` takes the parent's span id — parentless outcome
   spans unrepresentable (C5).
8. The reference third-party patch, outside the runtime's crates, speaking the
   published protocol only (C2, C4, C6, Q7).
9. The tests of §4, with their negative twins; slice 1's tests still passing.
10. Updates: README status; SLICE1-REPORT's gap list marked with slice 2's
    rulings; ARCHITECTURE's confidence marks updated where slice 2 turns a
    "plausible" into a settled fact (the boundary driver's role-blindness) or
    the reverse.

---

*Design note. No code was written for it; nothing was committed or pushed.*
