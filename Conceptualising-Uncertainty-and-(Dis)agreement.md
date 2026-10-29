# Introduction

Cross-referencing can be treated as the construction of a fuzzy crossmap between `source` classifications and `target`EFGs. Each cross-reference represents a distribution of membership from a source unit across one or more target categories.

Within this framework, uncertainty arises from two fundamentally different sources. First, interpreters may disagree about how a source unit should be classified. Second, a source unit may be inherently ambiguous, requiring membership to be distributed across multiple target categories even when interpreters agree. The purpose of elicitation is therefore not to eliminate uncertainty, but to distinguish uncertainty arising from disagreement from uncertainty arising from genuine ecological ambiguity, while making the assumptions embedded in the crossmap explicit, measurable, and traceable across successive rounds.

This page outlines a conceptual framework for understanding agreement and uncertainty in fuzzy cross-references and identifies a set of measures that can be used to characterise variation among experts, identify problematic source units, and evaluate convergence during iterative elicitation.

# Agreement and Uncertainty as Properties of Cross-Maps

Agreement and uncertainty describe two complementary properties of a fuzzy crossmap.

## Agreement

Agreement concerns the similarity or variation of cross-maps among interpreters. Agreement measures quantify the extent to which experts produce similar membership allocations and address questions such as:

- Are interpreters allocating memberships similarly?
- Do particular source units generate disagreement?
- Is a specific interpreter systematically different from the group?
- Does disagreement decline during successive IDEA rounds?

Agreement is therefore a property of variation between interpreters.

## Uncertainty

Uncertainty concerns the structure of membership distributions within a cross-map. It reflects the extent to which a source unit can be confidently associated with a single target category, or whether membership must be distributed across multiple categories. Uncertainty is therefore a property of the membership distribution itself.

Uncertainty measures address questions such as:

- How concentrated or diffuse is a classification?
- Does a source unit sit near the boundary between EFG concepts?
- Is the consensus classification dominated by a single EFG or shared across several?
- Does uncertainty decline during successive IDEA rounds?

## Interpreting Agreement and Uncertainty Together

Agreement and uncertainty provide complementary information about the quality and interpretation of a cross-reference.Importantly, uncertainty does not necessarily imply disagreement. 

High uncertainty indicates that membership is distributed across multiple EFGs, suggesting that the source unit occupies a conceptual boundary between categories. Unlike disagreement, uncertainty may remain high even when agreement is strong - a source unit may exhibit high uncertainty because all interpreters agree that it spans multiple EFG concepts. Conversely, interpreters may disagree strongly while each remains individually confident in their classification.

As a result, a source unit may exhibit:

- high agreement and high uncertainty;
- low uncertainty and high disagreement;
- high levels of both;
- or low levels of both.

Distinguishing these situations is a central objective of this framework.

## Interpreting Agreement and Uncertainty Together

Agreement and uncertainty provide complementary information about the quality and interpretation of a cross-reference.

| |Low Uncertainty|High Uncertainty|
|---|---|---|
|High Agreement|Clear consensus. The source is strongly associated with a single EFG.|Shared ambiguity. Interpreters agree that the source spans multiple EFG concepts.|
|Low Agreement|Competing interpretations. Interpreters disagree despite relatively clear category definitions.|Complex case. Both disagreement and ecological ambiguity are high.|

This distinction allows disagreement among interpreters to be separated from ambiguity inherent in the classification problem itself, supporting more targeted discussion and interpretation during cross-reference elicitation.

# Formalising

## Notation


Let:

- $i=1,…,N$ denote source units;
- $c=1,…,K$ denote target EFG categories;
- $j=1,…,M$ denote interpreters.
- $r = 1,\dots,R$ denote elicitation rounds.

For source unit $i$, interpreter $j$ assigns a fuzzy membership vector during round $r$:

$$
\boldsymbol{\mu}_{i,j}^{(r)} = [\mu_{i,j,1}^{(r)},\mu_{i,j,2}^{(r)},...,\mu_{i,j,K}^{(r)}]
$$

