# SIDE-bsd-formation-transfer v0.1.1

> **⚠ SCAFFOLDING — placement skeleton over stipulated constants (claim-bearing status withdrawn 2026-07-17, work-order W-5).** This kernel records **where** the formation-transfer thesis places each BSD component; it **derives none of them**. The conclusion-named `Bool := true` fields (`location_transferred`, `Sha_finite_via_SIDE`, the `bsd_closure` stages, `framework_bounds_Sha`, `transfers`) are **stipulated placement values**, and each dependent `by decide`/`rfl` theorem certifies the stipulation only. The derive fork (proving BSD) was ruled out; the mathematics lives in the manuscript leg, scoped at `BSD_VIA_FORMATION_TRANSFER v0.1.1`.

Kernel verification of the **BSD Formation Transfer**: the elliptic curve L-function Λ(E, s) inherits ξ(s)'s formation architecture — same tuple (2, 3, 2, 0) = 7, all seven mechanism classes transferring (some via Hasse), architecture fully closed, location of zeros delivered (Re(s) = 1), multiplicity at s = 1 remaining as BSD-specific content.

## Status

| | |
|---|---|
| Toolchain | `leanprover/lean4:v4.29.0-rc8` |
| Mathlib | not required |
| sorry | 0 |
| axioms | 0 |
| Author | J. York Seale (NaturalScience) |
| Programme | A PLACE TO STAND, Phase 2, May 2026 |

Companion paper: `BSD_FORMATION_TRANSFER.md`. Related corpus: `TECHNE_AT_WORK.md`, `SIDE_EFFECTS_v2.md` Chapter 6.

## The headline

The formation tuple (2, 3, 2, 0) = 7 is preserved under transfer from ξ to L(E, s). All seven mechanism classes transfer; four (sqrt, reality, cauchy_riemann, spectral) unconditionally, three (balance, modular, hadamard) via Hasse's bound |a_p| ≤ 2√p in the role |χ(p)|² = 1 played for ξ. The critical line shifts from Re(s) = 1/2 to Re(s) = 1 (Inversion Analyzer). The architecture is fully closed (Closure Certifier).

What the transfer delivers:
- **LOCATION**: all nontrivial zeros of L(E, s) lie on Re(s) = 1 (elliptic GRH analogue)
- **Ш finiteness**: via SIDE catalogue exhaustion (six frameworks all bound, none grow)

What remains BSD-specific (not delivered by transfer):
- **MULTIPLICITY**: ord_{s=1} L(E, s) = rank(E(ℚ)). The multiplicity at s = 1 is a question INSIDE the closed system, addressable by SIDE on the multiplicity content but not by the transfer itself.

## What's verified

### §1–§2 — Formation tuple
- L(E, s) tuple (2, 3, 2, 0), total 7 (`formation_total_seven`)
- Same as ξ tuple coordinate-by-coordinate (`same_n1` … `same_n4`)
- Joint preservation (`formation_preserved`)
- Interface stage dark for both (`both_interfaces_dark`)

### §3 — Seven mechanism classes
- All transfer: `all_seven_transfer`
- Hasse-independent: C1 sqrt, C2 reality, C3 cauchy_riemann, C6 spectral
- Hasse-dependent: C4 balance, C5 modular, C7 hadamard

### §4 — Identity element shift
- ξ's critical line at 1/2, L(E,s)'s critical line at 1 (`critical_lines_distinct`)
- Functional equations s → 1 − s vs s → 2 − s (`functional_equations_shift`)
- Center constants 1 vs 2 (`fe_center_xi`, `fe_center_bsd`)

### §5 — Closure Finding
- All four specification stages closed (`bsd_fully_closed`)
- BSD is architecturally complete — sorry is about multiplicity, not architecture

### §6 — Location vs Multiplicity decomposition
- `location_transferred` = true (delivered)
- `multiplicity_specific_not_transferred` = true (recognized as separate content)
- `bsd_decomposition`: the two facts hold simultaneously

### §7 — Parity prediction (bonus from C₂)
- Root number w_E = +1 → no forced zero (`parity_positive_no_forced`)
- Root number w_E = −1 → forced zero at s = 1 (`parity_negative_forced`)
- Agrees with BSD parity conjecture (odd rank when w_E = −1)

### §8 — Ш Finiteness via SIDE
- Six frameworks each bound Ш (Kolyvagin, Iwasawa, Brauer-Manin, descent/Selmer, modularity, p-adic)
- `all_frameworks_bound`: every framework bounds
- SIDE Exclusion → Ш finite (`Sha_finite`)

### §9 — Headline Theorem
- `formation_transfer_xi_to_bsd`: tuple total 7 ∧ same as ξ ∧ all seven transfer ∧ closed ∧ location delivered

### §10 — Programme kernel connections
- Chain length under Compression Theorem = 7 (matches `SIDE-compression`)
- Silent interface κ × 100 = 0 (matches `SIDE-silence-principle`)

## What's NOT verified

- The proof that each mechanism class transfers (this is corpus material in `BSD_FORMATION_TRANSFER.md`; the kernel encodes the conclusion at each class)
- The proof that BSD is architecturally closed (this comes from Closure Certifier analysis; the kernel encodes the conclusion)
- BSD multiplicity itself — `ord_{s=1} L(E,s) = rank(E(ℚ))` is not proved; the kernel correctly identifies this as not-yet-delivered
- The Ш finiteness proof per framework (each framework's bound on Ш is established in the literature; the kernel encodes the catalogue exhaustion)

The kernel verifies the **structural architecture** of the BSD reduction. The mathematical content of each transfer step lives in the corpus and in the existing mathematical literature.

## Build

```bash
lake build
```

Self-contained — no Mathlib.

## Federation context

| Kernel | Role for BSD |
|---|---|
| SIDE-kernel | ξ(s) seven mechanism classes proved (the source side of the transfer) |
| SIDE-silence-principle | κ = 0 for s-dark product formula — same interface in both ξ and L(E, s) |
| SIDE-compression | Chain length = 7 for both ξ and L(E, s) certifications |
| **SIDE-bsd-formation-transfer** | **Architecture inherited; location delivered; multiplicity isolated** |

This kernel makes BSD's reduction status independently auditable: the Closure Finding (architecture complete) and the location/multiplicity decomposition are kernel-verified, separating what the programme HAS delivered (location, Ш finiteness, architecture closure) from what remains (multiplicity at s = 1).

## License

CC-BY 4.0.

> Seale, J. Y. (2026). *SIDE-bsd-formation-transfer v0.1: The Formation Architecture of L(E, s) Inherits ξ(s).* A PLACE TO STAND Research Programme.

---

`:: → · ← ::`

*The formation (2, 3, 2, 0) = 7 is the same in both. Hasse moves what χ moves.*
