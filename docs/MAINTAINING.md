# Maintaining Ekorn-Pipeline-Futures

How this distribution is kept, from a commit to a CPAN release. While
it's run from Ekorn-Pipeline's session (`CLAUDE.md`), its steps are
Ekorn-Pipeline's, in that project's `docs/MAINTAINING.md`, with this
distribution's name in place of Ekorn-Pipeline's. What differs:

- **Its decisions** are in Ekorn-Pipeline's record of 2026-0064, not
  here.
- **Its libraries** are `perl-<version>@ekorn-pipeline-futures`, one for
  each Perl Ekorn uses, with this `cpanfile`'s modules, Ekorn::Pipeline
  from CPAN among them. To fill one afresh:

  ```sh
  perlbrew exec --with perl-5.36.3@ekorn-pipeline-futures cpanm -n --installdeps --with-develop --with-recommends .
  ```

- **Its tests** run with `prove`, from this directory. A test needing a
  loop or a client skips without it; its modules are `cpanfile`'s test
  recommends, which the libraries have:

  ```sh
  perlbrew exec --with perl-5.36.3@ekorn-pipeline-futures prove -l t xt
  ```

  To try a change to Ekorn::Pipeline before it's on CPAN, put its
  working copy first, with `-I../Ekorn-Pipeline/lib`.
- **Coverage** has floors in `scripts/coverage`, all at 100%, whose
  arguments go to `prove`:

  ```sh
  perlbrew exec --with perl-5.36.3@ekorn-pipeline-futures scripts/coverage
  ```

- **There are no generated manuals** and no `xt/` yet.

When it stands alone, this file takes its own steps.
