---
title: "Frostman Measures and Null Sets"
label: section:Frostman_Measures_and_Regularity
description: "Frostman measures, the mass distribution principle, and Frostman's lemma; how classical projection theorems use them; and new fractal dimensions (capacitary, Frostman, optimality) whose agreements separate analytic sets, measure regular sets, and sets with optimal oracles."
---

The {term}`Marstrand-Mattila Projection Theorem` (Theorem [%s](#theorem:marstrand_projection_original)) and its various refinements have historically been stated for Borel or {term}`analytic sets <Analytic set>` {cite:p}`Mat17; FFJ14`. Without some sort of hypothesis on the set, Stull already showed that the Axiom of Choice and the Continuum Hypothesis together could build a counterexample (see Theorem 23 of {cite:t}`Stu21`). 

But we also know that analyticity is too strong (at least, in the plane). The same conclusion holds for all {term}`weakly regular` sets {cite:p}`LS17`, and even more generally for every set with {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>` (Theorem [%s](#theorem:Marstrand_optimal_oracles)). How do these algorithmic hypotheses compare to the classical measure-theoretic conditions and conclusions of Marstrand–Mattila?

The classical proofs of Marstrand-Mattila employ special measures which, in some sense, spread their mass relatively evenly. Given the discussion in Section [%s](#section:Measures_and_Hausdorff_Dimension), it won't be too surprising that such a condition will connect back to {term}`measure regularity <Measure regular>` (see Definition [%s](#definition:measure_regular)). We will introduce two ways in which these so-called *{term}`Frostman measures <Frostman measure>`* can interact with a set $X$: the measure might *be entirely supported on* $X$; or, more weakly, it might dedicate at least some non-zero mass to $X$. Even weaker: an {term}`oracle <Oracle>` which computes the measure may be hard to improve upon at many points of $X$. On this page, we'll show how each scenario defines a fractal dimension, forming a chain:

$$
\begin{aligned}
\dim_{\operatorname{cap}} X \leq \dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X \leq \dim_{\operatorname{H}} X \leq \dim_{\operatorname{P}} X.
\end{aligned}
$$

Each inequality can be strict.

## Conventions

On this page, $\mu$ will always denote a {term}`finite Borel measure` on $\mathbb{R}^m$, and $\mu^*$ its associated {term}`Method I outer measure` from Section [%s](#section:Measures_and_Hausdorff_Dimension), given by
$$
\begin{aligned}
\mu^*(X) = \inf \set{\mu(B)}{\text{$B \supseteq X$ is Borel}}.
\end{aligned}
$$
Sets $X \subseteq \mathbb{R}^m$ will be arbitrary.

We'll use the phrase "$X$ is **visible** to $\mu$" as a shorthand for $\mu^*(X) > 0$. 

For any Borel set $B$, the {term}`restriction <Restriction>` $\mu \llcorner B$ (sending $E \mapsto \mu(B \cap E)$) is again a finite Borel measure. Notice that if $X \cap B$ is visible to $\mu$, then $X$ is visible to $\mu \llcorner B$: as any Borel $E \supseteq X$ has 
$$
(\mu \llcorner B)(E) = \mu(B \cap E) \geq \mu^*(X \cap B).
$$

If $K$ is a closed set which is [$\mu$-conull](<#term-Conull set>) (i.e., $\mu(\mathbb{R}^m \setminus K) = 0$), we say $\mu$ is **supported** in $K$.

Where it makes sense, we prefer to show *classical* geometric measure-theoretic proofs in this section. Effective versions of these results will follow in later sections.

## Frostman Measures

:::{prf:definition} Cf. Theorem 2.1 of {cite:t}`Mat17`; after {cite:t}`Fro35`
:label: definition:Frostman_measure
Let $s \geq 0$. A finite Borel measure $\mu$ on $\mathbb{R}^m$ is an **$s$-Frostman measure** if

$$
\begin{aligned}
\mu(B_\delta(x)) \leq^* \delta^s \qquad \text{for all $x \in \mathbb{R}^m$ and $\delta > 0$}.
\end{aligned}
$$
:::

Such Frostman measures are convenient to work with because their measure cannot concentrate too heavily on any single ball. That is, balls at every scale behave like ($\geq s$)-dimensional sets under $\mu$. 

:::{prf:example} Examples of Frostman measures
1. Lebesgue measure $\lambda$ restricted to $[0,1]^m$ is $m$-Frostman.
2. The uniform measure on the middle-thirds Cantor set is $(\log 2 / \log 3)$-Frostman.
3. Every finite Borel measure $\mu$ is $0$-Frostman.
4. Every $s$-Frostman measure is also $(s_-)$-Frostman for each $0 \leq s_- < s$.
5. Every $s$-Frostman measure has $\underline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \mu(x) \geq s$ for all $x$.
:::
:::{dropdown} Proof
1. Any open ball in $\mathbb{R}^m$ of radius $\delta$ has Lebesgue measure on the order of $\delta^m$.
2. Let $\mu_C$ denote the uniform (Cantor-Lebesgue) measure: it's the unique Borel probability measure assigning mass $2^{-k}$ to each of the $2^k$ stage-$k$ intervals of length $3^{-k}$. 
    
    Set $s := \log 2 / \log 3$, so that $3^{-s} = 2^{-1}$. For any $\delta < 1$, we may pick an appropriate level $k \in \omega$ with $3^{-(k+1)} \leq \delta < 3^{-k}$. Then the open interval $B_\delta(x)$ has length $2\delta < 2 \cdot 3^{-k}$. And since distinct stage-$k$ intervals of $C$ have length $3^{-k}$ and are separated by gaps of length at least $3^{-k}$, the interval $B_\delta(x)$ meets at most two of them. Hence
    $$
    \begin{aligned}
    \mu_C(B_\delta(x)) \leq 2 \cdot 2^{-k} = 2 \cdot 3^{-sk} = 2 \cdot 3^s \cdot \left(3^{-(k+1)}\right)^s \leq 4 \delta^s.
    \end{aligned}
    $$
3. Monotonicity gives $\mu(B_\delta(x)) \leq \mu(\mathbb{R}^m) \cdot \delta^0$ for any $x$ and $\delta > 0$.
4. This is clear but requires two cases. Let $\mu(B_\delta(x)) \leq C \delta^s$ for all $x$ and $\delta > 0$. If $\delta \leq 1$, then $\delta^s \leq \delta^{s_-}$, so $\mu(B_\delta(x)) \leq C \delta^{s_-}$, too. 

    But, if $\delta > 1$, then $s_- \geq 0$ and finiteness of $\mu$ give $\mu(B_\delta(x)) \leq \mu(\mathbb{R}^m) \leq \mu(\mathbb{R}^m) \cdot \delta^{s_-}$. Thus for all $\delta > 0$,
    $$
    \mu(B_\delta(x)) \leq \max\seq{C, \mu(\mathbb{R}^m)} \cdot \delta^{s_-}.
    $$
5. By Definition [%s](#definition:dyadic_local_dimension), it suffices to show $\mu(Q_r(x)) \leq^* 2^{-sr}$ for all $x$ and almost every $r$. Indeed, $Q_r(x) \subseteq B_{\sqrt{m} \cdot 2^{-r}}(x)$. Hence $\mu(Q_r(x)) \leq^* (\sqrt{m} \cdot 2^{-r})^s =^* 2^{-sr}$ for all $r$.
:::

### Energy

The Frostman condition is a worst-case bound over all balls. Often, satisfying this bound *on average* suffices.

:::{prf:definition} Cf. Definition 10 of {cite:t}`Rei08` and Section 2 of {cite:t}`Mat17`
:label: definition:s_energy
Let $s \geq 0$ and let $\mu$ be a finite Borel measure on $\mathbb{R}^m$. The **$s$-energy** of $\mu$ is

$$
\begin{aligned}
I_s(\mu) := \iint \frac{d\mu(x) \, d\mu(y)}{\norm{x - y}^s}.
\end{aligned}
$$
:::

Energy and the Frostman condition are interchangeable up to an arbitrarily small loss in the exponent $s$:

:::{prf:observation} Cf. Section 3.2 of {cite:t}`Rei08` and Section 2 of {cite:t}`Mat17`
:label: observation:energy_vs_frostman
Let $s \geq 0$ and let $\mu$ be a finite Borel measure on $\mathbb{R}^m$.

1. If $\mu$ is [$s$-Frostman](<#term-Frostman measure>) and $0 \leq s_- < s$, then $I_{s_-}(\mu) < +\infty$.
2. If $I_s(\mu) < +\infty$, then for every $C > 0$, the {term}`restriction` of $\mu$ to 
    $$
    F_C := \set{x \in \mathbb{R}^m}{\int \norm{x - y}^{-s} \, d\mu(y) \leq C}
    $$ 
    is $s$-Frostman, and these sets exhaust $\mu$-almost every point as $C \to +\infty$.
:::
:::{dropdown} Proof
1. Fix $x \in \mathbb{R}^m$. Since $s > s_- \geq 0$, $\mu$ has no atoms. Decomposing the integral in $y$ outside the unit ball and over the half-open dyadic shells within the unit ball gives:
    $$
    \begin{aligned}
    \int \norm{x - y}^{-s_-} d\mu(y) &= \int_{\norm{x - y} \geq 1} \underbrace{\norm{x - y}^{-s_-}}_{\leq 1} d\mu(y) + \sum_n \int_{\norm{x - y} \in [2^{-n - 1}, 2^{-n})} \underbrace{\norm{x - y}^{-s_-}}_{\leq 2^{(n + 1)s_-}} d\mu(y)\\
    &\leq \mu(\mathbb{R}^m) + \sum_n 2^{(n + 1)s_-} \cdot \mu\left(B_{2^{-n}}(x)\right)\\
    &\leq \mu(\mathbb{R}^m) + C \cdot 2^{s_-} \sum_n 2^{-n(s - s_-)} < +\infty,
    \end{aligned}
    $$
    where $C$ is the Frostman constant of $\mu$ and the geometric series converges since $s_- < s$. Integrating this uniform bound over $x$ against the finite measure $\mu$ yields $I_{s_-}(\mu) < +\infty$.
2. Each $F_C$ is Borel, as the integral in its definition is lower semicontinuous. Since $I_s(\mu) < +\infty$, the integral is finite for $\mu$-almost every $x$, so the sets $F_C$ exhaust $\mu$-almost every point as $C \to +\infty$. 
    
    Now take any open ball $B_\delta(x)$. It suffices to only consider those $B_\delta(x)$ intersecting $F_C$. Pick $x_0 \in B_\delta(x) \cap F_C$. Every $y \in B_\delta(x)$ has $\norm{x_0 - y} < 2\delta$, so $x_0 \in F_C$ implies
    $$
    \begin{aligned}
    C \geq \int_{B_\delta(x)} \frac{d\mu(y)}{\norm{x_0 - y}^s} \geq (2\delta)^{-s} \cdot \mu(B_\delta(x)) \geq (2\delta)^{-s} \cdot (\mu \llcorner F_C)(B_\delta(x)),
    \end{aligned}
    $$
    giving $(\mu \llcorner F_C)(B_\delta(x)) \leq (2^s C) \delta^s$.
:::

### The Mass Distribution Principle

That the Frostman exponent $s$ bounds {term}`Hausdorff dimension` from below is well known. And by the second part of Observation [%s](#observation:energy_vs_frostman), the same goes for energy:

:::{prf:lemma} Mass Distribution Principle; Cf. Theorem 9 of {cite:t}`Rei08`
:label: lemma:mass_distribution_principle
Let $s > 0$, let $\mu$ be a finite Borel measure on $\mathbb{R}^m$, and suppose $X \subseteq \mathbb{R}^m$ is {term}`visible` to $\mu$. If either

1. $\mu$ is [$s$-Frostman](<#term-Frostman measure>), or
2. $\mu$ has finite [$s$-energy](#term-energy),

then $\mathcal{H}^s(X) > 0$. In particular, $\dim_{\operatorname{H}} X \geq s$.
:::

:::{dropdown} Proof
1. **Assuming $\mu$ is $s$-Frostman**:

    Take an arbitrary cover of $X$ by sets $X_n$ of diameters $d_n$. Any non-empty $X_n$ with $d_n = 0$ is a singleton, which is [$\mu$-null](<#term-Null set>) since $s > 0$. Each of the other $X_n$ lies in an open ball $B_n$ of radius $2 d_n$ centered at one of its points, so $\mu(B_n) \leq^* (2 d_n)^s$. The union of these balls and singletons is a Borel set containing $X$. So, by the definition of $\mu^*$ and the {term}`subadditivity <Subadditivity>` of $\mu$:
    $$
    \begin{aligned}
    0 < \mu^*(X) \leq \sum_n \mu(B_n) \leq^* 2^s \cdot \sum_n d_n^s.
    \end{aligned}
    $$
    Hence the $s$-dimensional weight of every cover of $X$ is bounded below by a positive constant multiple of $\mu^*(X)$.

2. **Assuming $\mu$ has finite $s$-energy**:

    Let $F_n$ be the Borel sets from the second part of Observation [%s](#observation:energy_vs_frostman) with $C = n$, so that $\bigcup_n F_n$ is $\mu$-conull and each $\mu \llcorner F_n$ is $s$-Frostman. By the countable subadditivity of $\mu^*$,
    $$
    0 < \mu^*(X) \leq \mu\p{\mathbb{R}^m \setminus \bigcup_n F_n} + \sum_n \mu^*(X \cap F_n) = \sum_n \mu^*(X \cap F_n),
    $$
    so $X \cap F_n$ is visible to $\mu$ for some $n$. Hence $X$ is visible to the $s$-Frostman measure $\mu \llcorner F_n$, and the first part applies.
:::

By Corollary [%s](#corollary:effective_vs_dyadic_local_dimension), if $\mu$ is $s$-Frostman, then for every oracle $A$, $\mu$-almost every $x$ has $\dim^A(x) \geq s$. So, for each oracle, a Frostman measure supplies many points which look at least $s$-dimensional with respect to that oracle. If $X$ is visible to $\mu$, then $X$ cannot avoid such points. Taking $A$ to be a {term}`Hausdorff oracle` for $X$, some $x \in X$ has $\dim_{\operatorname{H}} X \geq \dim^A(x) \geq s$.

## Frostman's Lemma

The {term}`mass distribution principle` turns a measure into a lower bound on dimension. {term}`Frostman's lemma` embodies the converse.

:::{prf:theorem} Frostman's Lemma; Cf. Theorem 2.1 of {cite:t}`Mat17` and Theorem 18 of {cite:t}`Rei08`
:label: theorem:Frostman_lemma
Let $K \subseteq \mathbb{R}^m$ be compact and $s > 0$. 

If $\mathcal{H}^s(K) > 0$, then there is a non-zero [$s$-Frostman measure](<#term-Frostman measure>) $\mu$ {term}`supported` in $K$.
:::

:::{dropdown} Proof sketch
The classical proof (Cf. Theorem 2.1 of {cite:t}`Mat17`) constructs $\mu$ as a weak-$*$ limit of measures $\mu_r$ supported in $K$ (after rescaling $K \subseteq (0, 1)^m$). At depth $r$, start by placing a point mass of weight $2^{-sr}$ inside each {term}`dyadic cube` $Q \in \mathcal{Q}^m_r$ meeting $K$, then work upward from depth $r - 1$ to $0$, scaling down the mass inside any cube $Q \in \mathcal{Q}^m_n$ whenever it exceeds $2^{-sn}$. Every point of $K$ remains in a maximal cube of exact mass $2^{-sn}$, so the total mass $\mu_r(K)$ stays uniformly bounded away from $0$ by a constant multiple of the Method I outer measure $\mathcal{H}^{\rho_s}_{\operatorname{I}}(K) > 0$. By weak-$*$ compactness on $K$, a subsequential limit $\mu$ is non-zero, supported in $K$, and inherits the $s$-Frostman bound on balls from the dyadic bound $\mu_r(Q) \leq 2^{-sn}$.
:::

## Capacitary Dimension

Analyticity usually finds its way into classical proofs via Frostman's lemma: if $X$ is analytic and $0 < s < \dim_{\operatorname{H}} X$, then Theorem [%s](#theorem:compact_non_null_compact_s_set_subset) supplies a compact $K \subseteq X$ with $0 < \mathcal{H}^s(K) < +\infty$, and Frostman's lemma [%s](#theorem:Frostman_lemma) places an $s$-Frostman measure on $K$. Thus, *an analytic set carries Frostman measures of every exponent below its Hausdorff dimension*. This motivates the following fractal dimension notion for arbitrary sets:

:::{prf:definition} 
:label: definition:capacitary_dimension
The **capacitary dimension** of $X \subseteq \mathbb{R}^m$ is

$$
\begin{aligned}
\dim_{\operatorname{cap}} X := \sup \set{\dim_{\operatorname{H}} K}{\text{$K \subseteq X$ is compact}}.
\end{aligned}
$$

Call $X$ **capacitary regular** if $\dim_{\operatorname{cap}} X = \dim_{\operatorname{H}} X$.
:::

Recall from Proposition [%s](#proposition:hausdorff_g_delta_hull) that we can always enlarge $X$ to a $G_\delta$ set of the same Hausdorff dimension. Similarly, Proposition [%s](#proposition:packing_borel_hull) says we can always enlarge $X$ to an $F_{\sigma \delta}$ set of the same {term}`packing dimension`. We ask: how much dimension can we retain if we insist on finding a Borel *subset* of $X$?

:::{prf:observation}
:label: observation_capacitary_dimension_from_F_sigma_subsets
In $\mathbb{R}^m$ we have

$$
\begin{aligned}
\max_{\substack{F \subseteq X\\ F \text{ is } F_\sigma}}\dim_{\operatorname{H}} F
= \dim_{\operatorname{cap}} X
&\leq \dim_{\operatorname{H}} X
= \min_{\substack{G \supseteq X\\ G \text{ is } G_\delta}}\dim_{\operatorname{H}} G,\\
\sup_{\substack{K \subseteq X\\ K \text{ is compact}}}\dim_{\operatorname{P}} K = \max_{\substack{F \subseteq X\\ F \text{ is } F_\sigma}}\dim_{\operatorname{P}} F
&\leq \dim_{\operatorname{P}} X
= \min_{\substack{G \supseteq X\\ G \text{ is } F_{\sigma \delta}}}\dim_{\operatorname{P}} G.
\end{aligned}
$$
:::

:::{dropdown} Proof
To prove the first claim regarding Hausdorff dimension, recall that every $F_\sigma$ set in $\mathbb{R}^m$ is a countable union of compact sets. Countable stability says that any such $F \subseteq X$ has dimension at most $\dim_{\operatorname{cap}} X$. Conversely, take compact $K_n \subseteq X$ whose dimensions tend to $\dim_{\operatorname{cap}} X$. Their union attains the maximum.

The second claim regarding packing dimension follows by the same argument.
:::

In fact, we could equivalently replace $F_\sigma$ by Borel in the maxima over $F \subseteq X$ above. Indeed, every Borel subset of $X$ is {term}`analytic <Analytic set>`, so by Theorem [%s](#theorem:Sigma_0_2_subsets_dimension) it contains an $F_\sigma$ subset preserving both fractal dimensions.

We take the label *capacitary* from the literature (Cf. Definition 12 of {cite:t}`Rei08`), where this dimension is instead defined through capacities, or measures of the size of a set through the best-distributed measure it can carry.

:::{prf:definition} Cf. Definition 11 of {cite:t}`Rei08`
:label: definition:s_capacity
Let $s \geq 0$ and $X \subseteq \mathbb{R}^m$. The **[$s$-capacity](#term-capacity)** of $X$ is

$$
\begin{aligned}
C_s(X) := \sup_\mu \set{\frac{1}{I_s(\mu)}}{\text{$\mu$ is a Borel probability measure supported in some compact $K \subseteq X$}},
\end{aligned}
$$

where $I_s(\mu)$ is the $s$-energy from Definition [%s](#definition:s_energy).
:::

In particular, $C_s(X) > 0$ exactly when some non-zero measure supported in a compact subset of $X$ has finite $s$-energy.

:::{prf:proposition} Cf. Theorem 13 of {cite:t}`Rei08` and Theorem 2.2 of {cite:t}`Mat17`
:label: proposition:capacitary_dimension_via_capacity
For every $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{cap}} X = \sup\set{s \geq 0}{C_s(X) > 0}.
\end{aligned}
$$
:::

:::{dropdown} Proof
($\leq$): If $0 \leq s < \dim_{\operatorname{cap}} X$, pick a compact $K \subseteq X$ and some $s_+$ with $s < s_+ < \dim_{\operatorname{H}} K$, so that $\mathcal{H}^{s_+}(K) = +\infty$. Frostman's lemma [%s](#theorem:Frostman_lemma) gives a non-zero $(s_+)$-Frostman measure $\mu$ supported in $K$, and $I_s(\mu) < +\infty$ by the first part of Observation [%s](#observation:energy_vs_frostman). Thus, $\mu$ normalized witnesses $C_s(X) > 0$ by Definition [%s](#definition:s_capacity).

($\geq$): If $C_s(X) > 0$ for some $s > 0$, then by Definition [%s](#definition:s_capacity) we may fix a probability measure $\mu$ supported in some compact $K \subseteq X$ with $I_s(\mu) < +\infty$. Since $K$ is visible to $\mu$, the second part of the mass distribution principle [%s](#lemma:mass_distribution_principle) gives $\dim_{\operatorname{H}} K \geq s$. By Definition [%s](#definition:capacitary_dimension), $\dim_{\operatorname{cap}} X \geq s$.
:::

Under the Axiom of Determinacy, every set is {term}`capacitary regular`. Indeed, for every $0 < s < \dim_{\operatorname{H}} X$, there is a compact $K \subseteq X$ with $\dim_{\operatorname{H}} K \geq s$ by Corollary 1 of {cite:t}`CFJ20`.

In contrast, under the Axiom of Choice, some sets can be highly capacitary irregular. The [Bernstein set](https://en.wikipedia.org/wiki/Bernstein_set) counterexample discussed in Section [%s](#section:Measures_and_Hausdorff_Dimension) exemplifies this: any Bernstein set $X \subset [0,1]$ has full outer Lebesgue measure, so $\dim_{\operatorname{H}} X = 1$. Yet each of its compact subsets is countable, so $\dim_{\operatorname{cap}} X = 0$. The complement $[0,1] \setminus X$ is also a Bernstein set, so {term}`capacitary dimension` is not even finitely stable: $[0,1]$ is the union of two sets of capacitary dimension $0$.

## Frostman Dimension

While a set may not carry a Frostman measure, the mass distribution principle [%s](#lemma:mass_distribution_principle) only asks that the set be visible to the measure in order to conclude something about its Hausdorff dimension. This suggests the following new fractal dimension definition.

:::{prf:definition}
:label: definition:frostman_dimension
The **Frostman dimension** of $X \subseteq \mathbb{R}^m$ is

$$
\begin{aligned}
\dim_{\operatorname{Frost}} X := \sup \set{s \geq 0}{\text{$X$ is visible to some $s$-Frostman measure}}.
\end{aligned}
$$

Call $X$ **Frostman regular** if $\dim_{\operatorname{Frost}} X = \dim_{\operatorname{H}} X$.
:::

Immediately, we can situate this fractal dimension amongst the others:

:::{prf:proposition}
:label: proposition:capacitary_vs_frostman_regular
For every $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{cap}} X \leq \dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{H}} X.
\end{aligned}
$$
:::

:::{dropdown} Proof
For the left inequality: if $0 < s < \dim_{\operatorname{cap}} X$, pick a compact $K \subseteq X$ with $\dim_{\operatorname{H}} K > s$, so that $\mathcal{H}^s(K) = +\infty$. Frostman's lemma [%s](#theorem:Frostman_lemma) gives a non-zero $s$-Frostman measure $\mu$ supported in $K$. Any Borel $B \supseteq X$ also contains $K$, so 
$$
\mu(B) \geq \mu(K) = \mu(\mathbb{R}^m) > 0.
$$ 
Hence, $X$ is visible to $\mu$.

The right inequality is just the mass distribution principle [%s](#lemma:mass_distribution_principle).
:::

Once again, combining Theorem [%s](#theorem:compact_non_null_compact_s_set_subset) and Frostman's lemma [%s](#theorem:Frostman_lemma) implies every analytic set is {term}`Frostman regular`. Since Hausdorff dimension may not exceed the ambient dimension in Euclidean space, so too will every set with positive outer Lebesgue measure be Frostman regular: with $\dim_{\operatorname{Frost}} X = \dim_{\operatorname{H}} X = m$. 

In particular, a Bernstein set $X \subset [0,1]$ has
$$
\dim_{\operatorname{cap}} X = 0 < 1 = \dim_{\operatorname{Frost}} X.
$$

Moreover, unlike capacitary dimension, {term}`Frostman dimension` is countably stable. Indeed, $\mu^*$ is an outer measure, so $\mu^*\p{\bigcup_n X_n} \leq \sum_n \mu^*(X_n)$. If the union is visible to an $s$-Frostman measure, then so is some $X_n$, so $\dim_{\operatorname{Frost}} \bigcup_n X_n = \sup_n \dim_{\operatorname{Frost}} X_n$.

Recall from Section [%s](#section:Measures_and_Hausdorff_Dimension) that for a {term}`metric outer measure` $\mu$ with $\mu(X) > 0$,

$$
\begin{aligned}
\overline{\dim}_{\operatorname{H}}(\mu \llcorner X) = \inf \set{\dim_{\operatorname{H}}(X \setminus N)}{\text{$N \subseteq X$ is $\mu$-null}},
\end{aligned}
$$ 

where $\mu \llcorner X$ denotes the restriction of $\mu$ to $X$ sending $E \mapsto \mu(X \cap E)$. Both Frostman dimension and this one ask the same thing of a measure: after discarding its {term}`null sets <Null set>`, how much of the dimension of $X$ is left? Frostman dimension asks this of Frostman measures on $X$ only, while $\overline{\dim}_{\operatorname{H}}(\mu \llcorner X)$ asks it of any metric outer measure on $X$. In fact, their answers agree: Frostman regularity is exactly {term}`Hausdorff measure regularity <Hausdorff measure regular>` from Definition [%s](#definition:measure_regular).

:::{prf:theorem}
:label: theorem:frostman_regular_iff_measure_regular
For every nonempty $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{Frost}} X = \max_\mu \set{\overline{\dim}_{\operatorname{H}}(\mu \llcorner X)}{0 < \mu(X) < +\infty},
\end{aligned}
$$

where the maximum is taken over all metric outer measures $\mu$ on $\mathbb{R}^m$.

In particular, $X$ is {term}`Frostman regular` if and only if $X$ is {term}`Hausdorff measure regular`.
:::

:::{dropdown} Proof
($\leq$): If $\dim_{\operatorname{Frost}} X = 0$, pick any $x_0 \in X$; then $\delta_{x_0}^*$ is a metric outer measure with $0 < \delta_{x_0}^*(X) = 1 < +\infty$ and $\overline{\dim}_{\operatorname{H}}(\delta_{x_0}^* \llcorner X) = 0$. Otherwise, take a sequence $0 < s_n < \dim_{\operatorname{Frost}} X$ with $s_n \to \dim_{\operatorname{Frost}} X$. By definition, we may fix $s_n$-Frostman probability measures $\mu_n$ with $\mu_n^*(X) > 0$. Define the metric outer measure 
$$
\mu := \sum_n 2^{-n-1} \mu_n^*.
$$
Of course, it satisfies: $0 < \mu(X) \leq 1$. We claim that this $\mu$ attains the maximum on the RHS of the theorem statement. Indeed, let $N \subseteq X$ be $\mu$-null. Then, $N$ must be $\mu_n^*$-null for every $n$. Then, by subadditivity:
$$
\mu_n^*(X \setminus N) = \mu_n^*(X) > 0.
$$
Lemma [%s](#lemma:mass_distribution_principle) (applied to $X \setminus N$ and $\mu_n$) then gives $\dim_{\operatorname{H}}(X \setminus N) \geq s_n$ for every $n$. This implies $\overline{\dim}_{\operatorname{H}}(\mu \llcorner X) \geq \dim_{\operatorname{Frost}} X$.

($\geq$): Take any metric outer measure $\mu$ with $0 < \mu(X) < +\infty$, and let $0 < s < \overline{\dim}_{\operatorname{H}}(\mu \llcorner X)$. We'll produce an $s$-Frostman measure to which $X$ is visible. 

As justified in the proof of Lemma [%s](#lemma:improvement_set_null), $\mu \llcorner X$ is a finite Borel measure. Let us gather points where $\mu \llcorner X$ exhibits certain behaviors on their associated dyadic rational cubes.

$$
\begin{aligned}
D &:= \set{x \in X}{(\mu \llcorner X)(Q_r(x)) > 2^{-sr} \text{ for infinitely many } r}, \text{ and}\\
F_n &:= \set{x \in \mathbb{R}^m}{(\mu \llcorner X)(Q_r(x)) \leq 2^{-sr} \text{ for all } r \geq n}.
\end{aligned}
$$

Every $x \in D$ has $\underline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} (\mu \llcorner X)(x) \leq s$, so $\dim_{\operatorname{H}} D \leq s$ by the first part of Theorem [%s](#theorem:dyadic_Billingsley). And we note that each $F_n$ is Borel (being a countable intersection of unions of dyadic cubes), and $X \setminus D \subseteq \bigcup_n F_n$.

If $(\mu \llcorner X)(F_n) = 0$ for every $n$, then $N := X \setminus D$ would be a $\mu$-null subset of $X$ with $\dim_{\operatorname{H}}(X \setminus N) = \dim_{\operatorname{H}} D \leq s$, contradicting our choice of $s$. 

So, fix $n \in \omega$ with $(\mu \llcorner X)(F_n) > 0$. We claim that $\mu \llcorner (X \cap F_n)$ is $s$-Frostman. Any ball of radius $\delta \in (2^{-r-1}, 2^{-r}]$ with $r \geq n$ meets at most $3^m$ cubes from $\mathcal{Q}^m_r$. Each of those cubes which meets $F_n$ has $(\mu \llcorner X)$-measure at most $2^{-sr} < (2\delta)^s$, while the rest are $(\mu \llcorner (X \cap F_n))$-null. Likewise, for any ball $B_\delta(x)$ of larger radius $\delta > 2^{-n}$, we have by finiteness:
$$
(\mu \llcorner(X \cap F_n))(B_\delta(x)) \leq \mu(X) \leq (2^{sn} \cdot \mu(X)) \cdot \delta^s.
$$

Finally, every Borel $B \supseteq X$ has 
$$
(\mu \llcorner (X \cap F_n))(B) = \mu(X \cap F_n) = (\mu \llcorner X)(F_n) > 0,
$$
so $X$ is visible to $\mu \llcorner (X \cap F_n)$.
:::

This gives another classical explanation of Stull's original measure criterion (Corollary [%s](#corollary:Stull_measure_conditions)) but via Frostman measures: these types of measure regularity hypotheses apply exactly when $X$ is visible to Frostman measures of every exponent below $\dim_{\operatorname{H}} X$.

## Frostman Measures and Projections

Our aim is to apply Frostman measures to the standard projection results. We'll begin by working in the plane using orthogonal projections $p_\theta$ as we did in Section [%s](#section:Optimal_Oracles_via_Kolmogorov_Complexity). 

Given a finite Borel measure $\mu$ on $\mathbb{R}^2$, we can define its **projection** in direction $\theta$ as the measure $\mu_\theta$ on $\mathbb{R}$ defined by $\mu_\theta(E) := \mu(p_\theta^{-1}(E))$. 

Now, suppose a planar set $X \subseteq \mathbb{R}^2$ is visible to a Frostman measure $\mu$. For every $\theta$, $p_\theta X$ is visible to $\mu_\theta$:

$$
\begin{aligned}
\mu_\theta^*(p_\theta X) \geq \mu^*(X) > 0,
\end{aligned}
$$

as the preimage of a Borel set containing $p_\theta X$ is a Borel set containing $X$. Thus, whenever $\mu_\theta$ remains well distributed over $\mathbb{R}$ (like how $\mu$ is on $X$), the mass distribution principle forces $p_\theta X$ to be large.

Equipped with this argument, we see that having a Frostman measure on a set is very powerful.

### Energy and the Dimension of Projections

Energy is a convenient quantity in our studies as it behaves well under projections. For any $0 < s < 1$ and any $0 \neq x \in \mathbb{R}^2$, we have $p_\theta(x) = \norm{x} \cos(\theta - \arg x)$. Consider the integral expression:

$$
\begin{aligned}
\int_0^\pi \frac{d\theta}{\abs{p_\theta(x)}^s} = \frac{c_s}{\norm{x}^s}, \qquad \text{where } c_s := \int_0^\pi \frac{d\theta}{\abs{\cos \theta}^s} < +\infty.
\end{aligned}
$$

Substituting $x \mapsto x - y$ and integrating against $\mu \times \mu$ yields

```{math}
:label: equation:energy_of_projections
\begin{aligned}
\int_0^\pi I_s(\mu_\theta) \, d\theta = c_s \cdot I_s(\mu) \qquad (0 < s < 1).
\end{aligned}
```

This is a result about averages: if $\mu$ has finite $s$-energy, then so does $\mu_\theta$ for almost every $\theta$. This computation, due to {cite:t}`Kau68` (see Section 2 of {cite:t}`FFJ14` or the proof of Theorem 3.1 in {cite:t}`Mat17`), supports us in proving a variant of the planar Marstrand-Mattila Projection Theorem.

:::{prf:theorem} Generalization of Theorem 3.1(1) of {cite:t}`Mat17`
:label: theorem:projections_frostman_regular
For every $X \subseteq \mathbb{R}^2$ and almost every $\theta \in [0, \pi]$,
$$
\begin{aligned}
\dim_{\operatorname{H}}(p_\theta X) \geq \min \seq{\dim_{\operatorname{Frost}} X, 1}.
\end{aligned}
$$
:::

:::{dropdown} Proof
The $\dim_{\operatorname{Frost}} X = 0$ case is trivial. Now, fix $0 < s < \min\seq{\dim_{\operatorname{Frost}} X, 1}$, and take an $(s_+)$-Frostman measure $\mu$ for $s_+ > s$ to which $X$ is visible. 

Then $I_s(\mu) < +\infty$ by the first part of Observation [%s](#observation:energy_vs_frostman), so by ([%s](#equation:energy_of_projections)), $I_s(\mu_\theta) < +\infty$ for almost every $\theta$. For each such $\theta$, we have
 
$$
\mu_\theta^*(p_\theta X) \geq \mu^*(X) > 0,
$$

so the second part of Lemma [%s](#lemma:mass_distribution_principle), applied to $\mu_\theta$ and $p_\theta X$, gives $\dim_{\operatorname{H}}(p_\theta X) \geq s$.

Doing this for a sequence $0 < s_n \nearrow \min\seq{\dim_{\operatorname{Frost}} X, 1}$ and intersecting the resulting full-measure sets of $\theta \in [0, \pi]$ gives a full-measure set of directions on which $\dim_{\operatorname{H}}(p_\theta X) \geq \min\seq{\dim_{\operatorname{Frost}} X, 1}$.
:::

Since $p_\theta$ is {term}`Lipschitz <Lipschitz continuous>` and maps into $\mathbb{R}$, we always have $\dim_{\operatorname{H}}(p_\theta X) \leq \min\seq{\dim_{\operatorname{H}} X, 1}$. So for Frostman regular sets, and in particular for analytic sets, this recovers the planar case of Theorem [%s](#theorem:marstrand_projection_original).

For Frostman regular sets (a.k.a., Hausdorff measure regular sets by Theorem [%s](#theorem:frostman_regular_iff_measure_regular)), we already had this conclusion: they must have optimal Hausdorff oracles by the second part of Theorem [%s](#theorem:optimal_oracles_sufficient), and Theorem [%s](#theorem:Marstrand_optimal_oracles) applies. But the above proof is purely classical.

### The Fourier Transform and the Measure of Projections

Marstrand's theorem has a second half (see Theorem 1.1 of {cite:t}`FFJ14`): if a planar $X$ is analytic with $\dim_{\operatorname{H}} X > 1$, then $p_\theta X$ has positive Lebesgue measure for almost every $\theta$. Our energy average equation ([%s](#equation:energy_of_projections)) requires $s < 1$, so it's not useful towards proving this. The standard proof, which also goes back to {cite:t}`Kau68`, instead uses the **Fourier transform** of a finite Borel measure,

$$
\begin{aligned}
    \widehat{\mu}(\xi) := \int e^{-2 \pi i (\xi \cdot x)} \, d\mu(x).
\end{aligned}
$$

Let's highlight three facts about $\widehat{\mu}$ (Cf. Sections 2 and 3 of {cite:t}`Mat17`, where they are stated for measures with compact support).

1. *Energy is a weighted $L^2$ norm of the Fourier transform*: on $\mathbb{R}^m$ and for $0 < s < m$, there is a constant $c$ with 
    $$
    I_s(\mu) = c \int \abs{\widehat{\mu}(\xi)}^2 \norm{\xi}^{s - m} d\xi.
    $$
2. *Projecting a measure restricts its Fourier transform to a line*: writing $e_\theta := (\cos\theta, \sin\theta)$, we can see by definition that $\widehat{\mu_\theta}(\tau) = \widehat{\mu}(\tau \cdot e_\theta)$ for every $\tau \in \mathbb{R}$.
3. *A measure with an $L^2$ Fourier transform is {term}`absolutely continuous` with respect to Lebesgue measure*: if a finite Borel measure $\mu$ on $\mathbb{R}$ has $\widehat{\mu} \in L^2$, then $\mu \ll \lambda$.

For a finite Borel measure $\mu$ on $\mathbb{R}^2$ with compact support, integrating the second fact in polar coordinates and then applying the first fact with $s = 1$ and $m = 2$ gives:

```{math}
:label: equation:L2_iff_finite_1_energy
\begin{aligned}
    \int_0^\pi \int_{\mathbb{R}} \abs{\widehat{\mu_\theta}(\tau)}^2 \, d\tau \, d\theta = \int_{\mathbb{R}^2} \abs{\widehat{\mu}(\xi)}^2 \norm{\xi}^{-1} \, d\xi = \frac{ I_1(\mu)}{c}.
\end{aligned}
```

So if $I_1(\mu) < +\infty$, equation ([%s](#equation:L2_iff_finite_1_energy)) implies $\widehat{\mu_\theta} \in L^2$ for (Lebesgue) almost every $\theta$. Hence, by the third fact, $\mu_\theta \ll \lambda$, too.

:::{prf:theorem} Cf. Theorem 3.1(2) of {cite:t}`Mat17`
:label: theorem:projections_measure_part
If $X \subseteq \mathbb{R}^2$ has $\dim_{\operatorname{Frost}} X > 1$, then $\lambda^*(p_\theta X) > 0$ for almost every $\theta \in [0, \pi]$.
:::

:::{dropdown} Proof
Suppose there is an $s$-Frostman measure $\mu$ with $s > 1$ and $\mu^*(X) > 0$. By countable subadditivity, $\mu^*(X \cap \overline{B}_n(0)) > 0$ for some closed ball $\overline{B}_n(0)$. So, replacing $\mu$ with the $s$-Frostman measure $\mu \llcorner \overline{B}_n(0)$, we may assume that $\mu$ has compact support. 

Then $I_1(\mu) < +\infty$ by the first part of Observation [%s](#observation:energy_vs_frostman), so $\mu_\theta \ll \lambda$ for almost every $\theta$. 

But, for any such $\theta$, any $\lambda$-null Borel set $B \supseteq p_\theta X$ would have
$$
\mu_\theta(B) \geq \mu^*(X) > 0 = \lambda(B),
$$
contradicting $\mu_\theta \ll \lambda$.
:::

## Optimality Dimensions

Each of the above results has asked that $X$ be visible to some {term}`Frostman measure`. Having {term}`optimal oracles <Optimal oracle>` asks for even less. Recall the {term}`improvement sets <Improvement set>` $N_X(A, B, \varepsilon)$ from Definition [%s](#definition:improvement_set).

:::{prf:definition}
:label: definition:optimality_dimension
Let $X \subseteq \mathbb{R}^m$. Its **Hausdorff** and **packing optimality dimensions** are defined respectively as:

$$
\begin{aligned}
\dim_{\operatorname{opt}} X &:= \sup_{A} \inf_{B, \, \varepsilon > 0} \dim_{\operatorname{H}}\p{X \setminus N_X(A, B, \varepsilon)},\\
\operatorname{Dim}_{\operatorname{opt}} X &:= \sup_{A} \inf_{B, \, \varepsilon > 0} \dim_{\operatorname{P}}\p{X \setminus N_X(A, B, \varepsilon)},
\end{aligned}
$$
where $A$ and $B$ range over all oracles.

Call $X$ **Hausdorff optimality regular** if $\dim_{\operatorname{opt}} X = \dim_{\operatorname{H}} X$, and **packing optimality regular** if $\operatorname{Dim}_{\operatorname{opt}} X = \dim_{\operatorname{P}} X$.
:::

Intuitively, {term}`optimality dimension` measures how much of the dimension of $X$ a single oracle $A$ can protect against every additional oracle $B$. Of course, this is at most all of $X$ itself. In fact, we can place each optimality dimension in two chains amongst the rest, and achieve the supremum in the definition.

:::{prf:proposition}
:label: proposition:optimality_dimension_properties
Let $X \subseteq \mathbb{R}^m$ be nonempty.

1. A single {term}`oracle` $A$ attains both $\dim_{\operatorname{opt}} X$ and $\operatorname{Dim}_{\operatorname{opt}} X$.
2. $\dim_{\operatorname{opt}} X \leq \dim_{\operatorname{H}} X$ and $\operatorname{Dim}_{\operatorname{opt}} X \leq \dim_{\operatorname{P}} X$.
3. $\dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X \leq \operatorname{Dim}_{\operatorname{opt}} X$.
4. $X$ is {term}`Hausdorff optimality regular <Optimality regular>` if and only if $X$ has {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>`. Similarly, $X$ is {term}`packing optimality regular <Optimality regular>` if and only if it has {term}`optimal packing oracles <Optimal packing oracle>`.
:::

:::{dropdown} Proof
1. Just as in the first part of Theorem [%s](#theorem:optimal_oracles_closure) (Cf. Lemma 5 of {cite:t}`Stu21`), for any oracles $A$, $A'$, and $B$, and any $\varepsilon > 0$,
    $$
    N_X(A \oplus A', B, \varepsilon) \subseteq N_X(A, A' \oplus B, \varepsilon / 2),
    $$
    so $X \setminus N_X(A, A' \oplus B, \varepsilon / 2) \subseteq X \setminus N_X(A \oplus A', B, \varepsilon)$. Thus, the infimum can only grow when $A$ is replaced by a join $A \oplus A'$. It suffices to join a sequence of oracles whose infima approach the supremum.

2. Both bounds follow immediately from $X \setminus N_X(A, B, \varepsilon) \subseteq X$. 

3. Let $\mu$ be an $s$-Frostman measure with $s > 0$ to which $X$ is visible. Lemma [%s](#lemma:improvement_set_null) applied to the metric outer measure $\mu^*$ yields an oracle $A$ for which $N_X(A, B, \varepsilon)$ is $\mu^*$-null for every $B$ and $\varepsilon > 0$. Then, by subadditivity, $\mu^*(X \setminus N_X(A, B, \varepsilon)) = \mu^*(X) > 0$. So, the mass distribution principle [%s](#lemma:mass_distribution_principle) gives $\dim_{\operatorname{H}}(X \setminus N_X(A, B, \varepsilon)) \geq s$.

4. For either dimension, Observation [%s](#observation:dimension_zero_optimal_oracles) handles the dimension zero case. 

    For positive dimensions, attainment makes the equality equivalent to having an oracle that leaves a full-dimensional remainder after every improvement set is deleted. 
    
    By the second part of Proposition [%s](#proposition:witness_condition_is_free), this says exactly that $A$ is {term}`fit <Fit oracle>` for $X$, which the first part of Proposition [%s](#proposition:witness_condition_is_free) identifies with $X$ having the corresponding optimal oracles.
:::

In algorithmic terms, for an $s$-Frostman measure $\mu$, an oracle which {term}`lower-semicomputes <Lower-semicomputable>` $\mu$ on $\mathcal{Q}^m$ cannot be improved at $\mu$-almost every point (see Lemmas [%s](#lemma:coding_bound_from_measure) and [%s](#lemma:measure_bound_almost_everywhere)), and removing the $\mu$-null set from $X$ on which the oracle can be improved still leaves a set of dimension at least $s$.

:::{prf:proposition}
:label: proposition:compact_versus_upper_dimensions_versus_optimality_dimension
Let $X \subseteq \mathbb{R}^m$ be nonempty. Then
$$
\begin{aligned}
\sup_{\substack{K \subseteq X \\ K \text{ compact}}} \dim_{\operatorname{H}} K &\leq \max_\mu \overline{\dim}_{\operatorname{H}}(\mu \llcorner X) \leq \dim_{\operatorname{opt}} X,\\
\sup_{\substack{K \subseteq X \\ K \text{ compact}}} \dim_{\operatorname{P}} K &\leq \max_\mu \overline{\dim}_{\operatorname{P}}(\mu \llcorner X) \leq \operatorname{Dim}_{\operatorname{opt}} X,
\end{aligned}
$$
where $\mu$ ranges over metric outer measures assigning $0 < \mu(X) < + \infty$.
:::
Note that the middle term for the Hausdorff variant is Frostman dimension, by Theorem [%s](#theorem:frostman_regular_iff_measure_regular).

:::{dropdown} Proof
For each dimension, the first inequality follows from the fact that each nonempty compact $K \subseteq X$ is both Hausdorff and packing measure regular (by Proposition [%s](#proposition:analytic_measure_regular)). Restricting a metric outer measure witnessing the corresponding measure regularity for $K$ to just $K$ itself, we see that a deletion of a {term}`null set` from $X$ leaves a subset of $K$ of full dimension. 

For the second inequality, let $(\mu_n)_n$ represent an interleaving of two sequences of metric outer measures approaching the Hausdorff and packing middle suprema in the claim. Put
$$
\overline{\mu} := \sum_n 2^{-n - 1} \frac{\mu_n \llcorner X}{\mu_n(X)}.
$$
We have that $\overline{\mu}(X) = 1$ by normalization. And any $\overline{\mu}$-null subset of $X$ must be null for each $\mu_n$. So, both
$$
\overline{\dim}_{\operatorname{H}}(\overline{\mu} \llcorner X) \geq \sup_\mu \overline{\dim}_{\operatorname{H}}(\mu \llcorner X) \quad \text{and} \quad \overline{\dim}_{\operatorname{P}}(\overline{\mu} \llcorner X) \geq \sup_\mu \overline{\dim}_{\operatorname{P}}(\mu \llcorner X).
$$

Finally, Lemma [%s](#lemma:improvement_set_null) gives an oracle whose improvement sets are all $\overline{\mu}$-null. The second inequality thus comes out from restricting the deletions of null sets to just these improvement sets.
:::

To clarify: having optimal Hausdorff oracles is not simply Hausdorff measure regularity in disguise. The inequality $\dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X$ can be maximally strict.

:::{prf:proposition} Cf. Theorem 7.6 of {cite:t}`Zin12`
:label: proposition:universally_null_example
Assuming the Axiom of Choice, for every $m \geq 1$ there exists $X \subseteq \mathbb{R}^m$ with

$$
\begin{aligned}
\dim_{\operatorname{Frost}} X = 0 < m = \dim_{\operatorname{opt}} X = \operatorname{Dim}_{\operatorname{opt}} X.
\end{aligned}
$$

In particular, $X$ has both {term}`optimal Hausdorff <Optimal Hausdorff oracle>` and {term}`packing oracles <Optimal packing oracle>`, yet is neither {term}`Hausdorff <Hausdorff measure regular>` nor {term}`packing measure regular`.
:::

:::{dropdown} Proof
Call a set $X \subseteq \mathbb{R}^m$ **universally null** if $\mu^*(X) = 0$ for every atomless finite Borel measure $\mu$ on $\mathbb{R}^m$. Under the Axiom of Choice (in ZFC), Theorem 7.6 of {cite:t}`Zin12` shows that every analytic set in $\mathbb{R}^m$ contains a {term}`universally null` subset of the same Hausdorff dimension; in particular, there is a universally null $X \subseteq \mathbb{R}^m$ with $\dim_{\operatorname{H}} X = m$.

Any $s$-Frostman measure with $s > 0$ has no atoms, so it assigns $X$ zero outer measure. Hence $\dim_{\operatorname{Frost}} X = 0$. So, $X$ is not Frostman regular. By Theorem [%s](#theorem:frostman_regular_iff_measure_regular), this is the same as saying $X$ is not Hausdorff measure regular.

Nor is $X$ packing measure regular. Take some metric outer measure $\nu$ assigning $0 < \nu(X) < +\infty$, and let $\tau$ denote the restriction of $\nu \llcorner X$ to just Borel sets. This $\tau$ is a finite Borel measure on $\mathbb{R}^m$ whose point masses lie in a countable set $S$. The restriction of $\tau$ to $\mathbb{R}^m \setminus S$ is thus atomless, so universal nullity gives $\nu(X \setminus S) \leq \tau^*(X \setminus S) = 0$. Deleting $X \setminus S$ thus leaves a countable set. So, both {term}`upper dimensions <Dimensions of a measure>` of $\nu \llcorner X$ are zero.

On the other hand, $m = \dim_{\operatorname{H}} X \leq \dim_{\operatorname{P}} X \leq m$, so $X$ is {term}`weakly regular` and thus has optimal oracles of both kinds by the fifth part of Theorem [%s](#theorem:optimal_oracles_sufficient). Finally, Proposition [%s](#proposition:optimality_dimension_properties), 

$$
\dim_{\operatorname{opt}} X = \dim_{\operatorname{H}} X = m = \dim_{\operatorname{P}} X = \operatorname{Dim}_{\operatorname{opt}} X.
$$
:::

In particular, weak regularity supplies optimal oracles even for sets which lose all their dimension under the deletion of $\mu$-null sets (constituting another proof of Theorem [%s](#theorem:frostman_regular_iff_measure_regular)). We've shown a genuinely different route not explained by the regularities-via-Frostman measures described here.

The remaining inequality $\dim_{\operatorname{opt}} X \leq \dim_{\operatorname{H}} X$ is strict for the sets of Theorem [%s](#theorem:optimal_oracles_AC_CH), assuming the Axiom of Choice and the Continuum Hypothesis.

{term}`Hausdorff optimality dimension <Optimality dimension>` is exactly the quantity which Stull's algorithmic proof of the planar Marstrand-Mattila Projection Theorem uses.

:::{prf:theorem} Cf. Theorem 22 of {cite:t}`Stu21`
:label: theorem:Marstrand_optimality_dimension
For every $X \subseteq \mathbb{R}^2$ and almost every $\theta \in [0, \pi]$,

$$
\begin{aligned}
\dim_{\operatorname{H}}(p_\theta X) \geq \min \seq{\dim_{\operatorname{opt}} X, 1}.
\end{aligned}
$$
:::

:::{dropdown} Proof
Let $s := \dim_{\operatorname{opt}} X$. If $s = 0$, the claim is trivial, so assume $s > 0$. By Proposition [%s](#proposition:optimality_dimension_properties), fix an oracle $A$ attaining $\dim_{\operatorname{opt}} X$, and let $\theta \in [0, \pi]$ be ML-random relative to $A$ (which holds for almost every $\theta$). Let $A_\theta$ be a {term}`Hausdorff oracle` for $p_\theta X$, and fix $\varepsilon > 0$. Since $\dim_{\operatorname{H}}(X \setminus N_X(A, \theta \oplus A_\theta, \varepsilon)) \geq s$, the {term}`Point-to-Set Principle` (Theorem [%s](#theorem:PTS_for_H_dimension)) {term}`relativized <Relativization>` to $A \oplus \theta \oplus A_\theta$ supplies a point $x \in X \setminus N_X(A, \theta \oplus A_\theta, \varepsilon)$ satisfying both
$$
\begin{aligned}
\dim^{A, \theta, A_\theta}(x) \geq s - \varepsilon \qquad \text{and} \qquad (\forall^\infty r)\brk{K^{A, \theta, A_\theta}_r(x) \geq K^A_r(x) - \varepsilon r}.
\end{aligned}
$$

From here, Stull's proof of Theorem 22 of {cite:t}`Stu21` (Theorem 24 of {cite:t}`Stu21_arxiv`) finishes the argument verbatim: his proof never uses that $A$ is a Hausdorff oracle for $X$, invoking optimality only to produce such a point $x$, and then applying the pointwise projection bound of {cite:t}`LS17` (Theorem 21 of {cite:t}`Stu21`) to force $\dim^{A, \theta, A_\theta}(p_\theta x)$ arbitrarily close to $\min\seq{s, 1}$ as $\varepsilon \to 0$. Since $A_\theta$ is a Hausdorff oracle for $p_\theta X$,
$$
\begin{aligned}
\dim_{\operatorname{H}}(p_\theta X) \geq \dim^{A_\theta}(p_\theta x) \geq \dim^{A, \theta, A_\theta}(p_\theta x),
\end{aligned}
$$
and letting $\varepsilon \to 0^+$ yields $\dim_{\operatorname{H}}(p_\theta X) \geq \min\seq{s, 1}$.
:::

By Proposition [%s](#proposition:optimality_dimension_properties), this theorem contains both Theorem [%s](#theorem:Marstrand_optimal_oracles) and Theorem [%s](#theorem:projections_frostman_regular). By contrast, we are not aware of any analogous extension of the measure half (Theorem [%s](#theorem:projections_measure_part)) from $\dim_{\operatorname{Frost}} X > 1$ to $\dim_{\operatorname{opt}} X > 1$—or to sets with optimal Hausdorff oracles.

## Comparing the Dimensions

Let's collect the chain of inequalities we've developed here.

:::{prf:theorem}
:label: theorem:four_dimensions
For every $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{cap}} X &\leq \dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X \leq \dim_{\operatorname{H}} X \leq \dim_{\operatorname{P}} X,\\
\dim_{\operatorname{cap}} X &\leq \dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X \leq \operatorname{Dim}_{\operatorname{opt}} X \leq \dim_{\operatorname{P}} X.
\end{aligned}
$$
:::

Under the Axiom of Choice, the first two inequalities in Theorem [%s](#theorem:four_dimensions) may be strict. Additionally under the Continuum Hypothesis, so may the separations between each optimality dimension and its corresponding fractal dimension. Meanwhile, the separation of Hausdorff and packing dimensions can even be exhibited by compact sets. 

Finally, these chains remain separate because there is no way in general to order $\dim_{\operatorname{H}}$ and $\operatorname{Dim}_{\operatorname{opt}}$. In one direction, there exists a compact set $X$ having packing dimension strictly greater than Hausdorff dimension and, by Theorem [%s](#theorem:optimal_oracles_sufficient), necessarily having optimal packing oracles:
$$
\dim_{\operatorname{H}} X < \dim_{\operatorname{P}} X = \operatorname{Dim}_{\operatorname{opt}} X.
$$
In the other direction, under $\mathsf{AC + CH}$, the construction in Corollary [%s](#corollary_optimality_regularity_under_set_theory_axioms) gives
$$
\dim_{\operatorname{opt}} X = \operatorname{Dim}_{\operatorname{opt}} X = 0 < \dim_{\operatorname{H}} X < \dim_{\operatorname{P}} X = m.
$$

We've also shown how:

- Analytic sets are {term}`capacitary regular`.
- {term}`Frostman regularity <Frostman regular>` matches {term}`Hausdorff measure regularity <Hausdorff measure regular>`. 
- Frostman regularity drives classical proofs of both halves of the planar Marstrand–Mattila theorem (Theorems [%s](#theorem:projections_frostman_regular) and [%s](#theorem:projections_measure_part)). 

On this page, we have explored how fractal dimension via {term}`Frostman measures <Frostman measure>` compares to that via optimal oracles. Looking at Theorem [%s](#theorem:four_dimensions), the classical measure-theoretic picture offered on this page sits entirely on the left end of this chain of inequalities.

Compare the forms of Frostman and Hausdorff optimality dimension (where we appeal to the alternative characterization in Theorem [%s](#theorem:frostman_regular_iff_measure_regular) of Frostman dimension in terms of upper Hausdorff dimension):

$$
\begin{aligned}
\dim_{\operatorname{Frost}} X &= \max_{\mu(X) \in (0, \infty)} \inf_{\mu(N) = 0} \dim_{\operatorname{H}}(X \setminus N),\\
\dim_{\operatorname{opt}} X &= \max_{A} \inf_{B, \, \varepsilon > 0} \dim_{\operatorname{H}}\bigl(X \setminus N_X(A, B, \varepsilon)\bigr).
\end{aligned}
$$

Each involves evaluating the Hausdorff dimension of the remainder of $X$ after subtracting a null set. While $N$ may be an arbitrary $\mu$-null set when evaluating Frostman dimension, $N$ ranges over a much narrower family of "improvement sets" $N_X(A, B, \varepsilon)$ when evaluating optimality dimension. 

Using the oracle from the third part of Proposition [%s](#proposition:optimality_dimension_properties) (in which $A$ lower-semicomputes $\mu$), it holds that $N_X(A, B, \varepsilon)$ is $\mu$-null. This yielded $\dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X$. But Proposition [%s](#proposition:universally_null_example) shows that restricting the allowed deletions genuinely enlarges the class of regular sets.

It is from this perspective that we say: it is apparent that any classical characterization of optimal oracles will have to make sense of this discrepancy in which null sets we subtract.
