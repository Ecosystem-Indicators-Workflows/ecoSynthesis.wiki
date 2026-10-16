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

This could include multiple columns:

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

Additional columns to consider would be `interpreter` and the date the interpretation was `updated`
.