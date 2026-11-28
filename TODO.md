# Planned work

## Before a first release of Ekorn-Pipeline-Futures

**From:** Ekorn-Pipeline's session, 2026-11-28 (Ekorn-Pipeline
19349c93402ee6856837de35632a669b245d3c8d, work uncommitted)
**Waiting on:** nothing

**What:** the distribution is set up from the prototype on
Ekorn-Pipeline's branch `experiment/2026-0064-future-stages`, with its
decisions in Ekorn-Pipeline's record
`docs/changes/2026-0064-future-stages.md`. Before a first release:

1. **The CI green on every job,** Windows included, on `develop`.
2. **The message for something that can't become ready.** A plain
   Future tied to no loop, still waiting after its wait, croaks "its
   event loop is already running", which isn't why. D2's wording covers
   both cases, so a change is a decision for Iain in the record.
3. **Coverage,** with floors in a `scripts/coverage`, as Ekorn's.
4. **`docs/MAINTAINING.md`'s release steps** tried once with `minil
   dist`, and the tarball's files read, before anything goes to CPAN.
5. **Branch protection on `main`,** as Ekorn-Pipeline's: a GitHub
   setting, so Iain's to agree.
6. **A perlbrew library** for its modules from CPAN, if Iain agrees,
   rather than the scratchpad's.

**Why:** a first release on CPAN can't be taken back, and the practice
asks for a wash-up before one.

**Files:** `lib/Ekorn/Pipeline/Futures.pm`, `t/`, `.github/workflows/test.yml`,
`docs/MAINTAINING.md`.

**Check it's done:** each step done or moved, with Iain's say where it
names him, and this task removed in the commit that finishes it.
