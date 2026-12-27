---
title: "Nearly Disjoint Dilations: Some Finite Cases, and Counterexamples"
---

> **Abstract.** Returning to density, we examine our main conjecture in the finite case.  
> We will be drawing lots of colorful squares to exhibit some interesting methods for analyzing specific finite cases, which will lead to a counterexample of the conjectured inequality.

---

$\newcommand{\NN}{\mathbb N}
\newcommand{\PP}{\mathbb P}
\newcommand{\dnat}{\mathrm d}
\newcommand{\dsup}{\overline{\mathrm d}}
\newcommand{\dinf}{\underline{\mathrm d}}
\newcommand{\proofqed}{\quad\quad\quad\square}$

**This post is a work in progress, if you got here via a footnote or something feel free to read it. It's going to be done soon now that I streamlined my diagram process.**

This is the third post in a series on density, which is the least popular subject on my blog but perhaps my favorite one to talk about - very unfortunate for everybody. Make sure to read [Density and GCDs][density1] and [Nearly Disjoint Dilations: Primes][density2] first!

Here is the conjecture we continue to contemplate:

> **Conjecture 1.** Suppose $A \perp B$. Then $\dsup(A) \leq H(B)^{-1}$.  
> When $H(B) = \infty$, the conclusion is $\dsup(A) = 0$.

At this point I'll assume you're familiar with my choice of notation.  
If you're not, then read the previous two posts.

Let's start by tallying up our current score against it:

> Using [Lemma 9][density1] we have a proof if $B$ is the finite set of all divisors of some integer.  
> In general, if $B$ is finite and we have a set $U$ such that $U \times B = \NN$ and $\dsup(U) \leq H(B)^{-1}$, then the lemma proves this case. This is the "trivial" finite case.
> 
> By a limiting argument, we can use the trivial finite cases to prove some divergent infinite cases like $B = \NN$ or $B = \lbrace 2k+1 \mid k \geq 0 \rbrace$ for example, as in [the gcd problem][density1].
> 
> With complicated probabilistic arguments, one can use a variant of Lemma 9 to prove the divergent coprime case, when $H(B)$ diverges and the elements of $B$ are relatively prime. This is the topic of the [second density post][density2], see the proof of Theorem 1. This includes $B = \PP$.
> 
> That last bit has some strange consequences - including for example that if $\dsup(A) > 0$, then we may find arbitrarily large primes $p, q$ such that $p < q < 1.001p$ and $\dsup(pA \cap qA) > 0$.

This is roughly where we left off.  
Our goal for today is to examine the general finite case and prove as much as we can.  
This is going to be an interesting and maybe complicated journey.

---

## Finite $B$ For Infants

Let's talk about the "trivial" case.  
Given a finite $B$, when can we find $U \times B = \NN$ with $\dsup(U) \leq H(B)^{-1}$?  
This seems hard. We know we can do it when $B$ is the set of all divisors of an integer.  
Can we do any others this way? Sure!

The easiest one I can think of is $B = \lbrace 1, 4 \rbrace$, for which we can pick

$$U = \lbrace 1, 2 \rbrace \times \lbrace 16^i \mid i \geq 0 \rbrace \times \lbrace 2i+1 \mid i \geq 0 \rbrace$$

The last term of the product has density $\frac{1}{2}$, then [Lemma 7][density1] twice gives

$$\dnat(U) = \left(1+\frac{1}{2}\right) \cdot \left(\sum_{i \geq 0} \frac{1}{16^i}\right) \cdot \frac{1}{2} = \frac{4}{5} = \left(1 + \frac{1}{4}\right)^{-1}$$

If you are uneasy about this, try verifying the details of Lemma 7 yourself, specifically make sure you understand why $\lbrace 2i+1 \mid i \geq 0\rbrace \perp \lbrace 16^i \mid i \geq 0\rbrace$ for example. Basically this is just a matter of being familiar with what my $\perp$ notation means.

Anyways, the most important reason why this one worked is that we can factorize $\NN = U \times B$ where each $n$ has a unique representation as $u \cdot b$ where $u \in U, b \in B$. The literature calls these "direct factors" of $\NN$, and it is proved in the paper [here][saffari] by Erdős, Saffari, and Vaughan that $\dnat(U)$ exists and equals $H(B)^{-1}$.

So if $B$ is a finite member of a direct factor pair, then our conjecture holds.

What if $B$ is less nice?

---

## "One-Dimensional" Case

Let's pick an integer $p > 1$ not necessarily prime, and consider $B \subseteq \lbrace 1, p, p^2, \ldots \rbrace$.

First, if $B$ is something like $\lbrace 1, p, p^2, p^3, p^4 \rbrace$, or some other complete prefix, then we can write $B$ as a member of a direct factor pair relatively simply as follows:

Let $U_0$ be the set of all proper divisors of $p$, and let $U_1$ be the set $\lbrace p^{5i} \mid i \geq 0\rbrace$.  
Also let $U_2$ be the set of all integers relatively prime to $p$.  
We can set $U = U_0 \times U_1 \times U_2$ and then $U \times B$ is a direct factor pair!

Okay, but what about something like

### $B = \lbrace 1, p^2, p^3 \rbrace$

where it's not part of a direct factor pair?

For this case and any other $B \subseteq \lbrace 1, p, p^2, \ldots \rbrace$, we start by decomposing $\NN$ as a product of three sets:
- The set of proper divisors of $p$
- The set of integers relatively prime to $p$
- The set of powers of $p$

We can factor the powers of $p$ out of $\NN$ and the result is the product of the first two sets, all integers not divisible by $p$. The set of integers whose prime factors all belong to $p$ is the product of the first and third set. 

Here is the big idea:

> **Lemma 16.** Assume $A \perp B$ where $B$ is a finite subset of $\lbrace 1, p, p^2, \ldots \rbrace$.  
> In this case, since $B$ is finite, assume that each $b_1 A \cap b_2 A$ is empty (see [Lemma 13][density2]).  
> For each $v$ not divisible by $p$, we examine the slice $A_v := A \cap \lbrace v p^i \mid i \geq 0 \rbrace$.  
> Then the condition on $A$ is equivalent to that $b_1 A_v \cap b_2 A_v$ is empty for all $v$ and all $b_1 \neq b_2 \in B$.  
> It's important as well that each $v$ we can pick gives us a different slice of $A$, and that each slice we get is just some subset of an infinite geometric series. All of the slices have zero density.

The behavior of $A_v$ is essentially independent of $v$, but when we try to maximize a prefix of $A$, the relative size of $v$ will play a part in determining how that slice of the prefix is filled. The nature of one specific (infinite) slice $A_v$ doesn't have much bearing on the density of the set $A$, but we can study how those slices look in general and get quite a bit of good information.

Since we are now examining parts of $A$ which are subsets of certain geometric series, we will visualize this as a sequence of squares as in the following diagram.

![onedim-2](./images/wip2/onedim-1.svg){:.img.centered}

$$A \perp \lbrace 1, p^2, p^3 \rbrace$$

$$A_v = A \cap v V_\text{pow} = \lbrace v, v \cdot p^5, v \cdot p^9, \ldots\rbrace$$

$$A_v \cap p^2 A_v = A_v \cap p^3 A_v = p^2 A_v \cap p^3 A_v = \emptyset$$

We see we're slotting together these shapes with no overlap.  
You should notice that in the shown configuration there is unnecessary empty space at $v \cdot p^4$, so we are able to slide everything afterwards towards the left one square and achieve a "better" packing.

You should also notice that the empty square inside the blob will never be filled! In fact,

> **Lemma 17.** If $A \perp \lbrace 1, p^2, p^3 \rbrace$, then $A \perp \lbrace 1, p, p^2, p^3 \rbrace$ so 
> 
$$\dsup(A) \leq H(\lbrace 1, p, p^2, p^3 \rbrace)^{-1} < H(\lbrace 1, p^2, p^3 \rbrace)^{-1}$$

_Proof._ The intersection $A \cap pA = \frac{1}{p^2} \left(p^2A \cap p^3A\right)$ has density zero.  
We have already proved the conjectured bound for the set $\lbrace 1, p, p^2, p^3 \rbrace$ and so we are done. $\proofqed$

So maybe this is not quite the most interesting case ever but we'll pretend otherwise because I can only draw so many squares without going insane.

Instead of that observation, it is slightly more interesting to consider the whole idea of reducing wasted space by sliding the shapes downwards. First we have to actually relate this to density.

> **Lemma 18 (Improvement).** Suppose $A_0$ is a set of natural numbers, and for each $n \geq 1$ the set $A_n$ is identical to $A_{n-1}$ except for making one element smaller (that means removing an element and adding some smaller natural number which was not already in $A_{n-1}$).
> If this sequence is finite then obviously $A_0$ and $A_n$ differ by at most $n$ elements, so they have the same upper and lower density. But, if the sequence is infinite, then we can define $A_\infty$ pretty easily, since each prefix $A_n \cap [k]$ can only change a finite number of times. Just say $k \in A_\infty$ iff $k$ is a member of all but finitely many of the $A_n$.  
> In this case, $\dsup(A_0) \leq \dsup(A_\infty)$ and $\dinf(A_0) \leq \dinf(A_\infty)$.  
> Also, if $A_n \perp B$ for all $n$, then $A_\infty \perp B$ as well.  
> It is useful to note that in all of the cases with finite $B$, we assume disjoint $B$-dilations, and we will aim to preserve this for all $A_n$, and if we succeed, we would have $\dsup(A_0 \times B) \leq \dsup(A_\infty \times B)$ and $\dinf(A_0 \times B) \leq \dinf(A_\infty \times B)$.

_Proof._ It is always true that $\lvert A_0 \cap [k] \rvert \leq \lvert A_\infty \cap [k] \rvert$.  
Divide by $k$ and do lim sup or inf to get the inequalities.  
$A_\infty \perp B$ is true because if $b_1 A_\infty \cap b_2 A_\infty$ were nonempty, then the same would be true of $A_n$ where $n$ is taken large enough so that a long enough prefix of $A_n$ matches $A_\infty$.  

As for the last bit, $A_\infty$ has disjoint $B$-dilations (same reason as previous sentence) and so $\lvert (A_0 \times B) \cap [k] \rvert \leq \lvert (A_\infty \times B) \cap [k] \rvert$, and again just divide by $k$ and do lim sup or inf. $\proofqed$

This gives us a pretty natural and intuitive result, which is that if we are intending for some set $A \perp B$ to maximize (natural, upper, lower) density, then we should not waste any space. If you can replace some integer in $A$ with some smaller integer, you should, and you can do this infinitely many times until you've obtained a new set $A$ for which doing so is no longer possible, and the density can only have increased. Neat.

