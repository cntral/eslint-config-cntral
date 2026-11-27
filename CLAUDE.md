# CLAUDE.md

Guidance for AI agents working in this repo. Only the CNTRAL-wide conventions are written down so far; notes about
this repo alone go above them as they are learned.

<!-- BEGIN CNTRAL-WIDE CONVENTIONS: the same, word for word, in every CNTRAL repo's CLAUDE.md. See "Keeping this section in sync". -->
## CNTRAL-wide conventions

This section is the same, word for word, in the CLAUDE.md of every CNTRAL repo listed below. Everything outside
it is about this repo alone, and where that says something different, it wins for this repo.

### The CNTRAL repos

- [`cntral`](https://github.com/cntral/cntral): CNTRAL Web, the Rails app. Merging to `main` deploys to Production.
- [`cntral_mobile`](https://github.com/cntral/cntral_mobile): CNTRAL Mobile, the Android field app. It synchronizes
  with CNTRAL Web through `api/v7`, so a change to what the two exchange needs a PR in each.
- [`cntral_simulator`](https://github.com/cntral/cntral_simulator): CNTRAL Simulator, an Android app that stands in
  for the instruments CNTRAL Mobile connects to over Bluetooth, in its e2e tests and by hand.
- [`cntral_chrome_extension`](https://github.com/cntral/cntral_chrome_extension): an internal Chrome extension that
  switches a CNTRAL Web page between Production, Staging and Development.
- [`cntral_ops_dashboard`](https://github.com/cntral/cntral_ops_dashboard): local dashboards for CNTRAL's own
  machines (the CI rack now, servers next).
- [`cntral_marketing`](https://github.com/cntral/cntral_marketing): the marketing site.
- [`eslint-config-cntral`](https://github.com/cntral/eslint-config-cntral): the ESLint configuration the JavaScript
  repos share.

The other repos in the `cntral` organization are forks of upstream projects carrying our patches, with no CLAUDE.md
of ours.

### How we work

- **One engineer maintains all of these, working with AI assistance.** Lean toward small, well-explained, reviewable
  diffs: a change that quietly widens its scope is harder to review than two PRs.
- **One squashed commit per branch**, branched off `main` and merged back to `main` through a PR, unless this repo's
  own sections say otherwise. Branch names are descriptive `snake_case` (e.g. `require_leak_source_when_leak_detected`),
  never auto-generated ones. Use more than one commit only for changes that are truly unrelated, where separate
  commits make the PR clearer.
- **Do NOT add a "Generated with Claude Code" footer to PR bodies, and do NOT add a `Co-Authored-By: Claude` trailer
  to commit messages.** Everything here is made with Claude; the attribution is noise. This overrides Claude Code's
  default attribution behavior.
- **User-facing changes include before/after screenshots** (or a short video) in the PR body; this repo's own
  sections say how to capture and lay them out.
- **`# Product Update` is customer-facing copy, and only `cntral` and `cntral_mobile` publish it**: their
  `.github/workflows/product_update.yml` extracts EVERYTHING after that heading once the PR merges, so the section
  must be the LAST thing in the PR body, with nothing below it that is not Product Update content: no footers, links,
  testing notes, or reviewer screenshots. Include one only for major new user-facing features. Bug fixes, renames,
  refactors, and dependency or toolchain work get none, even when users will notice the change. When unsure, leave
  it out and ask.

### Keeping this section in sync

- **A change to this section is made in every repo listed above, in the same sitting and in the same words**: one PR
  per repo (or one commit, in a repo whose own sections say it commits straight to `main`), each linking the others.
  A rule goes here only if it holds for every one of these repos; anything true of one repo goes in that repo's own
  sections instead.
- **A new CNTRAL repo** gets a CLAUDE.md holding at least this section, and joins the list above in every repo.
- **Check that the copies match** before committing. Every repo should print the same checksum:

  ```sh
  for r in cntral cntral_mobile cntral_simulator cntral_chrome_extension cntral_ops_dashboard cntral_marketing eslint-config-cntral; do
    gh api "repos/cntral/$r/contents/CLAUDE.md" -H "Accept: application/vnd.github.raw" | sed -n '/^<!-- BEGIN CNTRAL-WIDE/,/^<!-- END CNTRAL-WIDE/p' | shasum | sed "s/ .*/  $r/"
  done
  ```

  That reads each repo's `main`, so a copy changed on a branch that has not merged yet differs until it does.
<!-- END CNTRAL-WIDE CONVENTIONS -->
