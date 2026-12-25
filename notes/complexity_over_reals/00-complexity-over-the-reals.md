---
title: "Algorithmic Complexity over the Reals"
label: chapter:complexity_over_reals
description: "Chapter overview: lifting prefix complexity to Euclidean space, effective Hausdorff and packing dimensions, point-to-set principles, and robustness of the lift."
---

This chapter lifts algorithmic complexity from {term}`finitary objects <Finitary object>` to infinitary ones (like points of Euclidean space) through their finitary approximations, and uses the lift to study {term}`effective fractal dimension <Effective dimension>`. We show how this lift satisfies some desirable properties which imply that many distinct approaches to measuring algorithmic information content all produce the same effective dimension notion. We also include how effective fractal dimension connects to classical fractal dimension via the {term}`point-to-set principles <Point-to-Set Principle>`.

- [Lifting Prefix Complexity to Reals](#section:Lifting_Prefix_Complexity_to_Reals): the standard lift of {term}`prefix complexity` to $\mathbb{R}^m$.
- [Effective Hausdorff and Packing Dimensions](#section:Effective_Hausdorff_Dimension) relates the lower and upper complexity ratios to effective dimensions.
- [Effective Dimension Variants](#section:Conditional_and_Mutual_Dimensions): {term}`mutual <Mutual dimension>` and {term}`conditional dimension`.
- [Point-to-Set Principles](#section:PTS) recovers {term}`Hausdorff <Hausdorff dimension>` and {term}`packing dimensions <Packing dimension>` from pointwise effective dimensions and discusses refinements for {term}`Hausdorff measure <Hausdorff outer measure>`.
- [Robustness of the Lift](#section:Robustness_of_the_Lift): showing that the order of optimizers in the definition of conditional prefix complexity makes no difference up to sub-linear factors, and a conditional {term}`symmetry of information` result.
- [Effective Dimension under Uniformly Continuous Maps](#section:Effective_Dimension_under_Uniformly_Continuous_Maps): confirming a modulus processing inequality for conditional prefix complexity under computable, {term}`uniformly continuous maps <Uniformly continuous function>`; concluding conditional dimension is invariant under bi-computable, {term}`bi-Lipschitz continuous <Bi-Lipschitz>` maps.