We're now able to deal with slightly grosser looking one-dimensional sets like 

### $B = \lbrace 1, p^3, p^4 \rbrace$

Notice that $B$ can actually slot into itself this time:

![onedim-2](./images/wip2/onedim-2.svg){:.img.centered}

But thankfully we can make sense of it, and the packing you think is optimal is indeed the best.  
Consider these strategies to improve the slice $A_v$:
- If $v p^0$ is not in $A_v$, just slide the entire slice down (divide it by a suitable power of $p$) until it is
- If $v p^i$ is in $A_v$, and $v p^{i+1}$ and $v p^{i+2}$ aren't in $A_v \times B$, then replace the next smallest member of $A_v$ with $v p^{i+2}$
- If $v p^i$ and $v p^{i+2}$ are in $A_v$, and $v p^{i+7}$ is not in $A_v \times B$, then slide the rest of the slice down so that it is: replace all of the members $v p^j$ with $j > i+7$ with $v p^{j-k}$ where $k$ is the smallest positive integer such that $v p^{i+7}$ shows up.

First, we need to be convinced that these actions will always preserve $A \perp B$. The first one is pretty clear, but the other two are more obvious with these diagrams (I have labeled them with $p^i$ instead of $v \cdot p^i$ because the text was getting a bit too small, but you get the idea):

![improvement-034](./images/wip2/improvement-034.svg){:.img.centered}

Now, so long as I say the magic words "perform the first legal improvement from the list", we obtain a set $A_{\infty}$ of possibly higher density for which none of those listed improvements are possible.  

It turns out that the improvements I listed actually totally determine $A_v$, which can be seen by just looking at each $v p^0, v p^1, \ldots$ in order. By the first rule, $v p^0 \in A_v$. Since $A \perp B$, we can't include $v p^1$, so by the second rule, we have to have $v p^2 \in A_v$. Together that covers everything up to $v p^6$, and then the third rule tells us $v p^7 \in A_v$, and so on (see the bottom row of the image above, set $i = 0$).

So there is a set $A$ which maximizes density, and its density is[^ftnote_onedim_034]

$$\frac{p^4(p^2+1)(p-1)}{p^7-1}$$

and, by algebra, if we multiply this by $H(B) = 1 + \frac{1}{p^3} + \frac{1}{p^4}$ and simplify, we get

$$\frac{1 + p + p^2 + p^3 + p^4 + p^6}{1 + p + p^2 + p^3 + p^4 + p^5 + p^6} < 1$$

so in fact $\dsup(A) < H(B)^{-1}$ here. $\proofqed$

By the way, that massive fraction is in fact the maximum of $\dinf(A \times B)$ and $\dsup(A \times B)$, since our improvement rules also maximize those for free. It could have been written this way:

$$1 - \frac{p^{-1}}{1 + p^{-1} + p^{-2} + p^{-3} + p^{-4} + p^{-5} + p^{-6}}$$

which emphasizes the _relative density_ of $A \times B$ over integers whose number of $p$ factors are between $7k$ and $7k+6$ for each $k \geq 0$. As you can see in the images above, in each such set of integers, everything except for $v \cdot p^{7k+1}$ gets covered. We'll return to similar ideas later.

Okay, one silly idea left to note about this particular case.

Since $A \perp \lbrace 1, p^3, p^4 \rbrace$, we also have $A \perp \lbrace 1, p \rbrace$. Notice that $1 + \frac{1}{p^3} + \frac{1}{p^4} < 1 + \frac{1}{p}$ for all $p \geq 2$ so actually this case is stupidly easy, at least when it comes to showing it satisfies Conjecture 1. It's still worthwhile to study it since we've been able to compute the exact maximum value of the upper density of $A$, and these ideas generalize.

Here's a mildly more interesting example.

### $B = \lbrace 1, p, p^5 \rbrace$

First, this is what the greedy packing looks like:

![greedy-015](./images/wip2/greedy-015.svg){:.img.centered}

Things look pretty similar to the previous case and so it's natural to expect that we can write similar improvement rules that would prove this is optimal. Our three improvement rules from before can be modified in a natural way:

- If $v p^0$ is not in $A_v$, just slide the entire slice down (divide it by a suitable power of $p$) until it is
- If $v p^i$ is in $A_v$, and $v p^{i+2}$ and $v p^{i+3}$ aren't in $A_v \times B$, then replace the next smallest member of $A_v$ with $v p^{i+2}$
- If $v p^i$ and $v p^{i+2}$ are in $A_v$, and $v p^{i+8}$ is not in $A_v \times B$, then slide the rest of the slice down so that it is: replace all of the members $v p^j$ with $j > i+8$ with $v p^{j-k}$ where $k$ is the smallest positive integer such that $v p^{i+8}$ shows up.

Again the more interesting of these rules is the second one. You can draw the diagram to justify why that rule works yourself. The interesting thing is that these three rules don't completely determine the slice $A_v$ anymore.

We can deduce $v p^0 \in A_v$, and then rule two tells us $v p^2$ or $v p^3$ is next, but we actually don't know which, because they actually both fit. Obviously it would only make sense we want the smaller one, so we suggest a rule:

- If $v p^i$ is in $A_v$, and $v p^{i+3}$ is in $A_v$, then replace $v p^{i+3}$ with $v p^{i+2}$.

But this rule is garbage and doesn't work, because we have no reason to believe that it is always *possible* to perform it.  
Indeed, it is not:

![obstruction-015](./images/wip2/obstruction-015.svg){:.img.centered}

I am unable to replace $v \cdot p^{i+3}$ with $v \cdot p^{i+2}$ because of the presence of $v \cdot p^{i+7}$ in $A_v \times B$. Very unfortunate.

When you see this particular packing, it might be strange that anything else would even be considered, because look how nicely it covers all the squares but one! Alas, since we're eventually considering arbitrarily large prefixes of $A$, and for relatively large $v$, the slices $A_v$ only matter up to $v \cdot p^2$ or so, the "bad" packing is a bit better. But, in the long run, at the expensive of just one uncovered square, we get to cover many many more squares overall.

To continue, I am going to go back to speaking very generally about *every finite B* for a quick section, derive some general results, and then we'll jump back to this case again.

---

## Intermezzo: General Slice-Analysis for Finite $B$

In this section, $B$ is any finite set of integers, and $A \perp B$.

During the previous section, it was very helpful to consider the slices $A_v$ which were subsets of certain geometric series such that each $A_v$ behaved independently from all of the other ones. We can in fact do it in general, we just need to define carefully.

Let $\mathbb P_B$ be the set of prime numbers which are factors of any integer in $B$. Decompose $\mathbb N$ as a product of two sets:

- The set of integers whose prime factors are all in $\mathbb P_B$
- The set of integers not divisible by any prime in $\mathbb P_B$

The second set has a natural density equal to (by [Lemma 7](density1))

$$\left[\prod_{p \in \mathbb P_B} \left(1+p^{-1}+p^{-2}+\ldots\right)\right]^{-1} = \prod_{p \in \mathbb P_B} \left(1-p^{-1}\right)$$

> **Lemma 19.** Assume $A \perp B$ where $B$ is finite.  
> WLOG, each $b_1 A \cap b_2 A$ is empty (see [Lemma 13][density2]).  
> For each $v$ not divisible by any $p$ in $\mathbb P_B$ (as defined above), we examine the slice  
> 
$$A_v := A \cap \left\lbrace v \prod_{p \in \mathbb P_B} p^{i_p} \mid \text{each } i_p \geq 0 \right\rbrace$$
> 
> Then the condition on $A$ is equivalent to that $b_1 A_v \cap b_2 A_v$ is empty for all $v$ and all $b_1 \neq b_2 \in B$.  

For certain cases $B$, like $B = \lbrace 1, 4, 4^5 \rbrace$ for instance, this will give you different slices than if you set $p = 4$ in the previous sections, since $4$ is not prime. But the difference is basically immaterial because taking such $B$ as a subset of the powers of two is also fine.

Now instead of thinking about improvement rules, which could potentially exist but are in general not really so useful, we are going to think about upper density by maximizing the size of specific prefixes of $A$ when $A \perp B$.

> **Lemma 20.** Consider all subsets $T$ of the set of integers whose prime factors are all in $\mathbb P_B$, such that $T \perp B$. Define $t(x)$ to be $\max T(x)$, and define $t_{\times B}(x)$ to be $\max \left\lbrack T \times B\right\rbrack(x)$. 
> 
> Whenever $A \perp B$, the upper density of $A$ is at most
> 
$$\prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right) \times \sum_{n \geq 1} \left(\frac{1}{n} - \frac{1}{n+1}\right) t(n)$$
> 
> and the upper density of $A \times B$ is at most
> 
$$\prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right) \times \sum_{n \geq 1} \left(\frac{1}{n} - \frac{1}{n+1}\right) t_{\times B}(n)$$
> 
> and both of these bounds are achievable (not necessarily at the same time).

_Proof._ Let's start by just showing these are upper bounds. Let $x$ be some arbitrarily large number - we will maximize $A(x)$ given $A \perp B$.

As planned, examine each slice $A_v$ for each $v$ not divisible by any primes in $\mathbb P_B$. Note that

$$\begin{align*}A(x) &= \sum_v A_v(x) \\ \left\lbrack A \times B \right\rbrack (x) &= \sum_v \left\lbrack A_v \times B \right\rbrack (x)\end{align*}$$

since the slices are disjoint and make up $A$. Now, $A_v$ is just $v$ times some subset of the integers whose prime factors are all in $\mathbb P_B$. So $\max_A A_v(x) = t(x/v)$ and $\max_A \left\lbrack A_v \times B \right\rbrack(x) = t_{\times B}(x/v)$. Therefore, for any $A \perp B$,

$$\begin{align*}A(x) &\leq \sum_v t(x/v) \\ \left\lbrack A \times B \right\rbrack(x) &\leq \sum_v t_{\times B}(x/v)\end{align*}$$

To evaluate those, consider ranges of $v$ for which $x/v$ rounds down to the same integer. For $\frac{1}{2} x < v \leq x$, we have $t(x/v) = t(1)$, and for $\frac{1}{3} x < v \leq \frac{1}{2} x$, we have $t(x/v) = t(2)$, and in general when $\frac{1}{n+1} x < v \leq \frac{1}{n} x$, we have $t(x/v) = t(n)$. The same idea works with $t_{\times B}(n)$. So we need to estimate the number of $v$ in each of these ranges.

