# Creating & Updating README

- Make a boilerplate .qmd README `usethis::use_readme_qmd()`
- Then build with `devtools::build_readme()` to output .md files that GH will render on web view

Can embed exeutable chunks that output plots. In that case, don't forget to *also* commit and push the resulting figure files from `build_readme()`, so they display on GitHub and CRAN!