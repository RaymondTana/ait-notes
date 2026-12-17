---
title: "A Classical Characterization of Optimality Dimension"
label: section:Classical_Characterization_of_Optimality
description: "Exponentially μ-null sets, a purely classical characterization of optimality dimension and optimal Hausdorff oracles in ℝ^m, its Method II outer measure formulation, a classical proof of Marstrand–Mattila across all Grassmannians G(m, n), and comparisons with Orponen and Miyabe."
---

The goal of this chapter has been to find an exact classical characterization of having optimal (Hausdorff) oracles. We actually offer such a characterization for the more general $\dim_{\operatorname{opt}} X$ (with having optimal Hausdorff oracles characterized by the special case $\dim_{\operatorname{opt}} X = \dim_{\operatorname{H}} X$, by Proposition [%s](#proposition:optimality_dimension_properties)).

This characterization will necessarily unify the two popular branches towards having optimal oracles: namely, {term}`Hausdorff measure-regularity<Hausdorff measure-regular>` (i.e., {term}`Frostman-regularity <Frostman-regular>`) and {term}`weak regularity<Weakly regular>`.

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
\mu(Q_r(x)) < 2^{-\frac{\varepsilon}{2} r} \cdot 2^{-K^{A, B}_r(x)} \quad (\exists^\infty r).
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

## Unifying Both Routes to Optimal Oracles

Theorem [%s](#theorem:optimal_oracles_sufficient) features two seemingly unrelated routes to having optimal Hausdorff oracles: {term}`weak regularity <Weakly regular>` and {term}`Hausdorff measure-regularity <Hausdorff measure-regular>` (equivalently, {term}`Frostman-regularity <Frostman-regular>`). 

By Theorem [%s](#theorem:four_dimensions), Hausdorff measure-regularity implies optimality-regularity. Indeed, we now have a classical argument for $\dim_{\operatorname{Frost}} X \leq \dim_{\operatorname{opt}} X$: any metric outer measure $\mu$ with $0 < \mu(X) < +\infty$ may be restricted to $X$ as $\mu \llcorner X$, which itself may be restricted to the Borel subsets of $\mathbb{R}^m$; this produces a finite Borel measure with an associated Method I outer measure to which $\mu \llcorner X$ is absolutely continuous. By the first part of Observation [%s](#observation:exponentially_null_properties), resisting all $\mu$-null deletions trivially implies resisting all exponentially null deletions with respect to its finite Borel restriction. And Theorems [%s](#theorem:frostman_regular_iff_measure_regular) and [%s](#theorem:optimality_dimension_exponentially_null) translate this to say Frostman dimension is bounded by optimality dimension.

Let's show that weak regularity also implies optimality-regularity. But first, recall the notation $N(X, \delta)$ from Definition [%s](#definition:delta_ball_covering_number) for a set $X \subseteq \mathbb{R}^m$ and radius $\delta > 0$: the *$\delta$-ball covering number* of $X$ is the least number of open $\delta$-balls required to cover $X$.

:::{prf:proposition}
:label: proposition:weakly_regular_classical_witness
Let $X \subseteq \mathbb{R}^m$ be {term}`weakly regular` with $s := \dim_{\operatorname{H}} X = \dim_{\operatorname{P}} X > 0$. Then there exists a finite Borel measure $\mu$ on $\mathbb{R}^m$ such that every exponentially $\mu$-null set $N \subseteq X$ has $\dim_{\operatorname{H}} N < s$ (and hence $\dim_{\operatorname{H}}(X \setminus N) = s$).
:::

:::{dropdown} Proof
As shown in Theorem [%s](#theorem:packing_dimension_box_characterization), packing dimension is equivalently characterized as upper modified box-counting dimension. Thus, since $\dim_{\operatorname{P}} X = s$, for each $n \geq 1$, we might cover $X \subseteq \bigcup_{k \in \omega} X_{n, k}$ by nonempty, bounded sets each with {term}`upper box-counting dimension` $\overline{\dim}_{\operatorname{B}} X_{n, k} < s + \frac{1}{n} =: s_n$.

Fixing $n$ and $k$, we may collect for each $r \in \omega$ all the dyadic cubes at depth $r$ meeting $X_{n, k}$: 
$$
\mathcal{D}_{n, k, r} := \set{Q \in \mathcal{Q}^m_r}{Q \cap X_{n, k} \neq \emptyset}. 
$$

Since each open $2^{-r}$-ball meets at most $3^m$ cubes of $\mathcal{Q}^m_r$, it holds that 
$$
\abs{\mathcal{D}_{n, k, r}} \leq 3^m \cdot N(X_{n, k}, 2^{-r})\quad (\forall r \in \omega).
$$ 

Since $\overline{\dim}_{\operatorname{B}} X_{n, k} < s_n$, we have
$$
C_{n, k} := \sum_{r \in \omega} \abs{\mathcal{D}_{n, k, r}} \cdot 2^{-s_n r} \in (0, +\infty).
$$
Define the atomic Borel probability measure
$$
\mu_{n, k} := \frac{1}{C_{n, k}} \sum_{r \in \omega} \sum_{Q \in \mathcal{D}_{n, k, r}} 2^{-s_n r} \, \delta_{\operatorname{center}(Q)},
$$
concentrated on the dyadic rationals, and then form the Borel probability measure
$$
\mu := \sum_{n = 1}^\infty \sum_{k = 0}^\infty 2^{-(n + k + 1)} \, \mu_{n, k}.
$$

Consider an exponentially $\mu$-null subset $N \subseteq X$, witnessed by $\varepsilon > 0$ and $\mathcal{S}_r \subseteq \mathcal{Q}^m_r$ with $\sum_{r \in \omega} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{S}_r} < +\infty$. Without loss of generality, we may assume $\varepsilon < s$, pick $n \geq 1$ with $1 / n < \varepsilon$, and set $s_{n, \varepsilon} := s_n - \varepsilon \in (0, s)$.

Fix $k \in \omega$. Of course, every $Q \in \mathcal{S}_r \cap \mathcal{D}_{n, k, r}$ contains its own center, so
$$
\mu(Q) \geq 2^{-(n + k + 1)} \mu_{n, k}(Q) \geq \frac{2^{-(n + k + 1)}}{C_{n, k}} \cdot 2^{-s_n r} =^* 2^{-s_n r},
$$
up to a scalar depending only on $n$ and $k$. Hence
$$
(\diam Q)^{s_{n, \varepsilon}} = m^{s_{n, \varepsilon}/2} \, 2^{-s_{n, \varepsilon}r} = m^{s_{n, \varepsilon}/2} \, 2^{\varepsilon r} \cdot 2^{-s_n r} \leq^* 2^{\varepsilon r} \, \mu(Q).
$$

Therefore, for every $R \in \omega$, the cubes $\bigcup_{r \geq R} (\mathcal{S}_r \cap \mathcal{D}_{n, k, r})$ cover $N \cap X_{n, k}$ with diameters at most $\sqrt{m} \cdot 2^{-R}$ and direct $s_{n, \varepsilon}$-dimensional weight
$$
\sum_{r \geq R} \sum_{Q \in \mathcal{S}_r \cap \mathcal{D}_{n, k, r}} (\diam Q)^{s_{n, \varepsilon}}
\leq^* \sum_{r \geq R} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{S}_r} \xrightarrow[R \to \infty]{} 0.
$$
Thus $\mathcal{H}^{s_{n, \varepsilon}}(N \cap X_{n, k}) = 0$, giving $\dim_{\operatorname{H}}(N \cap X_{n, k}) \leq s_{n, \varepsilon}$. 

By countable stability of Hausdorff dimension, 
$$
\dim_{\operatorname{H}} N = \sup_{k \in \omega} \dim_{\operatorname{H}}(N \cap X_{n, k}) \leq s_{n, \varepsilon} < s,
$$
and therefore $\dim_{\operatorname{H}}(X \setminus N) = s$.
:::

## Optimality by Method II

Informally, a set is not resilient to the deletion of exponentially null sets if it can be partitioned into an exponentially $\mu$-null piece and an $s$-null piece. 

On $\mathcal{Q}^m$, combining two null ideals corresponds to taking the minimum of their {term}`premeasures <Premeasure>`. That is, given a finite Borel measure $\mu$ on $\mathbb{R}^m$ and $s, \varepsilon > 0$, define the following premeasure on $\mathcal{Q}^m \cup \seq{\emptyset}$:
$$
\rho^{\varepsilon, s}_\mu(Q) := \min\seq{2^{\varepsilon r} \, \mu(Q), \; 2^{-s r}} \qquad (\text{when } Q \in \mathcal{Q}^m_r),
$$
and let $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}$ denote its associated {term}`Method II outer measure`.

:::{prf:proposition}
:label: proposition:optimality_dimension_method_II
For every finite Borel measure $\mu$ on $\mathbb{R}^m$ and every $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\inf\set{\dim_{\operatorname{H}}(X \setminus N)}{\text{$N \subseteq X$ is exponentially $\mu$-null}} = \sup \set{s > 0}{(\forall \varepsilon > 0)\brk{\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X) > 0}}.
\end{aligned}
$$

In particular, for every nonempty $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{opt}} X
&= \max_{\mu} \sup \set{s > 0}{(\forall \varepsilon > 0)\brk{\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X) > 0}} \\
&= \sup \set{s > 0}{(\exists \mu)(\forall \varepsilon > 0)\brk{\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X) > 0}},
\end{aligned}
$$

