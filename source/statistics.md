---
title: Statistics
permalink: /statistics/
nav: Statistics
nav_order: 6
---

# Statistics


## Bayesian Statistics

Knowledge = update(prior, data)


$$
P(\theta | D) = \frac{P(D | \theta) \pi(\theta)}{P(D)}
$$

Likelihood
$$
\mathcal{L}_\theta = p(D | \theta, M)
$$

Bayesian Evidence
$$
P( D | M) = \int{}{} p(D | \theta, M) \pi(\theta) d\theta
$$

Bayes factor
$$
B_{01} = \frac{P(D|M_0)}{P(D|M_1)}
$$

<details markdown="1">
<summary>References</summary>

- Liddle, A. R. (2009). Statistical methods for cosmological parameter selection and estimation. Ann. Rev. Nucl. Part. Sci. 59, 95-114. [arXiv:0903.4210](https://arxiv.org/abs/0903.4210)

</details>

--- 

*“If it disagrees with experiment it is wrong.”*

-- Richard P. Feynman, *The Character of Physical Law* (1965).
