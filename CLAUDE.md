# Working on Ekorn-Pipeline-Futures

The shared practice, from its working copy beside this one
([nukopian/claude-practice](https://github.com/nukopian/claude-practice)):

@../claude-practice/PRACTICE.md

## What it is

Stages for Ekorn::Pipeline that wait on Futures and promises, for
concurrent I/O: `in_futures($n, $block)` calls a block for each value,
in the stage, and keeps up to `$n` of what it returns in flight,
passing the results on in the order the values came;
`in_futures_as_ready` passes them on as they're ready. A block gives
whatever Future::AsyncAwait's `await` takes: a Future, such as
IO::Async's, or a Mojo::Promise. The run stays synchronous.

## Run from Ekorn-Pipeline's session

Iain made this repository on 2026-11-28 for Ekorn-Pipeline's roadmap
2026-0064, and has Ekorn-Pipeline's session keep control of it, its code
and its distribution, until it can stand alone as a neighbouring project
with its own roadmap. Until then, these differ from the practice:

- **No `ROADMAP.md` or `docs/changes/` here.** The item and its
  decisions are Ekorn-Pipeline's 2026-0064, in its `ROADMAP.md` and its
  record, `docs/changes/2026-0064-future-stages.md`, beside this working
  copy. A decision about this distribution is settled there, as one of
  that record's, and work follows it.
- **No `TODO.md` here either.** The next steps are the plan in that
  record, with what's done under its "What happened", where Iain
  decided on 2026-11-28 they'd be kept, rather than a second list here
  that could drift from it. Read that record at the start of a session
  that works on this distribution.
- **The prototype** this grew from is on Ekorn-Pipeline's tag
  `archive/2026-0064-future-stages`, once the branch
  `experiment/2026-0064-future-stages`, whose README has what was found.
- **Ekorn-Pipeline's rules apply here** where they're about Perl, tests,
  style and releases: its `CLAUDE.md`'s Perl, Tests, Style and Commits
  sections, and its `docs/MAINTAINING.md`, with this distribution's
  name. Where this file says otherwise, this file wins.

When Iain says it stands alone, it takes a `ROADMAP.md`, records and a
`CLAUDE.md` of its own, and this section goes.

## Perl

- **Perl 5.36 or later;** modules start `use v5.36`. A module using
  `try`/`catch` adds `use experimental qw(try);`.
- **It needs Ekorn::Pipeline v0.5.x and Future to run, and nothing
  else.** Future::AsyncAwait, IO::Async, Net::Async::HTTP and Mojolicious
  are what callers bring, so only the tests recommend them, and a test
  needing one skips without it. Adding a runtime dependency is Iain's
  decision.
- **Ekorn::Pipeline's range is `>= v0.5.0, < v0.6.0`,** in `cpanfile`,
  for `kept_origin` (Ekorn-Pipeline's 2026-0060). A v0.6.0 of Ekorn is a
  task for this distribution, as it is for DBIx-Squirrel.
- **Minilla builds the distribution,** as Ekorn-Pipeline's does: the
  README is `README.pod`, `Changes` keeps an "Unreleased" heading, and a
  release does its own git steps, as Ekorn's `docs/MAINTAINING.md` says.
- **Run everything with the library named,** never `perlbrew switch` or
  `use`: `perlbrew exec --with perl-5.36.3@ekorn-pipeline-futures ...`.
  Iain made a library of that name for each Perl Ekorn uses, 5.36.3,
  5.38.5, 5.40.5, 5.42.3 and 5.44.0, each with this `cpanfile`'s
  modules, its develop and recommended ones included.

## Tests

- **Test2::V0, never Test::More,** with Test2::Plugin::NoWarnings in
  every file.
- **A test that needs a loop or a client skips without it,** so the
  distribution installs where only Future is.
- **The CI runs on Windows too,** with Strawberry Perl: concurrency is
  where a design can pass on Unix and fail there (Ekorn-Pipeline
  2026-0065).
- **Every promise is tried against the stages it doesn't mention:**
  stages that hold values back, split, stop, die or nest, as
  Ekorn-Pipeline's 2026-0062 asks.

## Style

- **Perl::Tidy and Perl::Critic,** with the same `.perltidyrc` and
  `.perlcriticrc` as Ekorn-Pipeline's, run on Perl 5.44.
- **A closure run for each value reads `$_[0]`, without a signature,**
  with a comment saying why, as Ekorn's do; other subs keep theirs.
- **Every regex takes `x`, and its operator with parentheses.**

## Commits

- Conventional, signed, saying why as well as what; pushed to
  `develop`. `main` moves only at a release, by fast-forward, with a
  signed tag, which Iain agrees first.
- **On CPAN, Iain is `Iain Campbell <cpanic@cpan.org>`,** the only
  address in the distribution; `.mailmap` maps his GitHub noreply
  address to it.
- **Secrets:** betterleaks scans history in CI; a commit is scanned
  before it's pushed, with `betterleaks dir --config .betterleaks.toml
  --redact --exit-code 1` on what it changed. A finding stops the work.
