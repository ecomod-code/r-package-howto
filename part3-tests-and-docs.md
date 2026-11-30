---
title: "Part 3: Tests and documentation"
---

## Documentation

R packages document their functions in help files, which users open with `?rolling_mean`. You do not write these files yourself. [roxygen2](https://roxygen2.r-lib.org/) generates them from specially formatted comments directly above each function, so the documentation stays next to the code it describes.

An R function is documented with comment lines starting with `#'`:

```r
#' Add one to a number
#'
#' @param x A numeric vector.
#' @return `x` plus one.
#' @examples
#' add_one(1:3)
#' @export
add_one <- function(x) x + 1
```

The first line becomes the title. Lines starting with `@` are tags: `@param` describes an argument, `@return` the result, and `@examples` holds code that shows how to use the function. `@export` adds the function to `NAMESPACE`, which makes it available to users. Functions without `@export` stay internal to the package.

With cpp11 ([part 2b](part2b-cpp11-setup.md)), C++ functions cannot carry roxygen comments; you document the R function that calls them, as shown there. With Rcpp, C++ functions exported with `// [[Rcpp::export]]` are documented the same way as R functions, with `//'` instead of `#'`. The block goes directly above the export line, as in the wrapper from [part 2](part2-rcpp-setup.md):

```cpp
//' Rolling mean of a numeric vector
//'
//' @param x Numeric vector.
//' @param k Window width, a positive integer.
//' @return Numeric vector of length `length(x) - k + 1`.
//' @examples
//' rolling_mean(1:5, 2)
//' @export
// [[Rcpp::export]]
```

This works because `compileAttributes()` copies these comments into `R/RcppExports.R`. There roxygen2 finds them like any other R comment and writes `man/rolling_mean.Rd`. You document each function once, in the file where it is defined.

Two things follow from this. The comment block must be in the same file as `// [[Rcpp::export]]`, which in our layout is `src/wrappers.cpp`. And `R CMD check` runs all `@examples`, so they must work on a freshly installed package without any setup.

`devtools::document()` runs `compileAttributes()`, updates `NAMESPACE` and writes the help files in one call.

## Tests

Unit tests are small pieces of code that call your functions and compare the result with what you expect. Run them after every change and you will notice at once when something breaks. In our layout there are two layers to test: the R function users call and the C++ core behind it.

### R side

```r
usethis::use_testthat(edition = 3)
usethis::use_test("rolling-mean")
```

`use_testthat(edition = 3)` sets up [testthat](https://testthat.r-lib.org/), the standard test framework for R packages. It creates the folder `tests/testthat/` and adds testthat to `Suggests` in `DESCRIPTION`. The `edition` argument selects testthat's current behaviour, the third edition, and records it in `DESCRIPTION` as `Config/testthat/edition: 3`. Without the argument usethis picks the edition of your installed testthat, which today gives the same result; stating it explicitly documents the choice. `use_test("rolling-mean")` creates the test file `tests/testthat/test-rolling-mean.R` and opens it.

Tests group expectations inside `test_that()` blocks. Test the error cases too:

```r
test_that("rolling_mean averages a sliding window", {
  expect_equal(rolling_mean(c(1, 3, 5), 2), c(2, 4))
  expect_error(rolling_mean(1:3, 5))
})
```

### C++ side

testthat can also run tests written in C++, using the [Catch](https://github.com/catchorg/Catch2) test framework. testthat ships its own copy of Catch, version 1.9.6. Newer guides and the Catch documentation describe Catch2, whose syntax differs in places, so stick to the examples here and in testthat's documentation (`?testthat::use_catch`).

```r
testthat::use_catch()
```

`use_catch()` adds several files: `src/test-runner.cpp`, which sets up Catch, an example test in `src/test-example.cpp`, `R/catch-routine-registration.R`, and `tests/testthat/test-cpp.R`, which runs the C++ tests as part of `devtools::test()`. Delete the example test once you have your own. Unlike most usethis functions, `use_catch()` does not edit `DESCRIPTION`. It only prints a reminder, so add the two entries yourself:

```r
usethis::use_package("testthat", type = "LinkingTo")
usethis::use_package("xml2", type = "Suggests")
```

The first lets the compiler find the Catch headers inside testthat. The second is needed to read Catch's test results back into R.

A Catch test includes the header of the core from part 2 and calls the core function directly, without going through R. Put it in a file whose name starts with `test-`, for example `src/test-rolling-mean.cpp`:

```cpp
#include <testthat.h>
#include "rolling-mean.h"

context("rolling_mean_core") {
  test_that("a width-2 window averages neighbours") {
    std::vector<double> x{1.0, 3.0, 5.0};
    auto out = rolling_mean_core(x, 2);
    expect_true(out.size() == 2u);
    expect_true(out[0] == 2.0);
  }
  test_that("an invalid width throws") {
    expect_error(rolling_mean_core(std::vector<double>{1.0}, 5));
  }
}
```

A test file can only call functions that are declared in a header. This is why the core in part 2 has one.

The C++ tests run inside the R session that `devtools::test()` starts. This means they can also test functions that use Rcpp types, such as `rolling_sum()` from [part 2](part2-rcpp-setup.md#alternative-rcpp-types-directly):

```cpp
#include <testthat.h>
#include "rolling-sum.h"

context("rolling_sum") {
  test_that("a width-2 window sums neighbours") {
    Rcpp::NumericVector x = {1.0, 3.0, 5.0};
    Rcpp::NumericVector out = rolling_sum(x, 2);
    expect_true(out.size() == 2);
    expect_true(out[0] == 4.0);
  }
  test_that("an invalid width throws") {
    expect_error(rolling_sum(Rcpp::NumericVector{1.0}, 5));
  }
}
```

`devtools::test()` recompiles the package and runs both layers. The C++ results appear in the same summary as the R tests. You will see one `SKIP` with the reason `empty test`. This is normal: the generated `test-cpp.R` runs the C++ tests outside a `test_that()` block, and testthat reports that block as empty.

### Check

Finish with `devtools::check()`. On Ubuntu with the distribution's R, two messages come from the environment and not from your package: a locale warning (`LC_CTYPE … cannot be honored`) and a NOTE about the non-portable compiler flag `-mno-omit-leaf-frame-pointer`, which Debian's R build sets. The GitHub runners in [part 4](part4-github-ci-website.md) show neither.
