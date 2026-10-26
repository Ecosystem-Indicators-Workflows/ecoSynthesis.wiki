```
# ---- Step 1: set up the environment (run once) ------------------------------
# 'remotes' installs packages straight from GitHub.
# ecoSynthesis is not on CRAN, so it comes from the GitHub repo.
if (!requireNamespace("remotes", quietly = TRUE)) install.packages("remotes")
if (!requireNamespace("ecoSynthesis", quietly = TRUE)) {
  remotes::install_github("Ecosystem-Indicators-Workflows/ecoSynthesis")
}

# ---- Step 2: load packages ---------------------------------------------------
library(ecoSynthesis) # membership_tbl(), membership_target_heatmap(), data
library(ggplot2)      # ggsave() to write the plot to file

# ---- Step 3: get the data ----------------------------------------------------
# TASVEG_xref ships with the package: Tasmanian vegetation units (VEGCODE)
# crosswalked to IUCN Global Ecosystem Typology functional groups (efg)
# by 4 interpreters. One row = one source -> target membership call.
data("TASVEG_xref")
head(TASVEG_xref)

# ---- Step 4: convert to a membership_tbl -------------------------------------
# Tells the package which column plays which role. The plot functions
# only accept this class, raw data frames are rejected.
TASVEG_memb <- membership_tbl(
  TASVEG_xref,
  source_id   = "VEGCODE", # unit being classified
  target_id   = "efg",     # class it is assigned to
  membership  = "memb",    # membership value (0-1)
  interpreter = "interp"   # who made the call
)

# ---- Step 5: plot the heatmap ------------------------------------------------
# Each tile = number of source units an interpreter assigned to a target.
# Blank tile = interpreter never used that target -> check for a
# different reading of the class or a typo in the target id.
p <- membership_target_heatmap(TASVEG_memb)
p

# ---- Step 6 (optional): save -------------------------------------------------
ggsave("TASVEG_target_heatmap.png", p, width = 8, height = 7, dpi = 150)
```