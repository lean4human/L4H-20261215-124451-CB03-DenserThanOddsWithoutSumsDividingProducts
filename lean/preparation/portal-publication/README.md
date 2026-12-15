# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Can sets whose distinct pairs have sums that do not divide their products be denser than the odd numbers?

## Original statement

    Does there exist a real constant $\varepsilon>0$ such that for arbitrarily large positive integers $N$, there is an admissible set $A$ with $|A|\ge (\tfrac12+\varepsilon)N$?

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and new problems and results in combinatorial number theory, 1980, Chapter 4, Unit Fractions, p. 37. The admissibility condition follows the distinct-element reading in Erdős Problem 327.

## Definitions and assumptions

    For a positive integer $N$, a set $A\subseteq\{1,\ldots,N\}$ is admissible if every pair of distinct elements $a,b\in A$ satisfies $a+b\nmid ab$. The odd integers in $\{1,\ldots,N\}$ form an admissible set of size $\lceil N/2\rceil$.

## Source attribution

Authors: Paul Erdős, Ronald L. Graham

Location: Chapter 4, Unit Fractions, printed p. 37, PDF p. 33. Question asking whether the set can be substantially larger than the odd numbers.

Wouter van Doorn gave an upper bound. Donald Della Pietra’s revised preprint claims a fixed positive improvement for every sufficiently large bound, which would also answer the arbitrarily-large-bound reading.

Previous manuscript commit: `9a180b76a392e5c780f3d15e82d331b275fea0ae`

## 中文题名

互异元素之和不整除乘积的集合能否比奇数更密集？

## 中文题面

是否存在固定的实数 $\varepsilon>0$，使得对无穷多个正整数 $N$，都能找到满足条件的集合 $A$，且 $|A|\ge (\tfrac12+\varepsilon)N$？

## 中文假设

给定正整数 $N$，若 $A\subseteq\{1,\ldots,N\}$ 中任意两个不同元素 $a,b$ 都满足 $a+b\nmid ab$，则称 $A$ 满足条件。区间 $\{1,\ldots,N\}$ 内的全体奇数满足条件，个数为 $\lceil N/2\rceil$。

## 中文来源说明

保罗·埃尔德什、罗纳德·L. 格雷厄姆，《组合数论中的新旧问题与结果》，1980 年，第 4 章《单位分数》，刊本第 37 页。互异条件采用 Erdős 问题第 327 题的表述。

## Mathematical value

The formalization specifies a uniform improvement over half and makes explicit the quantifier on the interval bounds and the distinctness of the tested pair.

## 中文价值说明

形式化固定超过二分之一的统一幅度，并明确区间上界的量词和待检验元素对的互异条件。
