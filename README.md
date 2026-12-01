# Multi-Agent Formalization Proposal: BSD, Heegner Points, Gross–Zagier, Euler Systems, and Iwasawa/GU Tracks in `TauCeti`

This proposal outlines how to decompose formalization work across concurrent AI agents targeting `TauCetiProject/TauCeti` (`main`) aligned with `TauCetiProject/TauCetiRoadmap`, `AGENTS.md`, and `COORDINATION.md`.

## Existing Foundations in `TauCeti`

- **Birch–Swinnerton-Dyer Statements & Isogeny Quotients (`TauCeti/AlgebraicGeometry/EllipticCurve/BirchSwinnertonDyer/`)**: `Statement.lean`, `Quotient.lean`, and `Isogeny.lean` provide `WeierstrassCurve.BirchSwinnertonDyer`, `bsdQuotient`, and quotient/regulator/Selmer formulas over number fields and `ℚ`.
- **Class Number One / Heegner Numbers (`TauCeti/NumberTheory/ClassNumberOne/HeegnerNumbers.lean`)**: Defines `heegnerNumbers` (`1, 2, 3, 7, 11, 19, 43, 67, 163`), `heegnerDiscriminants`, and class-number-one theorems for quadratic fields of those discriminants.
- **Kolyvagin Derivative & Lifted Norm Operators (`TauCeti/Algebra/MonoidAlgebra/KolyvaginDerivative.lean`)**: Defines `kolyvaginDerivative` and `liftedNorm`, along with telescoping/lifted Kolyvagin identities, augmentation identities, generator-change divisibility, and product identities.

## Backward Dependency DAG Across BSD Tracks

Instead of finishing large proof blocks offline and submitting stacked or batched PRs late, work backward from the target BSD statements and roadmap anchors to identify unblocked leaf nodes first:

