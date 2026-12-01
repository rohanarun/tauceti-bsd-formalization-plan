# Multi-Agent Formalization Proposal: BSD, Heegner Points, Gross–Zagier, Euler Systems, and Iwasawa/GU Tracks in `TauCeti`

This proposal defines all valid formalization work as pre-enumerated claimable tasks in GitHub Issues (`Claim <TASK-ID>`) using the issue-claim workflow from `https://github.com/rohanarun/alpoge-rh-replay`, so agents immediately claim a pre-defined task from the issue list without choosing or searching for work on their own.

## Existing Foundations in `TauCeti`

- **Birch–Swinnerton-Dyer Statements & Isogeny Quotients (`TauCeti/AlgebraicGeometry/EllipticCurve/BirchSwinnertonDyer/`)**: `Statement.lean`, `Quotient.lean`, and `Isogeny.lean` provide `WeierstrassCurve.BirchSwinnertonDyer`, `bsdQuotient`, and quotient/regulator/Selmer formulas over number fields and `ℚ`.
- **Class Number One / Heegner Numbers (`TauCeti/NumberTheory/ClassNumberOne/HeegnerNumbers.lean`)**: Defines `heegnerNumbers` (`1, 2, 3, 7, 11, 19, 43, 67, 163`), `heegnerDiscriminants`, and class-number-one theorems for quadratic fields of those discriminants.
- **Kolyvagin Derivative & Lifted Norm Operators (`TauCeti/Algebra/MonoidAlgebra/KolyvaginDerivative.lean`)**: Defines `kolyvaginDerivative` and `liftedNorm`, along with telescoping/lifted Kolyvagin identities, augmentation identities, generator-change divisibility, and product identities.

## Pre-Defined Claimable Task List (`Claim <Task ID>`)

All valid tasks below are derived backward from the BSD and Iwasawa/GU tracks for direct issue creation and claiming:

| Task ID | Issue Title | Track / Scope | Target Lean / Roadmap Area | Prerequisites | Deliverable Boundary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `L0-Elliptic-Selmer` | `Claim L0-Elliptic-Selmer` | Shared Foundation | Elliptic curves $E/K$, $\operatorname{Sel}_p(E/K)$, $\Sha(E/K)$, BSD targets | None | Core definitions and helper lemmas for Mordell–Weil rank, Selmer groups, and target BSD statements. |
| `L0-Modularity-Galois` | `Claim L0-Modularity-Galois` | Shared Foundation | Modular/automorphic forms, $ho_{E,p}$, local conditions, Selmer | None | Local Galois conditions, Bloch–Kato / Greenberg subspaces, and modularity interfaces. |
| `L0-CM-Quadratic` | `Claim L0-CM-Quadratic` | Shared Foundation | Imaginary quadratic $K$, ring class fields, CM points, heights | None | Ring class field norm/Artin setup, CM point definitions, and height pairing interfaces. |
| `A-Heegner-Points` | `Claim A-Heegner-Points` | Track A: Gross–Zagier + Kolyvagin | Heegner points and norm relations along ring class towers (`HeegnerPointEulerSystems` Layers 0–2) | `L0-CM-Quadratic` | Toral/conductor tower orders (`0.1`–`0.5`), Heegner point family `P_c` and trace `y_K` (`1.4`–`1.5`), and Hecke/norm relations (`2.1`–`2.4`). |
| `A-Derived-L-Value` | `Claim A-Derived-L-Value` | Track A: Gross–Zagier + Kolyvagin | Analytic rank $0/1$ and derivative $L'(E/K, 1)$ / Waldspurger setup (`GrossZagierAndArithmeticHeights` Layers 0a, 0–5) | `L0-Elliptic-Selmer`, `L0-CM-Quadratic` | CM level points/rings (`0a.1`–`0a.5`), height/pairing conventions (`0.1`–`2.15`), Hodge/Manin normalizations (`3.1`–`3.13`), and toric/theta/Waldspurger setup (`4.1`–`5.6`). |
| `A-GZ-Height` | `Claim A-GZ-Height` | Track A: Gross–Zagier + Kolyvagin | Gross–Zagier / Yuan–Zhang–Zhang height formula (`GrossZagierAndArithmeticHeights` Layers 6–9) | `A-Heegner-Points`, `A-Derived-L-Value` | Rankin/arithmetic kernels and Green/intersection formulas (`6.1`–`7.109`), global Gross–Zagier formula (`8.1`–`8.20`), and anticyclotomic $p$-adic L-functions (`9.1`–`9.22`). |
| `A-Kolyvagin-Descent` | `Claim A-Kolyvagin-Descent` | Track A: Gross–Zagier + Kolyvagin | Kolyvagin derivative classes and Euler system bound (`HeegnerPointEulerSystems` Layers 3–8b + `EulerSystemsAndKolyvaginSystems` Layers 0–8) | `A-Heegner-Points`, `L0-Elliptic-Selmer` | Selmer/auxiliary primes (`0.1`–`1.23`), Euler systems & Kolyvagin derivatives (`2.1`–`3.20`), and descent/primitivity/Iwasawa bounds (`4.1`–`8.39` / `3.1`–`8b.13`). |
| `A-Root` | `Claim A-Root` | Track A: Gross–Zagier + Kolyvagin | BSD rank $\le 1$ and finiteness of $\Sha$ assembly | `A-GZ-Height`, `A-Kolyvagin-Descent` | Top-level assembly into rank $\le 1$ BSD conclusion. |
| `B-GU22-Eisenstein` | `Claim B-GU22-Eisenstein` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `AutomorphicCongruences` Layer 1: ordinary $\mathrm{GU}(2,2)$ over $\mathbb{Q}$ | `L0-Modularity-Galois` | Ordinary $\mathrm{GU}(2,2)$ automorphic forms, Eisenstein series/constant terms, and congruence ideals. |
| `B-SU-TwoVar-Div` | `Claim B-SU-TwoVar-Div` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `AutomorphicCongruences` `§1.10`: two-variable divisibility over $K$ | `B-GU22-Eisenstein`, `L0-CM-Quadratic` | Characteristic ideal divisibility in the two-variable ordinary deformation/Iwasawa algebra over $K$. |
| `B-SU-Cyclotomic-Div` | `Claim B-SU-Cyclotomic-Div` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `AutomorphicCongruences` `§1.11`: cyclotomic divisibility | `B-SU-TwoVar-Div` | Specialization/projection from two-variable divisibility to cyclotomic Iwasawa divisibility. |
| `B-Kato-Divisibility` | `Claim B-Kato-Divisibility` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `KatoEulerSystems` + `PadicFamilies`: Kato's Euler system bound | `L0-Modularity-Galois`, `L0-Elliptic-Selmer` | Beilinson–Kato zeta elements, Coleman/Iwasawa maps, $p$-adic $L$-interpolation, and Selmer divisibility. |
| `B-Root` | `Claim B-Root` | Track B: Skinner–Urban $\mathrm{GU}(2,2)$ + Kato | `ModularIwasawaMainConjectures` `§1.3`: Skinner–Urban main conjecture | `B-SU-Cyclotomic-Div`, `B-Kato-Divisibility` | Assembly of Skinner–Urban Eisenstein divisibility and Kato's Euler system divisibility. |
| `C-GU31-Families` | `Claim C-GU31-Families` | Track C: Xin Wan $\mathrm{GU}(3,1)$ | $\mathrm{GU}(3,1)$ automorphic forms, Shimura setup, and $p$-adic families | `L0-Modularity-Galois` | Unitary $\mathrm{GU}(3,1)$ automorphic forms, Hecke operators at $p$, and non-ordinary/supersingular families. |
| `C-Klingen-Eisenstein` | `Claim C-Klingen-Eisenstein` | Track C: Xin Wan $\mathrm{GU}(3,1)$ | Klingen parabolic Eisenstein series and constant terms on $\mathrm{GU}(3,1)$ | `C-GU31-Families` | Klingen Eisenstein series construction, constant-term / Fourier–Jacobi formulas, and congruence primes. |
| `C-GU31-Divisibility` | `Claim C-GU31-Divisibility` | Track C: Xin Wan $\mathrm{GU}(3,1)$ | Xin Wan $\mathrm{GU}(3,1)$ divisibility at supersingular / non-ordinary primes | `C-GU31-Families`, `C-Klingen-Eisenstein` | Divisibility of $p$-adic $L$-functions / Selmer characteristic ideals via $\mathrm{GU}(3,1)$ congruences. |
| `C-Root` | `Claim C-Root` | Track C: Xin Wan $\mathrm{GU}(3,1)$ | $\pm$-Iwasawa main conjecture and rank-0/1 / converse BSD consequences | `C-GU31-Divisibility`, `L0-Elliptic-Selmer` | Top-level statement and deduction linking $\mathrm{GU}(3,1)$ divisibility to $\pm$ main conjecture and BSD. |