I think the easiest way to do this is to let $n_0$ be some large integer (to be sent to infinity later) and analyze the sum with $\frac{1}{n_0+1}x < v \leq x$ first. For each range $\frac{1}{n+1}x < v \leq \frac{1}{n}x$ with $n \leq n_0$, the number of $v$ in that range is $\prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right) \times \left(\frac{x}{n} - \frac{x}{n+1}\right) + o(x)$, by using the known density of the set of all $v$.

To estimate the sums over $v \leq \frac{1}{n_0+1}x$, we want to give an upper bound on the integers of the form $v \prod_{p \in \mathbb P_B} p^{i_p} \leq x$ with each $i_p \geq 0$.

First, if $\prod_{p \in \mathbb P_B} p^{i_p} \leq n_0 + 1$, then any of the $v \leq \frac{1}{n_0+1}x$ would produce a product in the range we're counting. The number of choices for all the $i_p$ will be $\mathcal O_{n_0}(\log(n_0)^{\vert\mathbb P_B\vert})$, so the contribution to each sum is at most 

$$x \cdot \mathcal O_{n_0}\left(\frac{\log(n_0)^{\vert\mathbb P_B\vert}}{n_0+1}\right)$$

Next, if $\prod_{p \in \mathbb P_B} p^{i_p} > n_0+1$, then only $v \leq \frac{x}{\prod_{p \in \mathbb P_B} p^{i_p}}$ will contribute to the sums. Therefore, the total value of either of the sums we're estimating, over $v \leq \frac{1}{n_0+1}x$, is

$$x \cdot \mathcal O_{n_0}\left(\frac{\log(n_0)^{\vert\mathbb P_B\vert}}{n_0+1}\right) + \sum_{\prod p^{i_p} > n_0+1} \frac{x}{\prod p^{i_p}}$$

Since $\sum \frac{1}{\prod p^{i_p}}$ converges, the sum over $\prod p^{i_p} > n_0 + 1$ is arbitrarily small as $n_0$ gets big, I'll just replace it with $o_{n_0}(1)$. The first term above is $x \cdot o_{n_0}(1)$ as well since logs grow so slowly. Yay!

So,

$$A(x) \leq x \times \prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right) \times \sum_{n \leq n_0} \left(\frac{1}{n} - \frac{1}{n+1}\right)t(n) + n_0 \cdot o(x) + x \cdot o_{n_0}(1)$$

Divide by $x$ and let $x \to \infty$, taking lim sup:

$$\dsup(A) \leq \prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right) \times \sum_{n \leq n_0} \left(\frac{1}{n} - \frac{1}{n+1}\right)t(n) + o_{n_0}(1)$$

and then let $n_0 \to \infty$ to get the claimed inequality. The last few steps are identical to get the inequality for $\dsup(A \times B)$. 

Okay, so how can we justify the fact that these inequalities are actually achievable for some specific infinite $A$, since we proved them by analyzing prefixes and maximizing $A(x)$? We might be troubled by the true fact that sometimes, maximizing $A(x)$ may include some integers which force $A(2x)$ (for example) to be much smaller than we otherwise would want it.

We can get around this if we realize that, since we're thinking about upper density, we're satisfied if _some_ infinite sequence of prefixes roughly achieves the density we're after. There is a very easy construction to do this.

Take some function $f(k)$ which grows quickly, to be chosen later. For each $k$, maximize the prefix $A(f(k))$ and throw in all of the chosen integers which satisfy $f(k-1) \times \max B < a \leq f(k)$. Check that no two of these ranges can cause issues for each other, so $A \perp B$ still. The number of elements in our chosen $A$, up to $f(k)$, is at least $\max_A A(f(k)) - f(k-1)$.

In order for the prefixes up to $f(k)$ to approximately achieve our density bound, we just need $f(k-1) / f(k) \to 0$, so something like $f(k) = 2^{k^2}$ is a good choice. $\proofqed$

Lemma 20 isn't actually that hard, I think the result is really intuitive, and maybe I'm overcomplicating it. I think that a problem like this deserves very careful analysis though, since the conjecture we're thinking about this whole time is "obvious" and yet totally resists every attempt to prove it (we'll see why later).

> **Lemma 21.** Let $n_1, n_2, n_3, \ldots$ be the smallest integers with $t(n_k) = k$.  
> Then, whenever $A \perp B$, the upper density of $A$ is at most
> 
$$\prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right) \times \left(\frac{1}{n_1} + \frac{1}{n_2} + \frac{1}{n_3} + \ldots\right)$$
> 
> A similar idea works for maximizing the upper density of $A \times B$.  
> Again the bounds are tight.

_Proof._ The sum from before telescopes. $\proofqed$

We can try this out on one of the trivial cases from before, say $B = \lbrace 1, p^2 \rbrace$ for instance, where $p$ is actually a prime this time:

![tiling-computation-02](./images/wip2/tiling-computation-02.svg){:.img.centered}

We see $n_1 = 1, n_2 = p, n_3 = p^4, n_4 = p^5$, and so on, so that the maximum upper density of $A \perp B$ in this case is

$$\begin{align*}\dsup(A) &\leq \left(1-p^{-1}\right) \times \left(1 + p^{-1} + p^{-4} + p^{-5} + p^{-8} + p^{-9} + \ldots\right) \\ &= \left(1-p^{-1}\right) \times \left(1 + p^{-1}\right) \times \frac{1}{1 - p^{-4}} = \frac{1}{1+p^{-2}} = H(B)^{-1}\end{align*}$$

Okay, phew, everything is working as it should.

One more convenient lemma here:

> **Lemma 22.** Suppose $m_1, m_2, \ldots, m_i$ are integer "witnesses" with $t(m_k) \geq k$ for each $k$, but each not necessarily minimal. Then there exists $A \perp B$ with upper density _at least_
> 
$$\dsup(A) \geq \prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right) \times \left(\frac{1}{m_1} + \frac{1}{m_2} + \frac{1}{m_3} + \ldots+\frac{1}{m_i}\right)$$

_Proof._ We know the bound from Lemma 21 is tight. The _minimal_ integers with $t(n_k) \geq k$ exist, and $n_k \leq m_k$, so $\frac{1}{n_k} \geq \frac{1}{m_k}$, and this produces the lower bound we want. $\proofqed$

There is an unbelievably cute consequence of the previous lemmas, and I like it so much I'm going to upgrade it to a Theorem[^ftnote_theorem].  
Here it is:

> **Theorem 2.** If $B$ is finite, and there is some $A \perp B$ such that $\dsup(A \times B) = 1$, then there is also some $A' \perp B$ such that $A' \times B = \NN$. In other words, every integer is represented as a product $ab$ exactly once (this is called a direct factor pair in the literature, if you forgot).

_Proof._ Since we're considering $A \times B$ for a moment, let $n_1, n_2, n_3, \ldots$ be the smallest integers with $t_{\times B}(n_k) = k$. The set $\lbrace n_1, n_2, n_3, \ldots \rbrace$ will be some subset of the products of powers of primes in $\mathbb P_B$. If $\dsup(A \times B) = 1$ for some $A$, then this cannot be a proper subset, since the sum of inverses of all possible products of powers of primes is just going to be $\prod_{p \in \mathbb P_B} \left(1 - p^{-1} \right)^{-1}$.  
If $\sum n_k^{-1}$ is less than this, then Lemma 21 says

$$\begin{align*}\dsup(A \times B) &\leq \prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right) \times \left(\frac{1}{n_1} + \frac{1}{n_2} + \frac{1}{n_3} + \ldots\right)\\
&< \prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right) \prod_{p \in \mathbb P_B} \left(1 - p^{-1}\right)^{-1} = 1\end{align*}$$

which contradicts $\dsup(A \times B) = 1$. $\proofqed$

It is very natural if you keep in mind the mechanisms behind this. If any particular slices (in some range according to the size of the prefix considered) fail to cover the integers perfectly, then there will be some nonzero deficit that does not asymptotically depend on the size of the prefix, so the density of $A \times B$ is limited. Still, very cute result I think.

Anyway, now that we have some machinery we can return to 

### $B = \lbrace 1, p, p^5 \rbrace$ (again)

To compute the maximum upper density of $A \perp B$ in this case, we need to determine the behavior of $t(n)$. We expect that for small $n$, the greedy tiling will probably win, and for modestly large $n$ (probably like $n \geq p^3$ or something) the "sophisticated" tiling which starts $\lbrace 1, p^3, p^6, \ldots\rbrace$ will win. If this is in fact the case, then we would have $n_1 = 1, n_2 = p^2, n_3 = p^6, n_4 = p^9,$ and so on, and the maximum upper density of $A \perp B$ would be

$$\begin{align*}\dsup(A) &\leq \left(1-p^{-1}\right) \times \left(1+p^{-2}+p^{-6}+p^{-9}+\ldots\right) \\ &= \left(1-p^{-1}\right) \times \left(\frac{1}{1-p^{-3}} - p^{-3} + p^{-2}\right) \\ &= \frac{(p-1)(p^6+p^4-p^3-p+1)}{p^4(p^3-1)} \quad \stackrel{?}{<} \quad \frac{1}{1 + p^{-1} + p^{-5}}\end{align*}$$

Yuck... ok fine

$$\begin{align*}\frac{(p-1)(p^6+p^4-p^3-p+1)}{p^4(p^3-1)} \times \left(1 + p^{-1} + p^{-5}\right) &= \frac{p^9 - p^5 + p^4 + p^2 - 2p + 1}{p^9} \\
&= 1 - \frac{p^5 - p^4 - p^2 + 2p - 1}{p^9} \\
&= 1 - \frac{(p-1)(p^4 - p + 1)}{p^9} \\
&\leq 1 - \frac{15}{p^9}\end{align*}$$

I was trying for a little while to prove the lemma "if conjecture bound holds for $p=2$ then it does for all $p$" but I think the idea I was trying to use was just completely the reverse from how it works in reality. I do think that lemma is true, but maybe just because I think the conjecture bound holds in these one dimensional cases no matter what $p$ is anyways. I don't know, if I figure it out then I'll come back and replace this section and the gross algebra above.

Anyways I still need to actually show that

> **Lemma ($B = \lbrace 1, p, p^5 \rbrace$ works).** We have $n_1 = 1, n_2 = p^2,$ and $n_k = p^{3k-3}$ for $k \geq 3$.

_Proof._ Suppose we are maximizing $T \subseteq \lbrace 1, p, p^2, \ldots, p^i \rbrace$ with $T \perp B$.  
We can start with $t(p^i) \geq 1 + \lfloor i/3 \rfloor$ by using $T = \lbrace 1, p^3, p^6, \ldots \rbrace$ as before.

