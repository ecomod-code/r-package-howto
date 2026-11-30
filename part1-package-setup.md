---
title: "Part 1: Package setup"
---

## Prerequisites

Two R packages do most of the work in this guide. **usethis** automates setup tasks: it creates files, edits `DESCRIPTION` and configures git and GitHub for you. **devtools** runs the daily development tasks: loading, documenting, testing and checking the package. Installing both also pulls in roxygen2 (documentation), testthat (unit tests) and pkgbuild (compiling).

```r
install.packages(c("devtools", "usethis"))
```

On Linux, R packages that contain C or C++ code are compiled with the system compiler, and some of them need extra system libraries. On Ubuntu, devtools itself needs these:

```bash
sudo apt install libcurl4-openssl-dev libssl-dev libxml2-dev libgit2-dev \
                 libfreetype6-dev libpng-dev libjpeg-dev libtiff-dev \
                 libwebp-dev libharfbuzz-dev libfribidi-dev
```

On Windows, install the Rtools release that [CRAN lists for your R version](https://cran.r-project.org/bin/windows/Rtools/) and let the installer add it to the `PATH`. Rtools provides the compiler and build tools. R has been 64-bit only since version 4.2, so you can ignore any 32-bit instructions in older guides.

## Create the package

```r
usethis::create_package("~/code/mypkg")
```

`create_package()` creates the folder `mypkg` with the minimal structure of an R package: a `DESCRIPTION` file, a `NAMESPACE` file, an empty `R/` folder for your code and a `.Rbuildignore` that lists files R should leave out when it builds the package. In RStudio it also creates a project file and opens the package in a new session. Run all following commands from inside that session.

```r
usethis::use_gpl_license(version = 3)
```

This writes the full license text to `LICENSE.md` and sets the `License` field in `DESCRIPTION`.

Choose a license for every package, even a small one. Without a license, copyright law applies in full: nobody may use, copy or modify your code, even if it is publicly visible on GitHub. Most people do not intend this, but it is what happens by default. There are many licenses to choose from, and [choosealicense.com](https://choosealicense.com/) explains the differences in plain language. For R packages the two common choices are the GPL, which requires that modified versions stay open source, and the MIT license, which allows almost any use (`usethis::use_mit_license()`). This guide uses GPL-3.

```r
usethis::use_readme_md()
usethis::use_package_doc()
usethis::use_git()
```

`use_readme_md()` creates `README.md`. GitHub shows it as the start page of your repository, so it should say what the package does and how to install it.

`use_package_doc()` creates `R/mypkg-package.R`. This file documents the package as a whole (what users see with `?mypkg`), and it is the place for package-wide settings such as which compiled code to load. Part 2 relies on this file: when you add C++ code there, `use_rcpp()` writes the necessary settings into it automatically. If the file is missing, `use_rcpp()` only prints instructions that you would have to copy by hand.

`use_git()` turns the package folder into a git repository and offers to make a first commit.

## Fill in DESCRIPTION

`DESCRIPTION` holds the package's metadata: name, title, version, authors, license and the packages it depends on. Edit it by hand:

- `Title`: one line in title case, without a full stop at the end.
- `Description`: one paragraph that says what the package does.
- `Authors@R`: your real name, e-mail address and, if you have one, your ORCID.

`create_package()` puts a placeholder into the `License` field that reads like a command. If you ran `use_gpl_license()` above, it has already been replaced.

You do not need to set up roxygen2 separately. `create_package()` already enables Markdown in roxygen comments and creates a `NAMESPACE` that roxygen2 manages. `NAMESPACE` lists which of your functions users can call and which functions from other packages you use. Never edit it by hand, because `devtools::document()` overwrites it.

## The development loop

You will repeat four commands all the time:

- `devtools::load_all()` loads the current state of your code into the session, as if the package were installed. Shortcut in RStudio: Ctrl+Shift+L.
- `devtools::document()` turns your roxygen comments into help files in `man/` and regenerates `NAMESPACE`.
- `devtools::test()` runs your unit tests (part 3).
- `devtools::check()` runs `R CMD check`, the same set of checks CRAN uses. Run it before you share anything.

In RStudio, tick *Build → Configure Build Tools → Generate documentation with Roxygen*. The *Build and Reload* command then documents, installs and reloads in one step, so the help files never fall behind the code. Positron and VS Code have no such option. Call `devtools::document()` yourself or bind it to a task.

Once `DESCRIPTION` is filled in, commit:

```bash
git add .
git commit -m "Fill in package metadata"
```
