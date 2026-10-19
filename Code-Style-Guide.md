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

# Syntax

Variable and function names should use only lowercase letters, numbers, and `_`.
Use underscores (`_`) (so called snake case) to separate words within a name.

```R
# Good
day_one
day_1

# Bad
DayOne
dayone
```

Base R uses dots in function names (`contrib.url()`) and class names
(`data.frame`), but it's better to reserve dots exclusively for the S3 object
system. In S3, methods are given the name `function.class`; if you also use
`.` in function and class names, you end up with confusing methods like
`as.data.frame.data.frame()`.

If you find yourself attempting to cram data into variable names (e.g. `model_2018`, `model_2019`, `model_2020`), consider using a list or data frame instead.

Generally, variable names should be nouns and function names should be verbs.
Strive for names that are concise and meaningful (this is not easy!).

```R
# Good
day_one

# Bad
first_day_of_the_month
djm1
```

Where possible, avoid re-using names of common functions and variables. This
will cause confusion for the readers of your code.

```R
# Bad
T <- FALSE
c <- 10
mean <- function(x) sum(x)
```

## Spacing

### Commas

Always put a space after a comma, never before, just like in regular English.

```R
# Good
x[, 1]

# Bad
x[,1]
x[ ,1]
x[ , 1]
```

### Parentheses

Do not put spaces inside or outside parentheses for regular function calls.

```R
# Good
mean(x, na.rm = TRUE)
      x * 2
    else
      x * 3
  }
```

* When present, `else` should be on the same line as `}`.

* Avoid implicit type coercion (e.g. from numeric to logical) in the condition of an if statement:

  ```R
  # Good
  if (length(x) > 0) {
    # do something
  }

  # Bad
  if (length(x)) {
    # do something
  }
  ```


> [!NOTE]
> `&` and `|` should never be used inside of an `if` clause because they can return vectors. Always use `&&` and `||` instead.


> [!NOTE]
> `ifelse(x, a, b)` is not a drop-in replacement for `if (x) a else b`. `ifelse()` is vectorised (i.e. if `length(x) > 1`, then `a` and `b`  will be recycled to match) and it is eager (i.e. both `a` and `b` will always be evaluated).


### Control flow modifiers

Syntax that affects control flow (like `return()`, `stop()`, `break`, or `next`) should always go in their own `{}` block:

```R
# Good
if (y < 0) {
  stop("Y is negative")
}

find_abs <- function(x) {
  if (x > 0) {
    return(x)
  }
  x * -1
}

for (x in xs) {
  if (is_done(x)) {
    break
  }
}

# Bad
if (y < 0) stop("Y is negative")

find_abs <- function(x) {
  if (x > 0) return(x)
  x * -1
}

for (x in xs) {
  if (is_done(x)) break
}
```

### Switch statements

* Avoid position-based `switch()` statements (i.e. prefer names).
* Each element should go on its own line unless all element can fit on one line.
* Elements that fall through to the following element should have a space after `=`.
* Provide a fall-through error unless you have previously validated the input.

```R
# Good
switch(x,
  a = ,
  b = 1,
  c = 2,
  stop("Unknown `x`", call. = FALSE)
)

# Bad
switch(x,
  a =,
  b = 1,
  c = 2
)
switch(x,
  a = long_function_name1(), b = long_function_name2(),
  c = long_function_name2()
)
switch(y, 1, 2, 3)
```

## Semicolons

Semicolons are never recommended.
In particular, don't put `;` at the end of a line, and don't use `;` to put multiple commands on one line.

```R
# Good
my_helper()
my_other_helper()

# Bad
my_helper();
my_other_helper();

{ my_helper(); my_other_helper() }
```

## Assignment

Use `<-`, not `=`, for assignment.

```R
# Good
x <- 5

# Bad
x = 5
```

## Data

### Character vectors

Use `"`, not `'`, for quoting text. The only exception is when the text already
contains double quotes and no single quotes.

```R
# Good
"Text"
'Text with "quotes"'
'<a href="http://style.tidyverse.org">A link</a>'

# Bad
'Text'
'Text with "double" and \'single\' quotes'
```

### Logical vectors

Prefer `TRUE` and `FALSE` over `T` and `F`.

## Comments

Each line of a comment should begin with the comment symbol and a single
space: `# `

In data analysis code, use comments to record important findings and analysis
decisions. If you need comments to explain what your code is doing, consider
rewriting your code to be clearer. 

[syntax]: https://rdrr.io/r/base/Syntax.html
# Functions

## Naming

As well as following the general advice for object names in @sec-objectnames, strive to use verbs for function names:

```R
# Good
add_row()
permute()

# Bad
row_adder()
permutation()
```

## Anonymous functions

Use the new lambda syntax: `\(x) x + 1` when writing short anonymous functions (i.e. when you define a function in an argument without giving it an explicit name).

```R
# Good
map(xs, \(x) mean((x + 5)^2))
map(xs, function(x) mean((x + 5)^2))

# Bad
map(xs, ~ mean((.x + 5)^2))
```

Don't use `\()` for multi-line functions:

