---
title: "Optimal Oracles via Kolmogorov Complexity"
label: section:Optimal_Oracles_via_Kolmogorov_Complexity
description: "Stull's optimal oracles via Kolmogorov complexity, equivalent full-dimensional forms, which sets have them, and the connection to Marstrand's projection theorem."
---

By the {term}`Point-to-Set principles <Point-to-Set Principle>` (Theorems [%s](#theorem:PTS_for_H_dimension) and [%s](#theorem:PTS_for_Packing_dimension)), a single {term}`oracle` $A$ can witness both {term}`Hausdorff <Hausdorff dimension>` and {term}`packing dimensions <Packing dimension>` for a nonempty set $X \subseteq \mathbb{R}^m$ (simply join a {term}`Hausdorff oracle` and a {term}`packing oracle`): 
$$
\dim_{\operatorname{H}} X = \sup_{x \in X} \dim^A(x) \quad \text{and} \quad \dim_{\operatorname{P}} X = \sup_{x \in X} \operatorname{Dim}^A(x).
$$

Such oracles are upward closed (with respect to {term}`Turing-reducibility <Turing reducible>`): so the equalities hold even after joining onto $A$ some extra oracle $B$. In this sense, $A$ is relatively "optimal" for $X$. But, adding extra oracle strength can only *decrease* the {term}`effective dimensions <Effective dimension>`. *A priori*, we do not have strong claims about the savings $K^A_r(x) - K^{A, B}_r(x)$ as the precision level grows. 

In {cite:t}`Stu21`, D. Stull asked that $A$ not only witness the point-to-set principles for a set, but also that $A$ prevent extra oracle strength from leading to big complexity savings at almost every precision level and for at least *one* point of nearly full effective dimension. Such an oracle would be even more "optimal" for $X$. His original motivation was the {term}`Marstrand-Mattila Projection Theorem` (Theorem [%s](#theorem:marstrand_projection_original)) over $\mathbb{R}^2$: while its classical proof asks $X$ be {term}`analytic <Analytic set>`, Stull showed the conclusion holds for the broader class of sets with {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>`: see Theorem [%s](#theorem:Marstrand_optimal_oracles).

In this chapter, we work over Euclidean space $\mathbb{R}^m$. Assessing whether $X \subseteq \mathbb{R}^m$ has optimal oracles really only makes sense if $X$ is nonempty.

## Optimal Oracles

The following is Stull's original, algorithmic information theoretic definition for *{term}`optimal oracles <Optimal oracle>`*. 

:::{prf:definition} Definitions 3 and 26 of {cite:t}`Stu21`
:label: definition:optimal_oracles
An oracle $A$ is an **optimal Hausdorff oracle** for $X$ if:

1. $A$ is a Hausdorff oracle for $X$; and
2. for every oracle $B$ and every $\varepsilon > 0$, there is a point $x \in X$ such that $\dim^{A, B}(x) \geq \dim_{\operatorname{H}} X - \varepsilon$ and
    $$
    \begin{aligned}
    (\forall^\infty r) \brk{K^{A, B}_r(x) \geq K^A_r(x) - \varepsilon r}.
    \end{aligned}
    $$



An oracle $A$ is an **optimal packing oracle** for $X$ if:

1. $A$ is a packing oracle for $X$; and
2. for every oracle $B$ and every $\varepsilon > 0$, there is a point $x \in X$ such that $\operatorname{Dim}^{A, B}(x) \geq \dim_{\operatorname{P}} X - \varepsilon$ and
    $$
    \begin{aligned}
    (\forall^\infty r) \brk{K^{A, B}_r(x) \geq K^A_r(x) - \varepsilon r}.
    \end{aligned}
    $$
:::

We say that $X$ **has optimal Hausdorff (or, packing) oracles** if there exists an optimal Hausdorff (resp. packing) oracle for $X$.

Notice that for either notion of optimal oracles, the second condition asks only for a single point whose complexity the additional oracle $B$ can't reduce by a linear amount at almost every precision. It turns out that this is equivalent to asking the same for *many* such points—that is, removing the points where $B$ *can* linearly improve on $A$ should leave a full-dimensional subset of $X$. Let's collect those "improvable" points into a set.

:::{prf:definition}
:label: definition:improvement_set
For oracles $A$, $B$, and $\varepsilon > 0$, the **improvement set** of $X$ is

$$
\begin{aligned}
N_X(A, B, \varepsilon) := \set{x \in X}{(\exists^\infty r) \brk{K^{A, B}_r(x) < K^A_r(x) - \varepsilon r}}.
\end{aligned}
$$
:::

:::{prf:proposition} Propositions 4 and 27 of {cite:t}`Stu21`
:label: proposition:full_dimensional_preservation
Let $A$ be an {term}`oracle` and $\dim_{\operatorname{H}} X > 0$. Then $A$ is an {term}`optimal Hausdorff oracle` for $X$ if and only if $A$ is a {term}`Hausdorff oracle` for $X$ and $\dim_{\operatorname{H}}(X \setminus N_X(A, B, \varepsilon)) = \dim_{\operatorname{H}} X$ for every oracle $B$ and every $\varepsilon > 0$.

An analogous statement holds for {term}`optimal packing oracles <Optimal packing oracle>`, replacing all occurrences of $\dim_{\operatorname{H}}$ with $\dim_{\operatorname{P}}$.
:::

:::{dropdown} Proof
Let $s := \dim_{\operatorname{H}} X$, and fix an oracle $B$ and $\varepsilon > 0$.

($\impliedby$): Applying the Point-to-Set Principle (Theorem [%s](#theorem:PTS_for_H_dimension)) to $X \setminus N_X(A, B, \varepsilon)$ yields:

$$
0 < s = \dim_{\operatorname{H}}(X \setminus N_X(A, B, \varepsilon)) \leq \sup_{x \in X \setminus N_X(A, B, \varepsilon)} \dim^{A, B}(x).
$$

So $X \setminus N_X(A, B, \varepsilon)$ has elements $x$ with $\dim^{A, B}(x) \geq s - \varepsilon$, each of which serves the second condition in Definition [%s](#definition:optimal_oracles).

($\implies$): Suppose instead that $d := \dim_{\operatorname{H}}(X \setminus N_X(A, B, \varepsilon)) < s$. Then let $C$ be a Hausdorff oracle for $X \setminus N_X(A, B, \varepsilon)$ and fix $0 < \delta < \min\seq{\varepsilon, s - d}$. 

The second condition of Definition [%s](#definition:optimal_oracles), applied to the additional oracle $B \oplus C$ and tolerance $\delta$, guarantees $\exists x \in X$ with $\dim^{A, B, C}(x) \geq s - \delta$ and

$$K^{A, B, C}_r(x) \geq K^A_r(x) - \delta r \quad (\forall^\infty r).$$

Does $x \stackrel{?}{\in} N_X(A, B, \varepsilon)$? If so, then for infinitely many $r \in \omega$,

$$
\begin{aligned}
K^A_r(x) - \delta r \leq K^{A, B, C}_r(x) \leq^+ K^{A, B}_r(x) < K^A_r(x) - \varepsilon r,
\end{aligned}
$$

a contradiction to $\delta < \varepsilon$. Otherwise, $x \in X \setminus N_X(A, B, \varepsilon)$, so by the Point-to-Set Principle (Theorem [%s](#theorem:PTS_for_H_dimension)),
$$
s - \delta \leq \dim^{A, B, C}(x) \leq \dim^C(x) \leq d,
$$ 
a contradiction to $d < s - \delta$.

The proof for optimal packing oracles follows the same form.
:::

We can't ask much more from the statement of Proposition [%s](#proposition:full_dimensional_preservation).

:::{prf:observation}
:label: observation:improvement_set_observations
Let $A$ be an {term}`oracle` and $X \subseteq \mathbb{R}^m$.

1. **No single point may serve every additional oracle:** if the dimension of $X$ is positive, no $x \in X$ witnesses the second condition of Definition [%s](#definition:optimal_oracles) for every oracle $B$ and $\varepsilon > 0$.
2. **Few points can have their complexity under $A$ always preserved:** for every $\varepsilon > 0$,
    $$
    \dim_{\operatorname{H}} \p{X \setminus \bigcup_B N_X(A, B, \varepsilon)} \leq \dim_{\operatorname{P}} \p{X \setminus \bigcup_B N_X(A, B, \varepsilon)} \leq \varepsilon.
    $$
    In particular, when $A$ is optimal and $X$ has positive dimension, although each $X \setminus N_X(A, B, \varepsilon)$ is full-dimensional (for $\varepsilon$ bounded by the dimension of $X$), the {term}`improvement sets <Improvement set>` $N_X(A, B, \varepsilon)$ must vary with $B$.
:::

:::{dropdown} Proof
1. Taking $B := x$ gives $\dim^{A, x}(x) = \operatorname{Dim}^{A, x}(x) = 0$, which precludes $x$ from serving against itself whenever $\varepsilon < \dim_{\operatorname{H}} X$.
2. Fix $\varepsilon > 0$. The condition $x \notin N_X(A, x, \varepsilon)$ implies
    $$
    K^A_r(x) \leq K^{A, x}_r(x) + \varepsilon r \leq^+ K(r) + \varepsilon r\quad (\forall^\infty r),
    $$
    so $\dim^A(x) \leq \operatorname{Dim}^A(x) \leq \varepsilon$. That already shows that every $x \in X$ avoiding $N_X(A, B, \varepsilon)$ for all $B$ (i.e., lying in $X \setminus \bigcup_B N_X(A, B, \varepsilon)$) has $\operatorname{Dim}^A(x) \leq \varepsilon$. Applying the Point-to-Set Principle for packing dimension (Theorem [%s](#theorem:PTS_for_Packing_dimension)) gives the desired bound.
:::

Additionally, Proposition [%s](#proposition:full_dimensional_preservation) ignores dimension zero sets. That case is trivial.

:::{prf:observation}
:label: observation:dimension_zero_optimal_oracles

1. Every nonempty $X \subseteq \mathbb{R}^m$ with $\dim_{\operatorname{H}} X = 0$ has {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>`.
2. Every nonempty $X \subseteq \mathbb{R}^m$ with $\dim_{\operatorname{P}} X = 0$ has {term}`optimal packing oracles <Optimal packing oracle>`.
:::

:::{dropdown} Proof
Take $x_0 \in X$ and a Hausdorff oracle $A_0$ for $X$. Put $A := A_0 \oplus x_0$, which is still a Hausdorff oracle for $X$.

Fix $B$ and $\varepsilon > 0$. Trivially, $\dim^{A, B}(x_0) \geq 0 = \dim_{\operatorname{H}} X$. Since $A$ computes $x_0$, we have for all but finitely many $r \in \omega$ that:
$$
K^{A, B}_r(x_0) \geq 0 \geq K(r) - \varepsilon r \geq^+ K^A_r(x_0) - \varepsilon r.
$$

The proof for packing dimension is analogous.
:::

## Known Results

The following are results of {cite:t}`Stu21` related to having optimal oracles. First, closure under natural operations on oracles and sets.

:::{prf:theorem} Lemmas 5, 28, and 30, Observations 6 and 29, and Proposition 7 of {cite:t}`Stu21`
:label: theorem:optimal_oracles_closure

1. If $A$ is an {term}`optimal Hausdorff oracle` for $X$, then so is $A \oplus B$ for every {term}`oracle` $B$.
2. If $Y \subseteq X$ has $\dim_{\operatorname{H}} Y = \dim_{\operatorname{H}} X$ and $Y$ has optimal Hausdorff oracles, then $X$ has optimal Hausdorff oracles.
3. If $X = \bigcup_{n \in \omega} X_n$ and each $X_n$ has optimal Hausdorff oracles, then $X$ has optimal Hausdorff oracles.

Analogous statements hold for {term}`optimal packing oracles <Optimal packing oracle>` under $\dim_{\operatorname{P}}$.
:::

Oracles can encode information about measures by, for instance, encoding countably much information on how they assign measure to sets. The following result by D. Stull uses this idea to find a strong enough oracle making $N_X(A, B, \varepsilon)$ $\mu$-null.

:::{prf:lemma} Cf. Lemma 12 of {cite:t}`Stu21`
:label: lemma:improvement_set_null
Let $\mu$ be a metric outer measure on $\mathbb{R}^m$ with $0 < \mu(X) < +\infty$. Then there exists an {term}`oracle` $A$ such that for every oracle $B$ and every $\varepsilon > 0$, the set $N_X(A, B, \varepsilon)$ is [$\mu$-null](<#term-Null set>). Namely, any oracle $A$ which {term}`lower-semicomputes <Lower-semicomputable>` $Q \mapsto (\mu \llcorner X)(Q)$ on the {term}`dyadic cubes <Dyadic cube>` $\mathcal{Q}^m$ suffices.
:::

:::{dropdown} Proof
We claim that any oracle $A$ which can lower-semicompute the map $\mu \llcorner X$ on the domain $\mathcal{Q}^m$ suffices.

Since $\mu$ is metric, every Borel set is $\mu$-measurable, so $\mu \llcorner X$ defines a finite Borel measure on $\mathbb{R}^m$. By Lemma [%s](#lemma:coding_bound_from_measure) applied to $\nu = \mu \llcorner X$, there is a constant $c$ such that for all $x \in \mathbb{R}^m$ and all $r \gg 1$,

$$
\begin{aligned}
K^A_r(x) \leq -\log \left[(\mu \llcorner X)(Q_r(x)) \right] + c \log r.
\end{aligned}
$$

By Lemma [%s](#lemma:measure_bound_almost_everywhere) applied to $\nu = \mu \llcorner X$ relative to $A \oplus B$, after enlarging $c$, for $(\mu \llcorner X)$-almost every $x$ (call the exceptional set $E$) and all sufficiently large $r$ we have 
$$
K^{A, B}_r(x) \geq -\log\left[(\mu \llcorner X)(Q_r(x)) \right] - c \log r.
$$ 
Thus,
$$
K^{A, B}_r(x) \geq K^A_r(x) - 2c \log r \geq K^A_r(x) - \varepsilon r
$$ 
for all large $r$, so $x \notin N_X(A, B, \varepsilon)$. 

The exceptional set $E$ is $(\mu \llcorner X)$-null, so 
$$
\mu(N_X(A, B, \varepsilon)) \leq \mu(X \cap E) = (\mu \llcorner X)(E) = 0.
$$
:::

:::{prf:theorem} Cf. Theorems 13 and 33, Lemmas 15, 17, 32, 34 and Corollary 14 of {cite:t}`Stu21`
:label: theorem:optimal_oracles_sufficient
For nonempty $X \subseteq \mathbb{R}^m$ we have the following sufficient conditions.

For either Hausdorff or packing variants:
1. Every {term}`measure regular` set has {term}`optimal oracles <Optimal oracle>`.
2. Every {term}`gauge regular` set has optimal oracles. 

For $s > 0$:

3. Every {term}`s-set` has {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>`.
4. Every set with $\mathcal{P}^s(X) \in (0, +\infty)$ has {term}`optimal packing oracles <Optimal packing oracle>`.

The rest have both optimal Hausdorff and packing oracles:

5. Every {term}`weakly regular` set has both kinds of optimal oracles.
6. Every compact set has both kinds of optimal oracles.
7. Every $F_\sigma$ set has both kinds of optimal oracles.
8. Every {term}`analytic set` has both kinds of optimal oracles.
:::

:::{dropdown} Proof
Many of these are simple consequences of the others. Let $X \subseteq \mathbb{R}^m$ be the set in question. By Observation [%s](#observation:dimension_zero_optimal_oracles), we may assume $\dim_{\operatorname{H}} X > 0$.

1. **Measure regular sets:**

    Let $\mu$ witness the (Hausdorff/packing) measure regularity of $X$. Let $A$ be both an oracle guaranteed by Lemma [%s](#lemma:improvement_set_null) for $\mu$ and $X$ as well as strong enough to witness the corresponding point-to-set principle for $X$.

    So, for fixed oracle $B$ and $\varepsilon > 0$, Lemma [%s](#lemma:improvement_set_null) implies the set $N_X(A, B, \varepsilon)$ is $\mu$-null. Since $X$ is measure regular,
    $$
    \dim_{\operatorname{H}}(X \setminus N_X(A, B, \varepsilon)) = \dim_{\operatorname{H}} X \quad \text{and} \quad \dim_{\operatorname{P}}(X \setminus N_X(A, B, \varepsilon)) = \dim_{\operatorname{P}} X.
    $$
    Proposition [%s](#proposition:full_dimensional_preservation) now implies $A$ is an optimal (Hausdorff/packing) oracle for $X$.

2. **Gauge regular sets:**

    By Proposition [%s](#proposition:gauge_regular_implies_regular), every (Hausdorff/packing) gauge regular set is (Hausdorff/packing) measure regular.

3. **$s$-sets:**

    Every $s$-set is {term}`Hausdorff gauge regular`, as witnessed by the gauge $h_s$.

4. **Sets with $0 < \mathcal{P}^s(X) < +\infty$**:

    Every such set is {term}`packing gauge regular`, as witnessed by the gauge $h_s$.

5. **Weakly regular sets:**

    Let $s := \dim_{\operatorname{H}} X = \dim_{\operatorname{P}} X$. We claim that the join $A_{\operatorname{H}} \oplus A_{\operatorname{P}}$ of any {term}`Hausdorff oracle` $A_{\operatorname{H}}$ and any {term}`packing oracle` $A_{\operatorname{P}}$ for $X$ is itself an optimal Hausdorff oracle for $X$. 

    It's obvious by the {term}`Point-to-Set Principle` (Theorem [%s](#theorem:PTS_for_H_dimension)) that the more powerful oracle $A_{\operatorname{H}} \oplus A_{\operatorname{P}}$ is still a Hausdorff oracle for $X$.

    Now fix an oracle $B$ and $\varepsilon > 0$. Apply the Point-to-Set Principle again but to the oracle $A_{\operatorname{H}} \oplus A_{\operatorname{P}} \oplus B$ to pick an $x \in X$ with $\dim^{A_{\operatorname{H}}, A_{\operatorname{P}}, B}(x) > s - \tfrac{\varepsilon}{4}$; and derive for $r \gg 1$:
    $$
    \begin{aligned}
    K_r^{A_{\operatorname{H}}, A_{\operatorname{P}}}(x) &\leq^+ K_r^{A_{\operatorname{P}}}(x)\\
    &\leq \dim_{\operatorname{P}} X \cdot r + \frac{1}{4} \varepsilon r\\
    &= \dim_{\operatorname{H}} X \cdot r + \frac{1}{4} \varepsilon r\\
    &< \dim^{A_{\operatorname{H}}, A_{\operatorname{P}}, B}(x) \cdot r + \frac{1}{2} \varepsilon r\\
    &\leq K_r^{A_{\operatorname{H}}, A_{\operatorname{P}}, B}(x) + \varepsilon r.
    \end{aligned}
    $$
    This shows $A_{\operatorname{H}} \oplus A_{\operatorname{P}}$ is an optimal Hausdorff oracle. It's also an optimal packing oracle by monotonicity.

6. **Compact sets:**

    Define $s_n := \dim_{\operatorname{H}} X - \frac{1}{n}$ for $n \gg 1$. Since $s_n < \dim_{\operatorname{H}} X$, we know $\mathcal{H}^{s_n}(X) = +\infty$, so Theorem [%s](#theorem:compact_non_null_compact_s_set_subset) yields a sequence of $s_n$-sets $X_n \subset X$. By above, each $X_n$ has optimal Hausdorff oracles. So, by the third part of Theorem [%s](#theorem:optimal_oracles_closure), so does $\bigcup_n X_n \subseteq X$. But this set is of full dimension:
    $$
    \dim_{\operatorname{H}} \left(\bigcup_n X_n \right) = \sup_n \dim_{\operatorname{H}} X_n = \sup_n s_n = \dim_{\operatorname{H}} X.
    $$
    So, by the second part of Theorem [%s](#theorem:optimal_oracles_closure), $X$ also has optimal Hausdorff oracles.

    The same argument repeats with $\mathcal{P}^{s_n}$ and $\dim_{\operatorname{P}}$.

7. **$F_\sigma$ sets:**

    In $\mathbb{R}^m$, one may write any $F_\sigma$ set as the countable union of compact subsets. Since we have just shown that compact subsets have optimal Hausdorff oracles, we need only apply the third part of Theorem [%s](#theorem:optimal_oracles_closure) to finish.

8. **Analytic sets:**

    By Theorem [%s](#theorem:Sigma_0_2_subsets_dimension), $X$ has a $\boldsymbol{\Sigma}^0_2$ (i.e., $F_\sigma$) subset of the same Hausdorff dimension. By above, this subset has optimal Hausdorff oracles. So, by the second part of Theorem [%s](#theorem:optimal_oracles_closure), $X$ does too.
:::

The path towards proving Theorem [%s](#theorem:optimal_oracles_sufficient) for analytic sets (item 8) can be made dramatically shorter by observing the following:

:::{prf:proposition}
:label: proposition:analytic_measure_regular
Every nonempty {term}`analytic set` $X \subseteq \mathbb{R}^m$ is both {term}`Hausdorff measure regular` and {term}`packing measure regular`.
:::

:::{dropdown} Proof
Take $s_n \uparrow \dim_{\operatorname{H}} X > 0$. Then $\mathcal{H}^{s_n}(X) = +\infty$, so Theorem [%s](#theorem:compact_non_null_compact_s_set_subset) gives compact sets $K_n \subseteq X$ with $0 < \mathcal{H}^{s_n}(K_n) < +\infty$. Then
$$
\mu := \sum_n 2^{-n - 1} \frac{\mathcal{H}^{s_n} \llcorner K_n}{\mathcal{H}^{s_n}(K_n)}
$$
is a metric outer measure with $\mu(X) = 1$. 

If $E \subseteq X$ is $\mu$-null, then each $\mathcal{H}^{s_n}(K_n \cap E) = 0$, so {term}`subadditivity` gives 
$$
\mathcal{H}^{s_n}(K_n \setminus E) = \mathcal{H}^{s_n}(K_n) > 0.
$$
Hence $\dim_{\operatorname{H}}(X \setminus E) \geq s_n$ for every $n$.

Analogous steps work for the packing case.
:::

A quick consequence of Theorem [%s](#theorem:optimal_oracles_sufficient) and Proposition [%s](#proposition:full_upper_dimension) recovers Stull's criteria for having optimal Hausdorff oracles: 

:::{prf:corollary} Cf. Theorems 13 and 33 of {cite:t}`Stu21`
:label: corollary:Stull_measure_conditions
Let $\mu$ be a metric outer measure with $0 < \mu(X) < +\infty$. If $s = \dim_{\operatorname{H}} X$ and either

1. $\mu \ll \mathcal{H}^{s - \varepsilon}$ for every $0 < \varepsilon \leq s$, or 
2. $\mathcal{H}^s \ll \mu$ and $\mathcal{H}^s(X) > 0$,

then $X$ has {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>`.

Likewise: if $s = \dim_{\operatorname{P}} X$ and either
1. $\mu \ll \mathcal{P}^{s}$, or
2. $\mathcal{P}^s \ll \mu$ and $\mathcal{P}^s(X) > 0$,

then $X$ has {term}`optimal packing oracles <Optimal packing oracle>`.
:::

But whether *every* set has optimal oracles actually depends on the axioms of set theory.

:::{prf:theorem} Hausdorff case, Corollary 16 of {cite:t}`Stu21`
:label: theorem:optimal_oracles_AD
Assuming the Axiom of Determinacy ($\mathsf{AD}$), every nonempty $X \subseteq \mathbb{R}^m$ has both {term}`optimal Hausdorff <Optimal Hausdorff oracle>` and {term}`optimal packing oracles <Optimal packing oracle>`.
:::

Under $\mathsf{AD}$, $X$ contains a Borel subset that preserves both dimensions. For Hausdorff dimension, Corollary 1 of {cite:t}`CFJ20` gives compact subsets of $X$ whose dimensions approach $\dim_{\operatorname{H}} X$. For packing dimension, {cite:t}`PWY23` obtain the analogous approximation by closed sets on the real line under strong Turing determinacy, a consequence of $\mathsf{AD}$. Interleaving binary digits on each unit cube transfers the Borel approximation to $\mathbb{R}^m$.

Recall that $\mathsf{AD}$ contradicts the Axiom of Choice.

:::{prf:theorem} Lemma 18, Theorems 20, 35, and 37, and Corollary 36 of {cite:t}`Stu21`
:label: theorem:optimal_oracles_AC_CH
Assume the Axiom of Choice ($\mathsf{AC}$) and the Continuum Hypothesis ($\mathsf{CH}$).

1. For every $s \in (0, m)$, there is a set $X \subseteq \mathbb{R}^m$ with $\dim_{\operatorname{H}} X = s$ that does not have {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>`.
2. For every $0 < s_1 < s_2 \leq 1$, there is a set $X \subseteq \mathbb{R}$ with $\dim_{\operatorname{H}} X = s_1$ and $\dim_{\operatorname{P}} X = s_2$ realizing each of the following: having neither optimal Hausdorff nor {term}`optimal packing oracles <Optimal packing oracle>`; having optimal Hausdorff oracles but not optimal packing oracles; and having optimal packing oracles but not optimal Hausdorff oracles.
:::

The original motivation for optimal oracles is Marstrand's projection theorem (Theorem [%s](#theorem:marstrand_projection_original)), here in the planar case $m = 2$, $n = 1$. For $\theta \in [0, \pi]$, let $p_\theta : \mathbb{R}^2 \to \mathbb{R}$ be the projection $p_\theta(z) := z_1 \cos \theta + z_2 \sin \theta$.

:::{prf:theorem} Theorem 22 of {cite:t}`Stu21`
:label: theorem:Marstrand_optimal_oracles
If $X \subseteq \mathbb{R}^2$ has {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>`, then for almost every $\theta \in [0, \pi]$,

$$
\begin{aligned}
\dim_{\operatorname{H}}(p_\theta X) = \min\seq{\dim_{\operatorname{H}} X, 1}.
\end{aligned}
$$
:::

By Theorem [%s](#theorem:optimal_oracles_sufficient), this recovers Marstrand's theorem for analytic sets and the extension of {cite:t}`LS17` to weakly regular sets. Some hypothesis is needed: assuming $\mathsf{AC + CH}$, for every $s \in (0, 1)$ there is a set $X \subseteq \mathbb{R}^2$ with $\dim_{\operatorname{H}} X = 1 + s$ but $\dim_{\operatorname{H}}(p_\theta X) = s$ for every $\theta \in (\pi/4, 3\pi/4)$ (Theorem 23 of {cite:t}`Stu21`). Optimal oracles have since been used to construct universal sets of directions for projection theorems {cite:p}`FS24`.

## Witness and Fitness

The two conditions in Definition [%s](#definition:optimal_oracles) play different roles. The first is a **witness** condition: $A$ attains the minimum in a point-to-set principle. The second is a **{term}`fitness <Fit oracle>`** condition: $A$ cannot be *linearly* improved, at almost every precision, by any additional oracle power.

:::{prf:definition}
:label: definition:fit_oracle
An oracle $A$ is **Hausdorff/packing-fit** for $X$ if it satisfies the second condition of the definition of optimal Hausdorff/packing oracles in Definition [%s](#definition:optimal_oracles).
:::

A {term}`fit oracle` need not be a Hausdorff/packing oracle. For example, let $A$ be an optimal Hausdorff oracle for some $Y \subseteq \mathbb{R}^m$ with $\dim_{\operatorname{H}}(Y) < m$, and pick any $z \in \mathbb{R}^m$ sufficiently random relative to $A$ (so $\dim^A(z) = m$). Then $A$ is Hausdorff-fit for $X := Y \cup \seq{z}$, since the witnesses for $Y$ still serve, but $A$ is not a Hausdorff oracle for $X$.

:::{prf:proposition}
:label: proposition:witness_condition_is_free
The following hold for any {term}`oracle` $A$.

1. If $A$ is {term}`Hausdorff-fit <Fit oracle>` for $X$ and $A_0$ is a {term}`Hausdorff oracle` for $X$, then $A \oplus A_0$ is an {term}`optimal Hausdorff oracle` for $X$. In particular, $X$ has optimal Hausdorff oracles if and only if some oracle is Hausdorff-fit for $X$.
2. If $\dim_{\operatorname{H}} X > 0$, then $A$ is Hausdorff-fit for $X$ if and only if $\dim_{\operatorname{H}}(X \setminus N_X(A, B, \varepsilon)) = \dim_{\operatorname{H}} X$ for every oracle $B$ and every $\varepsilon > 0$.

Analogous statements hold for {term}`packing oracles <Packing oracle>` under $\dim_{\operatorname{P}}$.
:::

:::{dropdown} Proof
1. It is easy to see that additional oracle power on the Hausdorff oracle $A_0$ makes $A \oplus A_0$ a Hausdorff oracle for $X$, too.

    Given $B$ and $\varepsilon > 0$, apply the fitness of $A$ to the additional oracle $A_0 \oplus B$ up to $\varepsilon / 2$. This gives $x \in X$ with $\dim^{A, A_0, B}(x) \geq \dim_{\operatorname{H}} X - \varepsilon / 2$ and, for all but finitely many $r$:
    $$
    \begin{aligned}
    K^{A, A_0, B}_r(x) \geq K^A_r(x) - \tfrac{\varepsilon}{2} r \geq^+ K^{A, A_0}_r(x) - \tfrac{\varepsilon}{2} r \geq K^{A, A_0}_r(x) - \varepsilon r.
    \end{aligned}
    $$

2. The proof of Proposition [%s](#proposition:full_dimensional_preservation) never uses the first condition of Definition [%s](#definition:optimal_oracles).
:::

So, for sets of positive dimension, having optimal oracles amounts to a single condition:

$$
\begin{aligned}
&(\exists A)(\forall B)(\forall \varepsilon > 0) \brk{\dim_{\operatorname{H}}(X \setminus N_X(A, B, \varepsilon)) = \dim_{\operatorname{H}} X}, \quad \text{while}\\
&(\exists A)(\forall B)(\forall \varepsilon > 0) \brk{\dim_{\operatorname{P}}(X \setminus N_X(A, B, \varepsilon)) = \dim_{\operatorname{P}} X}.
\end{aligned}
$$

Fitness clarifies another simple condition for determining whether a set has optimal oracles. Essentially, the portion of the set which carries its dimension will determine whether the set has optimal oracles.

:::{prf:proposition}
:label: proposition:optimal_oracles_remove_lower_dimensional
Let $Y \subseteq X$ with $\dim_{\operatorname{H}}(X \setminus Y) < \dim_{\operatorname{H}} X$. Then $X$ has {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>` if and only if $Y$ does. 

An analogous statement holds for having {term}`optimal packing oracles <Optimal packing oracle>` under $\dim_{\operatorname{P}}$.
:::

:::{dropdown} Proof
($\impliedby$): By countable stability, it must be that the dimension of $Y$ matches that of $X$, which is positive. Then the second part of Theorem [%s](#theorem:optimal_oracles_closure) applies.

($\implies$): Let $A$ be fit for $X$, and fix $B$ and $\varepsilon > 0$. Since $N_Y(A, B, \varepsilon) = N_X(A, B, \varepsilon) \cap Y$, we have
$$
X \setminus N_X(A, B, \varepsilon) = \underbrace{\bigl(Y \setminus N_Y(A, B, \varepsilon)\bigr)}_{= (X \setminus N_X(A, B, \varepsilon)) \cap Y} \sqcup \underbrace{\bigl((X \setminus N_X(A, B, \varepsilon)) \setminus Y\bigr)}_{\subseteq X \setminus Y}.
$$

By monotonicity, the second term's dimension is bounded from above by that of $X$. Using Proposition [%s](#proposition:witness_condition_is_free) on $X$, countable stability forces the dimension of $Y \setminus N_Y(A, B, \varepsilon)$ to match that of $X$ and hence $Y$. Now applying Proposition [%s](#proposition:witness_condition_is_free) instead to $Y$, we see that $A$ is appropriately fit for $Y$, too.
:::
