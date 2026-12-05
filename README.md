# A bound for independent sets with no full neighbourhood in abelian Cayley graphs

An informal note with a Lean 4 proof, about open problems from

* Y. Caro, M. Petruševski, R. Škrekovski, Zs. Tuza, *The odd independence number of graphs, I:
  Foundations and classical classes*, [arXiv:2509.20763](https://arxiv.org/abs/2509.20763)
* the same authors, *II: Finite and infinite grids and chessboard graphs*,
  [arXiv:2510.01897](https://arxiv.org/abs/2510.01897)

An *odd independent set* is an independent set S such that every vertex outside S has either
no neighbour or an odd number of neighbours in S; α_od is the largest size, ϱ_od the largest
density.

## The result

**Theorem.** Let Γ be a finite abelian group and X = −X a set of r ≥ 3 non-zero elements.
If S is an independent set of Cay(Γ, X) and no vertex has all r of its neighbours in S, then

    |S| ≤ (r − 1)/(2r) · |Γ|.

For a box [1, n]^m in Z^m the same holds with |Γ| replaced by (n + 2ρ)^m, where ρ is the
largest coordinate of a generator.

When r is even this covers every odd independent set. The general bound for r-regular graphs
in Part I is (r − 1)/(2r − 1), which is tight there; the improvement uses the group structure.

| Graph | Before | With the theorem |
|---|---|---|
| Grid Z^d, d ≥ 2 | 3/8 ≤ ϱ_od(Z²) ≤ 5/13; ϱ_od(Z^d) ≥ 1/3 | ϱ_od(Z^d) = 1/2 − 1/(4d): 3/8, 5/12, 7/16, … |
| Knight graph, n × n board | (7/16)n² − O(n) ≤ α_od ≤ (7/15)n² | α_od ≤ (7/16)(n + 4)², so α_od = (7/16)n² + O(n) |
| Hypercube Q_d, d even | α_od ≤ (1 − 1/(2d−1))·2^(d−1) | α_od ≤ (1 − 1/d)·2^(d−1), with equality when d is a power of two |

The proof is half a page: a vertex outside S with r − 1 neighbours in S forces a neighbouring
vertex outside S with at most one neighbour in S, and a count finishes. See
[`note.pdf`](note.pdf).

## What has been checked, and how

| Claim | Check |
|---|---|
| The theorem for finite groups | Lean 4 proof, [`lean/CayleyBound.lean`](lean/CayleyBound.lean); depends only on `propext`, `Classical.choice`, `Quot.sound` |
| The theorem for boxes in Z^m | written argument in the note only |
| Application to grids, the knight graph and hypercubes | written argument; agrees with every exact value computed in `checks/` |
| The grid and hypercube constructions | written argument; exhaustive computer check in small cases |

This has not been refereed. One of the authors of the source papers was sent the note and
replied that the results look correct, but nobody has formally reviewed it.

## What was already known

The public repository
[the-omega-institute/trureturing](https://github.com/the-omega-institute/trureturing)
contains Lean proofs, dated October–December 2026, of

* the bound 3(n + 2)²/8 for the n × n grid (Problem 29 of Part II) — the case m = 2, r = 4 here;
* 1/2 − 1/(2q) ≤ ϱ_od(Z^d) ≤ (2d − 1)/(4d − 1), q the largest power of two ≤ 2d, hence the
  limit 1/2, which refutes Conjecture 28 of Part II;
* the hypercube construction used here.

Not found there or on arXiv (search of December 2026): the theorem above, the exact grid
values for d ≥ 3 and the construction attaining them, the knight bound, and the hypercube
upper bound. The older literature on perfect and efficient domination was not searched, and
a bound of this kind may exist there under another name.

## Files

| Path | Contents |
|---|---|
| `note.pdf`, `note.tex` | the note: statement, proof, constructions, evidence |
| `lean/` | Lean 4.35.0 / Mathlib project; `lake exe cache get && lake build` |
| `checks/stress.py` | exact maximum on random abelian Cayley graphs vs the bound |
| `checks/note_checks.py` | knight boards n = 3..8; counterexamples showing commutativity is needed |
| `checks/hypercube.py` | hypercube construction and exact α_od(Q_d) for small d |
| `checks/grid_construction.py` | brute-force check of the grid construction for d ≤ 5 |
| `checks/grid3d_lp.py` | a linear program over 3 × 3 × 3 windows returning 5/12 for Z³ |

The Python scripts need `ortools`, `numpy` and `scipy`.

## How this was made

The mathematics, the Lean proof and the scripts were produced by Claude, an AI system made by
Anthropic, in a project directed by the owner of this repository, who does not claim to have
verified the mathematics independently. Corrections are welcome: please open an issue.
