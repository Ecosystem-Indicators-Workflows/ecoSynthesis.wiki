# Measuring disagreement in membership functions among raters

To identify disagreement among interpreters during a fuzzy membership evaluation, we need measures that highlight different _types_ of disagreement. When there are multiple raters, we have three distinct lenses to examine agreement from:
- overall distance (how far apart are they?), 
- directional bias (is one rater consistently harsher than another? Is there a systemic misunderstanding?), 
- and conflict/entropy (how split or chaotic is the distribution of opinions? where is the group most divided?).

# Formalising the classification problem

Treat each item's (source) classification as a membership vector, or fuzzy partition.

Let:

- i be the *Item subscript* ($i = 1, 2, \dots, N$).
- c be the *Category subscript* ($c = 1, 2, \dots, K$).
- j and k represent *Assessor subscripts* ($j, k = 1, 2, \dots, M$). (https://www.researchgate.net/publication/369449615_Measuring_agreement_among_several_raters_classifying_subjects_into_one-or-more_hierarchical_nominal_categories_A_generalisation_of_Fleiss'_kappa)

For a single item $i$, an assessor $j$ assigns a full vector of scores across all categories:  

$$
\mathbf{\mu }_{i,j}=\left[\mu _{i,j,1},\,\mu _{i,j,2},\,\dots ,\,\mu _{i,j,K}\right]
$$

Where the sum of these values across all categories for that item is typically constrained to 1, representing a fuzzy partition of that item.

## Disagreement _Among Items_

Goal is to find which specific items are generating the most chaotic distribution of classification profiles among assessors.

### 1. Total Item Disagreement Vector Distance ($D_{i}$) #10 

To find out how much assessors disagree on the classification of a specific item $i$, you calculate the average distance between every pair of assessors' assignment vectors _for that item alone_.

Using the **Normalized Euclidean Distance** across the category ($c$):

$D_{i}=\frac{2}{M(M-1)}\sum _{j=1}^{M-1}\sum _{k=j+1}^{M}\sqrt{\frac{1}{K}\sum _{c=1}^{K}\left(\mu _{i,j,c}-\mu _{i,k,c}\right)^{2}}$

*Explanation*: 
You are fixing item $i$, computing the squared difference in scores between assessor $j$ and assessor $k$ for category $c$, summing across all categories ($c$), and averaging this across all unique pairs of assessors ($j, k$).

*Interpretation*: 
A high $D_{i}$ identifies an item that has high *allocation disagreement*. Assessors are placing this item into completely different categories.

- https://www.mdpi.com/1424-8220/22/12/4506
- https://www.researchgate.net/publication/236981060_Inter-Coder_Reliability_Assessment_with_Fuzzy_Kappa_Climate_Change_Discourse_Travel_Reviews_and_Visual_Images_Applications

### 2. Item-Specific Classification Entropy ($E_{i}$) #11 

Sometimes assessors don't wildly conflict, but they are all entirely uncertain about where an item belongs (e.g., every assessor gives an item a $0.33, 0.33, 0.33$ split across three categories). You find this by calculating the entropy of the _average group classification_ ($\bar{\mu }_{i,c}$) for item \(i\):

$$
E_{i}=-\frac{1}{\log _{2}(K)}\sum _{c=1}^{K}\bar{\mu}_{i,c}\log _{2}(\bar{\mu}_{i,c})\quad \text{where} \quad \bar{\mu}_{i,c}=\frac{1}{M}\sum _{j=1}^{M}\mu _{i,j,c}
$$

*Application & Interpretation:* 
Sorting items by $E_{i}$ identifies items that naturally sit on the complex boundaries of multiple classification categories, regardless of rater consensus. 

- https://www.datanovia.com/learn/machine-learning/clustering/fuzzy-clustering 
- https://hal.science/hal-00734389/document

## Overall agreement across items or assessors


### 3. Overall Systemic Agreement #12 

Now we aggregate over items and assessors

We can calculate single baseline representation uncertainty across entire classification process by averaging the individual item diagreements $D_i$ across entire universe of items ($N$)

$$
D_{\text{overall}}=\frac{1}{N}\sum_{i=1}^{N}D_{i}
$$

*Application & Interpretation:* 

If Round 1 $D_{\text{overall}}$ is high, across the board items are poorly classified. 
Round 2 discussion should see this metric reduce closer to 0.

### 4. Assessor-Specific Disagreement (Across all Items) #13

If you want to know which _assessor_ is misaligned with the rest of the group regarding how items are classified, you isolate a single assessor $j$ and measure their average distance to the group centroid across all items and categories:

$$
D_{\text{assessor}(j)}=\frac{1}{N}\sum _{i=1}^{N}\sqrt{\frac{1}{K}\sum _{c=1}^{K}\left(\mu _{i,j,c}-\bar{\mu}_{i,c}\right)^{2}}
$$

*Interpretation:* 
If one assessor has a massive $D_{\text{assessor}}$ value compared to the others, that individual is classifying items differently than the rest of the group systemically.