where

$0 \le \mu_{i,j,c}^{(r)} \le 1$

and

$$\sum_{c=1}^{K}\mu_{i,j,c}^{(r)} = 1$$

Each vector therefore represents an individual cross-map between a source unit and the target EFG classification for a particular elicitation round.

As discussion and feedback occur between rounds, interpreters may revise their cross-maps. Consequently, a source unit may be associated with multiple cross-maps from the same interpreter, one for each round of elicitation.

To support analysis and visualisation, the collection of individual cross-maps from a given round may be synthesised into an aggregated cross-map:

$$
\mathbf{A}_i^{(r)} = f( \boldsymbol{\mu}_{i,1}^{(r)}, \boldsymbol{\mu}_{i,2}^{(r)}, \dots, \boldsymbol{\mu}_{i,M}^{(r)} )
$$

where $f(\cdot)$ is an aggregation function.

The framework does not prescribe a particular aggregation method. The arithmetic mean 

$$
A_{i,c}^{(r)} = \frac{1}{M} \sum_{j=1}^{M} \mu_{i,j,c}^{(r)}
$$

may be used as a convenient implementation for exploratory analyses and initial implementation, but alternative aggregation procedures may be equally appropriate depending on the elicitation methodology.

Importantly, the aggregated cross-map should not be interpreted as consensus. Rather, it provides a collective representation of expert judgements from which uncertainty can be estimated.

Within the elicitation protocol, aggregation occurs after each elicitation round and provides information that may inform subsequent discussion and revision. Agreement and uncertainty measures may therefore be calculated independently for each round and compared through time to evaluate convergence and learning during the elicitation process.

Elicitation generates a sequence of evolving cross-maps. Agreement and uncertainty are therefore defined with respect to a particular elicitation round, while convergence describes changes in these quantities between rounds.

# Operationalising Agreement and Uncertainty

Agreement and uncertainty are conceptual properties of a collection of cross-maps. They are not directly observed, but must instead be estimated using quantitative measures derived from the membership distributions produced during elicitation.

Multiple measures may be appropriate depending on the characteristics of the classification problem, the aggregation procedure, and the objectives of the elicitation exercise. The measures presented here are therefore intended as nominal implementations that provide an interpretable starting point for analysis and visualisation rather than definitive or exhaustive formulations.

The framework distinguishes between:

- *agreement measures*, which quantify variation among interpreters; and
- *uncertainty measures*, which quantify the concentration or diffuseness of membership distributions.

Agreement and uncertainty are calculated independently for each elicitation round and may subsequently be compared across rounds to evaluate convergence.

## Agreement

Agreement describes the similarity of cross-maps among interpreters.

Agreement is concerned with variation among interpreters rather than the structure of any particular classification. Consequently, agreement measures are derived directly from the set of individual cross-maps submitted during an elicitation round.

High agreement indicates that interpreters assign similar memberships across target EFGs. Low agreement indicates competing interpretations of how a source unit should be cross-referenced.

### Source-Level Disagreement

A useful measure of agreement is the average pairwise distance between interpreter cross-maps for a particular source unit.

For source unit $i$ during round $r$:

$$
D_i^{(r)} = \frac{2}{M(M-1)} \sum_{j=1}^{M-1} \sum_{k=j+1}^{M} d \left( \boldsymbol{\mu}_{i,j}^{(r)}, \boldsymbol{\mu}_{i,k}^{(r)} \right)
$$

where d(⋅)d(⋅) is a distance metric between membership vectors.

One possible implementation is the normalised Euclidean distance:

$$
d \left( \boldsymbol{\mu}_{i,j}^{(r)}, \boldsymbol{\mu}_{i,k}^{(r)} \right) = \sqrt{ \frac{1}{K} \sum_{c=1}^{K} \left( \mu_{i,j,c}^{(r)} - \mu_{i,k,c}^{(r)} \right)^2 }
$$

**Interpretation**

- $D_i(r)≈0$ indicates strong agreement.
- Larger values indicate increasing disagreement.
- Sources with large $D_i(r)$​ may benefit from discussion during subsequent elicitation rounds.


