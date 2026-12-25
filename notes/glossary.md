---
title: "Glossary"
label: section:Glossary
description: "Short definitions of terms used in the notes — prefix complexity, semimeasures, Hausdorff and packing dimensions, regularity, and optimal oracles — each linked to its full definition."
numbering:
  title: false
  headings: false
---

Short descriptions of terms defined throughout these notes, each with a link to its full definition.

:::{glossary}
A priori complexity
: The complexity $\operatorname{KM}(\sigma) := -\log \mathbf{M}(\sigma)$ of a string, given by the optimal lower-semicomputable continuous semimeasure $\mathbf{M}$. See Section [%s](#section:Semimeasures).

A priori discrepancy
: The gap $\operatorname{\Delta M}_\rho(\sigma) := \operatorname{KM}(\sigma) + \log \rho([\sigma])$ between a string's a priori complexity and its mass under a premeasure $\rho$. See Definition [%s](#definition:algorithmic_discrepancies).

A priori probability
: The total weight $Q_M(a) := \sum_{M(\pi) \downarrow = a} 2^{-\operatorname{len}(\pi)}$ of all descriptions of a finitary object $a$ under a machine $M$. See Definition [%s](#definition:algorithmic_and_a_priori_probability).

Absolutely continuous
: An outer measure $\nu$ is absolutely continuous with respect to $\mu$, written $\nu \ll \mu$, if every $\mu$-null set is $\nu$-null. See Definition [%s](#definition_null).

Algorithm
: A procedure implementable by an oracle Turing machine equipped with an appropriate oracle. See Section [%s](#reasoning:computability).

Algorithmic probability
: The value $R_M(a) := 2^{-C_M(a)}$ given by a finitary object's shortest description under a machine $M$. See Definition [%s](#definition:algorithmic_and_a_priori_probability).

Analytic set
: A subset of a Polish space that is the continuous image of a Polish space. These are the $\boldsymbol{\Sigma}^1_1$ sets. See Section [%s](#section:Computability_Theory).

Arithmetic hierarchy
: Kleene's classification of sets of natural numbers into levels $\Sigma^0_n$, $\Pi^0_n$, $\Delta^0_n$ by the number of alternating quantifiers needed to define them from a computable relation. See Section [%s](#section:Computability_Theory).

Bayes’ Rule
: A rule for induction updating a hypothesis’s likelihood on additional observations via conditional probabilities. See Section [%s](#reasoning:principles).

Bi-computable
: An injection $f$ such that $f$ and its inverse on its image are both computable. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Bi-Lipschitz
: An injection $f$ for which both $f$ and its inverse on the image are Lipschitz continuous. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Bi-uniformly continuous
: A bijection that is both uniformly continuous and co-uniformly continuous; "bi-Lipschitz" and "bi-Hölder" are used likewise. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Capacitary dimension
: The supremum $\dim_{\operatorname{cap}} X$ of the Hausdorff dimensions of the compact subsets of $X \subseteq \mathbb{R}^m$; equivalently, the supremum of $s \geq 0$ with $C_s(X) > 0$. See Definition [%s](#definition:capacitary_dimension) and Proposition [%s](#proposition:capacitary_dimension_via_capacity).

Capacitary regular
: A set $X \subseteq \mathbb{R}^m$ whose capacitary and Hausdorff dimensions agree ($\dim_{\operatorname{cap}} X = \dim_{\operatorname{H}} X$). Every analytic set is capacitary regular. See Definition [%s](#definition:capacitary_dimension).

Capacity
: The $s$-capacity $C_s(X)$ of $X \subseteq \mathbb{R}^m$: the supremum of $1/I_s(\mu)$ over all Borel probability measures $\mu$ supported in compact subsets of $X$. See Definition [%s](#definition:s_capacity).

Cauchy representation
: A sequence of dyadic approximations to a real point $x$, the $r$-th accurate to within $2^{-r}$; it is standard if each approximation rounds $x$ down. See Section [%s](#section:Computability_Theory).

Chain rule
: For prefix complexity, $K(a,b\mid c) = K(a\mid c) + K(b\mid a,K(a\mid c),c) \pm O(1)$. Also called symmetry of information. See Theorem [%s](#theorem:chain_rule_for_K).

Coding Theorem
: Levin's theorem that prefix complexity and the negative logarithms of algorithmic probability, a priori probability, and the optimal lower-semicomputable discrete semimeasure all agree up to an additive constant. See Theorem [%s](#theorem:coding_theorem).

Co-Lipschitz constant
: A constant lower-bounding how much a function shrinks distances: no two points are mapped closer together than this many times their original distance. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Comparable
: Two strings are comparable ($\sigma \mid\mid \tau$) if one extends the other. See the [Notation](#section:Notation) page.

Complexity notion
: A numerical measure of a hypothesis's inherent complexity against some fixed set of simple primitives. Usually a map assigning a score along its domain, with a smaller score meaning simpler. See Sections [%s](#reasoning:primitives) and [%s](#reasoning:computability).

Compression algorithm
: An algorithm on finitary objects with an algorithmic inverse on its whole domain, read as compression (forward) and decompression (backward). See Section [%s](#reasoning:computability).

Computable metric space
: A metric space with a dense sequence $(a_i)_i$ for which the distances $d(a_i,a_j)$ are computable uniformly in $i,j$. See Section [%s](#section:Computability_Theory).

Computable Polish space
: A computable metric space whose metric is complete. See Section [%s](#section:Computability_Theory).

Computable premeasure
: A premeasure on binary strings whose values can be approximated to any requested precision uniformly in the string. See Sections [%s](#section:Computability_Theory) and [%s](#section:Algorithmic_Randomness).

Computable real
: A real number for which an algorithm produces a rational approximation with error at most $2^{-r}$ on input $r$. See Section [%s](#section:Computability_Theory).

Computable real function
: A function $f : \mathbb{R}^m \to \mathbb{R}^n$ computed by an oracle machine that turns any Cauchy representation of an input into a Cauchy representation of its output under $f$. See Section [%s](#section:Computability_Theory).

Computably compact
: A subset of a computable metric space that is empty or computably approximable, to any desired precision in Hausdorff distance, by finite subsets of the dense sequence. See Section [%s](#section:Computability_Theory).

Computably enumerable
: A set that is the domain of a Turing machine. Equivalently, a set which is either empty or the range of a total computable function. Abbreviated "c.e." See Section [%s](#section:Computability_Theory).

Conditional dimension
: The lower and upper conditional dimensions $\dim(x\mid y)$ and $\operatorname{Dim}(x\mid y)$ are the liminf and limsup, respectively, of $K_{r\mid r}(x\mid y)/r$ as $r\to\infty$. See Section [%s](#section:Conditional_and_Mutual_Dimensions).

Conditional prefix complexity
: For finitary objects, $K(a\mid b)$ is the length of a shortest prefix-free program for $a$ given $b$. For points, $K_{r\mid s}(x\mid y)$ takes the worst case over rational approximations to $y$ at precision $s$ of the shortest description of an approximation to $x$ at precision $r$. See Sections [%s](#section:Prefix_Comlexity) and [%s](#section:Lifting_Prefix_Complexity_to_Reals).

Constructive dimension
: J. Lutz's effective analogue of Hausdorff dimension, $\operatorname{cdim}(X)$: the infimum of $s$ such that some constructive $s$-supergale succeeds on $X$. See Section [%s](#section:Effective_Hausdorff_Dimension).

Constructive supergale
: A lower-semicomputable supergale. See Section [%s](#section:Semimeasures).

Continuous semimeasure
: A map on a sequence space whose value on each string is at least the combined value on its immediate extensions, so mass can only leak away as strings grow. See Section [%s](#section:Semimeasures).

Conull set
: A set whose complement is null. In particular, $Y \subseteq X$ is $\mu$-conull in $X$ if $\mu(X \setminus Y) = 0$. See Definition [%s](#definition_null).

Convex premeasure
: A premeasure on Cantor space whose value on each string is at most the combined value on its two one-bit extensions. See Section [%s](#section:Measures_and_Hausdorff_Dimension).

Co-uniformly continuous
: An injection whose inverse is uniformly continuous; "co-Lipschitz" and "co-Hölder" are used likewise. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Counting Theorem
: Chaitin's bounds on prefix complexity over the strings of a fixed length $n$: the most complex have complexity about $n + K(n)$, and few strings fall far below it. See Theorem [%s](#theorem:chaitin_counting_theorem).

Cover
: A Martin-Löf test $(U_n)_n$ covers $X$ if $X\subseteq\bigcap_n [U_n]$. A Solovay test covers $X$ if each $x\in X$ has infinitely many prefixes in the test. See Definition [%s](#definition:test_coverings).

Covering number
: The least number $N(X,\delta)$ of open balls of radius $\delta$ needed to cover $X$. The dyadic covering number $N_r(X)$ counts the depth-$r$ dyadic cubes meeting $X$. See Definition [%s](#definition:delta_ball_covering_number).

Cylinder set
: The set $[\sigma]$ of all infinite binary strings extending a finite string $\sigma$. See the [Notation](#section:Notation) page.

Dimension function
: A non-negative, non-decreasing, right-continuous function $h$ on $[0, \infty)$ with $h(t) = 0$ exactly when $t = 0$. Also called a gauge. See Definition [%s](#definition_dimension_function).

Dimensions of a measure
: For a nonzero outer measure $\mu$, the lower Hausdorff dimension is the infimum of $\dim_{\operatorname H} E$ over sets with $\mu(E)>0$. The upper Hausdorff dimension takes the infimum over $\mu$-conull sets. Replacing $\dim_{\operatorname H}$ by $\dim_{\operatorname P}$ gives the lower and upper packing dimensions of $\mu$. See Definition [%s](#definition:Hausdorff_dimension_of_a_measure).

Direct weight
: The total premeasure $\operatorname{DW}_\rho(\mathcal{V})$ of the cylinders of a collection of strings. See Definition [%s](#definition:weights).

Discrete semimeasure
: A map on a collection of finitary objects whose values sum to at most $1$. See Section [%s](#section:Semimeasures).

Dyadic cube
: A half-open cube $2^{-r}(a+[0,1)^m)$ with $a\in\mathbb Z^m$ and depth $r\in\omega$. The unique such cube containing $x$ is $Q_r(x)$. See [Notation](#section:Notation).

Dyadic local dimension
: The lower and upper dyadic local dimensions of a finite Borel measure $\nu$ at $x$ are the liminf and limsup of $-\log \nu(Q_r(x))/r$, respectively, as $r\to\infty$. See Definition [%s](#definition:dyadic_local_dimension).

Dyadic truncation
: The approximation $\restrict{x}{r}=2^{-r}\lfloor 2^r x\rfloor$, taken coordinatewise for tuples. See [Notation](#section:Notation).

Effective algorithm
: An algorithm needing no oracle: a Turing machine, or a program in any Turing-complete language; i.e., computable. See Section [%s](#reasoning:computability).

Effective compression algorithm
: A compression algorithm whose forward and backward maps are both effective algorithms. See Section [%s](#reasoning:computability).

Effective dimension
: The lower and upper asymptotic rates of prefix complexity per bit of precision give effective Hausdorff dimension $\dim$ and effective packing dimension $\operatorname{Dim}$, respectively. See Section [%s](#section:Effective_Hausdorff_Dimension).

Effective Hausdorff dimension
: On Cantor space, $\dim X = \sup_{x\in X}\liminf_{r\to\infty} K(x\upharpoonright r)/r$. This equals constructive dimension and the infimum of $s$ for which $X$ is Martin-Löf-$s$-null. See Theorem [%s](#theorem:asymptotic_coincidences_Cantor).

Effective packing dimension
: On Cantor space, $\operatorname{Dim} X = \sup_{x\in X}\limsup_{r\to\infty} K(x\upharpoonright r)/r$. Also called strong dimension. See Section [%s](#section:Effective_Hausdorff_Dimension).

Effectively closed
: The complement of an effectively open set; a $\Pi^0_1$-class. See Section [%s](#section:Computability_Theory).

Effectively compact
: A computable metric space that is computably compact in itself. See Section [%s](#section:Computability_Theory).

Effectively open
: A set $[S]$ of Cantor space generated by a c.e. set of strings $S$; a $\Sigma^0_1$-class. See Section [%s](#section:Computability_Theory).

Energy
: The $s$-energy $I_s(\mu) := \iint \norm{x - y}^{-s} \, d\mu(x) \, d\mu(y)$ of a finite Borel measure $\mu$ on $\mathbb{R}^m$; finite $s$-energy is an average-case analogue of the $s$-Frostman condition. See Definition [%s](#definition:s_energy).

Entropy notion
: A complexity notion satisfying some universality property across a class of other complexity notions. See Section [%s](#reasoning:computability).

Epicurus’ Principle of Multiple Explanations
: A principle of induction: every hypothesis consistent with all observations ought to keep some nonzero likelihood. See Section [%s](#reasoning:principles).

Exact Hausdorff gauge
: A dimension function $h$ with $0 < \mathcal{H}^h(X) < \infty$ for a given set $X$. See Definition [%s](#definition_exact_gauges).

Exact packing gauge
: A dimension function $h$ with $0 < \mathcal{P}^h(X) < \infty$ for a given set $X$. See Definition [%s](#definition_exact_gauges).

Expansive map
: A map $f$ on Cantor space is $\alpha$-expansive if, for all but finitely many $r$, the first $r$ bits of an input determine at least $\alpha \cdot r$ bits of its output. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Exponentially null
: A set $N$ is exponentially $\mu$-null at rate $\varepsilon>0$ if there are unions $U_r$ of depth-$r$ dyadic cubes with $N\subseteq\limsup_r U_r$ and $\sum_r 2^{\varepsilon r}\mu(U_r)<\infty$. The class of such sets is $\mathcal E^\varepsilon_\mu$, and $\mathcal E_\mu=\bigcup_{\varepsilon>0}\mathcal E^\varepsilon_\mu$. See Definition [%s](#definition:exponentially_null).

Extension
: A string $\tau$ extends $\sigma$ ($\sigma \preceq \tau$) if it agrees with $\sigma$ on every position of $\sigma$; a proper extension is one with $\sigma \neq \tau$. See the [Notation](#section:Notation) page.

Finitary object
: An element of a standard countable collection such as $\omega$, $2^{<\omega}$, $\mathbb{D}$, or $\mathbb{Q}$, all identified by computable bijections; also called hereditarily finite. See the [Notation](#section:Notation) page.

Finite Borel measure
: A countably additive measure $\mu$ on the Borel sets with finite total mass. For an arbitrary subset $X$, its outer measure is $\mu^*(X)=\inf\{\mu(B):X\subseteq B,\ B\text{ Borel}\}$. See Section [%s](#section:Frostman_Measures_and_Regularity).

Fit oracle
: An oracle is Hausdorff-fit or packing-fit if it satisfies the second condition for the corresponding optimal oracle. The witness may depend on the additional oracle and the tolerance. See Definition [%s](#definition:fit_oracle).

Frostman dimension
: The supremum $\dim_{\operatorname{Frost}} X$ of $s \geq 0$ for which $X \subseteq \mathbb{R}^m$ is visible to some $s$-Frostman measure. See Definition [%s](#definition:frostman_dimension).

Frostman measure
: A finite Borel measure $\mu$ on $\mathbb R^m$ is $s$-Frostman if $\mu(B_\delta(x))\leq C\delta^s$ for some constant $C$ and all $x\in\mathbb R^m$ and $\delta>0$. See Definition [%s](#definition:Frostman_measure).

Frostman regular
: A set $X\subseteq\mathbb R^m$ with $\dim_{\operatorname{Frost}}X=\dim_{\operatorname H}X$. This is equivalent to Hausdorff measure regularity. See Definition [%s](#definition:frostman_dimension) and Theorem [%s](#theorem:frostman_regular_iff_measure_regular).

Frostman's Lemma
: Frostman's theorem that every compact set $K \subseteq \mathbb{R}^m$ with $\mathcal{H}^s(K) > 0$ ($s > 0$) supports a non-zero $s$-Frostman measure. See Theorem [%s](#theorem:Frostman_lemma).

Gauge
: Another name for a dimension function. See Definition [%s](#definition_dimension_function).

Gauge regular
: In the Hausdorff or packing case, $X$ admits an exact gauge $h$ for the corresponding measure with $\liminf_{t\to0^+}\log h(t)/\log t$ equal to the corresponding dimension of $X$. See Definition [%s](#definition:gauge_regularity).

Hausdorff dimension
: The infimum of $s \geq 0$ for which a set is null with respect to the $s$-dimensional Hausdorff outer measure $\mathcal{H}^s$. See Definition [%s](#definition:Hausdorff_dimension).

Hausdorff distance
: The infimum of $\varepsilon > 0$ for which two sets are $\varepsilon$-close: every point of each lies within $\varepsilon$ of the other. See Section [%s](#section:Computability_Theory).

Hausdorff gauge regular
: A set with an exact Hausdorff gauge $h$ such that $\liminf_{t \to 0^+} \log h(t) / \log t$ matches the Hausdorff dimension of the set. In particular, every $s$-set is Hausdorff gauge regular. See Definition [%s](#definition:gauge_regularity).

Hausdorff measure regular
: A set $X$ for which some metric outer measure $\mu$ satisfies $0 < \mu(X) < \infty$ and $\overline{\dim}_{\operatorname{H}}(\mu \llcorner X) = \dim_{\operatorname{H}} X$. For a witnessing measure, removing any $\mu$-null subset of $X$ preserves its Hausdorff dimension. See Definition [%s](#definition:measure_regular).

Hausdorff oracle
: An oracle $A$ for which $\sup_{x\in X} \dim^A(x) = \dim_{\operatorname{H}} X$. See Theorem [%s](#theorem:PTS_for_H_dimension).

Hausdorff outer measure
: A Method II outer measure induced by a Hausdorff premeasure. See Section [%s](#section:Measures_and_Hausdorff_Dimension).

Hausdorff premeasure
: The premeasure $\rho_h$ that applies a dimension function $h$ to the diameter of a set. See Definition [%s](#definition_Hausdorff_premeasure).

Hölder continuous
: Uniformly continuous with a modulus that needs about $1/\alpha$ bits of input precision per bit of output precision, where $\alpha$ is its exponent; equivalently, output distances are bounded by a constant times the $\alpha$-th power of input distances. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Hypothesis
: A model for describing the source of some observations. See Section [%s](#reasoning:primitives).

Improvement set
: The set $N_X(A, B, \varepsilon)$ of points of $X$ whose complexity relative to $A$ drops by more than $\varepsilon r$ at infinitely many precisions $r$ when the oracle $B$ is added. See Definition [%s](#definition:improvement_set).

Induction
: Reasoning that reassigns likelihoods to hypotheses upon receiving more observations; also called inductive reasoning. See Section [%s](#reasoning:principles).

Infinitary object
: An object arising from finitary objects by a limiting process, such as an infinite binary string or a real number. See the [Notation](#section:Notation) page.

Information content measure
: Levin's notion: an upper-semicomputable partial function $F : \subseteq \mathscr{N} \to \omega$ on a collection of finitary objects with $\sum_a 2^{-F(a)} \leq 1$. See Section [%s](#section:Semimeasures).

Inverse-modulus
: A modulus of uniform continuity for the inverse of a co-uniformly continuous map. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

K-minimizer
: A finitary element $x \in X$ witnessing the minimum complexity $K(x) = K(X)$; an $\varepsilon$-approximate $K$-minimizer has $K(x) \leq K(X) + \varepsilon$. See Definition [%s](#definition:K_minimizer).

Kraft Inequality
: The bound that $2^{-K}$, summed over any collection of finitary objects, is at most $1$; a consequence of the universal machine being prefix-free. See Theorem [%s](#theorem:kraft_inequality).

Layered disjoint system
: A set of triples $(r,t,\sigma)$ whose blocks of strings indexed by $t$ are pairwise disjoint within each layer $r$. Abbreviated LDS. See Section [%s](#section:Lifting_Prefix_Complexity_to_Reals).

Left-approximator
: A computable map $\widehat{f}(i, r)$ that increases in $r$ to $f(i)$, witnessing that $f$ is lower-semicomputable. See Section [%s](#section:Computability_Theory).

Length-invariant
: A premeasure on Cantor space whose value on $\sigma$ depends only on $\operatorname{len}(\sigma)$. See Section [%s](#section:Measures_and_Hausdorff_Dimension).

Lightface Borel hierarchy
: The effective hierarchy of $\Sigma^0_n$-, $\Pi^0_n$-, and $\Delta^0_n$-classes of Cantor space, built up from effectively open sets. See Section [%s](#section:Computability_Theory).

Likelihood
: A numerical measure of a hypothesis's credibility. See Section [%s](#reasoning:primitives).

Linear sensitivity
: Bounds on how much $K_r(x)$ and $K_{r \mid s}(x \mid y)$ can change when a precision-level grows: at most linearly in the change. See Lemmas [%s](#lemma:linearity_r_no_condition) and [%s](#lemma:linearity_with_condition).

Lipschitz constant
: A constant upper-bounding how much a function stretches distances: no two points are mapped farther apart than this many times their original distance. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Lipschitz continuous
: Uniformly continuous with a modulus that costs only a constant number of extra bits of input precision; equivalently, having a Lipschitz constant. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Local dimension
: On Cantor space the lower local dimension of $\mu$ on $X$ is $\sup_{x\in X}\liminf_{r\to\infty}(-\log\mu([x\upharpoonright r]))/r$. See Definition [%s](#definition:local_dimension). For a point in Euclidean space, see Definition [%s](#definition:dyadic_local_dimension).

Locally Lipschitz continuous
: Lipschitz continuous on some open neighborhood of each point of the domain. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Locally optimal
: N. Lutz's optimality property for an outer measure among all strongly finite, lower-semicomputable outer measures. See Section [%s](#section:Effective_Hausdorff_Dimension).

Lower incompressibility ratio
: The supremum over $x\in X$ of $\liminf_{r\to\infty}K(x\upharpoonright r)/r$ on Cantor space. See Section [%s](#section:Effective_Hausdorff_Dimension).

Lower-semicomputable
: A real number, or a real-valued map on a collection of finitary objects (such as a semimeasure), whose lower graph $\set{(n, q)}{q < f(n)}$ is c.e.; equivalently, one approximable from below by a computable left-approximator. Also called left-c.e. See Section [%s](#section:Computability_Theory).

Marstrand-Mattila Projection Theorem
: For an analytic set $X\subseteq\mathbb R^m$, the orthogonal projection onto almost every $n$-plane has Hausdorff dimension $\min\{\dim_{\operatorname H}X,n\}$. The same conclusion holds for sets with optimal Hausdorff oracles. See Theorem [%s](#theorem:marstrand_projection_original) and Corollary [%s](#corollary:Marstrand_optimality_dimension_general).

Martin-Löf test
: A uniformly computably enumerable sequence $(U_n)_n$ of sets of strings of direct weight at most $2^{-n}$ at level $n$. Strong and vehement tests bound the prefix and vehement weights, respectively. See Definition [%s](#definition:tests).

Mass Distribution Principle
: The principle that if a set $X \subseteq \mathbb{R}^m$ is visible to a finite Borel measure $\mu$ which is $s$-Frostman or has finite $s$-energy ($s > 0$), then $\mathcal{H}^s(X) > 0$ and hence $\dim_{\operatorname{H}} X \geq s$. See Lemma [%s](#lemma:mass_distribution_principle).

Measure regular
: For either Hausdorff or packing dimension, $X$ is measure regular if some metric outer measure $\mu$ with $0<\mu(X)<\infty$ makes every $Y\subseteq X$ with $\mu(X\setminus Y)=0$ have the same dimension as $X$. See Definition [%s](#definition:measure_regular).

Method I outer measure
: Rogers's outer measure $\mathcal{H}^\rho_{\operatorname{I}}$ induced by a premeasure $\rho$, using covers with no bound on the diameters of their elements. Packing outer measures arise this way. See Section [%s](#section:Measures_and_Hausdorff_Dimension).

Method II outer measure
: Rogers's outer measure $\mathcal{H}^\rho$ induced by a premeasure $\rho$, using covers of diameter at most $\delta$ (the $\delta$-contents $\mathcal{H}^\rho_\delta$) and letting $\delta \to 0$. See Section [%s](#section:Measures_and_Hausdorff_Dimension).

Metric outer measure
: An outer measure $\mu$ satisfying $\mu(E\cup F)=\mu(E)+\mu(F)$ whenever $E$ and $F$ are a positive distance apart. Equivalently, every Borel set is $\mu$-measurable. See Section [%s](#section:Measures_and_Hausdorff_Dimension).

Minimal description
: A description $\pi$ of a finitary object $a$ (given $b$) of the least possible length; any $\pi$ with $M^{\overline{b}}(\pi) = a$ is an $M$-description. See Section [%s](#section:Prefix_Comlexity).

Minimum Description Length Principle
: A principle of selection preferring the hypothesis with both the simplest description and the simplest explanation of the observations. Abbreviated MDL. See Section [%s](#reasoning:principles).

Modified upper box-counting dimension
: The infimum of $\sup_i\overline{\dim}_{\operatorname B}X_i$ over countable covers by nonempty totally bounded sets $X_i$. It equals packing dimension. See Theorem [%s](#theorem:packing_dimension_box_characterization).

Modulus and data processing inequalities
: Bounds on how conditional prefix complexity changes under computable, uniformly continuous maps, controlled by their moduli. See Lemma [%s](#lemma:forward_data_processing_conditional).

Modulus of uniform continuity
: A non-decreasing $\mu : \omega \to \omega$ telling how much input precision suffices for a desired output precision: inputs within $2^{-\mu(r)}$ of each other have outputs within $2^{-r}$. See Definition [%s](#definition:modulus_of_uniform_continuity).

Mutual dimension
: The lower and upper mutual dimensions $\operatorname{mdim}(x:y)$ and $\operatorname{Mdim}(x:y)$ are the liminf and limsup, respectively, of $I_{r:r}(x:y)/r$ as $r\to\infty$. See Section [%s](#section:Conditional_and_Mutual_Dimensions).

Mutual information
: The algorithmic information $I(a : b \mid c) := K(a \mid c) - K(a \mid b, c)$ shared by finitary objects, lifted to sets and to reals at given precision-levels. See Section [%s](#section:Conditional_and_Mutual_Dimensions).

Neighborhood
: The $\delta$-neighborhood of a subset of a metric space consists of all points within distance $\delta$ of that subset. See the [Notation](#section:Notation) page.

Null set
: A set of outer measure zero. In particular, $\mu$-null means $\mu(X) = 0$, and $s$-null means $\mathcal{H}^s(X) = 0$. See Definition [%s](#definition_null).

Observations
: Data observed from some source. See Section [%s](#reasoning:primitives).

Occam’s Razor Principle
: A principle of selection preferring the simplest hypothesis consistent with all observations; more generally, that simpler hypotheses ought to get greater likelihoods. See Section [%s](#reasoning:principles).

Open ball
: In a metric space $(\Omega,d)$, the open ball $B_r(x)$ consists of the points $y$ with $d(x,y)<r$. See [Notation](#section:Notation).

Optimal
: A notion of universality in which an element of a class (of semimeasures, supergales, outer measures, ...) dominates each other element of the class up to a multiplicative constant. E.g., $\mathbf{m}$ and $\mathbf{M}$ are optimal among the lower-semicomputable discrete and continuous semimeasures, respectively. See Section [%s](#section:Semimeasures).

Optimal cover
: A cover of a set of strings whose direct weight equals the vehement weight of the set. See Definition [%s](#definition:optimal_cover).

Optimal Hausdorff oracle
: A Hausdorff oracle $A$ for $X$ such that, for every oracle $B$ and $\varepsilon > 0$, some $x \in X$ has $\dim^{A, B}(x) \geq \dim_{\operatorname{H}}(X) - \varepsilon$ and $K^{A, B}_r(x) \geq K^A_r(x) - \varepsilon r$ for all but finitely many $r$. See Definition [%s](#definition:optimal_oracles).

Optimal oracle
: A Hausdorff or packing oracle for $X$ that is also fit for $X$ in the corresponding sense. See Definitions [%s](#definition:optimal_oracles) and [%s](#definition:fit_oracle).

Optimal packing oracle
: A packing oracle $A$ for which every $B$ and $\varepsilon > 0$ admit $x \in X$ with $\operatorname{Dim}^{A, B}(x) \geq \dim_{\operatorname P} X - \varepsilon$ and $K_r^{A, B}(x) \geq K_r^A(x) - \varepsilon r$ for all sufficiently large $r$. See Definition [%s](#definition:optimal_oracles).

Optimality dimension
: The Hausdorff and packing optimality dimensions $\dim_{\operatorname{opt}}X$ and $\operatorname{Dim}_{\operatorname{opt}}X$ are the largest Hausdorff and packing dimensions, respectively, that a single oracle can guarantee for the remainder of $X$ after deleting any of its improvement sets. See Definition [%s](#definition:optimality_dimension).

Optimality regular
: A set $X$ is Hausdorff optimality regular if $\dim_{\operatorname{opt}}X=\dim_{\operatorname H}X$ and packing optimality regular if $\operatorname{Dim}_{\operatorname{opt}}X=\dim_{\operatorname P}X$. For nonempty $X$, each condition is equivalent to the existence of the corresponding optimal oracle. See Definition [%s](#definition:optimality_dimension) and Proposition [%s](#proposition:optimality_dimension_properties).

Oracle
: Extra information, given as a finite or infinite binary string (an infinite tape of data), that an oracle machine may consult during a computation. See Section [%s](#section:Computability_Theory).

Oracle machine
: A Turing machine that may also query, finitely often, the bits of an oracle during its computation; also called an oracle Turing machine or Turing functional. See Section [%s](#section:Computability_Theory).

Outer measure
: A monotone, countably subadditive function on all subsets of a space with values in $[0,+\infty]$ and value zero on the empty set. See Section [%s](#section:Measures_and_Hausdorff_Dimension).

Packing dimension
: The infimum of $s \geq 0$ for which a set is null with respect to the $s$-dimensional packing outer measure $\mathcal{P}^s$. Equivalently, the infimum, over countable covers of the set by nonempty totally bounded sets, of the supremum of their upper box-counting dimensions. See Definition [%s](#definition:packing_dimension) and Theorem [%s](#theorem:packing_dimension_box_characterization).

Packing gauge regular
: A set with an exact packing gauge $h$ such that $\liminf_{t \to 0^+} \log h(t) / \log t$ matches the packing dimension of the set. In particular, every set $X$ with $0 < \mathcal{P}^s(X) < \infty$ is packing gauge regular. See Definition [%s](#definition:gauge_regularity).

Packing measure regular
: A set $X$ for which some metric outer measure $\mu$ satisfies $0 < \mu(X) < \infty$ and $\overline{\dim}_{\operatorname{P}}(\mu \llcorner X) = \dim_{\operatorname{P}} X$. For a witnessing measure, removing any $\mu$-null subset of $X$ preserves its packing dimension. See Definition [%s](#definition:measure_regular).

Packing oracle
: An oracle $A$ for which $\sup_{x\in X} \operatorname{Dim}^A(x) = \dim_{\operatorname{P}} X$. See Theorem [%s](#theorem:PTS_for_Packing_dimension).

Packing outer measure
: The Method I outer measure $\mathcal{P}^h$ induced by the premeasure $\mathcal{P}^h_0$, which records the most expensive fine packings of a set by disjoint closed balls centered in it. See Definition [%s](#definition:packing_measure).

Packing premeasure
: For each $\delta>0$, take the supremum of $\sum_i h(2r_i)$ over disjoint closed balls centered in $X$ with radii $r_i\leq\delta$. The limit as $\delta\downarrow0$ is $\mathcal P^h_0(X)$. See Definition [%s](#definition:packing_measure).

Partial bi-computable
: Both partial computable and partial co-computable. Abbreviated p.b.c. See Section [%s](#section:Prefix_Comlexity).

Partial co-computable
: Injective, with a partial computable inverse on its range. Abbreviated p.c.c. See Section [%s](#section:Prefix_Comlexity).

Partial computable function
: A partial function computed by some Turing machine. Abbreviated p.c. See Section [%s](#section:Computability_Theory).

Perfect induction
: Induction by Bayes’ Rule using the true prior distribution on hypotheses, i.e., the one governing the source of the observations. See Section [%s](#reasoning:up_to_computability).

Plain Kolmogorov complexity
: The length $C(a \mid b)$ of a shortest description of a finitary object $a$ given $b$ by the universal machine. See Section [%s](#section:Prefix_Comlexity).

Point-to-Set Principle
: The Hausdorff dimension of $X$ is the minimum over oracles $A$ of $\sup_{x\in X}\dim^A(x)$. The packing dimension is the minimum of $\sup_{x\in X}\operatorname{Dim}^A(x)$. See Theorems [%s](#theorem:PTS_for_H_dimension) and [%s](#theorem:PTS_for_Packing_dimension).

Pointwise stability
: The property that the effective Hausdorff dimension of a set is the supremum of the effective dimensions of its points. See Section [%s](#section:Effective_Hausdorff_Dimension).

Prefix complexity
: The length $K(a \mid b)$ of a shortest description of a finitary object $a$ given $b$ by the universal prefix-free machine; it may be relativized to an oracle. See Section [%s](#section:Prefix_Comlexity).

Prefix complexity of a set
: For $X\subseteq\mathbb R^m$, $K(X)$ is the least $K(p)$ among rational points $p\in X$, or $+\infty$ if there are none. See Section [%s](#section:Lifting_Prefix_Complexity_to_Reals).

Prefix discrepancy
: The gap $\operatorname{\Delta P}_\rho(\sigma) := K(\sigma) + \log \rho([\sigma])$ between a string's prefix complexity and its mass under a premeasure $\rho$. See Definition [%s](#definition:algorithmic_discrepancies).

Prefix weight
: The supremum $\operatorname{PW}_\rho(\mathcal{V})$ of the direct weights of the prefix-free subsets of a collection of strings. See Definition [%s](#definition:weights).

Prefix-free
: A set of strings no two of which are comparable. See the [Notation](#section:Notation) page.

Prefix-free ball code
: A map from a prefix-free set of binary strings to closed balls of positive radius. The code length $L_r^\varphi(x)$ is the shortest length coding a ball of diameter at most $2^{-r}$ containing $x$, or $+\infty$ if none exists. See Definition [%s](#definition:prefix_free_ball_code).

Prefix-free machine
: An oracle machine whose domain is prefix-free for every oracle. See Section [%s](#section:Prefix_Comlexity).

Premeasure
: A non-negative function on a collection of sets, which also evaluates to zero on the empty set. See Definition [%s](#definition:premeasure).

Random
: A sequence is $\mathcal{T}$-$\rho$-random if it passes every test of type $\mathcal{T}$ for the premeasure $\rho$; otherwise it is effectively $\mathcal{T}$-$\rho$-null. See Section [%s](#section:Algorithmic_Randomness).

Randomness
: The inability of a specified class of procedures to detect patterns in an object. See Section [%s](#reasoning:computability).

Rapidly decreasing
: A sequence $(q_n)_n$ of positive rationals satisfying $2^n q_n\to0$. See Section [%s](#section:Semimeasures).

Reasoning
: Any procedure for assigning and updating likelihoods to a class of hypotheses. See Section [%s](#reasoning:primitives).

Relativization
: Generalizing notions or results from Turing machines to oracle machines with an arbitrary oracle. See Section [%s](#section:Computability_Theory).

Restriction
: The outer measure $\mu \llcorner X : E \mapsto \mu(E \cap X)$ obtained by restricting an outer measure $\mu$ to a set $X$. See Definition [%s](#restriction_of_measure).

Selection
: Any procedure for selecting or preferring a hypothesis. See Section [%s](#reasoning:primitives).

Sigma-finite
: A set is $\sigma$-finite with respect to a measure if it is a countable union of sets of finite measure. See Section [%s](#section:PTS).

Solomonoff induction
: A method for performing perfect induction over any computable prior probability distribution, using Bayes’ Rule. See Section [%s](#reasoning:up_to_computability).

Solovay test
: A c.e. set of strings with finite direct weight; a strong Solovay test has finite prefix weight instead. See Definition [%s](#definition:tests).

s-set
: For $s > 0$, a set for which the dimension function $h_s : t \mapsto t^s$ is an exact Hausdorff gauge. Equivalently, a set $X$ with $0 < \mathcal{H}^s(X) < +\infty$. See Definition [%s](#definition_exact_gauges).

Strong dimension
: Another name for effective packing dimension, given by the upper incompressibility ratio. See Section [%s](#section:Effective_Hausdorff_Dimension).

Strongly convex premeasure
: A premeasure on Cantor space whose value on each one-bit extension of a string is at least half its value on that string. See Section [%s](#section:Measures_and_Hausdorff_Dimension).

Strongly covers
: A sequence $(U_r)_r$ strongly covers $X$ if $X\subseteq\limsup_r U_r$, meaning each point of $X$ lies in infinitely many $U_r$. See Definition [%s](#definition:strongly_covers).

Subadditivity
: The property of a function that its value on a whole is at most the sum of its values on the parts. E.g., prefix complexity is subadditive on pairs up to an additive constant, while outer measures are subadditive on unions. See Section [%s](#section:Prefix_Comlexity).

Sub-linear term
: A term $o(r)$ that grows more slowly than any positive multiple of $r$. See the [Notation](#section:Notation) page.

Succeed
: A supergale succeeds on a set if its capital is unbounded along every point of that set; a continuous semimeasure $\rho$-succeeds if its mass outpaces $\rho$ by an unbounded factor along the prefixes of every point. See Section [%s](#section:Semimeasures).

Supergale
: A betting strategy that wagers on the successive bits of an infinite binary string, recording its capital after each finite prefix, in a game whose odds are set by a premeasure $\rho$. See Section [%s](#section:Semimeasures).

Supported
: A finite Borel measure $\mu$ on $\mathbb{R}^m$ is supported in a closed set $K$ if $K$ is $\mu$-conull, i.e., $\mu(\mathbb{R}^m \setminus K) = 0$. See Section [%s](#section:Frostman_Measures_and_Regularity).

Symmetry of information
: Another name for the chain rule for prefix complexity. See Theorem [%s](#theorem:chain_rule_for_K).

Total
: A partial function defined on the entire space of finitary objects. See Section [%s](#section:Computability_Theory).

Turing machine
: Turing's model of computation: a finite program reading and writing symbols on an unbounded tape. By the Church–Turing thesis, the functions Turing machines compute are exactly the intuitively computable ones. See Section [%s](#section:Computability_Theory).

Turing reducible
: $A \leq_{\operatorname{T}} B$ if some oracle machine computes $A$ from the oracle $B$; also called $B$-computable. See Section [%s](#section:Computability_Theory).

Two-part description
: A description of $a$ by a finite set $A \ni a$ together with $a$'s index in $A$, giving $K(a) \leq K(A) + \log \abs{A} + O(1)$. See Section [%s](#section:Prefix_Comlexity).

Uniformly continuous function
: A real function with a modulus of uniform continuity. See Section [%s](#section:Effective_Dimension_under_Uniformly_Continuous_Maps).

Universal complexity notion
: A complexity notion that dominates, simulates, or otherwise approximates an extremal score among a class of complexity notions. See Section [%s](#reasoning:computability).

Universal prior distribution
: A lower-semicomputable continuous semimeasure that dominates every other, up to a multiplicative constant. See Section [%s](#reasoning:up_to_computability).

Universal Turing machine
: A Turing machine computing a universal partial computable function which simulates every other machine. See Section [%s](#section:Computability_Theory).

Universally null
: A set $X \subseteq \mathbb{R}^m$ with $\mu^*(X) = 0$ for every atomless finite Borel measure $\mu$ on $\mathbb{R}^m$. See Proposition [%s](#proposition:universally_null_example).

Upper box-counting dimension
: The exponential growth rate $\limsup_{\delta \to 0^+} \log N(X, \delta) / (-\log \delta)$ of the number $N(X, \delta)$ of open $\delta$-balls needed to cover a totally bounded set $X$. See Definition [%s](#definition:upper_box_counting_dimension).

Upper incompressibility ratio
: The supremum over $x\in X$ of $\limsup_{r\to\infty}K(x\upharpoonright r)/r$ on Cantor space. See Section [%s](#section:Effective_Hausdorff_Dimension).

Upper-semicomputable
: A real number or real-valued function approximable from above by a computable nonincreasing sequence of rationals, uniformly in the input for a function. See Section [%s](#section:Computability_Theory).

Vehement weight
: The infimum of the direct weights of all collections of strings covering the open set generated by a set. See Definition [%s](#definition:weights).

Visible
: A set $X \subseteq \mathbb{R}^m$ is visible to a finite Borel measure $\mu$ if $\mu^*(X) > 0$. See Section [%s](#section:Frostman_Measures_and_Regularity).

Weakly regular
: A set whose Hausdorff and packing dimensions are equal. See Definition [%s](#definition:weak_regularity).
:::