where $\mu$ ranges over all finite Borel measures on $\mathbb{R}^m$.
:::

:::{dropdown} Proof
We will actually prove a slightly stronger equivalence: for any fixed $s > 0$,
$$
(\exists \varepsilon > 0)\brk{\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X) = 0}
\iff
(\exists \text{ exponentially $\mu$-null } N \subseteq X)\brk{\mathcal{H}^s(X \setminus N) = 0}.
$$
Indeed, the first equation follows from this stronger equivalence:
- Whenever $s$ is strictly less than the LHS of the first equality, every exponentially $\mu$-null $N \subseteq X$ has positive $\mathcal{H}^s(X \setminus N)$. This gives $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X) > 0$ for all $\varepsilon > 0$.
- Conversely, whenever $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X)$ is positive for all $\varepsilon > 0$, every exponentially $\mu$-null $N \subseteq X$ has positive $\mathcal{H}^s(X \setminus N)$, and thus $\dim_{\operatorname{H}}(X \setminus N) \geq s$.

So let us prove this alternate equivalence.

($\Rightarrow$): Suppose $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X) = 0$ for some $\varepsilon > 0$. For each $n \in \omega$, since $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}_{2^{-n}}(X) = 0$, choose a countable cover $\mathcal{D}_n \subseteq \mathcal{Q}^m$ of $X$ by cubes of diameter at most $2^{-n}$ (hence of depth at least $n$) with direct weight
$$
\sum_{Q \in \mathcal{D}_n} \rho^{\varepsilon, s}_\mu(Q) < 2^{-n}.
$$

