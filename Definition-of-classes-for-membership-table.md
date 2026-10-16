# Rationale for the proposed class

We want to build a coherent domain-specific language for crossreferencing ecological classifications. We are creatubg the first R implementation of membership-based ecosystem crosswalks, where tables, matrices, validation, aggregation, uncertainty, all share a common data model.

Membership tables in our package are no ordinary lookup table, they include fuzzy membership values, one to many relationships, multiple interpreters with potentially different rounds of interpretation. 

A dedicated membership table class would contribute a powerful package abstraction.

`class(x) <- c("membership_tbl", class(x))`

Basic methods will allow users to interact with this data structure:

```
print.membership_tbl()
plot.membership_tbl()
summary.membership_tbl()
```

The package will become much more useful if it validates the semantics of membership values.

```
validate_membership <- function(x) {
  stopifnot(all(x$membership >= 0))
  stopifnot(all(x$membership <= 1))
}
```

We can also include other functions like:

```
filter_membership()
aggregate_membership()
expand_membership()
collapse_membership()
membership_matrix()
```

# Canonical structure

The canonical structure could include multiple columns:

```
source_id
source_name

target_id
target_name

membership

evidence
confidence
notes
```

It will look like this:

```
tibble(
  source_id   = "MVG123",
  source_name = "River Red Gum woodland",
  target_id   = "T4.3",
  target_name = "Hummock savannas",
  membership  = 0.85,
  confidence  = "low"
)
```

Additional columns to consider would be `interpreter` and the date the interpretation was `updated`.

First implementation will only include a smaller set of core columns (`source_id, target_id, membership, interpreter`) and others will be implemented later or in other functions with expanded functionality.

# Validation

Consider including a function like `check_membership(x)` with output like

```
list(
  valid = FALSE,
  errors = c(
    "membership values > 1",
    "duplicated source-target relationships"
  ),
  warnings = c(
    "source concept MVG023 has total membership 0.75"
  )
)
```

Then `validate_membership` is a wrapper:

```
validate_membership(x) {
  res <- check_membership(x)

  if (!res$valid)
    stop(...)
}
```

An additional `print.membership_check()` function could format the output for users:

```
✓ Membership values are numeric 
✓ Membership values are within [0,1] 
✓ No duplicated relationships 
⚠ 12 source concepts have incomplete membership totals 
✗ 3 source concepts have totals greater than 1
```

# Implementation Notes

## Why S3 class

We are using S3 classes, discussion on pros/cons and trade-offs for our consideration here: https://adv-r.hadley.nz/oo-tradeoffs.html

## Testing method dispatch

When testing custom methods, make sure to use a proper workflow while using devtools:

1. code the method `print.myclass <- function(x, ...){}`
2. S3 methods should be exported with `#' @export` 
3. run `document()` before `load_all()` (this is how NAMESPACE will get properly updated)
4. run `load_all()`

If you skip `document()` and only run `load_all()`, it is possible to call the function directly with `print.myclass(instance_myclass)` and get the intended result, but it will use default print when calling `print(instance_myclass)`

You can test method dispatch with `sloop::s3_dispatch(print(instance_myclass))`.

See detailed discussion here: https://stackoverflow.com/questions/63449779/rs-s3-method-dispatching-does-not-work-when-sourcing-package