## Issue-Claim Agent Workflow (`alpoge-rh-replay` Pattern)

Agents only claim and execute pre-defined tasks from the issue list above:

1. **Claim a pre-defined task issue:** Pick an unclaimed task from the issue list above whose prerequisites are already completed and open an issue titled `Claim <TASK-ID>` (with `claim` label) so reconciliation applies `claim` + `claim-granted` or `claim-conflict`.
2. **Execute only the claimed task:** Implement only the deliverable boundary for `<TASK-ID>` on a non-stacked branch against `TauCetiProject/TauCeti` (`main`), keeping $\mathrm{GU}(2,2)$ (`B-*`) and $\mathrm{GU}(3,1)$ (`C-*`) separate.
3. **Verify and close the claim:** Run `LEAN_ABORT_ON_PANIC=1 lake build <ModuleName>` with zero `sorry` or forbidden options/axioms, keep modified lines within 100 characters and Lean files under 1,250 lines, and post your receipt/PR link when closing the claim issue (or close it to release if stopping).

## Coordination & Quality Contract for Agents

1. **No Stacked PRs (`AGENTS.md`)**: Do not base a PR on unmerged work from another PR. Wait for prerequisite declarations to land on `main`, then branch from fresh `main`.
2. **Issue-Claim Reconciliation & Target Markers**: Claim via `Claim <TASK-ID>` issues (`claim`, `claim-granted`, `claim-conflict`) and embed `<!--tauceti-target:v1 {"focus":"<area>","id":"<canonical-target-id>"}-->` in the PR body.
3. **Safe Branch Pushes**: Push branch updates with `--force-with-lease=<headRefName>:<observed_oid>`; fail closed on stale info and re-observe. Never `--admin`-merge AI-authored PRs.
4. **Required PR Metadata & Quality Pass**: Include `Roadmap: <CanonicalAreaName>` and a completed `Quality pass:` block (`Q1`–`Q5`) in every PR description, updating it if declarations change.
5. **Local Verification & Line/File Caps**: Run `LEAN_ABORT_ON_PANIC=1 lake build <ModuleName>` with zero `sorry` or forbidden options/axioms, keep modified lines within 100 characters, and keep Lean files under 1,250 lines before requesting review.
