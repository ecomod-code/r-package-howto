---
title: "Part 4: GitHub, CI/CD and the package website"
---

This part puts the package on GitHub, lets GitHub check it automatically after every push, and builds a website from its documentation.

Follow the steps in order. `use_coverage()` and `use_pkgdown_github_pages()` write links that contain the repository's address. If the repository does not exist yet, they stop with `Unsupported GitHub remote configuration: "no_github"`.

*Not yet tested end to end.* The commands below are the current usethis API, but they have not been run against a real GitHub repository for this guide. If a step behaves differently, please open an issue.

## 1. Credentials

R needs permission to create repositories and push code on your behalf. On GitHub this permission is a personal access token: a password that only works for the actions you allow.

```r
usethis::create_github_token()
gitcreds::gitcreds_set()
usethis::git_sitrep()
```

`create_github_token()` opens GitHub in the browser on the page for creating a token, with the right permissions already selected. Copy the token when GitHub shows it; you will not see it again. `gitcreds_set()` asks for the token and stores it in your system's credential store, where git and R both find it. `git_sitrep()` prints a report on your git and GitHub setup. If something is wrong, `usethis::gh_token_help()` explains how to fix it.

Older guides store the token as `GITHUB_PAT` in `.Renviron`. Don't do that: the credential store is safer, and that approach is no longer needed.

## 2. The repository

```r
usethis::use_github()
```

`use_github()` creates a public repository under your GitHub account, connects it to your local repository as the remote `origin`, pushes your commits and adds the repository's URLs to `DESCRIPTION`. To create it in an organisation instead, pass `organisation = "name"`.

Keep the repository public unless you have a reason not to. With `use_github(private = TRUE)` on a free GitHub account, two later steps stop working as described. GitHub Pages for private repositories requires a paid plan, so step 4 fails. And every CI run counts against a monthly quota of minutes, in which macOS and Windows jobs count several times over. Students get the paid features for free through the [GitHub Student Developer Pack](https://education.github.com/pack).

## 3. Continuous integration

Continuous integration (CI) means that a server builds and tests your code automatically after every push. On GitHub this is done by GitHub Actions, configured with YAML files in `.github/workflows/`. You do not write these files yourself; the r-lib team maintains ready-made workflows in [r-lib/actions](https://github.com/r-lib/actions).

```r
usethis::use_github_action("check-standard")
usethis::use_github_action("test-coverage")
usethis::use_coverage()
```

`use_github_action("check-standard")` copies the current version of the standard check workflow into `.github/workflows/R-CMD-check.yaml`. It runs `R CMD check` in five configurations: the current R release on macOS and Windows, and the development, current and previous R versions on Ubuntu. For a package with C++ code this is the main benefit. Your code is compiled with three different compilers and against three versions of R, which you cannot test on your own laptop. The workflow installs system libraries on Ubuntu automatically, so you do not need to repeat the `apt` list from [part 1](part1-package-setup.md).

`use_github_action("test-coverage")` adds a workflow that measures test coverage: which lines of your code are run by your tests. It uses the [covr](https://covr.r-lib.org/) package and uploads the result to [Codecov](https://about.codecov.io/), where you sign in with your GitHub account. Codecov may ask you to add an upload token to the repository as a secret named `CODECOV_TOKEN`. `use_coverage()` adds covr to `DESCRIPTION`.

### Badges

Badges are the small status images at the top of many READMEs. They show at a glance whether the last check passed, how much of the code the tests cover or how mature the package is. A green check badge tells anyone who installs your package with `pak::pak("user/mypkg")` that it builds and passes its tests.

A badge is a Markdown image wrapped in a link. The `README.md` from [part 1](part1-package-setup.md) already contains two marker lines, and usethis puts badges between them:

```markdown
<!-- badges: start -->
[![R-CMD-check](https://github.com/user/mypkg/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/user/mypkg/actions/workflows/R-CMD-check.yaml)
<!-- badges: end -->
```

Some badges are added automatically. `use_github_action("check-standard")` adds the R-CMD-check badge, and `use_github_action("test-coverage")` the Codecov badge. Others you add with a call:

```r
usethis::use_lifecycle_badge("experimental")  # development stage
usethis::use_cran_badge()                      # once the package is on CRAN
usethis::use_badge("name", href = "https://…", src = "https://…/badge.svg")
```

`use_lifecycle_badge()` takes one of the stages `"experimental"`, `"stable"`, `"superseded"` or `"deprecated"`, explained on the [lifecycle website](https://lifecycle.r-lib.org/articles/stages.html). `use_badge()` adds any other badge: `href` is where the badge links to, `src` the address of the image. If the README has no marker lines, usethis prints the badge line so you can paste it yourself. If you write the README as `README.Rmd`, run `devtools::build_readme()` afterwards to update `README.md`.

## 4. The website

[pkgdown](https://pkgdown.r-lib.org/) turns your README, help files and vignettes into a website, so users can read the documentation without installing the package.

```r
usethis::use_pkgdown_github_pages()
```

`use_pkgdown_github_pages()` creates the configuration file `_pkgdown.yml`, adds the local build folder `docs/` to `.gitignore`, adds a workflow that rebuilds the site after every push, switches on GitHub Pages for the repository and adds the site's URL to `DESCRIPTION`. To see the site before you push, run `pkgdown::build_site()`.

pkgdown stops with an error if an exported function is missing from the site's reference page. This catches functions you forgot to document. Once your package has more than a handful of functions, group them into sections under `reference:` in `_pkgdown.yml`.

## 5. Optional extras

`usethis::use_air()` sets up [Air](https://posit-dev.github.io/air/), which formats your R code consistently. `use_github_action("pr-commands")` adds a workflow that reacts to the comments `/document` and `/style` on pull requests. If several people work on the package, protect the `main` branch on GitHub so that changes can only be merged after CI has passed.
