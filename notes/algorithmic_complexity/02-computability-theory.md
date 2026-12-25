---
title: "Computability Theory"
label: section:Computability_Theory
description: "Turing machines, partial computable and computably enumerable sets, oracle machines and Turing reducibility, semicomputable reals, and the lightface hierarchies."
---

The primary difference between classical GMT and the newer AIT is that AIT attempts to deduce facts about fractal geometry when constrained by computational power. For our purposes, this computational power is not to do with time or space bounds on algorithms, but on the ability to answer problems via algorithms *at all*. This notion is called *computability*, and its main objects are algorithms, one of whose formalisms are the *{term}`Turing machines <Turing machine>`*. Below we present some of the fundamentals of the theory of computability, so that we might have the primitives and language with which to express arguments and results of AIT.

## Computability by Machines

We briefly review the necessary components of computability theory for discussing algorithmic randomness. Here, we accept Turing's model of computation as the “right” way to characterize *algorithmic* or *effective* procedures. According to the Church-Turing thesis, the subsets of the natural numbers or functions from natural numbers to natural numbers which are “intuitively algorithmic” are exactly those which may be computed by Turing machines. See {cite:t}`DH10` for more on the formalism of Turing machines.

To begin, we will consider partial functions of the form $\Phi : \subseteq \omega \to \omega$. If $\operatorname{dom}(\Phi) = \omega$, call $\Phi$ **total**. Each Turing machine $M$ **computes** a partial function $\Phi_M : \subseteq \omega \to \omega$ satisfying $n \in \operatorname{dom}(\Phi_M) \iff M(n) \downarrow$, and $n \in \operatorname{dom}(\Phi_M)$ implies $M(n) \downarrow= \Phi_M(n)$. All such $\Phi_M$ are called **partial computable (p.c.)** functions. Moreover, whenever $A = \operatorname{dom}\Phi_M$ is the domain of a Turing machine $M$, then $M$ is said to **computably enumerate** $A$, making $A$ **computably enumerable (c.e.)**. If both $A$ and its complement $\omega \setminus A$ are {term}`c.e. <Computably enumerable>`, then $A$ is called **computable**.

Proposition 2.2.2 of {cite:t}`DH10` helps to motivate the name “computably enumerable.” It states that $A$ is c.e. if and only if either $A$ is empty or there is a {term}`total` computable function $\Phi$ from $\omega$ onto $A$. That is, the non-empty c.e. sets are exactly those enumerated in some order by a Turing machine.

By the Enumeration Theorem (see Theorem 2.1.2 of {cite:t}`DH10`), there exists a single algorithm to enumerate all {term}`partial computable functions <Partial computable function>` $(\Phi_e)_{e \in \omega}$. Thus, there exists a **universal** partial computable function $f$ of two variables such that $f(e, n) = \Phi_e(n)$ for all $e, n \in \omega$ (note that they could both diverge). Let $\mathbf{U}$ be a Turing machine computing $f$, which is called a **universal Turing machine**.

A similar result holds for {term}`oracle machines <Oracle machine>` or Turing functionals (see {cite:p}`RS15` and {cite:p}`DH10` for more details). Intuitively, oracle machines are Turing machines which receive and may make use of the extra information encoded in some **oracle**. An oracle machine $M$ given {term}`oracle` $B \in 2^{\leq \omega}$ is said to compute a **$B$-partial computable function** $\Phi^B_M : \subseteq \omega \to \omega$ as before. Similarly, there is a single oracle machine (also called $\mathbf{U}$) which, given an oracle $B \in 2^{\leq \omega}$, will enumerate all $B$-partial computable functions $(\Phi^B_e)_{e \in \omega}$.

If there is an oracle machine $M$ that computes the set $A \subseteq \omega$ given an oracle $B$, then $A$ is said to be **Turing reducible** to $B$, or **$B$-computable**. This is denoted by $A \leq_{\operatorname{T}} B$. Similarly, a set $A$ is **computably enumerable in $B$** (or, **$B$-c.e.**) whenever $A = \operatorname{dom} \Phi$ for some $B$-partial computable function $\Phi$. **Relativization** is the process of generalizing notions or results from Turing machines to oracle machines given arbitrary oracle-power. Most results we cite from computability theory may be {term}`relativized <Relativization>` appropriately. We write $A \oplus B$ for the join of two oracles $A$ and $B$: itself an oracle which computes both and is computable from any other oracle computing both.

In later sections, we will also make use of lower- or upper-semicomputability. A real number $x \in \mathbb{R}$ is **lower-semicomputable** (or **left-c.e.**) if its Dedekind left cut $\set{q \in \mathbb{Q}}{q < x}$ is c.e. Similarly, a real-valued map $f: \omega \to \mathbb{R}$ is **lower-semicomputable** if its lower graph $\set{(n, q) \in \omega \times \mathbb{Q}}{q < f(n)}$ is c.e. If $f : \omega \to [a, \infty)$ has a known, computable codomain which is bounded from below, we may equivalently characterize lower-semicomputability by the ability to be approximated from below by some computable **left-approximator**. That is, suppose there exists a computable map $\widehat{f} : \omega \times \omega \to [a, b]$ satisfying:

