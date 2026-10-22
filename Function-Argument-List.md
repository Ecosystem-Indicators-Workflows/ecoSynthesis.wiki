## Groups of functions

- Import functions
- Data harmonisation functions 
- Process start functions
- Visualisation functions
- export and report functions
- Help and support functions
- Sample data example functions

## Function per step 

### Alignment between classifications

- [ ] Class for look up tables 
- [ ] Functions to filter not eligible units from

### Membership matrix

- [x] Class for membership tables
- [X] Check membership values
- [ ] Check valid source and target units
- [ ] Summarise membership by interpreter and round

### Per round assessment

Metrics and visualisation for one round/multiple observers

### Inter round assessment

Metrics and visualisation between rounds

### Membership aggregation

- [ ] Simple aggregation per target unit
- [ ] Best candidate (majority vote)
- [ ] Support for best candidate (max membership value)
- [ ] Agreement or disagreement between interpreters/rounds

### Spatial export / mapping

This is mostly through spatial packages such as `sf`, `terra`, or `fasterize`. We wont develop function here, but will show examples in the notebook.

## Formulas

Some notes here for formulas we can use in the function documentation

### Simple aggregation

Given a total number of $X$ interpreters and $J$ target units, for any target unit $k$ such as $k \in 1...J$, a simple measure of support for $k$ is the proportion between the sum of membership values ($m$) across interpreters and the sum of membership values across interpreters and targets:

$$
p_k = \sum_{x}^{X} m_{kx} / \sum_{j}^{J} \sum_{x}^{X} m_{jx}
$$