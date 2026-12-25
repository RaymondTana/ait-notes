---
title: "Point-to-Set Principles"
label: section:PTS
description: "Point-to-set principles: characterizing the Hausdorff dimension and measure of a set by the relativized effective dimensions of its individual points."
---

AIT defines {term}`effective dimension` under an algorithmic restriction; but in the limit of stronger computational powers, it is intuitive that AIT might recover the classically-defined fractal dimensions. The {term}`point-to-set principles <Point-to-Set Principle>` formalize this. In this context, a point-to-set (PTS) principle will characterize the fractal dimension or measure content of a subset by some {term}`local dimension` or measure assigned to its elements. We summarize the few PTS principles known for {term}`Hausdorff dimension` and the $s$-dimensional {term}`Hausdorff outer measures <Hausdorff outer measure>` via algorithmically-restricted quantities.

## PTS for Hausdorff and Packing Dimensions

Certain fractal dimension notions have pointwise, algorithmic characterizations (over simple spaces such as Cantor space and Euclidean space). This was originally shown for Hausdorff dimension in 2017 by J. Lutz and N. Lutz {cite:p}`LL18`.

:::{prf:theorem} {term}`Point-to-Set Principle`; Theorem 1 of {cite:t}`LL18`
:label: theorem:PTS_for_H_dimension
For any $X \subseteq 2^\omega$ or $X \subseteq \mathbb{R}^m$, we have

$$
\begin{aligned}
\dim_{\operatorname{H}} X = \min_{A \in 2^{\leq \omega}} \sup_{x \in X} \dim^A(x).
\end{aligned}
$$
:::

Notably, this implies that for each subset $X$, there exists an {term}`oracle` $A \in 2^{\leq \omega}$ which is powerful enough to simulate Hausdorff dimension by ML-$A$-$s$-tests. Any such oracle is called a **Hausdorff oracle** for $X$. 

An analogous formula holds for classical {term}`packing dimension`, swapping {term}`weak effective dimension <Effective Hausdorff dimension>` $\dim$ for {term}`strong dimension` $\operatorname{Dim}$:

:::{prf:theorem} {term}`Strong Point-to-Set Principle <Point-to-Set Principle>`; Theorem 2 of {cite:t}`LL18`
:label: theorem:PTS_for_Packing_dimension
For any $X \subseteq 2^\omega$ or $X \subseteq \mathbb{R}^m$, we have

$$
\begin{aligned}
\dim_{\operatorname{P}} X = \min_{A \in 2^{\leq \omega}} \sup_{x \in X} \operatorname{Dim}^A(x).
\end{aligned}
$$
:::

Likewise, any oracle attaining this minimum is called a **packing oracle** for $X$.

The main insight used to prove the Point-to-Set Principle involves the ability to build for a fixed set $X \subseteq \mathbb{R}^m$ an oracle $A$ with knowledge of how $X$ intersects with any given {term}`dyadic cube` from $\mathcal{Q}^m$. Arbitrary covers of $X$ exhibiting $\dim_{\operatorname{H}} X$ may be approximated using covers comprising dyadic cubes, and so the Hausdorff dimension of $X$ is the supremum of the size of the intersection with $X$ along nested sequences of dyadic cubes. Suppose that the intersection of a nested sequence intersecting with $X$ is the singleton set containing $x \in X$. Then $\dim^A(x)$ exactly captures how much dimension $X$ takes on at $x$.

In practice, the power of the Point-to-Set Principle is in proving lower-bounds for Hausdorff dimension. As remarked to me by Ryan Bushling, one might as well consider this a *local-to-global* principle for the following reason: in order to witness a lower bound on $\dim_{\operatorname{H}}X$, it is not enough to find a single sufficiently-random element $x \in X$, for any countable number of reals could be coded into an oracle. Instead, one must demonstrate the existence of *many* highly-complex elements of $X$, which requires knowledge of a large portion of the set to do.

The Point-to-Set Principle has found applications across geometric measure theory, including in bounding the Hausdorff dimension of Furstenberg sets {cite:p}`LS16; Stu18`, lineal extensions {cite:p}`BF25`, distance sets {cite:p}`ABW23`, and pinned-distance sets {cite:p}`Stu22_pinned`; as well as in extending the {term}`Marstrand-Mattila Projection Theorem` {cite:p}`Stu21`.

