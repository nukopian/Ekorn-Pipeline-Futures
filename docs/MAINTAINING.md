# Maintaining Ekorn-Pipeline-Futures

How this distribution is kept, from a commit to a CPAN release. While
it's run from Ekorn-Pipeline's session (`CLAUDE.md`), its steps are
Ekorn-Pipeline's, in that project's `docs/MAINTAINING.md`, with this
distribution's name in place of Ekorn-Pipeline's. What differs:

- **Its decisions** are in Ekorn-Pipeline's record of 2026-0064, not
  here.
- **Its tests** run with `prove`, from this directory, with Ekorn's
  `lib` beside it until Ekorn::Pipeline v0.5.x is installed:

  ```sh
  perlbrew exec --with perl-5.36.3@ekorn-pipeline prove -Ilib -I../Ekorn-Pipeline/lib t
  ```

  A test needing a loop or a client skips without it; its modules are
  `cpanfile`'s test recommends.
- **Coverage** has floors in `scripts/coverage`, all at 100%, run with
  the loops and clients on `@INC` and Ekorn's working copy first, as the
  library has an older Ekorn::Pipeline installed:

  ```sh
  perlbrew exec --with perl-5.36.3@ekorn-pipeline scripts/coverage -I../Ekorn-Pipeline/lib
  ```

- **There are no generated manuals** and no `xt/` yet.

When it stands alone, this file takes its own steps.
