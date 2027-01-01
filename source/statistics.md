---
title: Statistics
permalink: /statistics/
nav: Statistics
nav_order: 6
---

# Statistics


## Conventions

- Data $$D$$, model $$M$$ with parameters $$\theta$$.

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

## Gaussian Likelihood

$$
\begin{aligned}
\ln\mathcal{L}_\theta &= -\frac{1}{2}\chi^2+\text{const}\\
\chi^2 &\equiv \left(D-M(\theta)\right)^T \text{Cov}^{-1}\left(D-M(\theta)\right)\\
\text{Cov} &\equiv \left\langle\left(D-M(\theta)\right)\left(D-M(\theta)\right)^T\right\rangle_D
\end{aligned}
$$

- model prediction $$M(\theta)$$ and data covariance $$\text{Cov}$$, independent of $$\theta$$.
- $\chi^2$ (dimensionless) has units of $z^2$, the number of STD away

## Marginalization


## Fisher Matrix

$$
F_{ij} \equiv -\left\langle\frac{\partial^2\ln\mathcal{L}_\theta}{\partial\theta_i\partial\theta_j}\right\rangle_D
$$



## MCMC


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