Partition each $\mathcal{D}_n = \mathcal{A}_n \sqcup \mathcal{B}_n$ by placing 

$$
Q \in \mathcal{A}_n \quad \text{iff} \quad 2^{\varepsilon \operatorname{depth}(Q)} \, \mu(Q) \leq 2^{-s \operatorname{depth}(Q)}.
$$

Let $E \subseteq X$ be the set of points {term}`strongly covered <Strongly covers>` by $\bigl(\bigcup \mathcal{B}_n\bigr)_{n \in \omega}$. We will show that $N := X \setminus E$ is exponentially $\mu$-null with $\mathcal{H}^s(X \setminus N) = 0$.

For every $R \in \omega$, the cubes $\bigcup_{n \geq R} \mathcal{B}_n$ cover $E$ with diameters at most $\sqrt{m} \cdot 2^{-R}$ and direct $s$-dimensional weight
$$
\sum_{n \geq R} \sum_{Q \in \mathcal{B}_n} (\diam Q)^s
=^* \sum_{n \geq R} \sum_{Q \in \mathcal{B}_n} 2^{-s \operatorname{depth}(Q)}
< \sum_{n \geq R} 2^{-n} \xrightarrow[R \to \infty]{} 0,
$$
giving $\mathcal{H}^s(X \setminus N) = \mathcal{H}^s(E) = 0$.

Now, each $x \in N$ lies in $\bigcup \mathcal{B}_n$ for only finitely many $n$, and therefore must lie in $\bigcup \mathcal{A}_n$ for all sufficiently large $n$. Since cubes in $\mathcal{A}_n$ have depth at least $n$, grouping them by depth as $\mathcal{S}_r := \mathcal{Q}^m_r \cap \bigcup_{n \in \omega} \mathcal{A}_n$ gives a sequence $\bigl(\bigcup \mathcal{S}_r\bigr)_{r \in \omega}$ that strongly covers $N$, with

$$
\begin{aligned}
\sum_{r \in \omega} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{S}_r} &= \sum_{r \in \omega} \sum_{Q \in \mathcal{S}_r} 2^{\varepsilon r} \, \mu(Q)\\
&\leq \sum_{n \in \omega} \sum_{Q \in \mathcal{A}_n} 2^{\varepsilon \operatorname{depth}(Q)} \, \mu(Q)\\
&< \sum_{n \in \omega} 2^{-n} < +\infty.
\end{aligned}
$$

