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
