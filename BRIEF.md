# DESIGN BRIEF — continuum-runtime slice 2 (design note only, no code)

Repo: SuperInstance/continuum-runtime (public), main @ 1d72158
(slice 1: the stream core, kill test passing). Work in the clone in
your working directory. Write ONE file: DESIGN-SLICE2.md at repo
root. Commit nothing; do not push.

## Read first

SLICE1-REPORT.md (esp. its seven gaps), BUILD-BRIEF.md (the full
criteria list — slice 1 covered the stream, the loop, the kill test,
playback), ARCHITECTURE.md, FOUNDATIONS-APPLICATION.md (BEAM/OTP
semantics, Temporal discipline, span context).

## Your note must

1. Take slice 1's seven gaps one by one: for each, state whether it
   belongs in slice 2, later, or never — with the reason (dependency,
   risk, or the BUILD-BRIEF criterion it serves).
2. Scope slice 2 to the smallest set that makes the runtime *usable
   by something else*: the most likely candidate is the seam between
   the runtime and a real patch author — a patch SDK/shape, the
   boundary-driver enrolment the BUILD-BRIEF demands be provably
   privilege-free, and the span-context propagation end-to-end. Argue
   for or against that scoping from the texts, don't just accept it.
3. Give slice 2 the same shape slice 1 had: demonstrable criteria,
   each with the unattended test that would prove it (a kill test
   analogue for every claim).
4. Name what slice 2 must NOT become (the BUILD-BRIEF's non-goals:
   no self-modification, no genome loop — and anything else the
   architecture forbids).
5. End with "Open questions for the author": genuine rulings only
   (e.g. anything touching the deadband's pending status in the
   runtime, per slice 1's gap list) — stated with consequences,
   decided by no one here.

Design only. Your note will be refereed before any build brief is
written from it.