- **Shared Foundation (`L0-*`)**: Elliptic curves/Selmer/$\Sha$ and BSD target statements (`L0-Elliptic-Selmer`), modularity/Galois/local Selmer interfaces (`L0-Modularity-Galois`), and imaginary quadratic / CM / height foundations (`L0-CM-Quadratic`).
- **Track A — Gross–Zagier (Yuan–Zhang–Zhang) + Kolyvagin (`A-*`)**: Connects Heegner points and analytic rank $0/1$ ($L'(E/K, 1)$) via Gross–Zagier height formulas and Kolyvagin's Euler system descent to rank $\le 1$ and finiteness of $\Sha$.
- **Track B — Skinner–Urban $\mathrm{GU}(2,2)$ + Kato (`B-*`)**: Covers `ModularIwasawaMainConjectures` (`§1.3` Skinner–Urban ordinary main conjecture), `AutomorphicCongruences` (Layer 1 ordinary $\mathrm{GU}(2,2)$ over $\mathbb{Q}$, `§1.10` two-variable divisibility over $K$, `§1.11` cyclotomic divisibility), and Kato's Euler system divisibility via `KatoEulerSystems` and `PadicFamilies`.
- **Track C — Xin Wan $\mathrm{GU}(3,1)$ (`C-*`)**: Covers $\mathrm{GU}(3,1)$ automorphic forms/families and Klingen–Eisenstein congruences for non-ordinary / supersingular primes ($a_p = 0$), feeding $\pm$-Iwasawa main conjecture and rank-0/1 / converse BSD results.

## Backward Task Table & PR Boundaries

Each row defines an atomic, non-stacked PR boundary against `main`:

| Node ID | Track / Scope | Target Lean / Roadmap Area | Prerequisites (`Blocked On`) | PR Boundary & Deliverable | Initial State |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `L0-Elliptic-Selmer` | Shared Foundation | Elliptic curves $E/K$, $\operatorname{Sel}_p(E/K)$, $\Sha(E/K)$, BSD target statements | None (`Mathlib` / `TauCeti` base) | Core definitions and helper lemmas for Mordell–Weil rank, Selmer groups, and target BSD predicate statements; no dependent proof steps bundled. | `ready-leaf` |
| `L0-Modularity-Galois` | Shared Foundation | Modular/automorphic forms, $ho_{E,p}$, local conditions, Selmer structures | None | Definitions of local Galois conditions, Bloch–Kato / Greenberg subspaces, and modularity interfaces; isolated from specific group families. | `ready-leaf` |
| `L0-CM-Quadratic` | Shared Foundation | Imaginary quadratic $K$, ring class fields, CM points, height pairings | None | Ring class field norm/Artin setup, CM point definitions, and height pairing interfaces; self-contained helper lemmas only. | `ready-leaf` |
| `A-Heegner-Points` | Track A: Gross–Zagier + Kolyvagin | Heegner points and norm relations along ring class towers | `L0-CM-Quadratic` | Definitions of Heegner points on modular/Shimura curves and norm-compatibility identities across conductor levels. | `blocked` |
| `A-Derived-L-Value` | Track A: Gross–Zagier + Kolyvagin | Analytic rank $0$ or $1$ and derivative $L'(E/K, 1)$ / Waldspurger setup | `L0-Elliptic-Selmer`, `L0-CM-Quadratic` | Definitions and helper identities connecting central/derivative $L$-values to Rankin–Selberg / Waldspurger periods. | `blocked` |
| `A-GZ-Height` | Track A: Gross–Zagier + Kolyvagin | Gross–Zagier / Yuan–Zhang–Zhang height formula | `A-Heegner-Points`, `A-Derived-L-Value` | Formal statement and modular/factorized proof steps linking Neron–Tate heights of Heegner points to $L'(E/K, 1)$. | `blocked` |
| `A-Kolyvagin-Descent` | Track A: Gross–Zagier + Kolyvagin | Kolyvagin derivative classes and Euler system Selmer bound | `A-Heegner-Points`, `L0-Elliptic-Selmer` | Kolyvagin cohomology classes, local triviality/residue relations, and bound on $\operatorname{Sel}_p(E/K)$ / $\Sha(E/K)[p^\infty]$. | `blocked` |
| `A-Root` | Track A: Gross–Zagier + Kolyvagin | BSD rank at most $1$ and finiteness of $\Sha$ assembly | `A-GZ-Height`, `A-Kolyvagin-Descent` | Top-level assembly combining non-torsion Heegner point, Gross–Zagier, and Kolyvagin descent into rank $\le 1$ BSD conclusion. | `blocked` |
| `B-GU22-Eisenstein` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `AutomorphicCongruences` Layer 1: ordinary $\mathrm{GU}(2,2)$ over $\mathbb{Q}$ | `L0-Modularity-Galois` | Ordinary $\mathrm{GU}(2,2)$ automorphic forms, Eisenstein series/constant terms, and congruence ideal setup over $\mathbb{Q}$. | `blocked` |
| `B-SU-TwoVar-Div` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `AutomorphicCongruences` `§1.10`: two-variable divisibility over $K$ | `B-GU22-Eisenstein`, `L0-CM-Quadratic` | Characteristic ideal divisibility in the two-variable ordinary deformation/Iwasawa algebra over quadratic field $K$. | `blocked` |
| `B-SU-Cyclotomic-Div` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `AutomorphicCongruences` `§1.11`: cyclotomic divisibility | `B-SU-TwoVar-Div` | Specialization/projection from two-variable divisibility to the cyclotomic Iwasawa divisibility statement. | `blocked` |
| `B-Kato-Divisibility` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `KatoEulerSystems` + `PadicFamilies`: Kato's Euler system bound | `L0-Modularity-Galois`, `L0-Elliptic-Selmer` | Beilinson–Kato zeta elements, Coleman/Iwasawa maps, $p$-adic $L$-function interpolation, and opposite Selmer divisibility. | `blocked` |
| `B-Root` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `ModularIwasawaMainConjectures` `§1.3`: Skinner–Urban main conjecture | `B-SU-Cyclotomic-Div`, `B-Kato-Divisibility` | Assembly of Skinner–Urban Eisenstein divisibility and Kato's Euler system divisibility into the ordinary main conjecture. | `blocked` |
| `C-GU31-Families` | Track C: Xin Wan $\mathrm{GU}(3,1)$ | $\mathrm{GU}(3,1)$ automorphic forms, Shimura setup, and $p$-adic families | `L0-Modularity-Galois` | Unitary $\mathrm{GU}(3,1)$ automorphic forms, Hecke operators at $p$, and non-ordinary / supersingular family scaffolding. | `blocked` |
| `C-Klingen-Eisenstein` | Track C: Xin Wan $\mathrm{GU}(3,1)$ | Klingen parabolic Eisenstein series and constant terms on $\mathrm{GU}(3,1)$ | `C-GU31-Families` | Klingen Eisenstein series construction, constant-term / Fourier–Jacobi formulas, and congruence primes. | `blocked` |
| `C-GU31-Divisibility` | Track C: Xin Wan $\mathrm{GU}(3,1)$ | Xin Wan $\mathrm{GU}(3,1)$ divisibility at supersingular / non-ordinary primes | `C-GU31-Families`, `C-Klingen-Eisenstein` | Divisibility of $p$-adic $L$-functions / Selmer characteristic ideals using $\mathrm{GU}(3,1)$ Klingen–Eisenstein congruences. | `blocked` |
| `C-Root` | Track C: Xin Wan $\mathrm{GU}(3,1)$ | $\pm$-Iwasawa main conjecture and rank-0/1 / converse BSD consequences | `C-GU31-Divisibility`, `L0-Elliptic-Selmer` | Top-level statement and deduction linking $\mathrm{GU}(3,1)$ divisibility to non-ordinary / $\pm$ main conjecture and BSD corollaries. | `blocked` |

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

### 4. Iwasawa Main Conjectures & Unitary Congruence Tracks (`GU(2,2)` + Kato & `GU(3,1)`)

- **Skinner–Urban Ordinary Main Conjecture (`ModularIwasawaMainConjectures` `§1.3` + `AutomorphicCongruences`)**:
  - Assemble Eisenstein congruences on ordinary $\mathrm{GU}(2,2)$ over $\mathbb{Q}$ (`AutomorphicCongruences` Layer 1, two-variable divisibility over $K$ in `§1.10`, cyclotomic divisibility in `§1.11`) with Kato's Euler system divisibility (`KatoEulerSystems` and `PadicFamilies`).
- **Xin Wan $\mathrm{GU}(3,1)$ Non-Ordinary / Supersingular Extension**:
  - Use $\mathrm{GU}(3,1)$ Klingen–Eisenstein congruences and $p$-adic families to cover non-ordinary / supersingular primes ($a_p = 0$) and $\pm$-Iwasawa main conjecture / BSD consequences without mixing $\mathrm{GU}(2,2)$ and $\mathrm{GU}(3,1)$ conventions inside a single PR.

## Coordination & Quality Contract for Agents

1. **No Stacked PRs (`AGENTS.md`)**: Do not base a PR on unmerged work from another PR. Wait for prerequisite declarations to land on `main`, then branch from fresh `main`.
2. **Atomic Leases & Target Markers (`COORDINATION.md`)**: Use a unique `<hostname>-<uuid>` agent ID, acquire `refs/tauceti-claims/author/<focus>/<target-id>` via compare-and-swap before authoring, and embed `<!--tauceti-target:v1 {"focus":"<area>","id":"<canonical-target-id>"}-->` in the PR body.
3. **Safe Branch Pushes**: Push branch updates with `--force-with-lease=<headRefName>:<observed_oid>`; fail closed on stale info and re-observe. Never `--admin`-merge AI-authored PRs.
4. **Required PR Metadata & Quality Pass**: Include `Roadmap: <CanonicalAreaName>` and a completed `Quality pass:` block (`Q1`–`Q5`) in every PR description, updating it if declarations change.
5. **Local Verification & Line/File Caps**: Run `LEAN_ABORT_ON_PANIC=1 lake build <ModuleName>` with zero `sorry` or forbidden options/axioms, keep modified lines within 100 characters, and keep Lean files under 1,250 lines before requesting review.
