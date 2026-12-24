---
layout: page
title: Open Problems / Problem 1 Data
permalink: /problems/density-results/
date: 2026-12-23
classes: wide
---

This is a table of data related to my density problem [(see Problem 1)](/blog/problems/).$\newcommand{\NN}{\mathbb N}
\newcommand{\PP}{\mathbb P}
\newcommand{\dnat}{\mathrm d}
\newcommand{\dsup}{\overline{\mathrm d}}
\newcommand{\dinf}{\underline{\mathrm d}}
\newcommand{\proofqed}{\quad\quad\quad\square}
\newcommand{\ldnat}{\mathrm \delta}
\newcommand{\ldsup}{\overline{\mathrm \delta}}
\newcommand{\ldinf}{\underline{\mathrm \delta}}$

---

Below, $A$ is a set of naturals, $B$ is a set of naturals described in the table, and $A \perp B$.  

Also note that $\max \dinf(A) = \max \ldinf(A) = \max \ldsup(A)$ (this will be established in the blog post I am working on currently, available [here](/blog/wip2.html) while WIP).

| $B$ | $H(B)^{-1}$ | $\max \dsup(A)$ | $\max \dinf(A)$ | Notes |
| :---: | :---: | :---: | :---: | :---: |
| Any $B$ | | | $\leq H(B)^{-1}$ | See [Lemma 5][density1]. Bound is frequently loose. |
| [Direct factors][saffari] of $\NN$ | | $H(B)^{-1}$ | $H(B)^{-1}$ | Proof by info at link + [Lemma 9][density1]. This case also includes $B$ being the set of divisors of some integer, sets of integers relatively prime to some integer, sets of all powers of some integer, etc. |
| Pairwise coprime and $H(B) = \infty$ | $0$ | $0$ | $0$ | See [Theorem 1][density2]. Includes $B = \PP$. |
| $\lbrace 1, p^2, p^3 \rbrace$ for any $p$ | $\left(1 + p^{-2} + p^{-3}\right)^{-1}$ | $\left(1 + p^{-1} + p^{-2} + p^{-3}\right)^{-1}$ | Same as $\dsup$ | Somewhat trivial. Also notice $A \perp B$ also implies $A \perp \lbrace 1, p \rbrace$ which gives a better bound than $H(B)^{-1}$ already. | 


[density1]: /blog/2023/04/13/density-gcds.html
[density2]: /blog/2023/04/18/dilations-primes.html
[density3]: /blog/wip2.html
[saffari]: https://www.renyi.hu/~p_erdos/1979-10.pdf