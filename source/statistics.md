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

In general we look for a new law by the following process.
First we guess it. 
Then we compute the consequences of the guess to see what would be implied if this law that we guessed is right. 
Then we compare the result of the computation to nature, with experiment or experience, compare it directly with observation, to see if it works. 
If it disagrees with experiment it is wrong. 
In that simple statement is the key to science. 
It does not make any difference how beautiful your guess is. 
It does not make any difference how smart you are, who made the guess, or what his name is — if it disagrees with experiment it is wrong. That is all there is to it.

-- Richard P. Feynman, *The Character of Physical Law* (1965).
