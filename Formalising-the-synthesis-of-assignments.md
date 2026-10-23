We include here some notes for formulas we can use in the step of synthesis:

- Aggregation of membership values per target
- Best estimate / modal class
- Uncertainty in membership values
- Disagreement between interpreters

## Aggregation Formulas

### Simple aggregation

Given a total number of $X$ interpreters and $J$ target units, for any target unit $k$ such as $k \in 1...J$, a simple measure of support for $k$ is the proportion between the sum of membership values ($m$) across interpreters and the sum of membership values across interpreters and targets:

$$
p_k = \sum_{x}^{X} m_{kx} / \sum_{j}^{J} \sum_{x}^{X} m_{jx}
$$