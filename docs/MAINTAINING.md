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

- **The how-to is a manual,** as Ekorn's are: edit `docs/HOWTO.md`,
  never the POD, then make
  `lib/Ekorn/Pipeline/Futures/Manual/HowTo.pod` from it, and run `xt/`,
  which runs each recipe alone, as it stands (2026-0064's D7), and
  checks the manual is current:

  ```sh
  perlbrew exec --with perl-5.36.3@ekorn-pipeline-futures scripts/manuals
  perlbrew exec --with perl-5.36.3@ekorn-pipeline-futures prove -l xt
  ```

  `scripts/manuals`, `xt/manuals.t` and `xt/lib/Examples.pm` are
  Ekorn's, copied; a change to them that suits Ekorn's copies goes to
  those too. A PDF of the how-to, for reading, is
  `scripts/readme-pdf.sh docs/HOWTO.md`.

- **Minilla builds from what git tracks.** `minil build` and `minil
  dist` gather the files `git ls-files` lists, so a new test or module
  isn't in the tarball, nor in `META.json`'s view, until it's committed,
  or at least added: commit, then build, then read the tarball.
- **`minil build` points the README's CI badge at the branch it's run
  on,** `develop` usually. Put it back to `branch=main`, as the
  published README shows the release's, before committing `README.md`.
- **Installed in other libraries:** Iain had the distribution installed
  in the `ekorn-pipeline` and `dbix-squirrel-2` libraries, from this
  working copy, before its first release. Until then, install it there
  again after a change, from a clean, committed working copy, and tell
  DBIx-Squirrel's session. The install builds in this working copy, and
  leaves `blib/`, `Build` and `_build_params` behind, which the command
  removes: Devel::Cover would cover `blib/`'s copy rather than `lib/`,
  so `scripts/coverage` won't run while it's here.

  ```sh
  perlbrew exec --with perl-5.36.3@dbix-squirrel-2 cpanm -n --reinstall . && rm -rf blib Build _build_params
  ```

When it stands alone, this file takes its own steps.
