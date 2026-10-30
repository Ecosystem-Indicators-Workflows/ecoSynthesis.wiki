This wiki explains procedures and suggested guidelines for collaborating on and contributing to the `ecoSynthesis` package.

For now we differentiate between *collaborating* (active development and review from core team members) and *contribution* (contributions from non-core EIW project members or partner institutions, or from the EIW community). This is because each type of contribution requires different procedures to be followed when making contributions to this package.

# Setting up for working on `ecoSynthesis`

- Install `usethis::` and follow setup instructions at https://usethis.r-lib.org/articles/usethis-setup.html, you will likely have some of these things set up already as existing developers / coders, while some aspects are not necessary. A core 


# Convention after every edits/updates to check changes do not break.

`````
# Pre-commit routine: any change inside the package

Swap the placeholders: `<file>`, `<branch>`, `<pkg>`, `<message>`.

## 1. Terminal: check the branch
```bash
git status -sb
```
First line should read `## <branch>...origin/<branch>`, not master.

## 2. Terminal: get up to date
```bash
git pull --ff-only
```
Or in R: `usethis::pr_pull()` (same job, use only one)

## 3. Terminal: format
```bash
air format R/<file>.R
```
Or the whole package: `air format .`

## 4. Terminal: confirm formatting is clean (should print nothing)
```bash
air format --check .
```

## 5. R console: document, test, check
```r
devtools::document()
devtools::test()
devtools::check()
```
Aim for 0 errors | 0 warnings | 0 notes.

## 6. R console: only when you start using a new package via `pkg::fun()`
```r
usethis::use_package("<pkg>")
devtools::check()
```

## 7. Terminal: commit and push
```bash
git add -A R tests DESCRIPTION NAMESPACE man
```
```bash
git commit -m "<message>"
```
```bash
git push origin "<branch>"
```

## Extra steps by type of work

### New function
```r
usethis::use_r("<name>")
usethis::use_test("<name>")
```
Add a bullet to `NEWS.md`.

### New issue: fresh branch from master
```bash
git fetch origin
```
```bash
git switch --no-track -c "<branch>" origin/master
```
First push:
```bash
git push -u origin "<branch>"
```

## Notes
- If `check()` reports any error, warning or note, stop and fix it before committing.
- Quote branch names that contain `#`, because zsh treats `#` specially.
- Never commit or push on master; open a pull request instead.
`````