This are some notes on the sequence of commands to deal with draft articles that include functions/data in development.

## Check package is in good status

First, make sure current changes in functions, documentation, etc are working fine:

```
devtools::document()
devtools::check()
```
Solve any errors/warnings and repeat if necessary.

## Create article

```
use_this::use_article("TASVEG-example.qmd")
```

## Edit article

In your text editor of choice...

## Render article 

We render the article for static preview. 

```
devtools::install() # install current version, including in session/uncommited changes
pkgdown::build_article("articles/TASVEG-example") # render!
# pkgdown::build_article("articles/TASVEG-example", quiet = FALSE) # use this if there are errors, this will help locate the problem
devtools::uninstall() # uninstall current version before another cycle of edits.
```

## Build site

In order to test any changes to the colour scheme, or structure of the documentation:

```
pkgdown::build_site()
```