$$
\begin{aligned}
\widehat{f}(i, r) \leq \widehat{f}(i, r + 1) \leq f(i), \quad \text{and} \quad \lim_{r \to \infty} \widehat{f}(i, r) = f(i),
\end{aligned}
$$

for all $i, r \in \omega$. Then, it is straightforward to argue that the lower graph of $f$ is computably enumerable. Conversely, from an enumeration of the lower graph of $f$, one may define such a {term}`left-approximator` $\widehat{f}$ to $f$: for a given $i \in \omega$, one may approximate $f(i)$ as the largest rational $q$ such that $(i, q)$ has been enumerated into the lower graph of $f$. If no such rational has yet been approximated, we may take $\widehat{f}(i, r) = a$. Analogous definitions work for upper-semicomputability.

The definitions above are given for either subsets of the natural numbers or functions on the natural numbers, but they may be extended to the other standard collections of {term}`finitary objects <Finitary object>` discussed on the [Notation](#section:Notation) page via a computable bijection.

## Computable Analysis

Now, let us import some notions from computable analysis as presented in {cite:t}`KF82`. For the rest of this section, fix the ambient dimensions $m, n \in \omega$ and an oracle machine $M$.

Fix a map $\phi : \omega \to \mathbb{D}^m$ from the natural numbers to dyadic rationals in $\mathbb{R}^m$ satisfying $\phi(r) \in \mathbb{D}^m_r$ for all $r \in \omega$. Then, $\phi$ is said to be a **Cauchy representation** of $x \in \mathbb{R}^m$ if $\abs{\phi(r) - x} \leq 2^{-r}$ for all $r \in \omega$. If $\phi$ is a {term}`Cauchy representation` of $x$ further satisfying $\phi(r) \leq x < \phi(r) + 2^{-r}$ for all $r \in \omega$, then $\phi$ is said to be a **standard Cauchy representation** for $x$. Such a $\phi$ can compute the binary expansion of $x$ having no infinite tail of ones. For any $\phi: \omega \to \mathbb{D}^m$, we will denote by $M^\phi$ the partial map computed by $M$ given $\phi$ encoded as an infinite binary string for its oracle. And $M^x$ will denote the partial map computed by $M^\phi$, where $\phi$ is some standard Cauchy representation of $x$.

$M$ is said to **compute** a {term}`real function <Computable real function>` $f: \mathbb{R}^m \to \mathbb{R}^n$ if $\phi$ being a Cauchy representation for some $x \in \dom(f)$ implies $M^\phi$ is a Cauchy representation of $f(x)$.

Now, fix a metric space $(\Omega, d)$. Two subsets $X$ and $Y$ of $\Omega$ are said to be **$\varepsilon$-close** for $\varepsilon > 0$ if for each $x \in X$, there exists $y \in Y$ such that $d(x, y) < \varepsilon$, and vice versa. The **{term}`Hausdorff distance`** between $X$ and $Y$ is then defined:

$$
\begin{aligned}
d_{\operatorname{H}}(X, Y) = \inf \set{\varepsilon > 0}{\text{$X$ is $\varepsilon$-close to $Y$}}.
\end{aligned}
$$

We may now recall the effective versions of certain metric spaces as presented in {cite:t}`IK21`.

The triple $\mathbf{\Omega} = (\Omega, d, \alpha)$ is a **computable metric space** if $\alpha = (\alpha_i)_{i \in \omega}$ is a dense sequence in $(\Omega, d)$ for which the function mapping $(i, j) \mapsto d(\alpha_i, \alpha_j)$ is computable.

Take $\mathbf{\Omega} = (\Omega, d, \alpha)$ to be a {term}`computable metric space`. If $d$ happens to be a complete metric, call $\mathbf{\Omega}$ a **{term}`computable Polish space`**. Any subset $X \subseteq \Omega$ of a computable metric space is called **computably compact** if either $X = \emptyset$ or there exists a computable map $f : \omega \to \omega$ such that for each $k \in \omega$,

$$
\begin{aligned}
d_{\operatorname{H}}(X, \Lambda_{f(k)}) < 2^{-k},
\end{aligned}
$$

where $\Lambda_e$ is the $e$-th collection enumerated in a standard, computable enumeration of all finite sub-collections of $\alpha$. Then, the computable metric space $\mathbf{\Omega}$ is called **{term}`effectively compact`** if $\Omega$ is {term}`computably compact` in $\mathbf{\Omega}$.

## Lightface Hierarchies

Kleene's **arithmetic hierarchy** assigns definability-complexity levels to subsets of the natural numbers. Any set $A \subseteq \omega$ is a **$\Sigma^0_n$-set** if there is a computable relation $R$ on $n + 1$ arguments such that

$$
\begin{aligned}
a \in A \iff \exists x_1 \forall x_2 \cdots Qx_n R(x_1, ..., x_n, a),
\end{aligned}
$$

where the quantifiers alternate and end with $Q$ being $\exists$ whenever $n$ is odd, and $\forall$ when $n$ is even. A **$\Pi^0_n$-set** is the complement of a $\Sigma^0_n$ set. And a set which is both $\Sigma^0_n$ and $\Pi^0_n$ is called $\Delta^0_n$. For convenience, each of $\Delta^0_0$, $\Sigma^0_0$, and $\Pi^0_0$ are defined as containing exactly the computable sets. Moreover, a set is computably enumerable if and only if it is $\Sigma^0_1$, and computable if and only if it is $\Delta^0_1$. This hierarchy may be relativized to any oracle by permitting the relation be Turing-reducible to it.

Suppose $S \subseteq 2^{<\omega}$ is a c.e. set of finite binary strings. Then $[S] := \bigcup_{\sigma \in S}[\sigma]$ is called a **$\Sigma^0_1$-class**, or an **effectively open** subset of Cantor space. The complement of a $\Sigma^0_1$-class is called a **$\Pi^0_1$-class**, or an **effectively closed** subset. Starting from these base classes, an analogous hierarchy to Kleene's {term}`arithmetic hierarchy` forms for subsets of Cantor space. There are two ways to build higher levels of this lightface hierarchy. The first is by computable relations: a subset $U \subseteq 2^\omega$ is a **$\Sigma^0_n$-class** for $n \in \omega$ if there is a computable relation $R$ on $n$ arguments such that

$$
\begin{aligned}
\alpha \in U \iff \exists x_1 \forall x_2 \cdots Q x_n\ R(x_1, x_2, ..., \restrict{\alpha}{x_n}),
\end{aligned}
$$

again by alternating quantifiers with an appropriate choice for the innermost one $Q$. The complement of a $\Sigma^0_n$-class is a **$\Pi^0_n$-class**. But we may equivalently conceive of the $\Sigma^0_{n + 1}$-classes as uniformly-computable unions of $\Pi^0_n$-classes. This may be formalized using effective Borel codes. And a set which is both a $\Sigma^0_n$-class and a $\Pi^0_n$-class is also called a **$\Delta^0_n$-class**. These notions may be relativized to any oracle $B \in 2^{\leq \omega}$, notated with $B$ in the superscript: $\Sigma^{0, B}_n$, etc. The union of all levels $\bigcup_{\alpha < \omega} \Sigma^0_\alpha$ comprises the **arithmetical sets**, and $\bigcup_{\alpha< \omega_1^{\text{CK}}} \Sigma^0_\alpha$ the **hyperarithmetical sets**. 

The Fundamental Theorem of effective descriptive set theory states that for any $n \in \omega$, it holds that $\boldsymbol{\Sigma}^0_n = \bigcup_{B \in 2^{\leq \omega}} \Sigma^{0, B}_n$, where $\boldsymbol{\Sigma}^0_n$ denotes the corresponding level of the (boldface) Borel hierarchy from classical descriptive set theory. This motivates naming the hierarchy of $\Sigma^0_n$ and $\Pi^0_n$-classes as the **lightface Borel hierarchy**. Note that the union $\bigcup_{\alpha < \omega_1} \boldsymbol{\Sigma}^0_\alpha$ comprises exactly the **Borel sets**. 

Further note that these pointclass hierarchies have equivalents under second-order arithmetic: the **analytical sets** $\bigcup_{\alpha < \omega} \Sigma^1_\alpha$ and the **projective sets** $\bigcup_{\alpha < \omega} \boldsymbol{\Sigma}^1_\alpha$. Note that the [**analytic sets**](https://en.wikipedia.org/wiki/Analytic_set) sit at the level $\boldsymbol{\Sigma}^1_1$.

The definability hierarchies of descriptive set theory are useful for studying GMT. Fractal dimensions often admit results at lowest levels of the lightface and boldface Borel hierarchies. For instance, we will see Hitchcock's Correspondence Principle [%s](#theorem:correspondence_principle_for_H_dimension) for {term}`Hausdorff dimension`. Or, by Propositions [%s](#proposition:hausdorff_g_delta_hull) and [%s](#proposition:packing_borel_hull), every set has a $\boldsymbol{\Pi}^0_2$ (i.e., $G_\delta$) superset of the same Hausdorff dimension and a $\boldsymbol{\Pi}^0_3$ (i.e., $F_{\sigma \delta}$) superset of the same {term}`packing dimension`. What can be said about subsets? 

:::{prf:theorem} Cf. Theorem 1 of {cite:t}`Stu21` and {cite:t}`JP95`
:label: theorem:Sigma_0_2_subsets_dimension
Every {term}`analytic subset <Analytic set>` of a complete, separable metric space contains a single $\boldsymbol{\Sigma}^0_2$ (i.e., $F_\sigma$) subset with the same {term}`Hausdorff <Hausdorff dimension>` and {term}`packing dimensions <Packing dimension>`.
:::

In either case, take a countable union of compact subsets whose dimensions approach that of the analytic set, using Theorem [%s](#theorem:compact_non_null_compact_s_set_subset).
