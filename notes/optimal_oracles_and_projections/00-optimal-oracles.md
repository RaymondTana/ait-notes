---
title: "Optimal Oracles and Projection Results"
label: chapter:optimal_oracles_and_projections
description: "Chapter overview: Stull's optimal oracles as a case study in how algorithmic and classical methods interoperate."
---

This chapter explores notions from AIT to proving geometric measure theoretic results of sets under projections. We center on a powerful tool for GMT which has only ever been expressed in the language of AIT, without a corresponding characterization in classical terms. This chapter will present its classical counterparts. This development thus serves as a case study in how algorithmic and classical methods interoperate.

In particular, we study *{term}`optimal oracles <Optimal oracle>`*, a characteristic of a set first introduced by D. Stull {cite:p}`Stu21`. He considers an {term}`oracle <Oracle>` to be *optimal* for a set if it not only witnesses a {term}`point-to-set principle <Point-to-Set Principle>` for that set, but also resists being improved at computing points of that set under any additional oracle power. Stull's notion is defined using Kolmogorov complexity. Yet, this property controls classical statements from GMT such as {term}`Marstrand's projection theorem <Marstrand-Mattila Projection Theorem>`, and whether a set has optimal oracles can depend on set-theoretic axioms. This leaves much to explore. 

- [Optimal Oracles via Kolmogorov Complexity](#section:Optimal_Oracles_via_Kolmogorov_Complexity): Stull's definitions in the language of AIT, their equivalent full-dimensional forms, and what is known about which sets have optimal oracles.
- [Frostman Measures and Null Sets](#section:Frostman_Measures_and_Regularity): compares compact approximation, {term}`measure regularity <Measure regular>`, and {term}`optimality dimensions <Optimality dimension>`.
- [Classical Characterizations of Optimality](#section:Classical_Characterization_of_Optimality): [exponentially $\mu$-null sets](<#term-Exponentially null>), a classical characterization of optimality dimension and having optimal oracles, and a classical proof of Marstrand's projection theorem.
