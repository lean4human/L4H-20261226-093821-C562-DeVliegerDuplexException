# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does another two-term block in De Vlieger’s sequence fail divisibility

## Original statement

    Cut between every two coprime neighbors. In the lexicographically least sequence, is there a two-term block $(k,m)$ after the initial $(12,18)$ such that $k$ and $m$ have exactly the same prime divisors but $k\nmid m$? The terms are taken in their order of appearance.

## Source or original work

    Michael De Vlieger asked this in June 2026. His later note credits Yumihiro Fujikawa for a counterexample in a different sequence. The sequence conventions here draw on the Open Math Agents declaration by max-otc.

## Definitions and assumptions

    Call a positive integer eligible if its prime factorization has one exponent at least two and another equal to one. Consider infinite sequences of distinct eligible integers. For each prime $p$, every maximal run of consecutive multiples of $p$ must have length exactly two, including runs starting at the first term. Take the lexicographically least of these sequences, comparing at the first difference.