## Overall Disagreement

Agreement across an entire elicitation round may be summarised as:

$$
D_{overall}^{(r)} = \frac{1}{N} \sum_{i=1}^{N} D_i^{(r)}
$$

This measure provides an overall indication of convergence among interpreters.

## Interpreter Divergence

Agreement can also be examined at the interpreter level.

Let

$A_i(r)$

denote the aggregated cross-map for source ii.

The divergence of interpreter jj from the aggregated representation is:

$$
D_j^{(r)} = \frac{1}{N} \sum_{i=1}^{N} d \left( \boldsymbol{\mu}_{i,j}^{(r)}, \mathbf{A}_i^{(r)} \right)
$$

This measure identifies interpreters whose classifications differ substantially from the collective pattern observed during a round.


## Uncertainty

Uncertainty describes the structure of membership within an aggregated cross-map.

Unlike agreement, uncertainty is not concerned with variation among interpreters. Instead, it concerns the extent to which membership is concentrated within a single target category or distributed across multiple categories.

High uncertainty indicates that a source unit occupies a conceptual boundary between EFGs. Low uncertainty indicates a relatively unambiguous correspondence.

Importantly, uncertainty may remain high even when agreement is strong.

### Classification Entropy

A useful measure of uncertainty is Shannon entropy applied to the aggregated cross-map.

For source unit $i$ during round $r$ :

$$
E_i^{(r)} = -\frac{1}{\log_2(K)} \sum_{c=1}^{K} A_{i,c}^{(r)} \log_2 \left( A_{i,c}^{(r)} \right)
$$

where

$A_{i,c}(r)$​

is the membership assigned to category cc within the aggregated cross-map.

**Interpretation**

- $E_i(r)≈0$ indicates membership concentrated within a single EFG.
- $E_i(r)≈1$ indicates diffuse membership across multiple EFGs.
- High entropy suggests a boundary or mixed classification rather than disagreement among interpreters.

### Overall Uncertainty

Average uncertainty across an elicitation round may be expressed as:

$$
E_{overall}^{(r)} = \frac{1}{N} \sum_{i=1}^{N} E_i^{(r)}
$$

This provides a summary measure of ambiguity within the aggregated cross-reference.

## Change through rounds

### Convergence

Because agreement and uncertainty are defined for each elicitation round, changes in these quantities can be examined through time. For example:

$$\Delta D_{i}^{(r)} = D_{i}^{(r)} - D_{i}^{(r+1)}$$​

describes changes in disagreement between successive rounds, while

$$\Delta D_{overall}^{(r)} = D_{overall}^{(r)} - D_{overall}^{(r+1)}$$​

describes changes in system-wide classification uncertainty.

**Interpretation**

Positive values indicate increasing convergence or increasing concentration of memberships, respectively.

### Uncertainty

For source $i$ change in uncertainty can be formalised as:

$$
\Delta E_i^{(r)} = E_i^{(r)} - E_i^{(r+1)}
$$

while

$$
\Delta E_{overall}^{(r)} = E_{overall}^{(r)} - E_{overall}^{(r+1)}
$$

describes changes in system-wide uncertainty (measured as Entropy) across rounds.

### Stability of the aggregated cross-map


Distance between aggregated cross-maps from successive rounds:

$$
S_i^{(r)} = 1 - d \left( \mathbf{A}_i^{(r)}, \mathbf{A}_i^{(r+1)} \right)
$$

where d(⋅)d(⋅) may be any suitable distance measure between membership vectors.

# Summary of constructs and metrics

| Construct   | Metric (nominal implementation, alternatives TBD) |
| ----------- | ------------------------------------------------- |
| Agreement   | Average pairwise Euclidean distance $D_i(r)$​     |
| Uncertainty | Shannon entropy $E_i(r)$​                        |
| Convergence | $\Delta E_i(r), \Delta D_i(r)$                               |
| Stability   | ${S}_{i} (r)​$                                          |
