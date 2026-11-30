# Multi-Agent Formalization Proposal: Heegner Points, Gross–Zagier, and Kolyvagin/Euler Systems in `TauCeti`

This proposal outlines how to decompose formalization work across concurrent AI agents targeting `TauCetiProject/TauCeti` (`main`) aligned with `TauCetiProject/TauCetiRoadmap`, `AGENTS.md`, and `COORDINATION.md`.

## Existing Foundations in `TauCeti`

- **Birch–Swinnerton-Dyer Statements & Isogeny Quotients (`TauCeti/AlgebraicGeometry/EllipticCurve/BirchSwinnertonDyer/`)**: `Statement.lean`, `Quotient.lean`, and `Isogeny.lean` provide `WeierstrassCurve.BirchSwinnertonDyer`, `bsdQuotient`, and quotient/regulator/Selmer formulas over number fields and `ℚ`.
- **Class Number One / Heegner Numbers (`TauCeti/NumberTheory/ClassNumberOne/HeegnerNumbers.lean`)**: Defines `heegnerNumbers` (`1, 2, 3, 7, 11, 19, 43, 67, 163`), `heegnerDiscriminants`, and class-number-one theorems for quadratic fields of those discriminants.
- **Kolyvagin Derivative & Lifted Norm Operators (`TauCeti/Algebra/MonoidAlgebra/KolyvaginDerivative.lean`)**: Defines `kolyvaginDerivative` and `liftedNorm`, along with telescoping/lifted Kolyvagin identities, augmentation identities, generator-change divisibility, and product identities.

## Workstream Breakdown Across Agents

### 1. Heegner-Point Euler Systems (`TauCetiRoadmap/HeegnerPointEulerSystems`)

Assign one roadmap target per PR only after its prerequisites are merged on `main`:

- **Layer 0 — Quadratic Orders & CM Conductor Towers**:
  - `0.1` Local toral order (`ι⁻¹(g_v O_v g_v⁻¹)`).
  - `0.2` Transported global order (`E ∩ ∏_v Λ_v`) and finite-index / localization API.
  - `0.3` Toral orbit and ideal-class comparison (`Pic(Λ)`).
  - `0.4` Conductor-change kernel (`Pic(O_{cℓ}) → Pic(O_c)` and unit-index relations).
  - `0.5` Ring-class tower restriction, Artin compatibility, and Galois kernels.
- **Layers 1–2 — CM Points, Parametrizations, and Hecke/Norm Relations**:
  - `1.4` Jacobian basepoint and Hodge denominators (`d`-cleared degree-zero classes).
  - `1.5` Heegner point family (`P_c`) and bottom trace (`y_K = Tr_{K[1]/K} P_1`).
  - `2.1`–`2.4` Hecke neighbors, inert norm relations, split/ramified first-step relations, and repeated-conductor predecessors.
- **Layers 3–7 — Kummer Classes, Derivatives, and Descent Theorems**:
  - `3.1`–`3.6` Heegner Kummer classes and local Selmer conditions.
  - `4.1`–`4.10` Derivative coefficients, generator changes, and descent to `K`.
  - `5.1`–`5.9` Corrected local relations and arithmetic descent hypotheses.
  - `6.1`–`6.19` Howard, Gross, and Zhang descent and indivisibility theorems.
  - `7.1`–`7.13` Exceptional primes, CM, and RM descent.
- **Layers 8–8b — Anticyclotomic Families & Main-Conjecture Equalities**:
  - `8.1`–`8.45` and `8b.1`–`8b.13` Ordinary stabilization, Cornut–Vatsal nonvanishing, Howard/BCS/BDP anticyclotomic families, and split-prime equalities.

### 2. Gross–Zagier & Arithmetic Heights (`TauCetiRoadmap/GrossZagierAndArithmeticHeights`)

- **Layer 0a — CM Level Points & Ring-Class Towers**:
  - `0a.1`–`0a.5` Ring-class tower comparisons, cyclic-isogeny pairs `cmCyclicPair(b, 𝔫)`, optimal embeddings, quaternionic CM points, and level triples.
- **Layers 0–3 — Height Conventions, Pairings, Arakelov Intersections, and Hodge Classes**:
  - `0.1`–`0.12` Height convention dictionary (`canonicalHeight` = `h_x`, `neronTatePairing` = `B_x`, `regulator`), `c_∞`, and Artin/Galois conventions.
  - `1.1`–`1.5` Poincaré and character-component pairings.
  - `2.1`–`2.15` Admissible metrics, Green functions, and Faltings–Hriljac comparisons.
  - `3.1`–`3.13` Hodge classes, realizations, and Manin constant normalizations.
- **Layers 4–9 — Toric Functionals, Kernels, Global Formulas, and `p`-adic Logarithms**:
  - `4.1`–`4.7` Local toric functionals and test vectors.
  - `5.1`–`5.6` Coherent theta lifting and Waldspurger/central-value comparisons.
  - `6.1`–`6.78` and `7.1`–`7.109` Rankin/arithmetic kernels and local intersection/Green-kernel formulas.
  - `8.1`–`8.20` and `9.1`–`9.22` Global Gross–Zagier formulas and weight-two anticyclotomic `p`-adic L-functions / formal logarithms.

### 3. Euler & Kolyvagin Systems (`TauCetiRoadmap/EulerSystemsAndKolyvaginSystems`)

- **Layers 0–1 — Selmer Data & Auxiliary Primes**:
  - `0.1`–`0.10` Selmer triples, cartesian local conditions, and core ranks.
  - `1.1`–`1.23` Auxiliary prime fields, finite–singular comparison maps, and Mazur–Rubin hypotheses.
- **Layers 2–3 — Euler Systems & Kolyvagin Derivatives**:
  - `2.1`–`2.9` Euler systems, norm relations, and twisting/conductor presentations.
  - `3.1`–`3.20` Norm and Kolyvagin derivative operators (`KolyvaginDerivative.lean`), Kolyvagin congruences, and Euler-to-Kolyvagin derivative maps.
- **Layers 4–8 — Descent Bounds, Primitivity, Higher Rank, and Iwasawa Variation**:
  - `4.1`–`4.21` and `5.1`–`5.13` Descent bounds, Cassels/self-dual structure, and Howard primitivity.
  - `6.1`–`6.9`, `7.1`–`7.7`, and `8.1`–`8.39` Stark/exterior-bidual systems, higher-rank descent, and `Λ`-adic Iwasawa divisibility.

## Coordination & Quality Contract for Agents

1. **No Stacked PRs (`AGENTS.md`)**: Do not base a PR on unmerged work from another PR. Wait for prerequisite declarations to land on `main`, then branch from fresh `main`.
2. **Atomic Leases & Target Markers (`COORDINATION.md`)**: Use a unique `<hostname>-<uuid>` agent ID, acquire `refs/tauceti-claims/author/<focus>/<target-id>` via compare-and-swap before authoring, and embed `<!--tauceti-target:v1 {"focus":"<area>","id":"<canonical-target-id>"}-->` in the PR body.
3. **Safe Branch Pushes**: Push branch updates with `--force-with-lease=<headRefName>:<observed_oid>`; fail closed on stale info and re-observe. Never `--admin`-merge AI-authored PRs.
4. **Required PR Metadata & Quality Pass**: Include `Roadmap: <CanonicalAreaName>` and a completed `Quality pass:` block (`Q1`–`Q5`) in every PR description, updating it if declarations change.
5. **Local Verification**: Run `LEAN_ABORT_ON_PANIC=1 lake build <ModuleName>` with zero `sorry` or forbidden options/axioms before requesting review.