Hence $N$ is exponentially $\mu$-null.

($\Leftarrow$): Suppose $N \subseteq X$ is exponentially $\mu$-null, witnessed by $\varepsilon > 0$ and $\mathcal{S}_r \subseteq \mathcal{Q}^m_r$, and $\mathcal{H}^s(X \setminus N) = 0$. By subadditivity of the outer measure $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}$, it suffices to show that both $N$ and $X \setminus N$ are $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}$-null.

For $N$, fix any $\delta > 0$. Since $\rho^{\varepsilon, s}_\mu(Q) \leq 2^{\varepsilon r} \, \mu(Q)$ and $\bigcup_{r \geq R} \mathcal{S}_r$ covers $N$ by cubes of diameter at most $\sqrt{m} \cdot 2^{-R} \leq \delta$ for all sufficiently large $R$,
$$
\mathcal{H}^{\rho^{\varepsilon, s}_\mu}_\delta(N)
\leq \sum_{r \geq R} \sum_{Q \in \mathcal{S}_r} 2^{\varepsilon r} \, \mu(Q)
= \sum_{r \geq R} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{S}_r} \xrightarrow[R \to \infty]{} 0.
$$
Thus $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(N) = \lim_{\delta \to 0^+} \mathcal{H}^{\rho^{\varepsilon, s}_\mu}_\delta(N) = 0$.

For $X \setminus N$, we compare $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}$ directly to $\mathcal{H}^s$. Take any $0 < \delta < 1$ and any $\delta$-cover $(U_i)_i$ of $X \setminus N$. Each $U_i$ of positive diameter satisfies $2^{-(r_i + 1)} \leq \operatorname{diam}(U_i) < 2^{-r_i}$ for some $r_i \in \omega$, so it meets at most $3^m$ cubes of $\mathcal{Q}^m_{r_i}$, each of diameter $\sqrt{m} \cdot 2^{-r_i} \leq 2\sqrt{m} \, \delta$ and direct $\rho^{\varepsilon, s}_\mu$-weight at most $2^{-s r_i} \leq 2^s \operatorname{diam}(U_i)^s$. Else, any singleton $U_i$ can be covered by a single cube of arbitrarily large depth and negligible weight. Taking the infimum over such covers gives
$$
\mathcal{H}^{\rho^{\varepsilon, s}_\mu}_{2\sqrt{m}\,\delta}(X \setminus N) \leq^* \mathcal{H}^s_\delta(X \setminus N),
$$
and letting $\delta \to 0^+$ yields $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X \setminus N) \leq^* \mathcal{H}^s(X \setminus N) = 0$.

Therefore $\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X) \leq \mathcal{H}^{\rho^{\varepsilon, s}_\mu}(N) + \mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X \setminus N) = 0$.

