# Select, Do Not Vote: Optimal List PAC Learning and Exact Transduction

How many labeled examples are needed for multiclass prediction when the learner may make several guesses per input?

[Full text](https://andotheror.github.io/p/select-do-not-vote-optimal-list-pac-learning-and-exact-transduction.pdf) | [Paper page](https://andotheror.github.io/p/select-do-not-vote-optimal-list-pac-learning-and-exact-transduction.html) | [DOI](https://doi.org/10.5281/zenodo.22061106)

## Abstract

List learning permits a classifier to return $\ell$ labels and counts a prediction as correct when the target appears anywhere in the list. Its realizable sample complexity is characterized qualitatively by the $\ell$-DS dimension $d$, but every known quantitative bound carries list-size dependence beyond $d$. We remove it. For every class of finite $\ell$-DS dimension $d$, a randomized learner uses 

$$O\\!\left(\frac{d+\log(1/\delta)}{\varepsilon}\right)$$

 samples. The algorithm does not aggregate lists. It samples a logarithmic number of prefix one-inclusion predictors and uses a fresh validation block to select one. This turns a high-probability average-risk inequality into a single list predictor without the $\ell+1$ loss of Top-$\ell$ voting. The rate is minimax sharp, uniformly in $\ell$. The lower bound uses functions with at most $d$ nondefault coordinates over $2\ell+1$ labels. We also solve fixed-design list transduction exactly. If $\mu_\ell$ is maximum excess hyperedge density, optimal randomized risk is $\mu_\ell/m$, while optimal deterministic risk is $\lceil\mu_\ell\rceil/m$. A one-coordinate class separates them by the sharp factor $\ell+1$. This is the list-valued extension of the Hall-complexity characterization for ordinary multiclass transduction. The same excess calculation strengthens the known i.i.d. transductive lower bound by $\ell+1$. List length can still reduce $d$, sometimes dramatically, but it creates no additional polynomial price once $d$ is fixed.

## Contributions

- A factor-free realizable upper bound $O((d+\log(1/\delta))/\varepsilon)$ for every class with $\ell$-DS dimension $d$.
- A matching minimax lower bound over a label alphabet of size $2\ell+1$, including the confidence term with no dependence on $\ell$.
- Exact fixed-design values: $\mu_\ell/m$ for randomized learners and $\lceil\mu_\ell\rceil/m$ for deterministic learners, with a sharp factor-$\ell+1$ separation.
- A factor-$\ell+1$ strengthening of the prior i.i.d. lower bound and, through a finite-seed cover argument, removal of $\ell$ from the fast $d/\varepsilon$ term in agnostic list learning up to logarithmic factors.

## Keywords

list learning, PAC learning, DS dimension, sample complexity, one-inclusion graph, transduction, list size, minimax rates

## Files

- `main_old_2026-08-11.pdf`, the paper as first published, with its OpenTimestamps proof `main_old_2026-08-11.pdf.ots`.
- `main.pdf`, the current version.
- source: `iclr2027_conference.bst`, `iclr2027_conference.sty`, `main.tex`, `references.bib`.