```R
# Good
map(xs, function(x) {
  mean((x + 5)^2)
})

# Bad
map(xs, \(x) {
  mean((x + 5)^2)
})
```

Or when creating named functions:

```R
# Good
cv <- function(x) {
  sd(x) / mean(x)
}

# Bad
cv <- \(x) sd(x) / mean(x)
```

Avoid using `\()` in a pipe, and remember to use informative argument names.

## Multi-line function definitions

There are two options if the function name and definition can't fit on a single line. In both cases, each argument goes on its own line; the difference is how deep you indent it and where you put `)` and `{`:

*   **Single-indent**: indent the argument name with a single indent (i.e. two spaces).
    The trailing `)` and leading `{` go on a new line.

    ```R
    # Good
    long_function_name <- function(
      a = "a long argument",
      b = "another argument",
      c = "another long argument"
    ) {
      # As usual code is indented by two spaces.
    }
    ```

*   **Hanging-indent**: indent the argument name to match the opening `(` of `function`.
    The trailing `)` and leading `{` go on the same line as the last argument.

    ```R
    # Good
    long_function_name <- function(a = "a long argument",
                                   b = "another argument",
                                   c = "another long argument") {
      # As usual code is indented by two spaces.
    }
    ```

These styles are designed to clearly separate the function definition from its body.

```R
# Bad
long_function_name <- function(a = "a long argument",
  b = "another argument",
  c = "another long argument") {
  # Here it's hard to spot where the definition ends and the
  # code begins, and to see all three function arguments
}
```

If a function argument can't fit on a single line, this is a sign you should rework the argument to keep it [short and sweet](https://design.tidyverse.org/defaults-short-and-sweet.html).

## `return()`

Only use `return()` for early returns. Otherwise, rely on R to return the result
of the last evaluated expression.

```R
# Good
find_abs <- function(x) {
  if (x > 0) {
    return(x)
  }
  x * -1
}
add_two <- function(x, y) {
  x + y
}

# Bad
add_two <- function(x, y) {
  return(x + y)
}
```

