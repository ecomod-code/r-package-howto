---
title: "Part 5: Qt Creator and CMake for Rcpp"
---

RStudio and Positron are good editors for R, but weak at debugging C++. A C++ IDE such as [Qt Creator](https://www.qt.io/product/development-tools) lets you set breakpoints, step through the code line by line, inspect variables and profile the program. For that, it has to compile the C++ code as an ordinary program, outside R. The layout from [part 2](part2-rcpp-setup.md) makes this possible, because the core does not depend on R.

This part builds such a program with [CMake](https://cmake.org/), the build system Qt Creator uses. A CMake file describes which source files make up a program and which libraries it needs; CMake then generates the actual build commands. The program also embeds a full R session through [RInside](https://cran.r-project.org/package=RInside), so you can use R to create test data or compute reference results while you debug the C++ code.

*Not yet tested:* the Qt Creator menu paths and the Windows setup at the end of this page. Qt Creator moves its settings between releases. The CMake file and `main()` below were built and run on Linux.

## A dev folder inside the package

The debug program lives in its own folder, `dev/`, inside the package. First tell R to leave this folder out when it builds the package:

```r
usethis::use_build_ignore("dev")
```

`use_build_ignore()` adds an entry to `.Rbuildignore`. The folder stays in your git repository, but it never ends up in the built package that users install.

Then create two files, `dev/CMakeLists.txt` and `dev/main.cpp`. In Qt Creator, choose *File → Open File or Project* and select `dev/CMakeLists.txt`. If Qt Creator puts its build folder inside `dev/`, add that folder to `.gitignore`.

```cmake
cmake_minimum_required(VERSION 3.16)
project(mypkg-rcpp-dev LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)   # the standard R 4.6 uses for packages
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# --- Ask R itself where everything is -----------------------------------
find_program(R_EXECUTABLE R REQUIRED)

function(r_config out_var)
  execute_process(COMMAND ${R_EXECUTABLE} ${ARGN}
                  OUTPUT_VARIABLE result OUTPUT_STRIP_TRAILING_WHITESPACE)
  set(${out_var} "${result}" PARENT_SCOPE)
endfunction()

r_config(R_HOME     RHOME)
r_config(R_CPPFLAGS CMD config --cppflags)
r_config(R_LDFLAGS  CMD config --ldflags)
r_config(R_BLAS     CMD config BLAS_LIBS)
r_config(R_LAPACK   CMD config LAPACK_LIBS)

# Rcpp:::CxxFlags() is deprecated -- ask for the header directory instead.
execute_process(COMMAND ${R_EXECUTABLE} --no-echo
                -e "cat(system.file('include', package = 'Rcpp'))"
                OUTPUT_VARIABLE RCPP_INCLUDE OUTPUT_STRIP_TRAILING_WHITESPACE)
execute_process(COMMAND ${R_EXECUTABLE} --no-echo
                -e "cat(system.file('include', package = 'RInside'))"
                OUTPUT_VARIABLE RINSIDE_INCLUDE OUTPUT_STRIP_TRAILING_WHITESPACE)
execute_process(COMMAND ${R_EXECUTABLE} --no-echo -e "cat(RInside:::LdFlags())"
                OUTPUT_VARIABLE RINSIDE_LDFLAGS OUTPUT_STRIP_TRAILING_WHITESPACE)

separate_arguments(R_CPPFLAGS_LIST UNIX_COMMAND "${R_CPPFLAGS}")
separate_arguments(LINK_FLAGS_LIST UNIX_COMMAND
                   "${R_LDFLAGS} ${R_BLAS} ${R_LAPACK} ${RINSIDE_LDFLAGS}")

# --- The package's C++ core, compiled outside R -------------------------
file(GLOB PKG_SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/../src/*.cpp")
list(FILTER PKG_SOURCES EXCLUDE REGEX "/(RcppExports|wrappers|test-[^/]*)\\.cpp$")

add_executable(mypkg-dev main.cpp ${PKG_SOURCES})
target_include_directories(mypkg-dev PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}/../src" "${RCPP_INCLUDE}" "${RINSIDE_INCLUDE}")
target_compile_options(mypkg-dev PRIVATE ${R_CPPFLAGS_LIST})
# Libraries must come AFTER the object files on the link line, so they go into
# target_link_libraries, not target_link_options.
target_link_libraries(mypkg-dev PRIVATE ${LINK_FLAGS_LIST})
target_link_options(mypkg-dev PRIVATE "-Wl,-rpath,${R_HOME}/lib")
```

The first block asks R where its headers and libraries are, so the file works on any machine with R installed and needs no hard-coded paths. The second block collects the core's source files from `../src/` and builds them together with `main.cpp` into a program called `mypkg-dev`. If your package uses cpp11, the file needs two small changes, listed in [part 2b](part2b-cpp11-setup.md#debugging).

Four details in this file each cost a failed build when we set it up:

- **Link order.** `R CMD config --ldflags` returns a list of libraries (`-lR -lpcre2-8 …`). The linker needs libraries *after* the object files that use them. Passed through `target_link_options()`, the list ends up in front of them and linking fails with `undefined reference to Rf_warning`. It has to go into `target_link_libraries()`.
- **`Rcpp:::CxxFlags()` is deprecated.** Older guides use it to find the Rcpp headers. It now warns that it "has not been needed since 2013 (!!) and may get removed in 2027". Use `system.file("include", package = "Rcpp")` instead. `RInside:::LdFlags()`, on the other hand, is still the supported way to link RInside.
- **R-facing sources are excluded.** `RcppExports.cpp`, `wrappers.cpp` and the `test-*.cpp` files only compile as part of R's package build, so the `list(FILTER …)` line removes them. The pattern is matched against the full path, which is why it starts with `/` and allows no `/` inside the file name. Without that, a package stored under a folder such as `~/code/test-models/` would lose all its sources.
- **The rpath.** `-Wl,-rpath,${R_HOME}/lib` records where `libR.so` is. Without it, the program builds but does not start.

`CMAKE_EXPORT_COMPILE_COMMANDS` writes a file `compile_commands.json` into the build folder. It lists the exact compiler call for every source file, which Qt Creator and other editors use for code completion and navigation, including the Rcpp headers.

## Driving it from main()

Install RInside once with `install.packages("RInside")`. Then write a `main()` that starts an R session and calls the core:

```cpp
#include <RInside.h>
#include <iostream>
#include "rolling-mean.h"

int main(int argc, char* argv[]) {
  RInside R(argc, argv);                  // a full R session inside the debugger

  std::vector<double> x{1.0, 3.0, 5.0, 7.0};
  auto out = rolling_mean_core(x, 2);     // breakpoints work normally here
  for (double v : out) std::cout << v << " ";
  std::cout << "\n";

  R["x"] = x;
  Rcpp::NumericVector expected = R.parseEval("(head(x, -1) + tail(x, -1)) / 2");
  std::cout << "R says: " << expected[0] << "\n";
  return 0;
}
```

`RInside R(argc, argv)` starts R inside the program. `R["x"] = x` copies a C++ vector into an R variable, and `R.parseEval()` runs R code and returns the result. Here R computes the same rolling mean as a reference. Because the R session is running, `main()` can also call functions that use Rcpp types directly, such as `rolling_sum()` from [part 2](part2-rcpp-setup.md#alternative-rcpp-types-directly). The CMake file already compiles them, since it excludes only the wrappers, the generated glue code and the tests. In your own code you might load a data file in R, pass it to the core and compare the core's output with an R implementation.

Rcpp objects are hard to inspect in the debugger: they point into R's memory, and the debugger shows only the pointer. Convert them to `std::vector`, `double` or `int` if you need to look at their contents. With the pure core, the code you debug works on such types anyway.

## Without RInside

Some bugs only show up when the code is called from R. In that case, debug the package itself. Build it with debug symbols and without optimisation by putting `CXXFLAGS = -g -O0` into `~/.R/Makevars`; this is your personal settings file, not the package's. Start R under the GNU debugger with `R -d gdb`, type `run` at the gdb prompt to start R, then call `devtools::load_all()` and run the code that triggers the bug. Alternatively, start R normally and attach Qt Creator to the running R process (*Debug → Start Debugging → Attach to Running Application*). This is less convenient than the standalone program, but it debugs the real call path from R.

Remove the line from `~/.R/Makevars` when you are done, otherwise every package you install afterwards is compiled without optimisation.

## Windows

On Windows the program has to be built with the compiler from Rtools, which you installed in [part 1](part1-package-setup.md). In Qt Creator, set it up as a kit: under the compiler settings, clone the MinGW C and C++ compiler entries and point them to `gcc.exe` and `g++.exe` in the Rtools folder. Then clone a kit and select these compilers. Only 64-bit works. Qt's own libraries are not compatible with this compiler, which is fine here, because the debug program is a console program without a graphical interface.