By our replacement rules from before, we either start with $\lbrace 1, p^2 \rbrace$ or with $\lbrace 1, p^3 \rbrace$. So for $i \geq 8$ we have $t(p^i) \leq 2+t(p^{i-8})$ and $t(p^i) \leq 2+t(p^{i-6})$. The second inequality is a bit generous since the $p^3$ could interfere with some things, but we pretend it doesn't and we get an upper bound.

The second inequality is clearly looser, so $t(p^i) \leq 2+t(p^{i-6})$ for $i \geq 8$.

Check the following: $t(1) = 1, t(p^2) = 2,$ and $t(p^i) = 1 + \lfloor i/3 \rfloor$ for $3 \leq i \leq 8$.  
We'll set up induction[^ftnote_ihateinduction] on $i \geq 9$ to show $t(i) = 1+\lfloor i/3 \rfloor$ there too.

$$t(p^i) \leq 2 + t(p^{i-6}) = 3 + \left\lfloor \frac{i-6}{3} \right\rfloor = 1 + \left\lfloor \frac{i}{3} \right\rfloor$$

Combine that with $t(p^i) \geq 1+\lfloor i/3 \rfloor$ from the start to get the equality.

The values $n_k$ as claimed can be read off from the values $1, p^2, p^6, p^9, \ldots$ where $t(n)$ changes. $\proofqed$

It is even easier to maximize $\dsup(A \times B)$ in this case.

> **Lemma.** This time, $n_k$ are the smallest integers with $t_{\times B}(n_k) = k$. Then $n_k = p^{k-1}$ for $k \leq 4$, and $n_k = p^k$ for $k > 4$. Therefore, if $A \perp B$, then  
> 
$$\dsup(A \times B) \leq 1 - p^{-4} + p^{-5}$$
> 
> and that bound is tight.

