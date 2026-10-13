This R package follows tidyverse conventions for writing and formatting code and its documentation.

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
