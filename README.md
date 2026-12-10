
<!-- README.md and index.md are generated from README.Rmd.
     Edit that file and render it the usual way: rmarkdown::render(), devtools::build_readme(), or the Knit button.
     The cynkratemplate package must be installed; it supplies the output format. -->

# mockr

<!-- badges: start -->

[![rcc](https://github.com/krlmlr/mockr/workflows/rcc/badge.svg)](https://github.com/krlmlr/mockr/actions)
[![CRAN_Status_Badge](https://www.r-pkg.org/badges/version/mockr)](https://cran.r-project.org/package=mockr)
[![Codecov test coverage](https://codecov.io/gh/krlmlr/mockr/graph/badge.svg)](https://app.codecov.io/gh/krlmlr/mockr/tree/main)
<!-- badges: end -->

The goal of mockr is to provide a drop-in replacement for [`testthat::local_mock()`](https://testthat.r-lib.org/reference/with_mock.html) and [`testthat::with_mock()`](https://testthat.r-lib.org/reference/with_mock.html)
which is deprecated in testthat 3.0.0.
The functions [`mockr::local_mock()`](https://krlmlr.github.io/mockr/reference/local_mock.html) and [`mockr::with_mock()`](https://krlmlr.github.io/mockr/reference/local_mock.html) are modeled closely after the original implementation,
but now only allow mocking functions in the package under test.
In contrast to the original implementation, no fiddling with R's internals is needed,
and the implementation plays well with byte-compiled code.
There are some caveats, though:

1.  Mocking external functions (in other packages) doesn't work anymore.
    This is by design.
    - If you need to mock an external function, write a wrapper.
    - If that external function is called by third-party code, you'll need to perhaps mock that third-party code,
      or look for a different way of implementing this test or organizing your code.
2.  You cannot refer to functions in your package via `your.package::` or `your.package:::` anymore.
    - Remove the `your.package:::`, your code and tests should run just fine without that.

If you encounter other problems, please [file an issue](https://github.com/krlmlr/mockr/issues).

## Goals and non-goals

mockr aims to:

- Provide a drop-in replacement for [`testthat::local_mock()`](https://testthat.r-lib.org/reference/with_mock.html) and [`testthat::with_mock()`](https://testthat.r-lib.org/reference/with_mock.html),
  modeled closely after the original implementation.
- Temporarily substitute functions in the package under test,
  for testing code that relies on functions that are slow,
  have unintended side effects or access resources that may not be available when testing.
- Do all of that at the R level, without fiddling with R's internals, and play well with byte-compiled code.
- Be aware of testthat,
  so that a `test_that()` block mocks correctly even when you execute it on its own in the current session.

It is explicitly not trying to:

- Mock external functions in other packages:
  this is by design, write a wrapper in your own package and use that wrapper exclusively.
- Substitute implementations of S3 methods:
  implement a subclass and add new methods only for that subclass instead.
- Support calls to your own functions qualified with `your.package::` or `your.package:::`:
  remove the prefix, your code and tests should run just fine without it.

## Example

``` r
library(mockr)

access_resource <- function() {
  message("Trying to access resource...")
  # For some reason we can't access the resource in our tests.
  stop("Can't access resource now.")
}

work_with_resource <- function() {
  resource <- access_resource()
  message("Fetched resource: ", resource)
  invisible(resource)
}

# Calling this function gives an error
work_with_resource()
#> Trying to access resource...
#> Error in `access_resource()`:
#> ! Can't access resource now.

local({
  # Here, we override the function that raises the error
  local_mock(access_resource = function() 42)

  # No error raised
  work_with_resource()
})
#> Fetched resource: 42
```

## Installation

Install from CRAN via

``` r
install.packages("mockr")
```

Or the development version from GitHub with:

``` r
# install.packages("pak")
pak::pak("krlmlr/mockr")
```

------------------------------------------------------------------------

## Code of Conduct

Please note that the mockr project is released with a [Contributor Code of Conduct](https://krlmlr.github.io/mockr/CODE_OF_CONDUCT.html).
By contributing to this project, you agree to abide by its terms.