_Proof._ See from our pictures from earlier (which I am copying here just so you don't need to scroll all the way back up again) that we can cover all the integers $1, p, p^2, p^3$, but there is no way to cover all of $1, p, p^2, p^3, p^4$, so $t_{\times B}(p^4) = 4$ still. We can cover at least $k$ of the powers up to $p^k$ for every $k > 4$ using the asymptotically optimal packing.

![greedy-015](./images/wip2/greedy-015.svg){:.img.centered}

![obstruction-015](./images/wip2/obstruction-015.svg){:.img.centered}

Therefore

$$\begin{align*}\dsup(A \times B) &\leq \left(1 - p^{-1}\right) \times \left(1 + p^{-1} + p^{-2} + p^{-3} + p^{-5} + p^{-6} + \ldots\right)\\
&\leq \left(1 - p^{-1}\right) \times \left(\frac{1}{1-p^{-1}} - p^{-4}\right)\\
&\leq 1 - p^{-4} + p^{-5}\end{align*}$$

The bound is tight because it was produced by Lemma 21. $\proofqed$

Let's just examine the numbers that pop out for $p = 2$, so $B = \lbrace 1, 2, 32 \rbrace$.

If $A \perp B$, then:
- Conjecture 1, which we have verified in this case, gives $\dsup(A) \leq H(B)^{-1} = \frac{32}{49} \approx 0.653$
- Direct computation using the determined values $n_k$ gives $\dsup(A) \leq \frac{71}{112} \approx 0.634$, which is tight

The difference between our expected bound and the real one is about $0.019$ which is really small.

Our computation just above also gives us $\dsup(A \times B) \leq \frac{31}{32} \approx 0.97$.

There are actually two more numbers I'm interested in computing, which are the maximum *lower* density of the sets $A$ and $A \times B$ in this case. They should be at most $71/112$ and $31/32$, but do we expect it to be the same this time around?

## Diversion: Maximizing Lower Density Using Logarithmic Density

You'd be forgiven for thinking I don't care about lower density at all (actually the phrase "lower density" only appears six times in the previous blog posts in this series) but you'll see that some really interesting stuff happens here. The techniques overlap enough with what I was doing before but they also have a totally weird and different flavor. Super enjoyable.

As I spoiled in my section header, I'm going to introduce a new notion of density in order to make some tricks work out nicely. This is the logarithmic density, and is defined like this:

$$\newcommand{\ldnat}{\mathrm \delta}
\newcommand{\ldsup}{\overline{\mathrm \delta}}
\newcommand{\ldinf}{\underline{\mathrm \delta}}\begin{align*}
\ldsup(A) &= \limsup_{x \to \infty} \frac{1}{\log(x)}\sum_{n \leq x,\, n \in A} \frac{1}{n}\\
\ldinf(A) &= \liminf_{x \to \infty} \frac{1}{\log(x)}\sum_{n \leq x,\, n \in A} \frac{1}{n}
\end{align*}$$

and obviously we define $\ldnat(A) = \ldsup(A) = \ldinf(A)$ if the limit exists.

The reason for $\log(x)$ as the denominator is that it is asymptotic to $\sum_{n \leq x} \frac{1}{n}$.  
Therefore logarithmic density is really just a weighted version of regular density.

Another way to think about this is in terms of random variables, which I like a lot.  
In the case of natural density, we're looking at uniform random variables $X$ on $\lbrace 1, 2, 3, \ldots, \lfloor x \rfloor \rbrace$, and then $\dsup(A) = \limsup_{x \to \infty} \text{Pr}(X \in A)$ for example.  
For logarithmic density, instead of a uniform distribution, we have $\text{Pr}(X = n) \propto \frac{1}{n}$ for each $n \leq x$, so the variable is skewed more towards being smaller. This dampens the effects of oscillations in the set $A$, so (for example) the set $A$ of integers with an odd number of binary bits _does_ have a logarithmic density, equal to $1/2$ (see the first section of [Density and GCDs][density1]).

One key property of logarithmic density we're going to use is the following:

> **Lemma 23.** We have $\dinf(A) \leq \ldinf(A)$. Consequently, also $\dsup(A) \geq \ldsup(A)$.

_Proof._ Suppose we pick any $c > 0$ so that $\dinf(A) > c$.  
Then for all large $x$, say $x \geq x_0$, we have $A(x) \geq cx$.

Now use [Abel's summation theorem][abel] to write

$$\begin{align*}
\sum_{a \leq x,\, a \in A} \frac{1}{a} &= \frac{A(x)}{x} + \int_1^x \frac{A(t)}{t^2}dt\\
&\geq \int_{x_0}^x \frac{ct}{t^2}dt\\
&= c\int_{x_0}^x \frac{1}{t}dt\\
&= c \log(x) - c \log(x_0)
\end{align*}$$

and therefore we have $\ldinf(A) \geq c$. Letting $c \to \dinf(A)$ from below we have $\ldinf(A) \geq \dinf(A)$.

The bound $\dsup(A) \geq \ldsup(A)$ comes from considering $A' = \NN - A$.  
We have $\dsup(A) = 1-\dinf(A') \geq 1-\ldinf(A') = \ldsup(A)$. $\proofqed$.

Logarithmic density is particularly amenable to our problem setup:

> **Lemma 24.** If $A \perp B$ and $B$ is finite then $\ldsup(A) \leq H(B)^{-1}$.  
> If $B$ is infinite then take larger and larger finite subsets of $B$ to prove the same bound.  
> Conjecture 1 holds for logarithmic density. Yay!

_Proof._ Since $B$ is finite, assume as always the $B$-dilations of $A$ are disjoint.  
Consider this inequality, by expanding the terms in the product:

$$\left(\sum_{a \leq x,\, a \in A} \frac{1}{a}\right) \times \left(\sum_{b \in B} \frac{1}{b}\right) \leq \sum_{n \leq x\max(B)} \frac{1}{n} \sim \log(x\max(B)) \sim \log(x)$$

Divide by $\log(x)$ and by $H(B)$ and let $x$ go to infinity.  
This equivalent of Conjecture 1 is literally so simple a baby could do it. $\proofqed$

Now let's see how we can use this to prove some neat, nontrivial things about the lower density in this problem setup. As for the one-dimensional cases from before, the direct factors are uninteresting since they have a natural density and we know the bound holds for those anyways, and $B = \lbrace 1, p^2, p^3 \rbrace$ is uninteresting since the set $A$ which achieves the best upper density also has a natural density, so the lower density is the same.

Lemma 18 (the improvement idea from earlier on this page) also shows us that $B = \lbrace 1, p^3, p^4 \rbrace$ is mostly uninteresting as well, since the best set $A$ again has a natural density.

So then we go back to studying $B = \lbrace 1, p, p^5 \rbrace$ for a moment. The plan is to produce an interesting upper bound on $\ldsup(A)$ which then translates to an upper bound on $\dinf(A)$. To do so, we are going to examine the contribution to the inverse sum from each slice $A_v$. It turns out we can do this in a relatively interesting way in general, so here is a reusable lemma:

> **Lemma 25.** Here, $B$ is a finite set of integers. Consider all subsets $T$ of the set of integers whose prime factors are all in $\mathbb P_B$ such that $T \perp B$ (this is the setup for Lemma 20). Define $\tau(B)$ to be $\max H(T)$, which exists. Then, if $A \perp B$,
> 
$$\ldsup(A) \leq \prod_{p \in \mathbb P_B} \left(1 - p^{-1} \right) \times \tau(B)$$
> 
> Also, 
> 
$$\ldsup(A \times B) \leq \prod_{p \in \mathbb P_B} \left(1 - p^{-1} \right) \times \tau(B) \times H(B)$$
> 
> Both of these are achieved by some $A$ which has a natural density, which makes the second inequality a little nicer since for such $A$ with $A \perp B$, we know $A \times B$ also has a natural density equal to $\dnat(A) H(B)$ (see [Lemma 7][density1]). This also means that, for finite $B$, we have $\max \dinf(A) = \max \ldinf(A) = \max \ldsup(A)$.

_Proof._ Let's start by justifying to ourselves that $\tau(B)$ is always defined. Clearly $H(T)$ is bounded above by $\prod_{p \in \mathbb P_B} \left(1 - p^{-1} \right)^{-1}$, so $\sup H(T)$ exists. We can explore early prefixes $T_0 \subseteq \lbrace 1, \ldots, k \rbrace$ such that we can always extend $T_0$ to some larger set $T$ which still satisfies $T \perp B$ and such that $H(T)$ approaches $\sup H(T)$. As we make $k$ higher, we just filter out the prefixes $T_0$ which we can no longer extend to approach $\sup H(T)$. Something something axiom of choice QED.

For $\ldsup(A)$, just do an easy upper bound based on the slices $A_v$ (defined in the same way we did way earlier):

$$\begin{align*}\sum_{a \leq x, a \in A} \frac{1}{a} &= \sum_{v \leq x} \sum_{a \leq x, a \in A_v} \frac{1}{a}\\ & \leq \sum_{vt \leq x} \frac{1}{vt}\end{align*}$$

where in the last sum we're adding over $t \in A_v / v$ for each slice $v$. Notice that $A_v / v$ satisfies the requirements for a set $T$ in Lemma 25, and so 

$$\sum_{a \leq x, a \in A} \frac{1}{a} \leq \sum_{v \leq x} \frac{1}{v} \tau(B) \sim \prod_{p \in \mathbb P_B}\left(1 - p^{-1}\right) \times \tau(B) \times \log(x)$$

due to the fact that the set of all $v$ for our slices has known natural density which therefore equals its logarithmic density. Divide by $\log(x)$ and send $x$ to infinity. 

The inequality for $\ldsup(A \times B)$ follows from an easy version of [Lemma 6][density1] for logarithmic upper density (try verifying it yourself). 

Both inequalities are achievable by taking whichever $T$ is such that $H(T) = \tau(B)$ and setting $A$ equal to the product of $T$ with the set of integers relatively prime to everything in $B$. $\proofqed$

So, if we can work out $\tau(B)$ for the sets $B$ we're interested in, we get potentially nice upper bounds on $\dinf(A)$, which is exciting! Here's the first cool result of that type.

> **Lemma 26.** When $B$ is a subset of the powers of an integer $p$, the value $\tau(B) = \max H(T)$ is maximized by choosing members of $T$ greedily. Therefore, lower density and upper/lower logarithmic density of $A$ with $A \perp B$ are all maximized by choosing members of $A$ greedily.

_Proof._ Suppose $T$ is a subset of powers of $p$ such that $T \perp B$ and $H(T)$ is maximized. If $T$ is not constructed by the greedy algorithm (repeatedly including the smallest $p^k$ such that $T \perp B$ still holds), then there would be a minimal $k \geq 0$ such that $p^k$ is not in $T$ and such that, by including $p^k$ and excluding all members of $T$ greater than $p^k$, we obtain a set $T'$ which still has $T' \perp B$. Such a set $T'$ has

$$H(T') \geq H(T) + p^{-k} - \sum_{j>k, \, p^j \in T} p^{-j} \geq H(T) + p^{-k} - \frac{p^{-k}}{p-1}$$

For $p > 2$ this is always a positive improvement over $H(T)$, and for $p = 2$ this is a positive improvement unless every power of $p$ greater than $2^k$ is in $T$, in which case $T'$ is as good as $T$ (and $\lvert B \rvert = 1$, since if $B$ had two different elements then we could pick two sufficiently large powers of $2$ in $T$ to match the difference in the exponents and cause trouble).

Therefore such $k$ must not exist, which means $T$ actually was generated by the greedy algorithm. $\proofqed$

> **Lemma.** For $B = \lbrace 1, p, p^5 \rbrace$, we have 
> 
$$\tau(B) = \frac{p^8 + p^6}{p^8 - 1}$$
> 
> and so if $A \perp B$, then
> 
$$\dinf(A) \leq \ldsup(A) \leq \frac{p^5}{p^5+p^4+p+1}$$
> 
> and
> 
$$\dinf(A \times B) \leq \ldsup(A \times B) \leq 1 - \frac{p}{p^5+p^4+p+1}$$
> 
> For $p = 2$, we get $\dinf(A) \leq \frac{32}{51} \approx 0.627$, compared to the tight bound $\dsup(A) \leq \frac{71}{112} \approx 0.634$ from earlier, and the loose bound $\dsup(A) \leq \frac{32}{49} \approx 0.653$ from Conjecture 1.  
> We also get $\dinf(A \times B) \leq \frac{49}{51} \approx 0.96$.

_Proof._ See the greedy construction from our drawings earlier. $\proofqed$

---

## Computer Exploration of One-Dimensional Case

I'll probably write some stuff here. TODO TODO TODO


---

Alright then, it's time to move onto the 

# "Two-Dimensional" Case

You can probably guess what's coming here, which is that we're now going to be looking at subsets of $\lbrace p^i q^j \rbrace$ for suitable $p, q$. This is obviously already incredibly general, so we'll start with just $p = 2$ and $q = 3$ and think for a bit about what we can do there.

## $B = \lbrace 1, 2, 3\rbrace$

Here we have $H(B) = 11/6$, and so we need to prove $\dsup(A) \leq 6/11$. We have developed many ideas that apply here (Lemma 20 and 21 for upper density, Lemma 25 for logarithmic and lower density) but I want to start somewhere else first.

This was one of the first cases I studied by hand a long time ago, so I want to go through some of the attempts I had made to show $\dsup(A) \leq 6/11$. I think that most attempts at a proof for this case (without using brute computer calculation) will fall slightly short of the desired bound. It's strange how elusive it seems to be, even though the maximum $\dsup(A)$ is smaller than $6/11$ by a decent margin. I am going to invite you to try and prove $\dsup(A) \leq 6/11$ yourself before you read the next section. Good luck!

### Upper Density

Remember that [Lemma 13][density2] lets us assume $A, 2A, 3A$ are pairwise disjoint.

---

**Failed Attempt 1**

A first attempt can be made by using the counting function $A(x) = \left\vert A \cap [x]\right\vert$.

Write $R = A \times B$, so that $R(x) = A(x) + A(x/2) + A(x/3)$.

We'll start with the bound $R(x) - R(x/2) \leq \frac{x}{2} + 1$. Expanding the function,

$$\begin{align*}
R(x) - R(x/2) &\leq \frac{x}{2} + 1\\
A(x) + A\left(\frac{x}{2}\right) + A\left(\frac{x}{3}\right) - A\left(\frac{x}{2}\right) - A\left(\frac{x}{4}\right) - A\left(\frac{x}{6}\right) &\leq \frac{x}{2} + 1
\end{align*}$$

Since $\frac x3 > \frac x4$, the term $A(x/3) - A(x/4)$ is nonnegative and can be removed from the left hand side:

$$A(x) - A\left(\frac{x}{6}\right) \leq \frac{x}{2} + 1$$

Now substituting $x/6$:

$$A\left(\frac{x}{6}\right) - A\left(\frac{x}{6^2}\right) \leq \frac{x}{2 \cdot 6} + 1$$

And then substituting $x/6$ again, and so on, until $x/6^n < 1$, we obtain

$$\begin{align*}
A(x) &= \left\lbrack A(x) - A\left(\frac x6\right)\right\rbrack + \left\lbrack A\left(\frac x6\right) - A\left(\frac{x}{6^2}\right)\right\rbrack + \ldots + \left\lbrack A\left(\frac{x}{6^{n-1}}\right) - A\left(\frac{x}{6^n}\right)\right\rbrack\\
&\leq \left\lbrack \frac{x}{2} + 1\right\rbrack + \left\lbrack \frac{x}{2 \cdot 6} + 1\right\rbrack + \left\lbrack \frac{x}{2 \cdot 6^2} + 1\right\rbrack + \ldots + \left\lbrack \frac{x}{2 \cdot 6^{n-1}} + 1\right\rbrack\\
&\leq n + \left(\sum_{k \geq 0} \frac{1}{2 \cdot 6^k}\right)x\\
&\leq n + \frac{3}{5}x
\end{align*}$$

We only needed to simplify a geometric series to get this result. We have $n = O(\log(x))$, so

$$A(x) \leq \frac{3}{5}x + O(\log(x))$$

Thus immediately $\dsup(A) \leq \frac{3}{5} = 0.6$, which is better than $2/3$ (from $A \perp \lbrace 1, 2 \rbrace$) but worse than $6/11 = 0.54\ldots$ which still is out of reach. Maybe there's some way to modify this telescoping method to get a tighter bound. Clearly there was some loss when we threw out $A(x/3) - A(x/4)$.

---

**Failed Attempt 2**

If we feel particularly inspired by [Lemma 9][density1], which proved a bunch of nice cases before, we can try and use some similar idea. As a reminder, if we have some $U \times B = \NN$, then $\dsup(A) \leq \dsup(U)$. Here, $B$ is not a direct factor of $\NN$, but we can still get a nice bound if $U \times B$ ALMOST covers $\NN$. 

We can let $U$ be the member of the direct factor pair with $\lbrace 1, 2, 3, 6 \rbrace$, so $U$ is the set of all integers who have an even number of factors of $2$ and an even number of factors of $3$. Then $\dnat(U) = 1/2$, and $\dnat(U \times B) = 11/12$.

Then, if $A \perp B$, we can measure $A \cap (U \times B)$ and $A \cap (U \times B)'$ separately - the latter has upper density at most $1/12$, which is not so bad, and the former has density at most $1/2$. The logic here is the same as in Lemma 9, so you should give it a try. We know upper density is subadditive so $\dsup(A) \leq \frac{1}{2} + \frac{1}{12} = \frac{7}{12} \approx 0.58$, which is a small improvement over our last attempt.

This line of thinking also makes me ask this potentially interesting question:

> **Question.** If $A \times B = \NN$, what are the minimum values of $\dinf(A)$ and $\dsup(A)$?
<!-- TODO future link where I actually consider this -->

Don't worry, I'm not going to write about it in this article, it's going to be long enough without it. It could be an interesting followup though.

---

**Successful Attempt 1**

Here we're just going to go ahead and use Lemma 20/21.

In this case and in other two-dimensional cases, where $B$ is a subset of some two parameter geometric progression $\lbrace p^i q^j \rbrace$, we will be displaying the slices $A_v := A \cap \lbrace v p^i q^j \mid i, j \geq 0 \rbrace$ as the infinite positive quadrant of a grid like this:

![blank-slice-2d](./images/wip2/blank-slice-2d.svg){:.img.centered}

Of course, we have a specific case to examine, which will be more interesting to look at. So here's a possible random slice for $B = \lbrace 1, 2, 3 \rbrace$ (and I'm also leaving off the factors $v$ since we don't really care about them for Lemma 20/21):

![random-123-blobs](./images/wip2/random-123-blobs.svg){:.img.centered}

You can definitely see a few places where we can obvious make some improvements, for example replacing $18$ with $9$, potentially replacing $972$ with $486$ (though we can't really see what's going on up there).

Hopefully this depiction is super clear - for this particular slice, we would have $A_v = \lbrace v, 4v, 18v, 24v, 32v, 81v, \ldots \rbrace$, where $v$ would be some integer not divisible by $2$ or $3$. Visually, it seems clear that we should be able to do a pretty good job slotting these shapes together. 

It's not a bad question, then, to ask what happens when we try using the greedy algorithm here.

![greedy-123-blobs](./images/wip2/greedy-123-blobs.svg){:.img.centered}

Uh... okay, clearly not as good of a packing as I was hoping.  
Whatever, let's at least prove it.

> **Lemma.** If the members of the set $A$ are chosen greedily, and $A \perp \lbrace 1, 2, 3 \rbrace$, then $A$ consists of all $v \cdot 2^{i} 3^{j}$ where $i, j$ are even and $v$ is not divisible by $2$ or $3$.

_Proof._ Search the sequence $A = \lbrace 1, 4, 5, 7, 9, 11, \ldots \rbrace$ on OEIS (it's one of mine, A339690). Don't read the details too carefully yet, or you'll spoil a nice surprise for later :) 

Suppose we have proven that $A \cap \lbrack n \rbrack$ is full of the desired elements, and let $n+1$ be written in the form $v \cdot 2^i 3^j$ for $i, j \geq 0$ and $v$ not divisible by $2, 3$. Suppose that $i, j$ are not both even, we will show that $n+1$ cannot be included in the set $A$.

If $i$ is odd and $j$ is even, then $v \cdot 2^{i-1}3^j$ is already an element of $A$, and so $n+1$ is twice an element of $A$ and cannot be added to the set. A similar idea works if $i$ is even and $j$ is odd.

If $i, j$ are both odd, then $2^{i+1} 3^{j-1}k = \frac{2}{3}(n+1) \leq n$ is an element of $A$.  
Then $2A$ would contain $2(n+1) = 2^{i+1} 3^j k$ and $3A$ would contain $3 \cdot 2^{i+1}3^{j-1}k = 2^{i+1} 3^j k$.  
In this case, $2A$ and $3A$ are not disjoint.

So $n+1 = 2^i 3^j k$ can only be included in $A$ if $i, j$ are both even. 

We can always include integers for which $i, j$ are both even during this greedy construction, so the lemma is proved. $\proofqed$

If you read Failed Attempt 2 (you did, right?) then you'll recognize that this is actually the set $U$. So, greedy algorithm gives $\dsup(A) = 1/2$ and $\dsup(A \times B) = 11/12$.


---

To compute the actual maximum of $\dsup(A)$, we need to be looking at some specific values $t(x), t_{\times B}(x)$ and the subsets $T$ of the powers of $2, 3$ which correspond to them. It turns out we don't have to look very far before we can find an improvement over the greedy algorithm:

![first-improvement-123](./images/wip2/first-improvement-123.svg){:.img.centered}

Note that this is only an improvement in the number of members of $T$, not in the number of members of $T \times B$. The left configuration covers five out of six cells with two members $T = \lbrace 1, 4, \ldots \rbrace$, and the right configuration covers a different five cells but this time with three members $T = \lbrace 1, 6, 8, \ldots \rbrace$. That means $t(8) = 3$ instead of $2$, but $t_{\times B}(8) = 5$ which is the same as in the greedy solution.

Here is a larger example:

![best-123-144](./images/wip2/best-123-144.svg){:.img.centered}

The left side is the lexicographically earliest optimal solution which shows $t(144) = 9$, and the right side is the lexicographically earliest optimal solution which shows $t_{\times B}(144) = 20$ (notice that we're covering an extra square compared to the one at the left). These things behave in a very interesting manner, and I really recommend you investigate on your own!

For now, just trust me that I have a really good computer program which computes these. By doing so, using Lemma 21, we can compute an interval on which we are confident $\max \dsup(A)$ and $\max \dsup(A \times B)$ live. It turns out the latter is much faster, because we can cover most of the natural numbers in a very forcing way, but optimizing $\max \dsup(A)$ leaves a lot of annoying wiggle room.

Our first successful proof that $\dsup(A) \leq 6/11$ comes from computing the sequence $n_1, n_2, \ldots$ of smallest integers such that $t(n_k) = k$, which starts

$$\lbrace 1, 4, 8, 16, 32, 36, 64, \ldots \rbrace$$

You can see the diagrams associated with these values below:

![123-calculation](./images/wip2/123-calculation.svg){:.img.centered}

To be sure that my sequence of $n_k$ values is correct, you would need to prove that these are actually the minimal examples which can fit $1, 2, 3,$ etc. corners onto them. It's intricate and so I just had my computer do it.

The sum of $1/n_k$ over the given values is $\frac{871}{576}$, and the sum of $1/n_k$ over all _possible_ values $n_k > 64$ is $\frac{23}{192}$ (computed by subtracting from $3$ all terms $1/(2^i 3^j)$ over $2^i 3^j \leq 64$), and so by Lemma 21 we have

$$\dsup(A) \leq \frac{1}{3} \times \left(\frac{871}{576} + \frac{23}{192}\right) = \frac{235}{432} \approx 0.544 < \frac{6}{11} \approx 0.545$$

Success! Conjecture 1 holds here. Probably you agree with me that this proof is far from ideal. It's really just brute force which makes me sad. It doesn't even immediately generalize... I mean, I guess it generalizes in the sense that we can just do brute force calculation on the rest of the cases too. Anyways, we should not be totally satisfied with this approach.

That being said, by computing all $n_k \leq 2^{32}$, we obtain the following interval:

$$\frac{626821099753399}{1218719480020992}\leq \max \dsup(A) \leq \frac{5641395144193769}{10968475320188928}$$

$$0.5143276\ldots \leq \max \dsup(A) \leq 0.5143281\ldots$$

The fraction with smallest denominator in this range is $\frac{700}{1361}$, but it would be totally crazy if that were actually the real value. I have basically no reason at all to suspect that $\max \dsup(A)$ here is not irrational. I will probably try to do a more detailed study of this particular value later, but we have more flavorful fish to fry.

Last data point for now: $\max \dsup(A \times B) \approx 0.922$, but its real identity is a miraculously rational constant with a ton of digits. Investigate on your own!

---

**Final / Best Attempt**

The best way that I have found to prove the desired result relies on the following idea.

> **Lemma 27.** If $S_1 \cup S_2 = \NN$ then $\dsup(A) \leq \dsup(A \cap S_1) + \dsup(A \cap S_2)$.

_Proof._ This is a consequence of subadditivity of lim sup (see [Lemma 2](density1)). $\proofqed$

> **Lemma 28.** If $S_1 \cup S_2 \cup \ldots = \NN$, and $\lim_{n \to \infty} \dsup(S_{n+1} \cup S_{n+2} \cup \ldots) = 0$, then
>
$$\dsup(A) \leq \sum_{k \geq 1} \dsup(A \cap S_k)$$

_Proof._ This is intuitive but actually seems subtle so I am going to give it real thought.  
Lemma 27 can be extended to families $S_1, S_2, \ldots, S_n$ without thinking by just applying it $n-1$ times.  
Now notice that

$$\NN - (S_1 \cup S_2 \cup \ldots \cup S_n) \subseteq S_{n+1} \cup S_{n+2} \cup \ldots$$

so that by Lemma 27, we have

$$\dsup(A) \leq \sum_{k \leq n} \dsup(A \cap S_k) + \dsup(S_{k+1} \cup S_{k+2} \cup \ldots)$$

If any partial sum for a given $n$ exceeds $1$ then we are trivially done. Otherwise it is bounded, and by monotonicity the sum converges to some constant $c = \sum_{k \geq 1} \dsup(A \cap S_k)$. We then have

$$\dsup(A) \leq c + \dsup(S_{k+1} \cup S_{k+2} \cup \ldots) \to c$$

and therefore that $\dsup(A) \leq \sum_{k \geq 1} \dsup(A \cap S_k)$ as desired. $\proofqed$

We will rewrite the inequality as follows when all $\dnat(S_k)$ exist:

$$\dsup(A) \leq \sum_{k \geq 1} \frac{\dsup(A \cap S_k)}{\dnat(S_k)} \cdot \dnat(S_k)$$

The conceptual reason for this may be clear.

The quantity $\dsup(A \cap S_k) / \dnat(S_k)$ can be interpreted as the relative upper density of $A$ in $S_k$.  
The strategy for the following proof is to select $S_k$ as a nice partition of $\NN$ such that $\sum \dnat(S_k) = 1$, and such that the relative density of $A$ in $S_k$ is at most $\frac{6}{11}$, at which point

$$\dsup(A) \leq \sum_{k \geq 1} \frac{\dsup(A \cap S_k)}{\dnat(S_k)} \cdot \dnat(S_k) \leq \sum_{k \geq 1} \frac{6}{11} \dnat(S_k) = \frac{6}{11}$$

The most useful part of this idea is that, when maximizing each $\dsup(A \cap S_k) / \dnat(S_k)$, we can just enforce $A \subseteq S_k$ completely, and then whatever manipulations we do on the set $A$ which might normally cause lots of problems outside of $S_k$ can be done so long as they don't cause problems inside of $S_k$. The problem of choosing the family of sets $S_k$ is now our focus. 

It happens that some very pleasant sets will do the trick.

> **Lemma 29.** Suppose $V, X, Y$ are sets such that $V \perp X$, $V \perp Y$, and such that $\dnat(V) > 0$ exists. Then
> 
$$\frac{\dnat(V \times Y)}{\dnat(V \times X)} = \frac{\dnat(V) H(Y)}{\dnat(V) H(X)} = \frac{H(Y)}{H(X)}$$

_Proof._ Everything works by [Lemma 7][density1]. $\proofqed$

We are going to let $V$ be the set of integers not divisible by $2, 3$, partition the set $\lbrace 2^i 3^j \mid i, j \geq 0 \rbrace$ into some nice sections $X_1, X_2, X_3, \ldots$ and then partition $\NN$ as $S_i = V \times X_i$ for Lemma 28.

In this particular instance, the shapes we'll make are so simple that our improvement rules (Lemma 18) will work on them again, which means that the $A$ which maximizes $\dsup(A \cap S_i) / \dnat(S_i)$ can be of the form $V \times Y$ for some $Y \subseteq X_i$, and then we can compute the relative density as $H(Y) / H(X_i)$.

The most natural shapes which are also the easiest to analyze are the ones of the form $X_i = \lbrace k, 2k, 3k \rbrace$. Here is the rule:

> Suppose $A$ is a subset of $S_i = V \times \lbrace k, 2k, 3k \rbrace$.  
> For each $v \in V$, if $vk$ is not in $A$ and either of $2vk, 3vk$ are in $A$, then replace them with $vk$. If none of $vk, 2vk, 3vk$ are in $A$ then add in $vk$.

This clearly maintains $A \subseteq V \times \lbrace k, 2k, 3k \rbrace$ as well as $A \perp \lbrace 1, 2, 3 \rbrace$. Even better, it uniquely determines that $A = V \times \lbrace k \rbrace = kV$, so that for this type of set $S_i$, we have (with Lemma 29)

$$\max_A \frac{\dsup(A \cap S_i)}{\dnat(S_i)} = \frac{H(\lbrace k \rbrace)}{H(\lbrace k, 2k, 3k \rbrace)} = \frac{6}{11}$$

Here is a partition $\lbrace X_i \rbrace$ corresponding to our random diagram from earlier, except this time we're using it for Lemma 28, so I've labeled each shape $X_i$ with the maximum relative upper density of $A \subseteq V \times X_i$ satisfying $A \perp \lbrace 1, 2, 3 \rbrace$.

![random-123-blobs-relative-density](./images/wip2/random-123-blobs-relative-density.svg){:.img.centered}

Unsurprisingly, the random gaps we've left cause us lots of issues, especially the singletons on which the maximum relative upper density of $A \subseteq V \times \lbrace k \rbrace$ is just $1$, since we can take $A = V \times \lbrace k \rbrace$ and that does satisfy $A \perp \lbrace 1, 2, 3 \rbrace$. The L-shapes that we analyzed a second ago work nicely though - we would just like one more shape to help us tile the quarter plane, and one which restricts the maximum relative upper density pretty well.

The shape we need is $X_i = \lbrace 2k, 3k, 6k \rbrace$, which we can visualize as a 180 degree rotation of the L shapes we were using already. Here is the relevant calculation:

> Suppose $A$ is a subset of $S_i = V \times \lbrace 2k, 3k, 6k \rbrace$.  
> For each $v \in V$, if $2vk$ is not in $A$ and either of $3vk, 6vk$ are in $A$, then replace them with $2vk$. If none of $2vk, 3vk, 6vk$ are in $A$ then add in $2vk$.

Okay, basically indistinguishable from the rule for the non-rotated shape, no new logic here.

Again this uniquely determines that $A = V \times \lbrace 2k \rbrace = 2kV$, so that for this type of set $S_i$, we have (with Lemma 29)

$$\max_A \frac{\dsup(A \cap S_i)}{\dnat(S_i)} = \frac{H(\lbrace 2k \rbrace)}{H(\lbrace 2k, 3k, 6k \rbrace)} = \frac{1}{2}$$

Wow!!

![123-best-proof](./images/wip2/123-best-proof.svg){:.img.centered}

These two shapes easily tile the quarter plane together, and this provides a nice partition $\lbrace S_i \rbrace$ of $\NN$ such that the relative density of $A$ in each $S_i$ is either at most $6/11$ or at most $1/2$, and so since $1/2$ is less than $6/11$, we conclude that $\max \dsup(A) < 6/11$. If you actually compute the weighted sum of the $6/11$ and $1/2$ times the density of each part $S_i$ then you get $\max \dsup(A) \leq 15/28 \approx 0.536$. Just a reminder that this isn't tight, since these parts can interfere with each other and we're ignoring that fact.

When does this generalize for $\lbrace 1, p, q \rbrace$? So long as $p < q$, the improvement rules for those two shapes we defined will work the same way, and the right-side-up L shape will give us a maximum relative upper density equal to the bound we're trying to prove, so we just need to look at the upside-down L shape. The relative upper density there is

$$\frac{p^{-1}}{p^{-1} + q^{-1} + (pq)^{-1}} = \frac{1}{1 + (p/q) + q^{-1}}$$

If we want this to be no larger than $1 / (1 + p^{-1} + q^{-1})$, then we require

$$1 + p^{-1} + q^{-1} \leq 1 + (p/q) + q^{-1}$$

and so $q \leq p^2$. If $q = p^2$, by the way, then $\lbrace 1, p, p^2 \rbrace$ is a member of a direct factor pair, so we just ignore that case. Our proof handles every $B = \lbrace 1, p, q \rbrace$ with $1 < p < q < p^2$ such that $p, q$ are relatively prime.[^ftnote_1pq]

We get an upper bound for $A \perp \lbrace 1, p, q \rbrace$ in those cases, which is

$$\dsup(A) \leq \frac{1+p^{-2}}{(1+p^{-1}+p^{-2})(1+q^{-1})} < \frac{1}{1 + p^{-1} + q^{-1}}$$

Next observation: we can accomplish the same thing with only one shape. Here it is:

![123-best-proof-rect](./images/wip2/123-best-proof-rect.svg){:.img.centered}

Okay, you can probably guess why this works, and you can see from my labels that we'll be finding that $15/28$ bound directly this time. All we need to do is write some improvement rules for subsets of these rectangles, which is really easy.

> Suppose $A$ is a subset of $S_i = V \times \lbrace k, 2k, 4k, 3k, 6k, 12k \rbrace$.  
> For each $v \in V$:  
> - If $vk$ is not in $A$, add it in, replacing either of $2k, 3k$ if necessary.
> - If $4vk$ is not in $A$, add it in, replacing either of $6k, 12k$ if necessary.

This is a straightforward combination of the previous two shapes' rules, and again determines $A = V \times \lbrace k, 4k \rbrace$, and so the relative density in each rectangle is at most (again by Lemma 29)

$$\frac{H(\lbrace k, 4k \rbrace)}{H(\lbrace k, 2k, 4k, 3k, 6k, 12k \rbrace)} = \frac{15}{28}$$

Once again this generalizes to all $\lbrace 1, p, q \rbrace$ with $1 < p < q < p^2$ such that $p, q$ are relatively prime.

What about $q > p^2$? Like, for example, $B = \lbrace 1, 2, 5 \rbrace$?  

Let's revisit that after we figure out what's going on with lower density in the $\lbrace 1, 2, 3 \rbrace$ case.

---

### Lower Density

Remember that the greedy algorithm's construction for $A \perp \lbrace 1, 2, 3 \rbrace$ looked like this:

![greedy-123-blobs](./images/wip2/greedy-123-blobs.svg){:.img.centered}

Also make sure you've got Lemma 25 in the front of your mind. We want to compute $\tau(\lbrace 1, 2, 3 \rbrace)$, which is the maximum sum of inverses $H(T)$ over $T$ being a subset of our quarter plane (set of integers $2^i 3^j$ with $i, j \geq 0$) satisfying $T \perp \lbrace 1, 2, 3 \rbrace$. The maximum lower density of $A$ will be $(1 - 2^{-1})(1 - 3^{-1})\tau(\lbrace 1, 2, 3 \rbrace) = \frac{1}{3} \tau(\lbrace 1, 2, 3 \rbrace)$.

It was true of some simpler cases earlier in the article, and it is true here: the greedy construction is also optimal when it comes to the lower / logarithmic density of the set $A$. The proof, however, is not as straightforward, because it is not quite as obvious why $\tau(B)$ should be obtained by the greedy algorithm (compare to Lemma 26, where the fact that including $p^k$ is better than including all of $p^{k+1}, p^{k+2}, \ldots$ means greedy is always optimal).

> **Lemma 30.** If $T$ is a set of integers all of the form $2^i 3^j$ such that $T, 2T, 3T$ are disjoint, then $H(T) \leq \frac{3}{2}$. Therefore if $A \perp \lbrace 1, 2, 3 \rbrace$, then $\dinf(A) \leq \frac{1}{2}$.

_Proof._ This proof bears some resemblance to the ideas present in the previous section - split all the integers $2^i 3^j$ into nice sections in which we better understand how the elements of $T$ can fit together.

For every integer $k \geq 0$, write $Q_k$ for the set of all integers of the form $2^i 3^j$ with $i+j = k$, and then let $T_k = T \cap Q_k$. We're looking at diagonals of the quarter-plane:

![123-diagonals](./images/wip2/123-diagonals.svg){:.img.centered}

Here we have 

$$T = \lbrace 18, 24, 32, 81, 108, \ldots \rbrace$$

$$T_0 = T_1 = T_2 = \emptyset \qquad T_3 = \lbrace 18 \rbrace \qquad T_4 = \lbrace 24, 81 \rbrace$$

and so on. 

We'll be thinking in terms of pairs of diagonals $Q_{2k}$ and $Q_{2k+1}$. The strategy here is to obtain an upper bound on $H(T_{2k}) + H(T_{2k+1})$, and then add this over all $k \geq 0$ to obtain an upper bound on $H(T)$.

Because $T, 2T$, and $3T$ are all disjoint, we have

$$\begin{align*}
H(Q_{2k+1}) &\geq H(T_{2k+1}) + H(2T_{2k}) + H(3T_{2k})\\
&\geq H(T_{2k+1}) + \left(\frac{1}{2} + \frac{1}{3}\right)H(T_{2k})
\end{align*}$$

We can add $\left(1 - \frac{1}{2} - \frac{1}{3}\right)H(T_{2k})$ to both sides to obtain

$$H(Q_{2k+1}) + \left(1 - \frac{1}{2} - \frac{1}{3}\right)H(T_{2k}) \geq H(T_{2k+1}) + H(T_{2k})$$

There's a specific reason I am not simplifying these fraction sums yet, just trust me for now. Anyways, we see that to maximize the right hand side, we should attempt to maximize $H(T_{2k})$. 

Doing that is very easy - since it's just a single diagonal, we prioritize inclusion of smaller integers (so larger sum of inverses) by sliding integers downwards. We will these out as specific rules for improving the diagonal $T_{2k}$, but here's what it looks like:

![123-diagonal-slide](./images/wip2/123-diagonal-slide.svg){:.img.centered}

(The order is $T_4$ at top left, after one improvement at top right, after two improvements at bottom left, after three improvements at bottom right.)

Here are the rules to follow to increase $H(T_{2k})$:

> If $2^{2k}$ is not in $T_{2k}$, include it, perhaps replacing $2^{2k-1} 3^1$.  
> If $2^{2k-2}3^2$ is not in $T_{2k}$, include it, perhaps replacing $2^{2k-3} 3^3$.  
> If $2^{2k-4}3^{4}$ is not in $T_{2k}$, include it, perhaps replacing $2^{2k-5} 3^{5}$.  
> ...  
> If $3^{2k}$ is not in $T_{2k}$, include it. If we make it to this last rule, there will be nothing to replace.

At the end, $T_{2k}$ is maximized by including every $2^i 3^j$ with $i+j = 2k$ and $i, j$ both even.

In this case, we can see that $\left(\frac{1}{2} + \frac{1}{3}\right)H(T_{2k})$ is exactly equal to $H(Q_{2k+1})$ - just look at the bottom right of the above diagram, where the entire diagonal $Q_{5}$ is covered by $2T_4$ and $3T_4$.

Here's that inequality we're working with again:

$$H(Q_{2k+1}) + \left(1 - \frac{1}{2} - \frac{1}{3}\right)H(T_{2k}) \geq H(T_{2k+1}) + H(T_{2k})$$

And remember this holds for ANY of the pairs of diagonals $T_{2k}, T_{2k+1}$ we are examining. We want the loosest upper bound possible, which we get when $H(T_{2k})$ is maximized, but in that case the left hand side magically simplifies! We get

$$\max_T H(T_{2k}) \geq H(T_{2k+1}) + H(T_{2k})$$

So it seems that this loosest-possible upper bound is actually tight, since we can just let $T_{2k+1}$ be empty and then maximize $T_{2k}$, and the sum over both diagonals at once is still optimal.

That means $\tau(\lbrace 1, 2, 3 \rbrace) = \max H(T)$ is equal to the sum of $2^{-i}3^{-j}$ over $i, j$ even, which is just a product of two geometric series with a sum of $3/2$ as desired. $\proofqed$

> **Lemma 31.** If $1 < p < q$ are relatively prime and $T$ is a set of integers all of the form $p^i q^j$ such that $T, pT, qT$ are disjoint, then  
> 
$$H(T) \leq \frac{1}{(1-p^{-2})(1-q^{-2})}$$
> 
> Therefore if $A \perp \lbrace 1, p, q \rbrace$, then 
> 
$$\dinf(A) \leq \frac{1}{1+p^{-1}+q^{-1}+(pq)^{-1}}$$
> 
> This is achievable by a set $A$ which satisfies $A \perp \lbrace 1, p, q, pq \rbrace$.

_Proof._ The proof of Lemma 30 did not depend on the values $2, 3$. It's all the same. I guess the only thing to check is that $1 - p^{-1} - q^{-1} \geq 0$ since that was relevant to the inequality in the proof, but since $1 < p < q$ we're good. $\proofqed$

---

## $B = \lbrace 1, 3, 4, 12, 18 \rbrace$, the First Counterexample

The title is a slight spoiler but whatever, that's the main reason why this case is interesting anyways. After all this time, Conjecture 1 will die. It's very sad, but I think it is still interesting to study conditions under which Conjecture 1 still holds, and all of these finite cases are super cool anyways.

Here's what this set $B$ looks like in its natural habitat:

![greedy-1341218](./images/wip2/greedy-1341218.svg){:.img.centered}

This is what we get if we choose elements of $A$ greedily. Probably this will optimize lower density but we would still need to check that. The configuration above leads to a set $A$ with $\dsup(A) = \frac{36}{65} \approx 0.554$, compared to $H(B)^{-1} = \frac{18}{31} \approx 0.5806$.

Here is the first value, $t(9) = 3$, which is an improvement over the greedy way:

![first-improvement-1341218](./images/wip2/first-improvement-1341218.svg){:.img.centered}

In order to show that there exists some $A \perp B$ with $\dsup(A) > H(B)^{-1}$, we just need a few values $t(m_k) \geq k$ as witnesses (see Lemma 22). I'm obviously going to present the ones $m_k$ which are actually the minimal integers with $t(m_k) = k$, but you don't need to prove that for it to suffice for a lower bound on the upper density of $A$. 

To exceed $18/31$, it turns out that we need to compute all the $m_k \leq 864$, which amounts to eleven diagrams.  
We can avoid some of this though.

> **Lemma 32.** Suppose that there exists a certain sequence (finite or infinite) of witnesses $m_1, m_2, \ldots$ with $t(m_k) \geq k$ for each k, again each not necessarily minimal. We know already by Lemma 22 that there exists some $A \perp B$ with upper density at least 
> 
$$\dsup(A) \geq \prod_{p \in \PP_B} \left(1 - p^{-1} \right) \times \left(\frac{1}{m_1} + \frac{1}{m_2} + \ldots\right)$$
> 
> and write $\dsup_0$ for the right hand side above. Typically this is easy to calculate, in the case above we're going to use the known greedy algorithm construction.  
> 
> Now suppose we produce a few *even better* witnesses $n_{k_1}, n_{k_2}, n_{k_3}, \ldots$ each with $t(n_{k_i}) \geq k_i$. Then we just replace each $m_{k_i}$ with the corresponding $n_{k_i}$, and we get some $A \perp B$ with upper density at least
> 
$$\dsup(A) \geq \dsup_0 + \prod_{p \in \PP_B} \left(1 - p^{-1} \right) \times \sum_i \left(\frac{1}{n_{k_i}} - \frac{1}{m_{k_i}}\right)$$

Okay, so for $B = \lbrace 1, 3, 4, 12, 18 \rbrace$, the greedy algorithm produces the sequence $\lbrace m_k \rbrace$ of witnesses

$$1, 2, 16, 27, 32, 54, 256, 432, \ldots$$

Next up we will show that the third, fourth, seventh, and eighth of these are suboptimal and can be replaced. Below, you can see some diagrams which show $t(9) \geq 3, t(16) \geq 4, t(128) \geq 7, t(162) \geq 8$.

![witnesses-1341218-1](./images/wip2/witnesses-1341218-1.svg){:.img.centered}

![witnesses-1341218-2](./images/wip2/witnesses-1341218-2.svg){:.img.centered}

Therefore we have some $A \perp \lbrace 1, 3, 4, 12, 18 \rbrace$ such that

$$\begin{align*}\dsup(A) &\geq \frac{36}{65} + \frac{1}{3} \left(\frac{1}{9} - \frac{1}{16} + \frac{1}{16} - \frac{1}{27} + \frac{1}{128} - \frac{1}{256} + \frac{1}{162} - \frac{1}{432}\right) \\ &\geq \frac{2349793}{4043520} \approx 0.5811\end{align*}$$

This exceeds $H(B)^{-1}$ by about $4.8 \times 10^{-4}$. Conjecture 1 is dead.

By computation of all $n_k \leq 2^{23}$ (and using the same trick as above to boost our lower bound just a bit) we get that $\max \dsup(A)$ lives in the interval

$$0.58176314 < \max \dsup(A) < 0.58176398$$

and so $\max \dsup(A)$ starts $0.581763\ldots$

The simplest fraction in that interval is $772/1327$ but that's definitely just garbage.

### Lower Density

Again the greedy solution is optimal. Here's that again:

![greedy-1341218](./images/wip2/greedy-1341218.svg){:.img.centered}

> **Lemma 33.** Let $k$ be of the form $2^i 3^j$. The maximum sum $H(T)$ over subsets $T$ of either of the below shapes (the right one only under consideration if $k$ is even), satisfying $T \perp \lbrace 1, 3, 4, 12, 18 \rbrace$, is $\frac{3}{2k}$, from $T = \lbrace k, 2k \rbrace$.

![1341218-33-blank](./images/wip2/1341218-33-blank.svg){:.img.centered}

![1341218-33-blank](./images/wip2/1341218-33-filled.svg){:.img.centered}

_Proof._ The sum of $1/t$ over everything except $k, 2k$ is about $1.42/k$, which is worse than the achievable $3/(2k)$. That means we have to use at least one of them. If $2k \in T$, the only other members of $T$ could be $k, 4k, 18k, \frac{9}{2}k$. If we are to use only one of them, $k$ is preferable. The only way to use at least two of them is to use $4k$ and $\frac{9}{2}k$, and this is worse. 

If we use $k$, then we can only fit one more integer, and $2k$ is preferable. $\proofqed$

> **Lemma 34.** We have $\tau(\lbrace 1, 3, 4, 12, 18 \rbrace) = \frac{108}{65}$ and so $\max \dinf(A) = \frac{36}{65}$ which is achieved by the greedy solution from a while ago.

_Proof._ Maximize $H(T)$ in each of the displayed chunks according to Lemma 33. $\proofqed$  
(I simplified the shapes a little bit because the diagram was a little bit busy... but you get the idea.)

![1341218-34-dissection](./images/wip2/1341218-34-dissection.svg){:.img.centered}

By the way, notice that we can't just reason on $4 \times 3$ rectangles since the top right corner can be filled. That's the reason we had to do a slightly weirder thing to prove the results.

TODO $A \times B$ stuff

---

## $B = \lbrace 1, 2, 3, 4, 6, 8, 12, 18, 24, 36 \rbrace$

TODO

---

## Code

The code for this blog post is available nowhere.

[density1]: /blog/2023/04/13/density-gcds.html
[density2]: /blog/2023/04/18/dilations-primes.html
[saffari]: https://www.renyi.hu/~p_erdos/1979-10.pdf
[abel]: https://en.wikipedia.org/wiki/Abel%27s_summation_formula

[^ftnote_onedim_034]: Here the set of integers not divisible by $p$ has density $1 - \frac{1}{p}$, and we're taking the product of that set with $\lbrace 1, p^2, p^7, p^9, \ldots \rbrace$. See [Lemma 7][density1] again if you want.  
[^ftnote_onedim_check_2]: If $B$ is not one-dimensional, in other words it is not a subset of the powers of $p$, then the exact shape of the blobs we're tiling will depend on the relative sizes of the factors involved, and so the numbers $n_k$ may not always be the same powers of the same primes in the same order.  
[^ftnote_ihateinduction]: Induction is objectively the worst way to ever decide to prove a claim, because it almost never seems to give you any actual insight about why whatever thing you're proving is actually true. I'm very sorry I used it. I'm trying to replace this with a proof without induction which should not be that hard I'm just really tired thanks partly to SanguineChameleon's 20th birthday bash (my team placed 7th overall which wasn't so bad, it was a good time).  
[^ftnote_theorem]: I realize actually I haven't felt strongly that many of my things need to be theorems. I mean that's pretty clear since I'm up to 26 Lemmas or something in this series and only two Theorems after this one. I actually went and checked, in the first blog post in this series, I said something about "definitions that will make our theorems look nicer" and then proceeded to not give a single theorem the entire time, only Lemmas.  
[^ftnote_1pq]: Maybe this extends to certain cases where $p, q$ are not relatively prime, but the case where $p, q$ don't share any factors allows us to define the slices in the most natural way. Let $V$ be the integers divisible by neither of $p, q$, and then each slice is $A_v := A \cap \lbrace v \cdot p^i q^j \mid i, j \geq 0 \rbrace$. These slices are disjoint since if $v p^i q^j = w p^k q^l$, one side will have an extra factor of $p$ or $q$ so long as $(i, j) \neq (k, l)$, which would imply one of $p, q$ divides one of $v, w$ which is not true. Also, if $x = py$ (or $x = qy$, or $px = qy$) for $x, y$ in $A$, then $x, y$ belong to the same slice (every integer has a well defined $p,q$-free part, obtained by dividing out $p$ until you can't and then dividing out $q$ until you can't, and these equations imply they have the same $p,q$-free part, which is the factor in $V$ - this does not work for eg. $p = 4, q = 6$, since $12$ does not have a well defined $4,6$-free part).

---