Well before the full Point-to-Set Principle was proved, L. Staiger {cite:p}`Sta89` and B. Ryabko {cite:p}`Rya93; Rya94` had already observed versions of the Point-to-Set Principle for simply-definable classes such as $\Sigma^0_2$-classes. This was slightly generalized by J. Hitchcock in {cite:t}`Hit05` in what he calls a *correspondence principle* between {term}`constructive dimension` and Hausdorff dimension {cite:p}`Hit05`. The spirit of any correspondence principle is to characterize a classical notion by unrelativized, effective means (i.e., avoiding oracles).

:::{prf:theorem} Correspondence Principle for {term}`Hausdorff dimension`, Theorem 5.3 of {cite:t}`Hit05`
:label: theorem:correspondence_principle_for_H_dimension
For any [$\Sigma^0_2$-class](<#term-Lightface Borel hierarchy>) $X \subseteq 2^\omega$, we have

$$
\begin{aligned}
\dim_{\operatorname{H}} X = \dim(X).
\end{aligned}
$$
:::

Hitchcock further showed that this correspondence broke down immediately beyond this level of the {term}`lightface Borel hierarchy`. 

Theorem 3.1 of {cite:t}`Con08` actually gives a countable $\Pi^0_1$ class with zero packing dimension yet full {term}`effective packing dimension`. This rules out a correspondence principle for packing dimension even at the level of {term}`effectively closed` sets.

## PTS and Local Dimensions of Measures

Recall the Lemmas [%s](#lemma:coding_bound_from_measure) and [%s](#lemma:measure_bound_almost_everywhere), which established the asymptotic agreement between the lift of {term}`prefix complexity` to $\mathbb{R}^m$ and the quantity $-\log \nu(Q_r(x))$ for any {term}`finite Borel measure` over $\mathbb{R}^m$. Dividing these results by the precision level suggests a local dimension notion over the dyadic cubes analogous to the form defined over Cantor space in Definition [%s](#definition:local_dimension). 

:::{prf:definition}
:label: definition:dyadic_local_dimension
Let $\nu$ be a finite Borel measure on $\mathbb{R}^m$ and $x \in \mathbb{R}^m$. The **lower** and **upper dyadic local dimensions** of $\nu$ at $x$ are
$$
\begin{aligned}
\underline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \nu(x) &:= \liminf_{r \to \infty} \frac{-\log \nu(Q_r(x))}{r}, \quad \text{and}\\
\overline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \nu(x) &:= \limsup_{r \to \infty} \frac{-\log \nu(Q_r(x))}{r}.
\end{aligned}
$$
:::

The asymptotic agreements from Lemmas [%s](#lemma:coding_bound_from_measure) and [%s](#lemma:measure_bound_almost_everywhere) thus relate these {term}`dyadic local dimensions <Dyadic local dimension>` back to the effective dimensions over $\mathbb{R}^m$.

:::{prf:corollary}
:label: corollary:effective_vs_dyadic_local_dimension
Let $\nu$ be a finite Borel measure on $\mathbb{R}^m$.
1. Suppose $A$ {term}`lower-semicomputes <Lower-semicomputable>` $Q \mapsto \nu(Q)$ on $\mathcal{Q}^m$. Then for every $x \in \mathbb{R}^m$: we have 
$$
\begin{aligned} 
\dim^A(x) \leq \underline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \nu(x) \quad \text{and} \quad \operatorname{Dim}^A(x) \leq \overline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \nu(x).
\end{aligned}
$$
2. For each fixed {term}`oracle` $A$ and for $\nu$-almost every $x$, we have
$$
\dim^A(x) \geq \underline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \nu(x) \quad \text{and} \quad \operatorname{Dim}^A(x) \geq \overline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \nu(x).
$$
:::

So, for each fixed oracle which knows how $\nu$ acts on the dyadic cubes, both effective dimensions agree $\nu$-almost everywhere with the corresponding dyadic local dimensions for $\nu$. Combined with the {term}`point-to-set principles <Point-to-Set Principle>`, we deduce Billingsley's lemma.

:::{prf:theorem} Billingsley's Lemma, dyadic form; cf. Lemma 1.4.1 of {cite:t}`BP17`
:label: theorem:dyadic_Billingsley
Let $\nu$ be a finite Borel measure on $\mathbb{R}^m$, $X \subseteq \mathbb{R}^m$, and $s \geq 0$.
1. $(\forall x \in X) [\underline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \nu(x) \leq s] \implies \dim_{\operatorname{H}} X  \leq s$.
2. $\nu^*(X) > 0$ and $(\forall x \in X) [\underline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \nu(x) \geq s] \implies \dim_{\operatorname{H}} X \geq s$.

The same holds with $\overline{\dim}^{\mathcal{Q}}_{\operatorname{loc}}$ and $\dim_{\operatorname{P}}$.
:::


:::{dropdown} Proof
1. Since $\mathcal{Q}^m$ is countable, some oracle $A$ lower-semicomputes $Q \mapsto \nu(Q)$. By Corollary [%s](#corollary:effective_vs_dyadic_local_dimension), $\dim^A(x) \leq s$ on $X$, so applying the Point-to-Set principle [%s](#theorem:PTS_for_H_dimension):
   $$
   \dim_{\operatorname{H}} X \leq \sup_{x \in X} \dim^A(x) \leq s.
   $$

2. Fix any oracle $A$. By Corollary [%s](#corollary:effective_vs_dyadic_local_dimension), the set of $x$ with $\dim^A(x) < \underline{\dim}^{\mathcal{Q}}_{\operatorname{loc}} \nu(x)$ is contained in a [$\nu$-null set](<#term-Null set>) $E$. Since $\nu^*(X) > 0$, some $x \in X \setminus E$ has $\dim^A(x) \geq s$. As $A$ was arbitrary, the Point-to-Set principle [%s](#theorem:PTS_for_H_dimension) gives $\dim_{\operatorname{H}} X \geq s$.

For packing dimension, use $\operatorname{Dim}$ for the effective dimension, and appeal to the Point-to-Set principle for packing dimension [%s](#theorem:PTS_for_Packing_dimension).
:::

Billingsley's Lemma contributes to the "local-to-global" theme of the point-to-set principles: how $\nu$ behaves on dyadic cubes local to the points of a set implies a global property about that set.

## PTS by Coding on Balls

K. Miyabe observed that the point-to-set principle factors into a purely classical coding theorem, followed by an encoding of countable data into an oracle {cite:p}`Miy26`.

Going forward, let $\mathcal{B}$ denote the collection of closed balls of positive radius in $\mathbb{R}^m$.

:::{prf:definition} Definitions 3.1, 3.2, and 4.1 of {cite:t}`Miy26`
:label: definition:prefix_free_ball_code
A **prefix-free ball code** is a map $\varphi : D \to \mathcal{B}$, where $D \subseteq 2^{<\omega}$ is {term}`prefix-free`. For $x \in \mathbb{R}^m$ and $r \in \omega$, its **code length** under $\varphi$ is

$$
\begin{aligned}
L^\varphi_r(x) := \min \set{\operatorname{len}(\pi)}{\pi \in D,\ x \in \varphi(\pi),\ \operatorname{diam} \varphi(\pi) \leq 2^{-r}},
\end{aligned}
$$

or $+\infty$ if no such $\pi$ exists. The code is **rational** if all of its values are rational closed balls.
:::

Note that Miyabe writes $K_\varphi(x; r)$ where we write $L^\varphi_r(x)$.

:::{prf:theorem} Theorem 1.1 (Theorems 3.3 and 4.2) of {cite:t}`Miy26`
:label: theorem:ball_code_characterization
For every nonempty $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{H}} X &= \min_{\varphi} \sup_{x \in X} \liminf_{r \to \infty} \frac{L^\varphi_r(x)}{r} =: \min_\varphi \operatorname{bcdim}_\varphi(X), \\
\dim_{\operatorname{P}} X &= \min_{\varphi} \sup_{x \in X} \limsup_{r \to \infty} \frac{L^\varphi_r(x)}{r} =: \min_\varphi \operatorname{bcDim}_\varphi(X),
\end{aligned}
$$

where $\varphi$ ranges over {term}`prefix-free ball codes <Prefix-free ball code>`.
:::

One might view the Hausdorff dimension result above as a Euclidean, ball-based counterpart to B. Ryabko's coding theorem for combinatorial sources in $A^\omega$ {cite:p}`Rya86`.

Here, we reproduce Miyabe's proofs.

:::{dropdown} Proof
1. **Hausdorff dimension**:
   Fix $\varphi$ and let $s := \sup_{x \in X} \liminf_r L^\varphi_r(x) / r$. Let's prove $\dim_{\operatorname{H}} X \leq s$. Consider any $s' > s$. Each $x \in X$ has infinitely many $r \in \omega$ with a name $\pi$ such that $x \in \varphi(\pi)$ of $\operatorname{diam} \varphi(\pi) \leq 2^{-r}$ and $\operatorname{len}(\pi) < s' \cdot r$. Thus,
   $$
   \operatorname{diam}(\varphi(\pi))^{s'} < 2^{-\operatorname{len}(\pi)}.
   $$ 

   As the length of these witnessing names must tend to infinity, it follows that for every $N$, the balls $\varphi(\pi)$ with $\operatorname{len}(\pi) \geq N$ and $\operatorname{diam}(\varphi(\pi))^{s'} < 2^{-\operatorname{len}(\pi)}$ cover $X$, each with diameter less than $2^{-N/s'}$. They exhibit

   $$
   \begin{aligned}
   \mathcal{H}^{s'}_{2^{-N/s'}}(X) \leq \sum_{\pi \in D,\ \operatorname{len}(\pi) \geq N} 2^{-\operatorname{len}(\pi)} \longrightarrow 0
   \end{aligned}
   $$

   by the {term}`Kraft Inequality` [%s](#theorem:kraft_inequality). Hence $\mathcal{H}^{s'}(X) = 0$ and so $\dim_{\operatorname{H}} X \leq s$.

   Now let's show $\dim_{\operatorname{H}} X$ is attainable. Let $s_n := \dim_{\operatorname{H}} X + \frac{1}{n}$. Each $\mathcal{H}^{s_n}(X) = 0$, so there exists a cover $\mathsf{B}_n$ of $X$ by rational closed balls $\overline{B}$ with, say, $\operatorname{diam} \overline{B} \leq 2^{-n}$ and $\sum (\operatorname{diam} \overline{B})^{s_n} \leq 2^{-n}$. We might encode these covers into a prefix-free code $\varphi$ by requesting for each such $\overline{B}$ a name of length $\ceil{s_n \cdot \log (1 / \operatorname{diam} \overline{B})}$. These requests have total Kraft weight at most 
   $$
   \sum_n \sum_{\overline{B} \in \mathsf{B}_n} 2^{-\ceil{s_n \cdot \log (1 / \operatorname{diam} \overline{B})}} \leq \sum_n 2^{-n} \leq 1,
   $$
   so the countable Kraft inequality (Lemma 3.6 of {cite:t}`Miy26`) guarantees such a $\varphi$. 

   Given $x \in X$ and $n \in \omega$, choose $x \in \overline{B} \in \mathsf{B}_n$ and let $r := \floor{\log(1 / \operatorname{diam} \overline{B})} \geq n$. Then,
   $$
   \frac{L^\varphi_r(x)}{r} < s_n + \frac{s_n + 1}{n} \implies \liminf_r \frac{L^\varphi_r(x)}{r} \leq \dim_{\operatorname{H}} X.
   $$
2. **Packing dimension**: 
   Fix $\varphi$ and take $s > \sup_{x \in X} \limsup_r L^\varphi_r(x) / r$ (assuming the supremum is finite). Let's prove $\dim_{\operatorname{P}} X \leq s$. 

   Write $X$ as a union over $k$ of the sets where $L^\varphi_r(x) < s r$ for all $r \geq k$. Each such set is covered at depth $r \geq k$ by at most $2^{sr}$ balls of diameter at most $2^{-r}$, by the Kraft inequality [%s](#theorem:kraft_inequality). Hence, every nonempty piece is bounded with upper box dimension at most $s$. So Theorem [%s](#theorem:packing_dimension_box_characterization) shows $\dim_{\operatorname{P}} X \leq s$.

   For the reverse direction, start by defining for each $n \geq 1$ a cover by nonempty bounded sets $X_{n, i}$ of upper box dimension less than $s_n := \dim_{\operatorname{P}} X + 1/n$. At each depth $r \in \omega$, pick one closed ball of diameter $2^{-r}$ per depth-($r + d$) dyadic cube of $X_{n, i}$ where $d$ satisfies $\sqrt{m} 2^{-d} \leq 1$. The sum $\sum_r 2^{-s_n r} N_{r + d}(X_{n, i})$ must converge, and we may choose an integer $c_{n, i} \geq 0$ so that $\ceil{s_n r} + c_{n, i}$ so that these balls have total Kraft weight at most $2^{- n - i - 1}$ over all $r$. This builds a prefix-free code where each $x$ belongs to some such piece for each $n$, giving $\limsup^\varphi_r(x) / r \leq s_n$ for each $n$. 
   <!-- Question: is this really Miyabe's proof? -->
:::

The effective version follows by rationalizing a minimizing code and storing it in an oracle.

:::{prf:lemma} Lemmas 5.2 and 5.4 of {cite:t}`Miy26`
:label: lemma:rationalize_and_encode_ball_codes
1. For every {term}`prefix-free ball code` $\varphi$, there is a rational prefix-free ball code $\varphi'$ with $L^{\varphi'}_r(x) \leq L^\varphi_{r+1}(x)$ for all $x$ and $r$.
2. For every rational prefix-free ball code $\varphi$, there is an {term}`oracle` $A$ with $L^{\mathbf{U}^A}_r(x) \leq^+ L^\varphi_r(x)$ for all $x$ and $r$.
:::

One can prove the first part by enlarging each ball of the original ball code to a rational closed ball of less than twice its diameter. For the second part: it suffices to encode both the domain and graph of the ball code.

:::{prf:theorem} {term}`Point-to-Set Principles <Point-to-Set Principle>` via {term}`Ball Codes <Prefix-free ball code>`; Theorem 5.5 of {cite:t}`Miy26`
:label: theorem:PTS_coding_form
For every nonempty $X \subseteq \mathbb{R}^m$,

$$
\begin{aligned}
\dim_{\operatorname{H}} X &= \min_{A \in 2^{\leq \omega}} \sup_{x \in X} \liminf_{r \to \infty} \frac{L^{\mathbf{U}^A}_r(x)}{r} =: \min_{A \in 2^{\leq \omega}} \operatorname{bcdim}^{\mathbf{U}^A}(X), \\
\dim_{\operatorname{P}} X &= \min_{A \in 2^{\leq \omega}} \sup_{x \in X} \limsup_{r \to \infty} \frac{L^{\mathbf{U}^A}_r(x)}{r} =: \min_{A \in 2^{\leq \omega}} \operatorname{bcDim}^{\mathbf{U}^A}(X).
\end{aligned}
$$
:::

:::{dropdown} Proof
Each $\mathbf{U}^A$ is a prefix-free ball code, so Theorem [%s](#theorem:ball_code_characterization) gives "$\geq$". For the reverse, take a minimizing code, rationalize it, and encode it into an oracle by Lemma [%s](#lemma:rationalize_and_encode_ball_codes).
:::

By Proposition [%s](#proposition:ball_vs_point_complexity), these are exactly $\dim^A(x)$ and $\operatorname{Dim}^A(x)$. So Theorem [%s](#theorem:PTS_coding_form) recovers Theorem [%s](#theorem:PTS_for_H_dimension) and its packing analogue (Corollary 5.9 of {cite:t}`Miy26`). Conversely, granting the point-to-set principle, the same two lemmas recover the rational-ball case of Theorem [%s](#theorem:ball_code_characterization).

## PTS for Hausdorff Measures

The original Point-to-Set Principle has recently been refined to the $s$-dimensional Hausdorff outer measures by P. Lutz and J. Miller {cite:p}`LM24`. These results also expand on the complexity characterizations of various partial randomness notions from Theorem [%s](#theorem:complexity_characterizations_of_randomness).

:::{prf:theorem}
:label: theorem:PTS_log_s_measure_and_sigma_finite
For every $X \subseteq 2^\omega$ and $s \geq 0$,

$$
\begin{aligned}
\log \mathcal{H}^s(X) =^+ \inf_{A \in 2^{\leq \omega}} \sup_{x \in X} \liminf_{r \to \infty}  \operatorname{\Delta M}^A_s(\restrict{x}{r}),
\end{aligned}
$$

and $X$ is not [$\sigma$-finite](#term-sigma-finite) with respect to $\mathcal{H}^s$ if and only if

$$
\begin{aligned}
(\forall A \in 2^{\leq \omega})(\exists x \in X) \brk{ \liminf_{r \to \infty} \operatorname{\Delta M}^A_s(\restrict{x}{r}) = \infty }.
\end{aligned}
$$
:::

By Theorem [%s](#theorem:complexity_characterizations_of_randomness), $X$ is not $\sigma$-finite in dimension $s$ if and only if there is a [strong Solovay-$A$-$s$-random](#term-random) element in $X$ for every oracle $A$.

:::{prf:corollary}
:label: corollary:PTS_null_or_finite
For every $X \subseteq 2^\omega$ and $s \geq 0$,

$$
\begin{aligned}
\mathcal{H}^s(X) > 0 & \iff(\forall A \in 2^{\leq \omega})(\exists x \in X)\brk{\liminf_{r \to \infty} \operatorname{\Delta M}_s^A(\restrict{x}{r}) > -\infty}\\
& \iff(\forall A \in 2^{\leq \omega})(\exists x \in X)\brk{\liminf_{r \to \infty} \operatorname{\Delta P}_s^A(\restrict{x}{r}) > -\infty}, \\
\mathcal{H}^s(X) < \infty &\iff (\exists A \in 2^{\leq \omega}) \brk{\sup_{x \in X} \liminf_{r \to \infty} \operatorname{\Delta M}_s^A(\restrict{x}{r}) < \infty}.
\end{aligned}
$$
:::

Again by Theorem [%s](#theorem:complexity_characterizations_of_randomness), $X$ is not $s$-null if and only if there is an ML-$A$-$s$-random element in $X$ for every oracle $A$.

In effect, these refined point-to-set principles demonstrate the usefulness of *a priori* complexity–defined by {term}`continuous semimeasures <Continuous semimeasure>`–in characterizing not just Hausdorff dimension but also the $s$-dimensional Hausdorff outer measures.

On $\mathbb{R}^m$, Miyabe's ball codes also give a classical characterization of nullity at a fixed exponent.

:::{prf:theorem} Hausdorff Nullity; Theorem 3.8 of {cite:t}`Miy26`
:label: theorem:ball_code_nullity
Let $s > 0$ and let $X \subseteq \mathbb{R}^m$ be nonempty. Then $\mathcal{H}^s(X) = 0$ if and only if there is a {term}`prefix-free ball code` $\varphi$ such that, for every $x \in X$,

$$
\begin{aligned}
\liminf_{r \to \infty} \p{L^\varphi_r(x) - sr} = -\infty.
\end{aligned}
$$
:::

Effectivizing as in Theorem [%s](#theorem:PTS_coding_form) gives a Euclidean analogue of the $\operatorname{\Delta P}$ characterization in Corollary [%s](#corollary:PTS_null_or_finite).

:::{prf:corollary}
:label: corollary:ball_PTS_nullity
Let $s > 0$ and let $X \subseteq \mathbb{R}^m$ be nonempty. Then

$$
\begin{aligned}
\mathcal{H}^s(X) > 0 \iff (\forall A \in 2^{\leq \omega})(\exists x \in X) \brk{\liminf_{r \to \infty} \p{L^{\mathbf{U}^A}_r(x) - sr} > -\infty}.
\end{aligned}
$$
:::

:::{dropdown} Proof
($\Leftarrow$): Each $\mathbf{U}^A$ is a prefix-free ball code, so appeal to Theorem [%s](#theorem:ball_code_nullity).

($\Rightarrow$): Suppose $\mathcal{H}^s(X) = 0$ and let $\varphi$ be the code guaranteed by Theorem [%s](#theorem:ball_code_nullity). Rationalize it, changing $L^\varphi_r(x) - sr$ by at most $s$. Then, encode it into an oracle $A$ by Lemma [%s](#lemma:rationalize_and_encode_ball_codes). Exchanging this $L^\varphi_r(x)$ for $L^{\mathbf{U}^A}_r(x)$ introduces at most $O(1)$ error. Thus, $\liminf_r (L^{\mathbf{U}^A}_r(x) - sr) = -\infty$ for every $x \in X$.
:::
