---
layout: page
title: Open Problems / Problem 1 Data
permalink: /problems/density-results/
date: 2026-12-23
---

This is a table of data related to my density problem [(see Problem 1)](/blog/problems/). 

I will update it as I figure stuff out.$\newcommand{\NN}{\mathbb N}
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

Also note that $\max \dinf(A) = \max \ldinf(A) = \max \ldsup(A)$ (see [Lemma 25][density3]).

| $B$ | $H(B)^{-1}$ | | $\max \dsup(A)$ | $\max \dinf(A)$ | Notes |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Any $B$ | | | | $\leq H(B)^{-1}$ | See [Lemma 5][density1]. Bound is frequently loose. |
| [Direct factors][saffari] of $\NN$ | | $=$ | $H(B)^{-1}$ | $H(B)^{-1}$ | Proof by info at link + [Lemma 9][density1]. This case also includes $B$ being the set of divisors of some integer, sets of integers relatively prime to some integer, sets of all powers of some integer, etc. |
| Pairwise coprime and $H(B) = \infty$ | $\displaystyle 0$ | $=$ | $\displaystyle 0$ | $\displaystyle 0$ | See [Theorem 1][density2]. Includes $B = \PP$. |
| $\displaystyle \lbrace 1, p^2, p^3 \rbrace$ for any $p$ | | $>$ | $\left(1 + p^{-1} + p^{-2} + p^{-3}\right)^{-1}$ | Same as $\dsup$ | [Somewhat trivial][density3]. Also notice $A \perp B$ also implies $A \perp \lbrace 1, p \rbrace$ which gives a better bound than $H(B)^{-1}$ already. | 
| $\displaystyle \lbrace 1, 4, 8 \rbrace$ | $\displaystyle \frac{8}{11} \approx 0.72$ | $>$ | $\displaystyle \frac{8}{15} \approx 0.53$ | Same as $\dsup$ | Above case, $p = 2$ |
| $\displaystyle \lbrace 1, p^3, p^4 \rbrace$ | | $>$ | $\displaystyle \frac{p^4(p^2-1)(p-1)}{p^7-1}$ | Same as $\dsup$ | See section just under [Lemma 18][density3] (which is also relevant). Again $A \perp B$ implies $A \perp \lbrace 1, p \rbrace$ which gives a significantly better bound than $H(B)^{-1}$.|
| $\displaystyle \lbrace 1, 8, 16 \rbrace$ | $\displaystyle \frac{16}{19} \approx 0.84$ | $>$ | $\displaystyle \frac{48}{127} \approx 0.38$ | Same as $\dsup$ | Above case, $p = 2$ |
| $\displaystyle \lbrace 1, p, p^5 \rbrace$ | | $>$ | $\displaystyle \frac{p^6+p^4-p^3-p+1}{p^6+p^5+p^4}$ | $\displaystyle \frac{p^5}{p^5+p^4+p+1}$ | Notably first simple case where $\max \dsup \neq \max \dinf$. See [Lemma 26][density3] and surrounding sections. |
| $\displaystyle \lbrace 1, 2, 32 \rbrace$ | $\displaystyle \frac{32}{49} \approx 0.653$ | $>$ | $\displaystyle \frac{71}{112} \approx 0.634$ | $\displaystyle \frac{32}{51} \approx 0.627$ | Above case, $p = 2$. The comparison of $32/49$ and $32/51$ is cute. |
| $\displaystyle \lbrace 1, 2, 3 \rbrace$ | $\displaystyle \frac{6}{11} \approx 0.55$ | $>$ | $0.5143278\ldots$ | $\displaystyle \frac{1}{2}$ | Constant for $\dsup$ suspected to be irrational, computed by finding all $n_k \leq 2^{28}$ with a computer (see [Lemma 21][density3]). For lower density, see [Lemma 25][density3] and TODO. | 
| $\displaystyle \lbrace 1, 3, 4, 12, 18 \rbrace$ | $\displaystyle \frac{18}{31} \approx 0.5806$ | $<$ | $\displaystyle 0.581\ldots$ | | Found by a bad computer program. Haven't written about this one yet. First counterexample to Conjecture 1. |

Here is another table, this time with statistics on $A \times B$ which can also be interesting.

| $B$ | $\max \dsup(A \times B)$ | $\max \dinf(A \times B)$ | Notes |
| :---: | :---: | :---: | :---: |
| [Direct factors][saffari] of $\NN$ | $1$ | $1$ | $A \times B = \NN$ by definition... |
| $\displaystyle \lbrace 1, p^2, p^3 \rbrace$ for any $p$ | $\displaystyle 1 - \frac{p^2}{p^3+p^2+p+1}$ | Same as $\dsup$ | [Somewhat trivial][density3].| 
| $\displaystyle \lbrace 1, 4, 8 \rbrace$ | $\displaystyle \frac{11}{15} \approx 0.73$ | Same as $\dsup$ | Above case, $p = 2$ |
| $\displaystyle \lbrace 1, p^3, p^4 \rbrace$ | $\displaystyle \frac{(p^4+p+1)(p^2-1)(p-1)}{p^7-1}$ | Same as $\dsup$ | This one and the ones above are optimized by the same $A$ which maximizes $\dsup(A)$ and $\dinf(A)$. |
| $\displaystyle \lbrace 1, 8, 16 \rbrace$ | $\displaystyle \frac{57}{127} \approx 0.45$ | Same as $\dsup$ | Above case, $p = 2$ |
| $\lbrace 1, p, p^5 \rbrace$ | $\displaystyle 1 - p^{-4} + p^{-5}$ | $\displaystyle 1 - \frac{p}{p^5+p^4+p+1}$ | See the section after [Theorem 2][density3]. |
| $\lbrace 1, 2, 32 \rbrace$ | $\displaystyle \frac{31}{32} \approx 0.968$ | $\displaystyle \frac{49}{51} \approx 0.961$ | Above case, $p = 2$ |
| $\lbrace 1, 2, 3 \rbrace$ | $\approx 0.922$ | $\displaystyle \frac{11}{12} \approx 0.917$ | The value $\dsup(A \times B)$ here is my favorite constant. It is a rational number with a huge denominator. Try and work it out yourself :) |

I'll plug in the rest once I've calculated the numbers.

<!-- 
| $\lbrace 1, 2, 32 \rbrace$ | $\frac{32}{49} \approx 0.653$ | $>$ | $\frac{71}{112} \approx 0.634$ | $\frac{32}{51} \approx 0.627$ | Above case, $p = 2$. The comparison of $32/49$ and $32/51$ is cute. |
| $\lbrace 1, 2, 3 \rbrace$ | $\frac{6}{11} \approx 0.55$ | $>$ | $0.5143278\ldots$ | $\frac{1}{2}$ | Constant for $\dsup$ suspected to be irrational, computed by finding all $n_k \leq 2^{28}$ with a computer (see [Lemma 21][density3]). For lower density, see [Lemma 25][density3] and TODO. | 
| $\lbrace 1, 3, 4, 12, 18 \rbrace$ | $\frac{18}{31} \approx 0.5806$ | $<$ | $0.581\ldots$ | | Found by a bad computer program. Haven't written about this one yet. First counterexample to Conjecture 1. | -->



[density1]: /blog/2023/04/13/density-gcds.html
[density2]: /blog/2023/04/18/dilations-primes.html
[density3]: /blog/wip2.html
[saffari]: https://www.renyi.hu/~p_erdos/1979-10.pdf