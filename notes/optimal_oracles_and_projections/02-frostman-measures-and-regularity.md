---
title: "Frostman Measures and Null Sets"
label: section:Frostman_Measures_and_Regularity
description: "Frostman measures, the mass distribution principle, and Frostman's lemma; how classical projection theorems use them; and four dimensions (capacitary, Frostman-regular, optimal, Hausdorff) whose agreements separate analytic sets, measure-regular sets, and sets with optimal oracles."
---

The Marstrand-Mattila Projection Theorem (Theorem [%s](#theorem:marstrand_projection_original)) and its various refinements have historically been stated for Borel or analytic sets {cite:p}`Mat17; FFJ14`. Without some sort of hypothesis on the set, Stull already showed that the Axiom of Choice and the Continuum Hypothesis together could build a counterexample (see Theorem 23 of {cite:t}`Stu21`). 

But we also know that analyticity is too strong (at least, in the plane). The same conclusion holds for all weakly regular sets {cite:p}`LS17`, and even more generally for every set with optimal Hausdorff oracles (Theorem [%s](#theorem:Marstrand_optimal_oracles)). Can we do better?

The classical proofs of Marstrand-Mattila employ special measures which, in some sense, spread their mass relatively evenly. Given the discussion in Section [%s](#section:Measures_and_Hausdorff_Dimension), it won't be too surprising that such a condition will connect back to measure-regularity (see Definition [%s](#definition:measure_regular)). So-called *Frostman measures* can interact with a set $X$ in three progressively weaker ways. The measure may *be entirely supported on* $X$. Or, more weakly, it might dedicate at least some non-zero mass to $X$. Or, even weaker: an oracle which computes the measure may be hard to improve upon at many points of $X$. On this page, we'll show how each scenario defines a fractal dimension, forming a chain:

$$
\begin{aligned}
\dim_{\operatorname{cap}} X \leq \dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X \leq \dim_{\operatorname{H}} X \leq \dim_{\operatorname{P}} X.
\end{aligned}
$$

Each inequality can be strict.

## Conventions

On this page, $\mu$ will always denote a finite Borel measure on $\mathbb{R}^m$, and $\mu^*$ its associated Method I outer measure as described in Section [%s](#section:Measures_and_Hausdorff_Dimension). Sets $X \subseteq \mathbb{R}^m$ will be arbitrary.

We'll use the phrase "$X$ is **visible** to $\mu$" as a shorthand for $\mu^*(X) > 0$. 

For any Borel set $B$, the restriction $\mu \llcorner B$ (sending $E \mapsto \mu(B \cap E)$) is again a finite Borel measure. Notice that if $X \cap B$ is visible to $\mu$, then $X$ is visible to $\mu \llcorner B$: as any Borel $E \supseteq X$ has 
$$
(\mu \llcorner B)(E) = \mu(B \cap E) \geq \mu^*(X \cap B).
$$

### Frostman Measures

:::{prf:definition} Cf. Theorem 2.1 of {cite:t}`Mat17`; after {cite:t}`Fro35`
:label: definition:Frostman_measure
Let $s \geq 0$. A finite Borel measure $\mu$ on $\mathbb{R}^m$ is an **$s$-Frostman measure** if

$$
\begin{aligned}
\mu(B_\delta(x)) \leq^* \delta^s \qquad \text{for all $x \in \mathbb{R}^m$ and $\delta > 0$}.
\end{aligned}
$$
:::

Such Frostman measures are convenient to work with because their measure cannot concentrate too heavily in any single ball. That is, balls at every scale behave like ($\geq s$)-dimensional sets under $\mu$. 

Concrete examples include:

- Lebesgue measure $\lambda$ restricted to $[0,1]^m$ is $m$-Frostman.
- The uniform measure on the middle-thirds Cantor set is ($\log 2 / \log 3$)-Frostman.
- A point mass is always $0$-Frostman.
- Every $s$-Frostman measure is also ($s_-$)-Frostman for each $0 \leq s_- < s$.
- Every $s$-Frostman measure has $\underline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \mu(x) \geq s$ for all $x$ (see Definition [%s](#definition:dyadic_local_dimension), noting $Q_r(x) \subseteq B_{\sqrt{m} \cdot 2^{-r}}(x)$).

### Energy

The Frostman condition is a worst-case bound over all balls. Often, an average is easier to track. In that vein, let's state the definition of the **$s$-energy** of $\mu$:

$$
\begin{aligned}
I_s(\mu) := \iint \frac{d\mu(x) \, d\mu(y)}{\norm{x - y}^s}.
\end{aligned}
$$

Energy and the Frostman condition are interchangeable up to an arbitrarily small loss in the "exponent" $s$ (Cf. Section 3.2 of {cite:t}`Rei08` and Section 2 of {cite:t}`Mat17`):

- if $\mu$ is $s$-Frostman and $0 \leq s_- < s$, then $I_{s_-}(\mu) < +\infty$; and
- if $I_s(\mu) < +\infty$, then $\mu$ restricted to the set $\set{x}{\int \norm{x - y}^{-s} d\mu(y) \leq C}$ is $s$-Frostman, and these sets exhaust $\mu$-almost every point as $C \to +\infty$.

### The Mass Distribution Principle

That the Frostman exponent $s$ bounds Hausdorff dimension from below is well known. And by the second fact above, the same goes for energy:

:::{prf:lemma} Mass Distribution Principle; Cf. Theorem 9 of {cite:t}`Rei08`
:label: lemma:mass_distribution_principle
Let $s > 0$, let $\mu$ be a finite Borel measure on $\mathbb{R}^m$, and suppose $X \subseteq \mathbb{R}^m$ is visible to $\mu$. If either

1. $\mu$ is $s$-Frostman, or
2. $\mu$ has finite $s$-energy,

then $\mathcal{H}^s(X) > 0$. In particular, $\dim_{\operatorname{H}} X \geq s$.
:::

:::{prf:proof}
1. **Assuming $\mu$ is $s$-Frostman**:

Take an arbitrary cover of $X$ by sets $X_n$ of diameters $d_n$. Any non-empty $X_n$ with $d_n = 0$ is a singleton, which is $\mu$-null since $s > 0$. Each of the other $X_n$ lies in an open ball $B_n$ of radius $2 d_n$ centered at one of its points, so $\mu(B_n) \leq^* (2 d_n)^s$. The union of these balls and singletons is a Borel set containing $X$. So, by the definition of $\mu^*$ and the subadditivity of $\mu$:

$$
\begin{aligned}
0 < \mu^*(X) \leq \sum_n \mu(B_n) \leq^* 2^s \cdot \sum_n d_n^s.
\end{aligned}
$$

Hence the $s$-dimensional weight of every cover of $X$ is bounded below by a positive constant multiple of $\mu^*(X)$.

2. **Assuming $\mu$ has finite $s$-energy**:

For each $n \in \omega$, define
$$
F_n := \set{x}{\int \norm{x - y}^{-s} d\mu(y) \leq n}.
$$
Finite energy makes the integral above finite for $\mu$-almost every $x$, so $\bigcup_n F_n$ is $\mu$-conull. Then, by the countable subadditivity of $\mu^*$,
$$
0 < \mu^*(X) \leq \mu\p{\mathbb{R}^m \setminus \bigcup_n F_n} + \sum_n \mu^*(X \cap F_n) = \sum_n \mu^*(X \cap F_n),
$$
so $X \cap F_n$ is visible to $\mu$ for some $n$. Hence $X$ is visible to $\mu \llcorner F_n$, which is itself $s$-Frostman. The first part thus applies.
:::

By Corollary [%s](#corollary:effective_vs_dyadic_local_dimension), if $\mu$ is $s$-Frostman, then for every oracle $A$, $\mu$-almost every $x$ has $\dim^A(x) \geq s$. So, for each oracle, a Frostman measure supplies many points which look at least $s$-dimensional with respect to that oracle. If $X$ is visible to $\mu$, then $X$ cannot avoid such points. Taking $A$ to be a {term}`Hausdorff oracle` for $X$, some $x \in X$ has $\dim_{\operatorname{H}} X \geq \dim^A(x) \geq s$.

## Frostman's Lemma

The mass distribution principle turns a measure into a lower bound on dimension. Frostman's lemma embodies the converse.

:::{prf:theorem} Frostman's Lemma; Cf. Theorem 2.1 of {cite:t}`Mat17` and Theorem 18 of {cite:t}`Rei08`
:label: theorem:Frostman_lemma
Let $K \subseteq \mathbb{R}^m$ be compact and $s > 0$. 

If $\mathcal{H}^s(K) > 0$, then there is a non-zero $s$-Frostman measure $\mu$ with $\mu(\mathbb{R}^m \setminus K) = 0$.
:::

:::{dropdown} Proof sketch
The classical proof (Cf. Theorem 2.1 of {cite:t}`Mat17`) constructs $\mu$ as a weak-$*$ limit of measures $\mu_r$ supported on $K$ (after rescaling $K \subseteq (0, 1)^m$). At depth $r$, start by placing a point mass of weight $2^{-sr}$ inside each dyadic cube $Q \in \mathcal{Q}^m_r$ meeting $K$, then work upward from depth $r - 1$ to $0$, scaling down the mass inside any cube $Q \in \mathcal{Q}^m_j$ whenever it exceeds $2^{-sj}$. Every point of $K$ remains in a maximal cube of exact mass $2^{-sj}$, so the total mass $\mu_r(K)$ stays uniformly bounded away from $0$ by a constant multiple of the Method I outer measure $\mathcal{H}^{\rho_s}_{\operatorname{I}}(K) > 0$. By weak-$*$ compactness on $K$, a subsequential limit $\mu$ is non-zero, supported on $K$, and inherits the $s$-Frostman bound on balls from the dyadic bound $\mu_r(Q) \leq 2^{-sj}$.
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

Call $X$ **capacitary-regular** if $\dim_{\operatorname{cap}} X = \dim_{\operatorname{H}} X$.
:::

Of course, all analytic sets are capacitary-regular, following the above discussion.

We take the label *capacitary* from the literature (Cf. Definition 12 of {cite:t}`Rei08`), where this dimension is instead defined through capacities, or measures of the size of a set through the best-distributed measure it can carry. The **$s$-capacity** of $X$ is defined via $s$-energies:

$$
\begin{aligned}
C_s(X) := \sup_\mu \set{\frac{1}{I_s(\mu)}}{\text{$\mu$ is a probability measure with compact support inside $X$}}.
\end{aligned}
$$

(Cf. Definition 11 of {cite:t}`Rei08`). In particular, $C_s(X) > 0$ exactly when some measure with compact support inside $X$ has finite $s$-energy.

:::{prf:proposition} Cf. Theorem 13 of {cite:t}`Rei08` and Theorem 2.2 of {cite:t}`Mat17`
:label: proposition:capacitary_dimension_via_capacity
For every $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{cap}} X = \sup\set{s \geq 0}{C_s(X) > 0}.
\end{aligned}
$$
:::

:::{prf:proof}
($\leq$): If $0 \leq s < \dim_{\operatorname{cap}} X$, pick a compact $K \subseteq X$ and some $s_+$ with $s < s_+ < \dim_{\operatorname{H}} K$, so that $\mathcal{H}^{s_+}(K) = +\infty$. Frostman's lemma [%s](#theorem:Frostman_lemma) gives a non-zero $(s_+)$-Frostman measure $\mu$ with $\mu(\mathbb{R}^m \setminus K) = 0$. Its support lies inside of $K$, and $I_s(\mu) < +\infty$. Thus, $\mu$ normalized witnesses $C_s(X) > 0$.

($\geq$): If $C_s(X) > 0$ for some $s > 0$, fix a probability measure $\mu$ with compact support $K \subseteq X$ and $I_s(\mu) < +\infty$. Since $K$ is visible to $\mu$, the second part of the mass distribution principle [%s](#lemma:mass_distribution_principle) gives $\dim_{\operatorname{H}} K \geq s$. By Definition [%s](#definition:capacitary_dimension), $\dim_{\operatorname{cap}} X \geq s$.
:::

Looking at Definition [%s](#definition:capacitary_dimension), monotonicity gives $\dim_{\operatorname{cap}} X \leq \dim_{\operatorname{H}} X$ in general. Under the Axiom of Determinacy, full capacitary-regularity extends beyond the analytic sets to all sets, since every set has a Borel subset of the same Hausdorff dimension {cite:p}`CFJ20`.

In contrast, under the Axiom of Choice, some sets can be highly capacitary-irregular. The [Bernstein set](https://en.wikipedia.org/wiki/Bernstein_set) counterexample discussed in Section [%s](#section:Measures_and_Hausdorff_Dimension) exemplifies this: any Bernstein set $X \subset [0,1]$ has full outer Lebesgue measure, so $\dim_{\operatorname{H}} X = 1$. Yet each of its compact subsets is countable, so $\dim_{\operatorname{cap}} X = 0$. The complement $[0,1] \setminus X$ is also a Bernstein set, so capacitary dimension is not even finitely stable: $[0,1]$ is the union of two sets of capacitary dimension $0$.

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

Call $X$ **Frostman-regular** if $\dim_{\operatorname{Frost}} X = \dim_{\operatorname{H}} X$.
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

:::{prf:proof}
For the left inequality: if $0 < s < \dim_{\operatorname{cap}} X$, pick a compact $K \subseteq X$ with $\dim_{\operatorname{H}} K > s$, so that $\mathcal{H}^s(K) = +\infty$. Frostman's lemma [%s](#theorem:Frostman_lemma) gives a non-zero $s$-Frostman measure $\mu$ with $\mu(\mathbb{R}^m \setminus K) = 0$. Any Borel $B \supseteq X$ also contains $K$, so 
$$
\mu(B) \geq \mu(K) = \mu(\mathbb{R}^m) > 0.
$$ 
Hence, $X$ is visible to $\mu$.

The right inequality is just the mass distribution principle [%s](#lemma:mass_distribution_principle).
:::

Once again, combining Theorem [%s](#theorem:compact_non_null_compact_s_set_subset) and Frostman's lemma [%s](#theorem:Frostman_lemma) implies every analytic set is Frostman-regular. Since Hausdorff dimension may not exceed the ambient dimension in Euclidean space, so too will every set with positive outer Lebesgue measure be Frostman-regular: with $\dim_{\operatorname{Frost}} X = \dim_{\operatorname{H}} X = m$. 

In particular, a Bernstein set $X \subset [0,1]$ has
$$
\dim_{\operatorname{cap}} X = 0 < 1 = \dim_{\operatorname{Frost}} X.
$$

Moreover, unlike capacitary dimension, Frostman dimension is countably stable. Indeed, $\mu^*$ is an outer measure, so $\mu^*\p{\bigcup_n X_n} \leq \sum_n \mu^*(X_n)$. If the union is visible to an $s$-Frostman measure, then so is some $X_n$, so $\dim_{\operatorname{Frost}} \bigcup_n X_n = \sup_n \dim_{\operatorname{Frost}} X_n$.

Recall from Section [%s](#section:Measures_and_Hausdorff_Dimension) that for a metric outer measure $\mu$ with $\mu(X) > 0$,

$$
\begin{aligned}
\overline{\dim}_{\operatorname{H}}(\mu \llcorner X) = \inf \set{\dim_{\operatorname{H}}(X \setminus N)}{\text{$N \subseteq X$ is $\mu$-null}},
\end{aligned}
$$ 

where $\mu \llcorner X$ denotes the restriction of $\mu$ to $X$ sending $E \mapsto \mu(X \cap E)$. Both Frostman dimension and this one ask the same thing of a measure: after discarding its null sets, how much of the dimension of $X$ is left? Frostman dimension asks this of Frostman measures on $X$ only, while $\overline{\dim}_{\operatorname{H}}(\mu \llcorner X)$ asks it of any metric outer measure on $X$. In fact, their answers agree: Frostman-regularity is exactly {term}`Hausdorff measure-regularity <Hausdorff measure-regular>` from Definition [%s](#definition:measure_regular).

:::{prf:theorem}
:label: theorem:frostman_regular_iff_measure_regular
For every nonempty $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{Frost}} X = \max_\mu \set{\overline{\dim}_{\operatorname{H}}(\mu \llcorner X)}{0 < \mu(X) < +\infty},
\end{aligned}
$$

where the maximum is taken over all metric outer measures $\mu$ on $\mathbb{R}^m$.

In particular, $X$ is Frostman-regular if and only if $X$ is Hausdorff measure-regular.
:::

:::{prf:proof}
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

As justified in the proof of Lemma [%s](#lemma:preservation_set_conull), $\mu \llcorner X$ is a finite Borel measure. Let us gather points where $\mu \llcorner X$ exhibits certain behaviors on their associated dyadic rational cubes.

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

This gives another classical explanation of Stull's original measure criterion (Corollary [%s](#corollary:Stull_measure_conditions)) but via Frostman measures: these types of measure-regularity hypotheses apply exactly when $X$ is visible to Frostman measures of every exponent below $\dim_{\operatorname{H}} X$.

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

:::{prf:proof}
The $\dim_{\operatorname{Frost}} X = 0$ case is trivial. Now, fix $0 < s < \min\seq{\dim_{\operatorname{Frost}} X, 1}$, and take an $(s_+)$-Frostman measure $\mu$ for $s_+ > s$ to which $X$ is visible. 

Then $I_s(\mu) < +\infty$, so by ([%s](#equation:energy_of_projections)), $I_s(\mu_\theta) < +\infty$ for almost every $\theta$. For each such $\theta$, we have
 
$$
\mu_\theta^*(p_\theta X) \geq \mu^*(X) > 0,
$$

so the second part of Lemma [%s](#lemma:mass_distribution_principle), applied to $\mu_\theta$ and $p_\theta X$, gives $\dim_{\operatorname{H}}(p_\theta X) \geq s$.

Doing this for a sequence $0 < s_n \nearrow \min\seq{\dim_{\operatorname{Frost}} X, 1}$ and intersecting the resulting full-measure sets of $\theta \in [0, \pi]$ gives a full-measure set of directions on which $\dim_{\operatorname{H}}(p_\theta X) \geq \min\seq{\dim_{\operatorname{Frost}} X, 1}$.
:::

Since $p_\theta$ is Lipschitz and maps into $\mathbb{R}$, we always have $\dim_{\operatorname{H}}(p_\theta X) \leq \min\seq{\dim_{\operatorname{H}} X, 1}$. So for Frostman-regular sets, and in particular for analytic sets, this recovers the planar case of Theorem [%s](#theorem:marstrand_projection_original).

For Frostman-regular sets (a.k.a., Hausdorff measure-regular sets by Theorem [%s](#theorem:frostman_regular_iff_measure_regular)), we already had this conclusion: they must have optimal Hausdorff oracles by the second part of Theorem [%s](#theorem:optimal_oracles_sufficient), and Theorem [%s](#theorem:Marstrand_optimal_oracles) applies. But the above proof is purely classical.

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
3. *A measure with an $L^2$ Fourier transform is absolutely continuous with respect to Lebesgue measure*: if a finite Borel measure $\mu$ on $\mathbb{R}$ has $\widehat{\mu} \in L^2$, then $\mu \ll \lambda$.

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

:::{prf:proof}
Suppose there is an $s$-Frostman measure $\mu$ with $s > 1$ and $\mu^*(X) > 0$. By countable subadditivity, $\mu^*(X \cap \overline{B}_n(0)) > 0$ for some closed ball $\overline{B}_n(0)$. So, replacing $\mu$ with the $s$-Frostman measure $\mu \llcorner \overline{B}_n(0)$, we may assume that $\mu$ has compact support. 

Then $I_1(\mu) < +\infty$, so $\mu_\theta \ll \lambda$ for almost every $\theta$. 

But, for any such $\theta$, any $\lambda$-null Borel set $B \supseteq p_\theta X$ would have
$$
\mu_\theta(B) \geq \mu^*(X) > 0 = \lambda(B),
$$
contradicting $\mu_\theta \ll \lambda$.
:::

## Optimality Dimension

Each of the above results has asked that $X$ be visible to some Frostman measure. Having optimal oracles asks for even less. Recall the sets $N_X(A, B, \varepsilon)$ from Definition [%s](#definition:preservation_set).

:::{prf:definition}
:label: definition:optimality_dimension
The **optimality dimension** of $X \subseteq \mathbb{R}^m$ is

$$
\begin{aligned}
\dim_{\operatorname{opt}} X := \sup_{A} \inf_{B, \, \varepsilon > 0} \dim_{\operatorname{H}} N_X(A, B, \varepsilon),
\end{aligned}
$$

where $A$ and $B$ range over all oracles.

Call $X$ **optimality-regular** if $\dim_{\operatorname{opt}} X = \dim_{\operatorname{H}} X$.
:::

Intuitively, $\dim_{\operatorname{opt}} X$ measures how much of $X$ (in terms of Hausdorff dimension) a single oracle $A$ can protect against every additional oracle $B$. Of course, this is at most all of $X$ itself, meaning $\dim_{\operatorname{opt}} X \leq \dim_{\operatorname{H}} X$.

We can place optimality dimension in a total order amongst the rest, and achieve the supremum in the definition.

:::{prf:proposition}
:label: proposition:optimality_dimension_properties
Let $X \subseteq \mathbb{R}^m$ be nonempty.

1. $\dim_{\operatorname{opt}} X$ is attained by some oracle $A$.
2. $\dim_{\operatorname{opt}} X \leq \dim_{\operatorname{H}} X$.
3. $\dim_{\operatorname{opt}} X = \dim_{\operatorname{H}} X$ iff $X$ has optimal Hausdorff oracles.
4. $\dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X$.
:::

:::{prf:proof}
1. Just as in the first part of Theorem [%s](#theorem:optimal_oracles_closure) (Cf. Lemma 5 of {cite:t}`Stu21`), for any oracles $A$, $A'$, and $B$, and any $\varepsilon > 0$,
$$
N_X(A, A' \oplus B, \varepsilon / 2) \subseteq N_X(A \oplus A', B, \varepsilon).
$$
So, the infimum can only grow when $A$ is replaced by a join $A \oplus A'$. It suffices to join a sequence of oracles whose infima approach the supremum.

2. The inequality is immediate from $N_X(A, B, \varepsilon) \subseteq X$. 

3. Observation [%s](#observation:dimension_zero_optimal_oracles) handles the $\dim_{\operatorname{H}} X = 0$ case. Otherwise, by the first part, equality means that some oracle $A$ has $\dim_{\operatorname{H}} N_X(A, B, \varepsilon) = \dim_{\operatorname{H}} X$ for every $B$ and $\varepsilon > 0$. By Proposition [%s](#proposition:witness_condition_is_free), this says exactly that $A$ is Hausdorff-fit for $X$, which is equivalent to $X$ having optimal Hausdorff oracles.

4. Let $\mu$ be an $s$-Frostman measure with $s > 0$ to which $X$ is visible. Lemma [%s](#lemma:preservation_set_conull) applied to the metric outer measure $\mu^*$ yields an oracle $A$ for which $N_X(A, B, \varepsilon)$ is $\mu^*$-conull in $X$ for every $B$ and $\varepsilon > 0$. Then, by subadditivity, $\mu^*(N_X(A, B, \varepsilon)) = \mu^*(X) > 0$. So, the mass distribution principle [%s](#lemma:mass_distribution_principle) gives $\dim_{\operatorname{H}} N_X(A, B, \varepsilon) \geq s$.
:::

In algorithmic terms, for an $s$-Frostman measure $\mu$, an oracle which lower-semicomputes $\mu$ on $\mathcal{Q}^m$ cannot be improved at $\mu$-almost every point (see Lemmas [%s](#lemma:coding_bound_from_measure) and [%s](#lemma:measure_bound_almost_everywhere)), and removing the $\mu$-null set from $X$ on which the oracle can be improved still leaves a set of Hausdorff dimension at least $s$.

This inequality $\dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X$ can be strict. Call $X \subseteq \mathbb{R}^m$ **universally null** if $\mu^*(X) = 0$ for every finite Borel measure $\mu$ on $\mathbb{R}^m$ without atoms. Assuming the Axiom of Choice, {cite:t}`Zin12` showed that every analytic set contains a universally null set of the same Hausdorff dimension. In particular, there is a universally null $X \subseteq \mathbb{R}^m$ with $\dim_{\operatorname{H}} X = m$.

:::{prf:proposition}
:label: proposition:universally_null_example
Let $X \subseteq \mathbb{R}^m$ be universally null with $\dim_{\operatorname{H}} X = m$. Then

$$
\begin{aligned}
\dim_{\operatorname{Frost}} X = 0 < m = \dim_{\operatorname{opt}} X.
\end{aligned}
$$

So, $X$ has optimal Hausdorff oracles but is not Hausdorff measure-regular.
:::

:::{prf:proof}
Any $s$-Frostman measure with $s > 0$ has no atoms, so it must assign $X$ zero outer measure. Hence $\dim_{\operatorname{Frost}} X = 0$. 

On the other hand, $m = \dim_{\operatorname{H}} X \leq \dim_{\operatorname{P}} X \leq m$, so $X$ is {term}`weakly regular` and thus has optimal Hausdorff oracles by Theorem [%s](#theorem:optimal_oracles_sufficient). The third part of Proposition [%s](#proposition:optimality_dimension_properties) finishes.
:::

So weak regularity seems to be a genuinely different route to optimal oracles not explained by the measure-based regularities.

The remaining inequality, $\dim_{\operatorname{opt}} X \leq \dim_{\operatorname{H}} X$ is strict for the sets of Theorem [%s](#theorem:optimal_oracles_AC_CH), assuming the Axiom of Choice and the Continuum Hypothesis.

Optimality dimension is exactly the quantity which Stull's algorithmic proof of the planar Marstrand-Mattila Projection Theorem uses.

:::{prf:theorem} Cf. Theorem 22 of {cite:t}`Stu21`
:label: theorem:Marstrand_optimality_dimension
For every $X \subseteq \mathbb{R}^2$ and almost every $\theta \in [0, \pi]$,

$$
\begin{aligned}
\dim_{\operatorname{H}}(p_\theta X) \geq \min \seq{\dim_{\operatorname{opt}} X, 1}.
\end{aligned}
$$
:::

:::{prf:proof}
Let $s := \dim_{\operatorname{opt}} X$. If $s = 0$, the claim is trivial, so assume $s > 0$. By Proposition [%s](#proposition:optimality_dimension_properties), fix an oracle $A$ attaining $\dim_{\operatorname{opt}} X$, and let $\theta \in [0, \pi]$ be ML-random relative to $A$ (which holds for almost every $\theta$). Let $A_\theta$ be a Hausdorff oracle for $p_\theta X$, and fix $\varepsilon > 0$. Since $\dim_{\operatorname{H}} N_X(A, \theta \oplus A_\theta, \varepsilon) \geq s$, the Point-to-Set Principle (Theorem [%s](#theorem:PTS_for_H_dimension)) relativized to $A \oplus \theta \oplus A_\theta$ supplies a point $x \in X$ satisfying both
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

By Proposition [%s](#proposition:optimality_dimension_properties), this theorem contains both Theorem [%s](#theorem:Marstrand_optimal_oracles) and Theorem [%s](#theorem:projections_frostman_regular). 

## Comparing the Dimensions

Let's collect the chain of inequalities.

:::{prf:theorem}
:label: theorem:four_dimensions
For every $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{cap}} X \leq \dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X \leq \dim_{\operatorname{H}} X \leq \dim_{\operatorname{P}} X.
\end{aligned}
$$

Under the Axiom of Choice, the first two inequalities may be strict. Under additionally the Continuum Hypothesis, so may the third. Meanwhile, the separation of Hausdorff and packing dimensions can even be exhibited by compact sets.
:::