---
title: "R Package How-To"
---

This guide shows how the [Ecosystem Modelling group](https://www.uni-goettingen.de/ecomod) builds R packages. It starts with a plain R package, adds C++ through Rcpp or cpp11, covers documentation and tests for both languages, sets up continuous integration with a package website, and ends with a setup for debugging the C++ code. If you want to learn about R packages in general, have a look at the [2nd edition of “R Packages” by Hadley Wickham and Jennifer Bryan.](https://r-pkgs.org/)

Each part builds on the previous one, but you can stop early. If your package contains only R code, parts 1, 3 and 4 are enough. For C++ code, choose either part 2 (Rcpp) or part 2b (cpp11). Parts 2, 2b and 5 assume you can read basic C++.

Linux is the primary platform. Where Windows differs, the text says so.

## Parts

- [Part 1: Package setup](part1-package-setup.md). Create the package skeleton, fill in the metadata, choose a license, put it under git and learn the development loop.
- [Part 2: Rcpp setup](part2-rcpp-setup.md). Add C++ code and split it into a pure C++ core and a thin layer that connects it to R.
- [Part 2b: cpp11 setup](part2b-cpp11-setup.md). The same with cpp11, an alternative to Rcpp that is strict about types and stops with an error where Rcpp converts silently.
- [Part 3: Tests and documentation](part3-tests-and-docs.md). Document R and C++ functions from one source and test both layers.
- [Part 4: GitHub, CI/CD and the package website](part4-github-ci-website.md). Publish the package, let GitHub check it on every push and build a website from its documentation.
- [Part 5: Qt Creator and CMake for Rcpp](part5-qtcreator-cmake.md). Compile the C++ core outside R so you can debug it in a proper C++ IDE.

## Status

Parts 1 to 3 and the CMake build in part 5 were tested on R 4.6.1 with usethis 3.2.2, Rcpp 1.1.2, roxygen2 8.1.1, testthat 3.3.2, RInside 0.2.19 and cpp11 0.5.5 by building throwaway packages from start to finish. If something does not work as described, please [open an issue](https://github.com/ecomod-code/r-package-howto/issues).
