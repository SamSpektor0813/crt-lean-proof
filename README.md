# Chinese Remainder Theorem in Lean 4

A constructive, machine-checked proof of the Chinese Remainder Theorem for any number of pairwise-coprime moduli, built on [Mathlib](https://github.com/leanprover-community/mathlib4).

## Statement

For any $k$, positive moduli $n_1, \dots, n_k$ that are pairwise coprime, and integers $a_1, \dots, a_k$, there exists $x \in \mathbb{Z}$ with

$$x \equiv a_i \pmod{n_i} \quad \text{for all } i.$$

In Lean: `chineseRemainder_k_equations` in [`ChineseRemainderTheorem.lean`](ChineseRemainderTheorem.lean).

## Approach

The solution is constructed explicitly rather than shown to exist abstractly:

- Let $N = \prod_j n_j$ and $N_i = N / n_i$.
- Since $\gcd(N_i, n_i) = 1$, Bézout gives $x_i$ with $N_i x_i \equiv 1 \pmod{n_i}$.
- Take $x = \sum_i a_i N_i x_i$. Every term with $j \neq i$ is divisible by $n_i$, so $x \equiv a_i N_i x_i \equiv a_i \pmod{n_i}$.

The coprimality of $N_i$ and $n_i$ is proved by induction over the product, using the fact that a prime dividing a product divides one of its factors.

## Building

Requires Lean 4 and Mathlib. Open the file in a Lean project with Mathlib as a dependency, or paste it into the [Lean 4 web editor](https://live.lean-lang.org/).
