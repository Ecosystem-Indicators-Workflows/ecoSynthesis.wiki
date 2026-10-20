This page discusses best practices and recommended approaches to writing tests in the `ecoSynthesis` package.

# Testing ggplot2 output

> [!NOTE]
> This content is minimally adapted from the [ggplot2 packages vignette](https://cran.r-project.org/web/packages/ggplot2/vignettes/ggplot2-in-packages.html)

The output of functions returning ggplot2 plots is recommended to be tested with the [vdiffr](https://cran.r-project.org/package=vdiffr) package, which is a tool to manage visual test cases (this is one of the ways we test ggplot2). If changes in ggplot2 or your code introduce a change in the visual output of a ggplot, tests will fail when you run them locally or as part of a Continuous Integration setup. 

To use vdiffr, `usethis::use_testthat()` to get started and add `vdiffr` to Suggests in your DESCRIPTION. Then, use `vdiffr::expect_doppleganger(<name of plot>, <ggplot object>)` to make a test that fails if there are visual changes in `<ggplot object>`. Note that it adds a dependency on how ggplot2 performs its rendering which may change between versions.

```R
test_that("output of ggplot() is stable", {
  vdiffr::expect_doppelganger("A blank plot", ggplot())
})
```