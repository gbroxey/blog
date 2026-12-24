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

Below, $A$ is a set of naturals, $B$ is a set of naturals described in the table, and $A \perp B$. Sometimes I'll leave the $H(B)^{-1}$ column empty, since you can just calculate it from $B$ directly, and it's only interesting to look at in specific cases. I've included a column to compare $H(B)^{-1}$ and $\max \dsup(A)$ as well, just in case you're curious. The whole point of [Conjecture 1][density1] is that I expected $\geq$ in every case, but it is not actually so simple.

Also note that $\max \dinf(A) = \max \ldinf(A) = \max \ldsup(A)$ (this will be established in the blog post I am working on currently, available [here](/blog/wip2.html) while WIP).

| $B$ | $H(B)^{-1}$ | | $\max \dsup(A)$ | $\max \dinf(A)$ | Notes |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Any $B$ | | | | $\leq H(B)^{-1}$ | See [Lemma 5][density1]. Bound is frequently loose. |
| [Direct factors][saffari] of $\NN$ | | $=$ | $H(B)^{-1}$ | $H(B)^{-1}$ | Proof by info at link + [Lemma 9][density1]. This case also includes $B$ being the set of divisors of some integer, sets of integers relatively prime to some integer, sets of all powers of some integer, etc. |
| Pairwise coprime and $H(B) = \infty$ | $0$ | $=$ | $0$ | $0$ | See [Theorem 1][density2]. Includes $B = \PP$. |
| $\lbrace 1, p^2, p^3 \rbrace$ for any $p$ | | $>$ | $\left(1 + p^{-1} + p^{-2} + p^{-3}\right)^{-1}$ | Same as $\dsup$ | [Somewhat trivial][density3]. Also notice $A \perp B$ also implies $A \perp \lbrace 1, p \rbrace$ which gives a better bound than $H(B)^{-1}$ already. | 
| $\lbrace 1, 4, 8 \rbrace$ | $\frac{8}{11} \approx 0.72$ | $>$ | $\frac{8}{15} \approx 0.53$ | Same as $\dsup$ | Above case, $p = 2$ |
| $\lbrace 1, p^3, p^4 \rbrace$ | | $>$ | $\frac{p^4(p^2-1)(p-1)}{p^7-1}$ | Same as $\dsup$ | See section just under [Lemma 18][density3] (which is also relevant). Again $A \perp B$ implies $A \perp \lbrace 1, p \rbrace$ which gives a significantly better bound than $H(B)^{-1}$.|
| $\lbrace 1, 8, 16 \rbrace$ | $\frac{16}{19} \approx 0.84$ | $>$ | $\frac{48}{127} \approx 0.38$ | Same as $\dsup$ | Above case, $p = 2$ |
| $\lbrace 1, p, p^5 \rbrace$ | | $>$ | $\frac{p^6+p^4-p^3-p+1}{p^6+p^5+p^4}$ | $\frac{p^5}{p^5+p^4+p+1}$ | Notably first simple case where $\max \dsup \neq \max \dinf$. See [Lemma 26][density3] and surrounding sections. |
| $\lbrace 1, 2, 32 \rbrace$ | $\frac{32}{49} \approx 0.653$ | $>$ | $\frac{71}{112} \approx 0.634$ | $\frac{32}{51} \approx 0.627$ | Above case, $p = 2$. The comparison of $32/49$ and $32/51$ is cute. |
| $\lbrace 1, 2, 3 \rbrace$ | $\frac{6}{11} \approx 0.55$ | $>$ | $0.5143278\ldots$ | $\frac{1}{2}$ | Constant for $\dsup$ suspected to be irrational, computed by finding all $n_k \leq 2^{28}$ with a computer (see [Lemma 21][density3]). For lower density, see [Lemma 25][density3] and TODO. | 



[density1]: /blog/2023/04/13/density-gcds.html
[density2]: /blog/2023/04/18/dilations-primes.html
[density3]: /blog/wip2.html
[saffari]: https://www.renyi.hu/~p_erdos/1979-10.pdf