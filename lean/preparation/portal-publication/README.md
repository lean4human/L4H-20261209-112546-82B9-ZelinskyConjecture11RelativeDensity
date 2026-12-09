# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Zelinsky’s Conjecture 11 on radical inequalities for primitive non-deficient numbers

## Original statement

    For a positive integer $n$, let $\sigma(n)$ be the sum of its positive divisors, let $\operatorname{rad}(n)$ be the product of its distinct prime divisors, and let $v_p(n)$ be the exponent of $p$ in $n$. Define
    $$
    B=\{n\ge 2 \mid p^{v_p(n)+1}<2\operatorname{rad}(n)\text{ for every prime }p\mid n\}.
    $$
    
    Let $C$ be the set of primitive non-deficient positive integers. Its members satisfy $\sigma(n)\ge 2n$ and $\sigma(d)<2d$ for every positive proper divisor $d$ of $n$. For a set $S$ of positive integers, write $S(x)=|\{n\in S\mid 1\le n\le x\}|$.
    
    Prove or disprove Zelinsky’s Conjecture 11,
    $$
    \lim_{x\to\infty}\frac{(B\cap C)(x)}{C(x)}=0.
    $$

## Source or original work

    Joshua Zelinsky, Must a Primitive Non-Deficient Number Always Have a Small Component?, Journal of Integer Sequences 29 (2026), Article 26.4.3. Cited text arXiv:2005.12115v5 (3 July 2026), DOI 10.48550/arXiv.2005.12115. §3, printed p. 9, Conjecture 11. The divisor sum, radical and primitive non-deficiency are introduced in §1, printed p. 1.

## Definitions and assumptions

    The counts include the upper endpoint $x$. For real $x\ge 1$, $S(x)=S(\lfloor x\rfloor)$, so the limit can be taken along natural numbers.
