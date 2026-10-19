This R package follows tidyverse conventions for writing and formatting code and its documentation. Content below is synthesised from the [tidyverse style guide](https://style.tidyverse.org/).

# Files

## Names


1.  File names should be **machine readable**: avoid spaces, symbols, and special characters. Prefer file names that are all lower case, and never
have names that differ only in their capitalization. Delimit words with `-` or `_`. Use `.R` as the extension of R files.

    ```markdown
    # Good
    fit_models.R
    utility_functions.R
    exploratory-data-analysis.R

    # Bad
    fit models.R
    foo.r
    ExploratoryDataAnalysis.r
    ```

2.  File names should be **human readable**: use file names to describe what's in the file.

    ```markdown
    # good
    report-draft-notes.txt

    # bad
    temp.r
    ```

    Use the same structure for closely related files:

    ```markdown
    # good
    fig-eda.png
    fig-model-3.png

    # bad
    figure eda.PNG
    fig model three.png
    ```

3.  File names should play well with default ordering. If your file names contain dates, use yyyy-mm-dd (ISO8601) format so they sort in chronological order. If your file names include numbers, make sure to pad them with the appropriate number of zeros so that (e.g.) 11 doesn't get sorted before 2. If files should be used in a specific order, put the number at the start, not the end.

    ```markdown
    # good
    01-load-data.R
    02-exploratory-analysis.R
    03-model-approach-1.R
    04-model-approach-2.R
    2025-01-01-report.Rmd
    2025-02-01.report.Rmd

    # bad
    alternative model.R
    code for exploratory analysis.r
    feb 01 report.Rmd
    jan 01 report.Rmd
    model_first_try.R
    run-first.r
    ```

    If you later realise that you've missed some steps, it's tempting to use `02a`,
`02b`, etc. However, I think it's generally better to bite the bullet and
rename all files.

4.  Don't [tempt fate](https://phdcomics.com/comics.php?f=1531) by using "final" or similar words in file names. Instead either rely on Git to track changes over time, or failing that, put the date in the file name.

    ```markdown
    # good
    report-2022-03-20.qmd
    report-2022-04-02.qmd

    # bad
    finalreport.qmd
    FinalReport-2.qmd
    ```

5. Package-specific considerations


* If a file contains a single function, give the file the same name as the
  function.

* If a file contains multiple related functions, give it a concise,
  but evocative name.

* Deprecated functions should live in a file with `deprec-` prefix.

## Organisation

In a file that contains multiple functions, public functions and their
documentation should appear first, with private functions appearing after all
documented functions. If multiple public functions share the same documentation,
they should all immediately follow the documentation block.


```R
# Bad
help_compute <- function() {
  # ... Lots of code ...
}

#' My public function
#'
#' This is where the documentation of my function begins.
#' ...
#' @export
do_something_cool <- function() {
  # ... even more code ...
  help_compute()
}
```

```R
# Good
#' Lots of functions for doing something cool
#'
#' ... Complete documentation ...
#' @name something-cool
NULL

#' @describeIn something-cool Get the mean
#' @export
get_cool_mean <- function(x) {
  # ...
}

#' @describeIn something-cool Get the sum
#' @export
get_cool_sum <- function(x) {
  # ...
}
```


# Style

## `cli::` for warnings and error handling

## lifecycle

- Use the `lifecycle::` package

## Accessibility

The package shall endeavour to be as accessible as possible.

- Add alt-text to pictures, plots, etc; see [https://posit.co/blog/knitr-fig-alt/](https://posit.co/blog/knitr-fig-alt/) for examples

# Procedure and implementation

## Use AIR for formatting

- `usethis::use_air()` setup for your editor (RStudio / vscode or positron) and project / workspace
  - For working interactively, will format code on save file
- GH actions will format code on pull request