Return statements should always be on their own line because they have important effects on the control flow. See also [control flow modifiers](#control-flow-modifiers).

```R
# Good
find_abs <- function(x) {
  if (x > 0) {
    return(x)
  }
  x * -1
}

# Bad
find_abs <- function(x) {
  if (x > 0) return(x)
  x * -1
}
```

If your function is called primarily for its side-effects (like printing,
plotting, or saving to disk), it should return the first argument invisibly.
This makes it possible to use the function as part of a pipe. `print` methods
should usually do this, like this example from [httr](http://httr.r-lib.org/):

```R
print.url <- function(x, ...) {
  cat("Url: ", build_url(x), "\n", sep = "")
  invisible(x)
}
```

## Comments

In code, use comments to explain the "why" not the "what" or "how". Each line of a comment should begin with the comment symbol and a single space: `# `.

```R
# Good

# Objects like data frames are treated as leaves
x <- map_if(x, is_bare_list, recurse)


# Bad

# Recurse only with bare lists
x <- map_if(x, is_bare_list, recurse)
```

Comments should be in sentence case, and only end with a full stop if they contain at least two sentences:

```R
# Good

# Objects like data frames are treated as leaves
x <- map_if(x, is_bare_list, recurse)

# Do not use `is.list()`. Objects like data frames must be treated
# as leaves.
x <- map_if(x, is_bare_list, recurse)


# Bad

# objects like data frames are treated as leaves
x <- map_if(x, is_bare_list, recurse)

# Objects like data frames are treated as leaves.
x <- map_if(x, is_bare_list, recurse)
```


# Pipes

## Introduction

Use `|>` to emphasise a sequence of actions, rather than the object that the actions are being performed on.

The tidyverse has been designed to work particularly well with the pipe, but you can use it with any code, particularly in conjunction with the `_` placeholder.

```R
strings |>
  str_replace("a", "b") |>
  str_replace("x", "y")

strings |>
  gsub("a", "b", x = _) |>
  gsub("x", "y", x = _)
```

Avoid using the pipe when:

* You need to manipulate more than one object at a time. Reserve pipes for a
  sequence of steps applied to one primary object.

* There are meaningful intermediate objects that could be given
  informative names.

## Whitespace

`|>` should always have a space before it, and should usually be followed by a new line. After the first step, each line should be indented by two spaces. This structure makes it easier to add new steps (or rearrange existing steps) and harder to overlook a step.

```R
# Good
iris |>
  summarize(across(where(is.numeric), mean), .by = Species) |>
  pivot_longer(!Species, names_to = "measure", values_to = "value") |>
  arrange(value)

# Bad
iris |> summarize(across(where(is.numeric), mean), .by = Species) |>
pivot_longer(!Species, names_to = "measure", values_to = "value") |>
arrange(value)
```

## Long lines

If the arguments to a function don't all fit on one line, put each argument on
its own line and indent:

```R
# Good
iris |>
  summarise(
    Sepal.Length = mean(Sepal.Length),
    Sepal.Width = mean(Sepal.Width),
    .by = Species
  )

# Bad
iris |>
  summarise(Sepal.Length = mean(Sepal.Length), Sepal.Width = mean(Sepal.Width), .by = Species)
```

For data analysis, we recommend using the pipe whenever a function needs to span multiple lines, even if it's only a single step.

```R
# Bad
summarise(
  iris,
  Sepal.Length = mean(Sepal.Length),
  Sepal.Width = mean(Sepal.Width),
  .by = Species
)
```

## Short pipes

It's ok to write a short pipe on a single line:

```R
# Ok
iris |> subset(Species == "virginica") |> _$Sepal.Length
iris |> summarise(width = Sepal.Width, .by = Species) |> arrange(width)
```

But because short pipes often become longer pipes, we recommend that you generally stick to one function per line:

```R
# Better
iris |>
  subset(Species == "virginica") |>
  _$Sepal.Length

iris |>
  summarise(width = Sepal.Width, .by = Species) |>
  arrange(width)
```

Sometimes it's useful to include a short pipe as an argument to a function in a
longer pipe. Carefully consider whether the code is more readable with a short
inline pipe (which doesn't require a lookup elsewhere) or if it's better to move
the code outside the pipe and give it an evocative name.

```R
# Good
x |>
  semi_join(y |> filter(is_valid))

# Ok
x |>
  select(a, b, w) |>
  left_join(y |> select(a, b, v), join_by(a, b))

# Better
x_join <- x |> select(a, b, w)
y_join <- y |> select(a, b, v)
left_join(x_join, y_join, join_by(a, b))
```

## Assignment

There are three acceptable forms of assignment:

*   Variable name and assignment on separate lines:

    ```R
    iris_long <-
      iris |>
      gather(measure, value, -Species) |>
      arrange(-value)
    ```

*   Variable name and assignment on the same line:

    ```R
    iris_long <- iris |>
      gather(measure, value, -Species) |>
      arrange(-value)
    ```

*   Assignment at the end of the pipe with `->`:

    ```R
    iris |>
      gather(measure, value, -Species) |>
      arrange(-value) ->
      iris_long
    ```

I think that the third is the most natural to write, but makes reading a little
harder: when the name comes first, it can act as a heading to remind
you of the purpose of the pipe.

## magrittr

Tidyverse style guide recommends you use the base `|>` pipe instead of magrittr's `%>%`.

```R
# Good
iris |>
  summarise(width = Sepal.Width, .by = Species) |>
  arrange(width)

# Bad
iris %>%
  summarise(width = Sepal.Width, .by = Species) %>%
  arrange(width)
```

The base pipe placeholder can only be used as a named argument. This guide adds that when you need to insert the left-hand side into an arbitrary argument position, magrittr's `.` placeholder is appropriate:

This provides a clear exception to the general recommendation to prefer `|>` over `%>%`.

```R
# Error
name <- "world"

name |>
  sprintf("Hello, %s!", _)
#> Error: pipe placeholder can only be used as a named argument

# Good
name %>%
  sprintf("Hello, %s!", .)
#> [1] "Hello, world!"
```

# ggplot2


## Introduction

Styling suggestions for `+` used to separate ggplot2 layers are very similar to those for `|>` in pipelines.


## Whitespace

`+` should always have a space before it, and should be followed by a new line. This is true even if your plot has only two layers. After the first step, each line should be indented by two spaces.

If you are creating a ggplot off of a dplyr pipeline, there should only be one level of indentation.

```R
# Good
iris |>
  filter(Species == "setosa") |>
  ggplot(aes(x = Sepal.Width, y = Sepal.Length)) +
  geom_point()

# Bad
iris |>
  filter(Species == "setosa") |>
  ggplot(aes(x = Sepal.Width, y = Sepal.Length)) +
    geom_point()

# Bad
iris |>
  filter(Species == "setosa") |>
  ggplot(aes(x = Sepal.Width, y = Sepal.Length)) + geom_point()
```


## Long lines

If the arguments to a ggplot2 layer don't all fit on one line, put each argument on its own line and indent:

```R
# Good
iris |>
  ggplot(aes(x = Sepal.Width, y = Sepal.Length, color = Species)) +
  geom_point() +
  labs(
    x = "Sepal width, in cm",
    y = "Sepal length, in cm",
    title = "Sepal length vs. width of irises"
  )

# Bad
iris |>
  ggplot(aes(x = Sepal.Width, y = Sepal.Length, color = Species)) +
  geom_point() +
  labs(x = "Sepal width, in cm", y = "Sepal length, in cm", title = "Sepal length vs. width of irises")
```

ggplot2 allows you to do data manipulation, such as filtering or slicing, within the `data` argument. Avoid this, and instead do the data manipulation in a pipeline before starting plotting.

```R
# Good
iris |>
  filter(Species == "setosa") |>
  ggplot(aes(x = Sepal.Width, y = Sepal.Length)) +
  geom_point()

# Bad
ggplot(filter(iris, Species == "setosa"), aes(x = Sepal.Width, y = Sepal.Length)) +
  geom_point()
```


