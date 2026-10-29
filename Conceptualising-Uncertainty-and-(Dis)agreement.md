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

For source unit $i$ , interpreter $j$ assigns a fuzzy membership vector during round $r$ :

$$
\boldsymbol{\mu}_{i,j}^{(r)} = [\mu_{i,j,1}^{\(r\)},\mu_{i,j,2}^{\(r\)},...,\mu_{i,j,K}^{\(r\)}]
$$

where

$0≤μ_{i,j,c}≤1$

and

$$\sum_{c=1}^{K}\mu_{i,j,c}^{(r)} = 1.$$

Each vector therefore represents an individual cross-map between a source unit and the target EFG classification for a particular elicitation round.

As discussion and feedback occur between rounds, interpreters may revise their cross-maps. Consequently, a source unit may be associated with multiple cross-maps from the same interpreter, one for each round of elicitation.

To support analysis and visualisation, the collection of individual cross-maps from a given round may be synthesised into an aggregated cross-map:

$$
\boldsymbol{A}_{i}^{\left(r\right)} =   f\(
  \boldsymbol{\mu}_{i,1}^{\(r\)},
  \boldsymbol{\mu}_{i,2}^{\(r\)},
  \dots,
  \boldsymbol{\mu}_{i,M}^{\(r\)}
  \)
$$

where $f\(\cdot\)$ is an aggregation function.

The framework does not prescribe a particular aggregation method. The arithmetic mean may be used as a convenient implementation for exploratory analyses and initial implementation, but alternative aggregation procedures may be equally appropriate depending on the elicitation methodology.

Importantly, the aggregated cross-map should not be interpreted as consensus. Rather, it provides a collective representation of expert judgements from which uncertainty can be estimated.

Within the elicitation protocol, aggregation occurs after each elicitation round and provides information that may inform subsequent discussion and revision. Agreement and uncertainty measures may therefore be calculated independently for each round and compared through time to evaluate convergence and learning during the elicitation process.

Elicitation generates a sequence of evolving cross-maps. Agreement and uncertainty are therefore defined with respect to a particular elicitation round, while convergence describes changes in these quantities between rounds.