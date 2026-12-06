# Contrib.GenericRing (staged)

Two files, both over a generic commutative ring `R`, no QOU or physics content:

- `IdealsPoints.lean`: for a unimodular column `v`, `L_v = {A : A v = 0}` is a left ideal of M_2(R), not a right ideal (when 1 ≠ 0); `L_v ⊆ L_w` when `cross v w = 0`; `A ∈ L_v` iff a character vanishes; matrices sharing two eigenlines with unit cross commute.
- `ChartAlgebra.lean`: R[x]/(x² − ε), its norm and conjugate, the embedding into M_2(R) with det = norm, and the two characters (b ± s·a) whose kernels annihilate each other.

**Status: NOT compiled against Mathlib.** They were checked with core Lean 4.24.0 only (`-DautoImplicit=false -s 65536`), using `Lean.Grind.CommRing` and `grind`. Porting to Mathlib's `CommRing`, `Matrix (Fin 2) (Fin 2) R` and `Ideal` is the next step; divided powers (exp(t·x)) are not written. Nothing here is proposed to upstream mathlib4.
