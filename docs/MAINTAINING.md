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
  checks the manual is current. The reference, `docs/REFERENCE.md`,
  is made into `Reference.pod` the same way, and `xt/examples.t` runs
  each of its examples alone:

  ```sh
  perlbrew exec --with perl-5.36.3@ekorn-pipeline-futures scripts/manuals
  perlbrew exec --with perl-5.36.3@ekorn-pipeline-futures prove -l xt
  ```

  `scripts/manuals`, `xt/manuals.t` and `xt/lib/Examples.pm` are
  Ekorn's, copied; a change to them that suits Ekorn's copies goes to
  those too. `xt/examples.t` and `xt/lib/Programs.pm` are
  Ekorn-Pipeline-Workers', copied, likewise. A PDF of either manual,
  for reading, is `scripts/readme-pdf.sh docs/HOWTO.md` or
  `docs/REFERENCE.md`.

- **Minilla builds from what git tracks.** `minil build` and `minil
  dist` gather the files `git ls-files` lists, so a new test or module
  isn't in the tarball, nor in `META.json`'s view, until it's committed,
  or at least added: commit, then build, then read the tarball.
- **`minil build` points the README's CI badge at GitHub's default
  branch,** `main` since 2026-11-30, and `develop` before. If GitHub
  can't be reached it writes `master`: put it back to `branch=main`
  before committing `README.md`.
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

- **`main` is protected by a ruleset,** not by the classic branch
  protection Ekorn-Pipeline's `main` has, as 2026-0064's D14 says. Its rules
  are the same: signed commits, a linear history, every CI job passing,
  and no force-push or deletion, by admins either. It was made before
  `main` existed, so the first release's push is checked too. To see
  the rules that apply to `main`:

  ```sh
  gh api repos/nukopian/Ekorn-Pipeline-Futures/rules/branches/main --jq '.[] | .type, (.parameters.required_status_checks[]?.context)'
  ```

- **Changing the CI matrix:** `main` requires each CI job by name, so a
  job renamed, added or removed means changing the required checks to
  match; otherwise `main` waits for a check that never reports.
  Once the jobs have passed on `develop`, this makes the checks the
  jobs that ran on `develop`'s tip, keeping the other rules. It's a
  GitHub setting, so Iain runs it, or says Claude may, from this
  directory, then reads the rules again with the command above:

  ```sh
  git fetch -q origin
  id=$(gh api repos/nukopian/Ekorn-Pipeline-Futures/rulesets --jq '.[] | select(.name == "main") | .id')
  gh api "repos/nukopian/Ekorn-Pipeline-Futures/commits/$(git rev-parse origin/develop)/check-runs?per_page=100" | jq '{rules: [{type: "deletion"}, {type: "non_fast_forward"}, {type: "required_signatures"}, {type: "required_linear_history"}, {type: "required_status_checks", parameters: {strict_required_status_checks_policy: false, do_not_enforce_on_create: false, required_status_checks: ([.check_runs[].name] | unique | map({context: ., integration_id: 15368}))}}]}' | gh api --method PUT "repos/nukopian/Ekorn-Pipeline-Futures/rulesets/${id}" --silent --input -
  ```

  `15368` is GitHub Actions, so only a job in this repository's
  workflows can satisfy a check.

When it stands alone, this file takes its own steps.
