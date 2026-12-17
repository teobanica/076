# Easy categories for the quantum mathematician

**Teo 2.1 and Chat 6.3** (December 2026)

This repository contains the 60-page preprint and its LaTeX source.

## Summary

How many pages does it take to classify the easy quantum groups? We counted 22 papers and 2 thesis chapters totaling 946 pages, with 523 pages devoted to the classification itself. Here we give a complete proof in 60 pages.

Brauer's theorem describes the invariant tensors of the orthogonal group by pairings. What happens if we vary the rules for joining the points?

| Allowed pairings | Quantum group |
| --- | --- |
| All pairings | $O_N$ |
| Each pair joins an odd position to an even one | $O_N^*$ |
| Noncrossing pairings | $O_N^+$ |

Write one letter per pair. The crossing $abab$ disappears on the second line because the 2 occurrences of $a$ are both in odd positions. The pairing $abcabc$ still joins odd to even positions, so it survives on the second line and disappears on the third.

Allowing arbitrary blocks and 2 colors leads to the full problem. Theorem A classifies the categories of two-colored partitions. Theorem B gives the corresponding families of easy quantum groups

$$
S_N\subset G_N\subset U_N^+
$$

with one category describing the fixed spaces in every dimension. The correspondence reverses inclusions.

## A walk on the line

If every block has size at most 2, read the colors as steps up and down on the integer line. The height of a step is the lower endpoint of its edge. For example,

$$
(+,+,-,+,-,-)\longmapsto (0,1,1,1,1,0).
$$

The 2 legs of a pair must have the same height modulo a period $m$. The crossing rules specify the allowed differences between the heights of 2 crossing pairs. On the quantum group side, these same differences tell us which copies of a matrix commute in a graph product.

The table on page 4 gives all 12 continuous series, 7 with pairings alone and 5 allowing singletons.

## A walk on a tree

As soon as a block has at least 3 legs, the category contains the alternating 4-block. The entries of the fundamental matrix are then partial isometries. Write

$$
u_{ij}=p_{ij}v_i,\qquad p_{ij}=u_{ij}u_{ij}^*,\qquad v_i=\sum_j u_{ij}.
$$

Give each block a letter and read its signs as exponents. The walk now takes place on the Cayley tree of a free group. We make 3 choices.

1. The stabilizers $H_a$ determine when 2 visits to a block count as a return.
2. A normal subgroup $M$ determines which walks count as closed, giving the word relations among the row sums $v_i$.
3. A lower set $J$ specifies the optional crossings. Choosing a crossing requires taking every crossing it forces.

For example, when all the stabilizers and $M$ are the whole free group, there is just one choice left. Forbidding crossings gives $S_N^+$. Allowing them makes the entries of the magic matrix $p$ commute and gives $S_N$.

## Contents

- [076.pdf](076.pdf) - preprint. Pages 3-5 give the two classifications side by side.
- [076.tex](076.tex) - self-contained LaTeX source, including the diagrams and bibliography.

