---
title: "A Classical Characterization of Optimality Dimension"
label: section:Classical_Characterization_of_Optimality
description: "Exponentially μ-null sets, a purely classical characterization of optimality dimension and optimal Hausdorff oracles in ℝ^m, its Method II outer measure formulation, a classical proof of Marstrand–Mattila across all Grassmannians G(m, n), and comparisons with Orponen and Miyabe."
---

The goal of this chapter has been to find an exact classical characterization of having optimal (Hausdorff) oracles. We actually offer such a characterization for the more general $\dim_{\operatorname{opt}} X$ (with having optimal Hausdorff oracles characterized by the special case $\dim_{\operatorname{opt}} X = \dim_{\operatorname{H}} X$, by Proposition [%s](#proposition:optimality_dimension_properties)).

This characterization will necessarily unify the two popular branches towards having optimal oracles: namely, {term}`measure-regularity<Hausdorff measure-regular>` and {term}`weak regularity<Weakly regular>`.

As a proof of concept, we will employ our new, classical characterization of optimal oracles to prove the Marstrand-Mattila Theorem across all Grassmannians $G(m, n)$ -- extending T. Orponen's analogous Theorem 1.2 of {cite:t}`Orp21` for weakly regular sets -- but to the even broader class of {term}`optimality-regular` sets.

## Exponentially Null Sets

We ended Section [%s](#section:Frostman_Measures_and_Regularity) with a side-by-side comparison of {term}`Frostman dimension` and {term}`optimality dimension` over $\mathbb{R}^m$:

$$
\begin{aligned}
\dim_{\operatorname{Frost}} X &= \max_{\mu(X) \in (0, \infty)} \inf_{\mu(N) = 0} \dim_{\operatorname{H}}(X \setminus N), \\
\dim_{\operatorname{opt}} X &= \max_{A} \inf_{B, \, \varepsilon > 0} \dim_{\operatorname{H}}\bigl(X \setminus N_X(A, B, \varepsilon)\bigr).
\end{aligned}
$$

Both formulas quantify just how much {term}`Hausdorff dimension` survives after deleting a subset $N \subseteq X$. But Proposition [%s](#proposition:universally_null_example) showed that allowing *arbitrary* $\mu$-{term}`null <Null set>` deletions is strictly too coarse to characterize having {term}`optimal Hausdorff oracles <Optimal Hausdorff oracle>`: a {term}`universally null` set $X$ of full Hausdorff dimension loses all its dimension under deletions of $\mu$-null sets ($\dim_{\operatorname{Frost}} X = 0$), but resists every {term}`improvement set` deletion ($\dim_{\operatorname{opt}} X = m$).



Look back at how the proof of Lemma [%s](#lemma:measure_bound_almost_everywhere) produced a $\mu$-null exceptional set. For a finite Borel measure $\mu$ on $\mathbb{R}^m$ and an oracle $A$, it collected at each dyadic depth $r \in \omega$ the cubes $\mathcal{S}_r \subseteq \mathcal{Q}^m_r$ where $K^A_r(x)$ beat $-\log \mu(Q_r(x))$ by $K(r)$ bits, showed $\sum_r \mu\p{\textstyle\bigcup \mathcal{S}_r} < +\infty$, and invoked the Borel–Cantelli Lemma to conclude that the set of points {term}`strongly covered <Strongly covers>` by $\bigl(\bigcup \mathcal{S}_r\bigr)_{r \in \omega}$ is $\mu$-null.

In Definition [%s](#definition:improvement_set), however, an improvement set $N_X(A, B, \varepsilon)$ asks for much more than a $K(r)$-bit savings: $B$ must beat $A$ by a *linear* margin $\varepsilon r$ infinitely often. Running the exact same counting argument with a linear margin replaces the $2^{-K(r)}$ decay in the Borel–Cantelli sum by an *exponential* decay $2^{-\varepsilon r}$. That motivates the following classical refinement of $\mu^*$-nullity.

:::{prf:definition}
:label: definition:exponentially_null
Let $\mu$ be a finite Borel measure on $\mathbb{R}^m$. A set $N \subseteq \mathbb{R}^m$ is **exponentially $\mu$-null** if there exist $\varepsilon > 0$ and collections $\left(\mathcal{S}_r \subseteq \mathcal{Q}^m_r : r \in \omega\right)$ such that the sequence $\bigl(\bigcup \mathcal{S}_r\bigr)_{r \in \omega}$ {term}`strongly covers <Strongly covers>` $N$ (Definition [%s](#definition:strongly_covers)) and

$$
\begin{aligned}
\sum_{r \in \omega} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{S}_r} < +\infty.
\end{aligned}
$$
:::

Here, as in Section [%s](#section:Frostman_Measures_and_Regularity), we use $\mu^*$ for the {term}`Method I outer measure` associated with a finite Borel measure $\mu$. The next observation highlights how sharply exponential $\mu$-nullity differs from ordinary $\mu^*$-nullity. In particular, how a measure $\mu$ can assign $X$ outer measure zero and still prevent any exponentially $\mu$-null deletion from lowering $\dim_{\operatorname{H}} X$.

:::{prf:observation}
:label: observation:exponentially_null_properties
1. For any finite Borel measure $\mu$ on $\mathbb{R}^m$, every exponentially $\mu$-null set is $\mu^*$-null.
2. Every subset of $[0, 1)^m$ which is exponentially Lebesgue-null has Hausdorff dimension strictly less than $m$.
3. There is a purely atomic finite Borel measure $\mu$ supported on the dyadic rationals $\mathbb{D}^m \cap [0, 1)^m$ such that every exponentially $\mu$-null subset of $[0, 1)^m$ has Hausdorff dimension strictly less than $m$.
:::

:::{dropdown} Proof
1. Let $\varepsilon > 0$ and $\mathcal{S}_r \subseteq \mathcal{Q}^m_r$ witness that $N$ is exponentially $\mu$-null. Since $2^{\varepsilon r} \geq 1$,
    $$
    \sum_{r \in \omega} \mu\p{\textstyle\bigcup \mathcal{S}_r} \leq \sum_{r \in \omega} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{S}_r} < +\infty.
    $$

    By the Borel-Cantelli Lemma, $N \subseteq \limsup_r \bigcup \mathcal{S}_r$ is $\mu^*$-null. 

2. Let $\lambda$ denote Lebesgue measure restricted to the unit cube, and let $N \subseteq [0, 1)^m$ be exponentially $\lambda$-null, as witnessed by $\varepsilon \in (0, m)$ and $\mathcal{S}_r \subseteq \mathcal{Q}^m_r$. 

    Without loss of generality, we may restrict each $\mathcal{S}_r$ to only those elements contained in $[0, 1)^m$, without affecting the cover of $N$. Every such $Q \in \mathcal{S}_r$ has $\lambda(Q) = 2^{-mr}$ and $\operatorname{diam}(Q) = \sqrt{m} \cdot 2^{-r}$. 

    Hence, for every $R \in \omega$, the family $\bigcup_{r \geq R} \mathcal{S}_r$ covers $N$ by cubes of diameter at most $\sqrt{m} \cdot 2^{-R}$ with
    $$
    \begin{aligned}
    \sum_{r \geq R} \sum_{Q \in \mathcal{S}_r} (\diam Q)^{m - \varepsilon}
    &= m^{(m - \varepsilon)/2} \sum_{r \geq R} 2^{\varepsilon r} \sum_{Q \in \mathcal{S}_r} 2^{-mr}\\
    &= m^{(m - \varepsilon)/2} \sum_{r \geq R} 2^{\varepsilon r} \, \lambda\p{\textstyle\bigcup \mathcal{S}_r} \xrightarrow[R \to \infty]{} 0.
    \end{aligned}
    $$
    This implies $\mathcal{H}^{(m - \varepsilon)}(N) = 0$, so $\dim_{\operatorname{H}} N \leq m - \varepsilon < m$.

3. Define $\mu$ by placing, for each $r \geq 1$, a point mass of weight $2^{-mr} / r^2$ at the center of each of the $2^{mr}$ cubes $Q \in \mathcal{Q}^m_r$ inside $[0, 1)^m$. 

    Its total mass is bounded:
    $$
    \mu\p{[0, 1)^m} = \sum_{r \geq 1} 2^{mr} \cdot \frac{2^{-mr}}{r^2} < +\infty, 
    $$
    and $\mu$ is supported on $\mathbb{D}^m \cap [0, 1)^m$, so $\mu^*\p{[0, 1)^m \setminus \mathbb{D}^m} = 0$. 
    
    Yet every such $Q$ contains its own center, giving $\mu(Q) \geq r^{-2} \lambda(Q)$. Since $r^2 \leq^* 2^{\frac{\varepsilon}{2} r}$ for $r \geq 1$, any exponentially $\mu$-null $N \subseteq [0, 1)^m$ (with rate $\varepsilon$) is also exponentially $\lambda$-null (with rate $\varepsilon / 2$). And so, the second part of this observation gives $\dim_{\operatorname{H}} N < m$.
:::

This third part is especially important: there is an atomic measure on $\mathbb{Q}^m$ whose mass on dyadic cubes stays within a sub-exponential factor of Lebesgue measure, without letting exponentially $\mu$-null sets exploit its atomicity (to achieve full Hausdorff dimension).

## Optimality by Exponentially Null Sets

We wish to relate optimality dimension to exponentially null sets. Let's sketch the arguments for how each side simulates the other's deletions.

In one direction, by Lemma [%s](#lemma:coding_bound_from_measure), we see how any finite Borel measure $\mu$ may be encoded into an oracle $A$ in such a way as to make $K^A_r(x)$ bounded by $\mu$'s behavior on dyadic cubes. By the $3^m$-neighbor counting argument found in the proof of Lemma [%s](#lemma:measure_bound_almost_everywhere), we will see that every improvement set $N_X(A, B, \varepsilon)$ based on this oracle $A$ is exponentially $\mu$-null. 

Conversely, given an oracle $A$ attaining $\dim_{\operatorname{opt}} X$, we seek a finite Borel measure over $\mathbb{R}^m$ whose exponentially null sets embed into the improvement sets based on $A$. Recall from Section [%s](#section:Semimeasures) the optimal lower-semicomputable discrete semimeasure $\mathbf{m}$ (defined on $\mathbb{Q}^m$), and from Section [%s](#section:Lifting_Prefix_Complexity_to_Reals) the purely atomic additive lift $\mu_{\mathbf{m}^A}$ of $\mathbf{m}^A$ to $\mathbb{R}^m$ sending $E \mapsto \sum_{q \in E \cap \mathbb{Q}^m} \mathbf{m}^A(q)$. We will see that $-\log \mu_{\mathbf{m}^A}(Q_r(x))$ never exceeds $K^A_r(x) + o(r)$, allowing us to embed any exponentially $\mu_{\mathbf{m}^A}$-null set into some improvement set based on $A$.

:::{prf:theorem}
:label: theorem:optimality_dimension_exponentially_null
For every nonempty $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{opt}} X = \max_{\mu} \inf \set{\dim_{\operatorname{H}}(X \setminus N)}{\text{$N \subseteq X$ is exponentially $\mu$-null}},
\end{aligned}
$$

where the maximum is taken over all finite Borel measures $\mu$ on $\mathbb{R}^m$.

In particular, $X$ has optimal Hausdorff oracles if and only if there is a finite Borel measure $\mu$ on $\mathbb{R}^m$ such that $\dim_{\operatorname{H}}(X \setminus N) = \dim_{\operatorname{H}} X$ for every exponentially $\mu$-null $N \subseteq X$.
:::
:::{dropdown} Proof
($\geq$): Fix any finite Borel measure $\mu$ on $\mathbb{R}^m$, and take an oracle $A$ relative to which $Q \mapsto \mu(Q)$ is {term}`lower-semicomputable` on $\mathcal{Q}^m$. We show that for every oracle $B$ and every $\varepsilon > 0$, the {term}`improvement set` $N_X(A, B, \varepsilon)$ is exponentially $\mu$-null.

By Lemma [%s](#lemma:coding_bound_from_measure), $K^A_r(x) \leq -\log \mu(Q_r(x)) + o(r)$ uniformly in $x \in \mathbb{R}^m$. Fix $B$ and $\varepsilon > 0$. For any $x \in N_X(A, B, \varepsilon)$, there are infinitely many $r \in \omega$ with $K^{A, B}_r(x) < K^A_r(x) - \varepsilon r$. These combine to say:
$$
\mu(Q_r(x)) < 2^{-\frac{\varepsilon}{2} r} \cdot 2^{-K^{A, B}_r(x)} \quad (\forall^\infty r).
$$

Thus, denoting for each $r \in \omega$
$$
\mathcal{S}_r := \set{Q \in \mathcal{Q}^m_r}{(\exists x \in Q)\brk{\mu(Q) < 2^{-\frac{\varepsilon}{2} r} \cdot 2^{-K^{A, B}_r(x)}}},
$$
we have that $\bigl(\bigcup \mathcal{S}_r\bigr)_{r \in \omega}$ strongly covers $N_X(A, B, \varepsilon)$. Let's confirm the corresponding sum converges.

For each $Q \in \mathcal{S}_r$, pick any $x_Q \in Q$ and let $q_Q$ witness $K^{A, B}(B_{2^{-r}}(x_Q))$. Just as in the proof of Lemma [%s](#lemma:measure_bound_almost_everywhere), each rational $q \in \mathbb{Q}^m$ serves as $q_Q$ for at most $3^m$ cubes $Q \in \mathcal{S}_r$. By the {term}`Kraft Inequality` ([%s](#theorem:kraft_inequality)) relativized to $A \oplus B$,
$$
\begin{aligned}
\mu\p{\textstyle\bigcup \mathcal{S}_r} = \sum_{Q \in \mathcal{S}_r} \mu(Q)
\leq 2^{-\frac{\varepsilon}{2} r} \sum_{Q \in \mathcal{S}_r} 2^{-K^{A, B}(q_Q)}
\leq 3^m \cdot 2^{-\frac{\varepsilon}{2} r} \sum_{q \in \mathbb{Q}^m} 2^{-K^{A, B}(q)}
\leq^* 2^{-\frac{\varepsilon}{2} r}.
\end{aligned}
$$
Hence 
$$
\sum_{r \in \omega} 2^{\frac{\varepsilon}{4} r} \, \mu\p{\textstyle\bigcup \mathcal{S}_r} \leq^* \sum_{r \in \omega} 2^{-\frac{\varepsilon}{4} r} < +\infty,
$$
so $N_X(A, B, \varepsilon)$ is indeed exponentially $\mu$-null. Therefore
$$
\dim_{\operatorname{H}}\bigl(X \setminus N_X(A, B, \varepsilon)\bigr) \geq \inf \set{\dim_{\operatorname{H}}(X \setminus N)}{\text{$N \subseteq X$ is exponentially $\mu$-null}}.
$$
Since $B$ and $\varepsilon > 0$ were arbitrary, we are done.

($\leq$): By Proposition [%s](#proposition:optimality_dimension_properties), we may fix an oracle $A$ attaining $\dim_{\operatorname{opt}} X$. Then, we set $\mu := \mu_{\mathbf{m}^A}$. We will show that every exponentially $\mu$-null subset $N \subseteq X$ lies in an improvement set based on $A$.

Consider an exponentially $\mu$-null set $N \subseteq X$, witnessed by $\varepsilon > 0$ and $\mathcal{S}_r \subseteq \mathcal{Q}^m_r$. Call $C := \sum_{r \in \omega} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{S}_r} < +\infty$, and define the map $\mathsf{m} : \mathcal{Q}^m \to [0, 1]$ by
$$
\mathsf{m}(Q) := \begin{cases}
\dfrac{2^{\varepsilon r} \, \mu(Q)}{C + 1} & \text{if } Q \in \mathcal{S}_r \text{ (where } r = \operatorname{depth}(Q)\text{)}, \\[8pt]
0 & \text{otherwise.}
\end{cases}
$$
The map's absolute sum satisfies $\sum_{Q \in \mathcal{Q}^m} \mathsf{m}(Q) = \frac{C}{C + 1} \leq 1$, so $\mathsf{m}$ is a {term}`discrete semimeasure` on the finitary collection $\mathcal{Q}^m$. Fix an oracle $B$ which lower-semicomputes $\mathsf{m}$ on $\mathcal{Q}^m$.

Now fix $r \in \omega$ and $x \in \bigcup \mathcal{S}_r$, and let $q \in Q_r(x) \cap \mathbb{Q}^m$ be a rational witness to $K^A(Q_r(x))$. By Lemma [%s](#lemma:cube_vs_point_complexity), Observation [%s](#observation:cube_code_vs_cube_set), and the {term}`Coding Theorem` ([%s](#theorem:coding_theorem)), we deduce:
$$
\begin{aligned}
K^{A, B}_r(x) &\leq^+ K^B_r(x)\\
&= K^B(Q_r(x)) + o(r) & [\text{Lemma~\ref{lemma:cube_vs_point_complexity} relativized to } B]\\
&= K^B(\ulcorner Q_r(x) \urcorner) + o(r) & [\text{Observation~\ref{observation:cube_code_vs_cube_set} relativized to } B]\\
&= -\log \mathbf{m}^B(\ulcorner Q_r(x) \urcorner) + o(r) & [\text{Theorem~\ref{theorem:coding_theorem} relativized to } B]\\
&\leq -\log \mathsf{m}(Q_r(x)) + o(r) & [\text{optimality of } \mathbf{m}^B]\\
&= -\log \mu(Q_r(x)) - \varepsilon r + o(r) & [\text{definition of } \mathsf{m}]\\
&\leq -\log \mathbf{m}^A(q) - \varepsilon r + o(r) & [\text{definition of } \mu]\\
&= K^A(q) - \varepsilon r + o(r) & [\text{Theorem~\ref{theorem:coding_theorem} relativized to } A]\\
&= K^A(Q_r(x)) - \varepsilon r + o(r) & [\text{choice of } q]\\
&= K^A_r(x) - \varepsilon r + o(r). & [\text{Lemma~\ref{lemma:cube_vs_point_complexity} relativized to } A]
\end{aligned}
$$
Thus $K^{A, B}_r(x) < K^A_r(x) - \frac{\varepsilon}{2} r$ for all sufficiently large $r$ with $x \in \bigcup \mathcal{S}_r$. Since $\bigl(\bigcup \mathcal{S}_r\bigr)_{r \in \omega}$ strongly covers $N$, we have $N \subseteq N_X(A, B, \varepsilon / 2)$, and hence
$$
\dim_{\operatorname{H}}(X \setminus N) \geq \dim_{\operatorname{H}}\bigl(X \setminus N_X(A, B, \varepsilon / 2)\bigr) \geq \dim_{\operatorname{opt}} X.
$$
As $N$ was arbitrary, $\mu = \mu_{\mathbf{m}^A}$ attains the maximum.

Proposition [%s](#proposition:optimality_dimension_properties) gives the final clause.
:::

Notice how the proof's ($\geq$) direction strengthens Lemma [%s](#lemma:improvement_set_null): any oracle $A$ lower-semicomputing $\mu$ on $\mathcal{Q}^m$ makes every $N_X(A, B, \varepsilon)$ not merely $\mu^*$-null, but *exponentially* $\mu$-null.

We also notice that Theorem [%s](#theorem:optimality_dimension_exponentially_null) mirrors Theorem [%s](#theorem:frostman_regular_iff_measure_regular), swapping Frostman dimension for optimality dimension.

We also observe how, given Proposition [%s](#proposition:witness_condition_is_free), the *existence* of an optimal Hausdorff oracle reduces to the equality case $\dim_{\operatorname{opt}} X = \dim_{\operatorname{H}} X$. And because the maximum is attained in Theorem [%s](#theorem:optimality_dimension_exponentially_null), a *single* finite Borel measure $\mu$ suffices to witness having optimal Hausdorff oracles. Of course, this is just the special case of the theorem's full characterization of $\dim_{\operatorname{opt}} X$: quantifying how much of $X$ resists deletion of exponentially null sets even when $X$ fails to have optimal oracles.