Theorem [%s](#theorem:optimality_dimension_exponentially_null) finishes the proof.
:::

This characterization of optimality dimension does not even involve deleting subsets: it is fully characterized by how finite Borel measures assign mass to dyadic cubes.

:::{prf:corollary}
:label: corollary:optimal_oracles_method_II
A nonempty set $X \subseteq \mathbb{R}^m$ has optimal Hausdorff oracles if and only if there exists a finite Borel measure $\mu$ on $\mathbb{R}^m$ such that
$$
\mathcal{H}^{\rho^{\varepsilon, s}_\mu}(X) > 0 \qquad \text{for every } 0 < s < \dim_{\operatorname{H}} X \text{ and every } \varepsilon > 0.
$$
:::

While every set $X \subseteq \mathbb{R}^m$ satisfies $\mathcal{H}^s(X) > 0$ for all $0 < s < \dim_{\operatorname{H}} X$, the optimality-regular sets are precisely those that remain positive for all $0 < s < \dim_{\operatorname{H}} X$ even after capping the dyadic Hausdorff premeasure $2^{-sr}$ by the term $2^{\varepsilon r} \, \mu(Q)$ coming from a finite Borel measure $\mu$.

## Marstrand–Mattila in All Dimensions

In Section [%s](#section:Frostman_Measures_and_Regularity), we proved Theorem [%s](#theorem:projections_frostman_regular) classically in the plane for $\dim_{\operatorname{Frost}} X$ via Kaufman's energy average, while Theorem [%s](#theorem:Marstrand_optimality_dimension) relied on Stull's planar algorithmic proof for $\dim_{\operatorname{opt}} X$. Meanwhile, T. Orponen gave a purely classical, combinatorial proof of Marstrand–Mattila in all dimensions for {term}`weakly regular` sets (Theorem 1.2 of {cite:t}`Orp21`). With Theorem [%s](#theorem:optimality_dimension_exponentially_null) in hand, we obtain a classical route to Marstrand–Mattila across all Grassmannians $G(m, n)$ for arbitrary $0 < n < m$ (equipped with the rotation-invariant probability measure $\gamma_{m, n}$, as in Theorem [%s](#theorem:marstrand_projection_original)) that extends Orponen's result to all {term}`optimality-regular` sets.

:::{prf:theorem}
:label: theorem:classical_Marstrand_exponentially_null
Let $0 < n < m$, let $X \subseteq \mathbb{R}^m$, and let $s \geq 0$. Suppose $\mu$ is a finite Borel measure on $\mathbb{R}^m$ such that $\dim_{\operatorname{H}}(X \setminus N) \geq s$ for every exponentially $\mu$-null set $N \subseteq X$. Then for $\gamma_{m, n}$-almost every $V \in G(m, n)$,

$$
\begin{aligned}
\dim_{\operatorname{H}}\bigl(\pi_V(X)\bigr) \geq \min\seq{s, n}.
\end{aligned}
$$
:::

:::{dropdown} Proof
The cases of $s = 0$ and $\mu(\mathbb{R}^m) = 0$ are trivial, and normalizing $\mu$ does not affect which subsets are exponentially $\mu$-null, so assume $s > 0$ and $\mu(\mathbb{R}^m) = 1$. 

It suffices to prove for any fixed $0 < t < \min\seq{s, n}$ that $\dim_{\operatorname{H}}(\pi_V(X)) \geq t$ for $\gamma_{m, n}$-almost every $V \in G(m, n)$, since then intersecting the corresponding full measure subsets of $G(m, n)$ over a countable sequence of $t_i \nearrow \min\seq{s, n}$ would yield the claim. 

Fix $t, t_\varepsilon, t_+$ and $\varepsilon > 0$ such that
$$
0 < t < t + 3 \varepsilon =: t_\varepsilon < \min\seq{s, n} \quad \text{and} \quad t_\varepsilon < t_+ < s,
$$
and put $c_m := 3\sqrt{m}$.

1. **Restrict $X$ to a Frostman-like subset $X_{\operatorname{good}}$**:

    An arbitrary Borel measure $\mu$ need not satisfy a Frostman ball bound everywhere, so we discard the points where $\mu$ concentrates too densely and pass to a piece of $X$ where $\mu$ obeys a $t_\varepsilon$-Frostman bound. Define
    $$
    \begin{aligned}
    D &:= \set{x \in \mathbb{R}^m}{(\exists^\infty r)\brk{\mu\bigl(B_{2^{-r}}(x)\bigr) > 2^{-t_\varepsilon r}}}, \\
    F_k &:= \set{x \in \mathbb{R}^m}{(\forall r \geq k)\brk{\mu\bigl(B_{2^{-r}}(x)\bigr) \leq 2^{-t_\varepsilon r}}} \qquad (k \in \omega),
    \end{aligned}
    $$
    so that $\mathbb{R}^m = D \sqcup \bigcup_{k \in \omega} F_k$.

    Since any ball of radius $2^{-r}$ meets at most $3^m$ cubes of $\mathcal{Q}^m_r$, whenever $\mu\bigl(B_{2^{-r}}(x)\bigr) > 2^{-t_\varepsilon r}$, there must be some $Q \in \mathcal{Q}^m_r$ for which $\mu(Q) > 3^{-m} \, 2^{-t_\varepsilon r}$. Moreover, the cube we denote $3Q$ (with the same center and orientation as $Q$ and triple the side-length) must contain $x$.

    No more than $\mu(\mathbb{R}^m) / (3^{-m} 2^{-t_\varepsilon r}) = 3^m 2^{t_\varepsilon r}$ cubes from $\mathcal{Q}^m_r$ may serve as such a $Q$. And, for any fixed $R \in \omega$, all the triple cubes of these cubes across the depths $r \geq R$ serve as a cover of $D$ with direct $t_+$-dimensional weight bounded by:
    $$
    \leq^* \sum_{r \geq R} 2^{-(t_+ - t_\varepsilon) r} \xrightarrow[R \to \infty]{} 0.
    $$
    
    This demonstrates $\mathcal{H}^{t_+}(D) = 0$ and hence $\mathcal{H}^{\rho^{\varepsilon, t_+}_\mu}(D) = 0$ (since $\mathcal{H}^{\rho^{\varepsilon, t_+}_\mu} \leq^* \mathcal{H}^{t_+}$).

    As $t_+ < s$, Proposition [%s](#proposition:optimality_dimension_method_II) gives $\mathcal{H}^{\rho^{\varepsilon, t_+}_\mu}(X) > 0$. By countable subadditivity over $X \subseteq D \cup \bigcup_{k \in \omega} (X \cap F_k)$, some choice of $k$ gives $X_{\operatorname{good}} := X \cap F_k$ satisfying
    $$
    \mathcal{H}^{\rho^{\varepsilon, t_+}_\mu}(X_{\operatorname{good}}) > 0 \quad \text{and} \quad (\forall x \in X_{\operatorname{good}})(\forall r) \brk{\mu\bigl(B_{2^{-r}}(x)\bigr) \leq 2^{t_\varepsilon k} \cdot 2^{-t_\varepsilon r} =^* 2^{-t_\varepsilon r}}.
    $$

    So $\mu$ satisfies the $t_\varepsilon$-Frostman condition at every point of this positive $\mathcal{H}^{\rho^{\varepsilon, t_+}_\mu}$-measure subset $X_{\operatorname{good}} \subseteq X$.

2. **Bound the contribution from heavy projected tubes**:

    For each $V \in G(m, n)$, let $\mu_V(E) := \mu(\pi_V^{-1}(E))$. A standard fact of geometric measure theory called the *Grassmannian transversality bound* bounds how probable it is for a projection under $\pi_V$ to be small (see Lemma 3.11 of {cite:t}`Mat95` for further details): it states that for every $z \in \mathbb{R}^m \setminus \seq{0}$ and $\delta > 0$,
    $$
    \gamma_{m, n}\set{V \in G(m, n)}{\norm{\pi_V(z)} < \delta} \leq^* \min\seq{1, \p{\frac{\delta}{\norm{z}}}^n},
    $$
    with hidden constant depending only on $m$ and $n$. 
    
    Note that for any $x \in X_{\operatorname{good}}$, since $\mu$ is $t_\varepsilon$-Frostman on $x$, we have $\mu(\seq{x}) = 0$. Moreover, for any $r \in \omega$, applying Fubini's Theorem and the Grassmannian transversality bound yields
    $$
    \begin{aligned}
    \int_{G(m, n)} &\mu_V\bigl(B_{c_m 2^{-r}}(\pi_V x)\bigr) \, d\gamma_{m, n}(V)\\
    &= \int_{\mathbb{R}^m} \gamma_{m, n}\set{V \in G(m, n)}{\norm{\pi_V(y - x)} < c_m 2^{-r}} \, d\mu(y) \\
    &\leq^* \int_{\mathbb{R}^m} \min\seq{1, \p{\frac{2^{-r}}{\norm{y - x}}}^n} \, d\mu(y)\\
    &\leq \mu\bigl(B_{2^{-r}}(x)\bigr) + \sum_{j = 0}^{r - 1} \p{\frac{2^{-r}}{2^{-(j + 1)}}}^n \mu\bigl(B_{2^{-j}}(x) \setminus B_{2^{-(j + 1)}}(x)\bigr) \\
    &\qquad + 2^{-nr} \, \mu\bigl(\mathbb{R}^m \setminus B_1(x)\bigr)\\
    &\leq^* 2^{-t_\varepsilon r} + 2^{-nr} \sum_{j = 0}^{r - 1} 2^{(n - t_\varepsilon) j} + 2^{-nr}\\
    &=^* 2^{-t_\varepsilon r},
    \end{aligned}
    $$
    where the fourth line splits $\mathbb{R}^m$ into $B_{2^{-r}}(x)$, the dyadic shells $B_{2^{-j}}(x) \setminus B_{2^{-(j + 1)}}(x)$ (on which $\norm{y - x} \geq 2^{-(j + 1)}$), and $\mathbb{R}^m \setminus B_1(x)$ (on which $\norm{y - x} \geq 1$), and the final step uses $t_\varepsilon < n$ to bound the geometric sum.

    For each $Q \in \mathcal{Q}^m_r$ meeting $X_{\operatorname{good}}$, fix one representative $x_Q \in Q \cap X_{\operatorname{good}}$, and collect the cubes lying in heavy projected tubes:
    $$
    \mathcal{T}_{V, r} := \set{Q \in \mathcal{Q}^m_r}{Q \cap X_{\operatorname{good}} \neq \emptyset \text{ and } \mu_V\bigl(B_{c_m 2^{-r}}(\pi_V x_Q)\bigr) > 2^{-(t + \varepsilon) r}}.
    $$
    We claim that these heavy-tube cubes contribute negligibly to the measure of $X_{\operatorname{good}}$ under $\rho^{\varepsilon, t_+}_\mu$. In particular, we claim $\sum_r 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{T}_{V, r}} < +\infty$ for almost every $V \in G(m, n)$. It suffices to bound the average $\mu$-mass of $\bigcup \mathcal{T}_{V, r}$ across $V \in G(m, n)$. Note that $t_\varepsilon - (t + \varepsilon) = 2\varepsilon$ and that $\mu(\mathbb{R}^m) = 1$, and apply Tonelli's Theorem and Markov's Inequality:
    $$
    \begin{aligned}
    \int_{G(m, n)} \mu\p{\textstyle\bigcup \mathcal{T}_{V, r}} \, d\gamma_{m, n}(V)
    &= \sum_{\substack{Q \in \mathcal{Q}^m_r \\ Q \cap X_{\operatorname{good}} \neq \emptyset}} \mu(Q) \, \gamma_{m, n}\set{V \in G(m, n)}{Q \in \mathcal{T}_{V, r}}\\
    &\leq \sum_{\substack{Q \in \mathcal{Q}^m_r \\ Q \cap X_{\operatorname{good}} \neq \emptyset}} \mu(Q) \cdot 2^{(t + \varepsilon) r} \int_{G(m, n)} \mu_V\bigl(B_{c_m 2^{-r}}(\pi_V x_Q)\bigr) \, d\gamma_{m, n}(V)\\
    &\leq^* \sum_{\substack{Q \in \mathcal{Q}^m_r \\ Q \cap X_{\operatorname{good}} \neq \emptyset}} \mu(Q) \cdot 2^{(t + \varepsilon) r} \cdot 2^{-t_\varepsilon r}\\
    &\leq 2^{-2\varepsilon r}.
    \end{aligned}
    $$
    We scale by $2^{\varepsilon r}$, sum over $r \in \omega$, and apply Tonelli's Theorem once more to confirm:
    $$
    \int_{G(m, n)} \sum_{r \in \omega} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{T}_{V, r}} \, d\gamma_{m, n}(V) \leq^* \sum_{r \in \omega} 2^{-\varepsilon r} < +\infty.
    $$

3. **Lift covers of $\pi_V(X_{\operatorname{good}})$ to covers of $X_{\operatorname{good}}$**:

    Fix any $V \in G(m, n)$ in the full-$\gamma_{m, n}$-measure set satisfying:
    $$
    \sum_r 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{T}_{V, r}} < +\infty.
    $$
    
    Identify $V$ isometrically with $\mathbb{R}^n$, and suppose for contradiction that $\dim_{\operatorname{H}}(\pi_V(X)) < t$. Then, by monotonicity, $\mathcal{H}^t(\pi_V(X_{\operatorname{good}})) = 0$. This means, for any $\delta > 0$, $W > 0$, and $R \in \omega$ satisfying $\sqrt{m} \cdot 2^{-R} \leq \delta$, there exists a cover $\mathcal{I} \subseteq \mathcal{Q}^n_{\geq R}$ of $\pi_V(X_{\operatorname{good}})$ by $n$-dimensional dyadic cubes of depth at least $R$ with 
    $$
    \sum_{I \in \mathcal{I}} 2^{-t \operatorname{depth}(I)} < W.
    $$

    For each $I \in \mathcal{I}$ of depth $r := \operatorname{depth}(I)$, collect all the $m$-dimensional dyadic cubes of the same depth not in the corresponding heavy projected tube and meeting both $X_{\operatorname{good}}$ and $I$ (when projected via $V$) into the set:
    $$
    \mathcal{L}_I := \set{Q \in \mathcal{Q}^m_r \setminus \mathcal{T}_{V, r}}{Q \cap X_{\operatorname{good}} \neq \emptyset \text{ and } \pi_V(Q) \cap I \neq \emptyset}.
    $$
    
    We claim for all $I \in \mathcal{I}$ that $\bigcup \mathcal{L}_I$ has small $\mu$-measure: i.e., that $\mu\p{\bigcup \mathcal{L}_I} \leq 2^{-(t + \varepsilon) r}$. This is clear when $\mathcal{L}_I = \emptyset$, so assume $\mathcal{L}_I$ is non-empty, and fix any $Q \in \mathcal{L}_I$. Then, for every $Q' \in \mathcal{L}_I$ and $x' \in Q'$, since $\pi_V$ is $1$-Lipschitz and $n < m$, we have
    
    $$
    \begin{aligned}
        \norm{\pi_V(x') - \pi_V(x_Q)}
        &\leq \diam(Q) + \diam(I) + \diam(Q') \\
        &= (2\sqrt{m} + \sqrt{n}) \cdot 2^{-r} < c_m 2^{-r}.
    \end{aligned}
    $$

    Thus every $Q' \in \mathcal{L}_I$ lies inside $\pi_V^{-1}\bigl(B_{c_m 2^{-r}}(\pi_V x_Q)\bigr)$, and because $Q \notin \mathcal{T}_{V, r}$,
    $$
    \begin{aligned}
    \mu\p{\textstyle\bigcup \mathcal{L}_I} \leq \mu_V\bigl(B_{c_m 2^{-r}}(\pi_V x_Q)\bigr) \leq 2^{-(t + \varepsilon) r}.
    \end{aligned}
    $$

    Now $\bigcup_{r \geq R} \mathcal{T}_{V, r} \cup \bigcup_{I \in \mathcal{I}} \mathcal{L}_I$ covers $X_{\operatorname{good}}$ by dyadic cubes of diameter at most $\sqrt{m} \cdot 2^{-R} \leq \delta$. Recalling that $\rho^{\varepsilon, t_+}_\mu(Q) \leq 2^{\varepsilon \operatorname{depth}(Q)} \, \mu(Q)$, we obtain
    $$
    \begin{aligned}
    \mathcal{H}^{\rho^{\varepsilon, t_+}_\mu}_\delta(X_{\operatorname{good}})
    &\leq \sum_{r \geq R} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{T}_{V, r}} + \sum_{I \in \mathcal{I}} 2^{\varepsilon \operatorname{depth}(I)} \, \mu\p{\textstyle\bigcup \mathcal{L}_I} \\
    &\leq \sum_{r \geq R} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{T}_{V, r}} + \sum_{I \in \mathcal{I}} 2^{-t \operatorname{depth}(I)} \\
    &< \sum_{r \geq R} 2^{\varepsilon r} \, \mu\p{\textstyle\bigcup \mathcal{T}_{V, r}} + W.
    \end{aligned}
    $$
    Letting $W \to 0^+$ and then $R \to \infty$ gives $\mathcal{H}^{\rho^{\varepsilon, t_+}_\mu}_\delta(X_{\operatorname{good}}) = 0$ for every $\delta > 0$, contradicting $\mathcal{H}^{\rho^{\varepsilon, t_+}_\mu}(X_{\operatorname{good}}) > 0$.
:::

Theorem [%s](#theorem:optimality_dimension_exponentially_null) guarantees there is a finite Borel measure exactly satisfying the assumptions of Theorem [%s](#theorem:classical_Marstrand_exponentially_null) for $s = \dim_{\operatorname{opt}} X$. This yields the full-dimensional Marstrand–Mattila Projection Theorem for optimality dimension and hence for every set with optimal Hausdorff oracles:

:::{prf:corollary} Generalization of Theorem 1.2 of {cite:t}`Orp21` and Theorem 22 of {cite:t}`Stu21`
:label: corollary:Marstrand_optimality_dimension_general
For every $0 < n < m$, every $X \subseteq \mathbb{R}^m$, and $\gamma_{m, n}$-almost every $V \in G(m, n)$,

$$
\begin{aligned}
\dim_{\operatorname{H}}\bigl(\pi_V(X)\bigr) \geq \min\seq{\dim_{\operatorname{opt}} X, \, n}.
\end{aligned}
$$

In particular, if $X \subseteq \mathbb{R}^m$ has optimal Hausdorff oracles, then for $\gamma_{m, n}$-almost every $V \in G(m, n)$,

$$
\begin{aligned}
\dim_{\operatorname{H}}\bigl(\pi_V(X)\bigr) = \min\seq{\dim_{\operatorname{H}} X, \, n}.
\end{aligned}
$$
:::