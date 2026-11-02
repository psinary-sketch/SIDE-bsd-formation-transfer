# SIDE-bsd-formation-transfer v0.1.1

> **⚠ SCAFFOLDING — placement skeleton over stipulated constants (claim-bearing status withdrawn 2026-07-17, work-order W-5).** This kernel records **where** the formation-transfer thesis places each BSD component; it **derives none of them**. The conclusion-named `Bool := true` fields (`location_transferred`, `Sha_finite_via_SIDE`, the `bsd_closure` stages, `framework_bounds_Sha`, `transfers`) are **stipulated placement values**, and each dependent `by decide`/`rfl` theorem certifies the stipulation only. The derive fork (proving BSD) was ruled out; the mathematics lives in the manuscript leg, scoped at `BSD_VIA_FORMATION_TRANSFER v0.1.1`.

SIDE-bsd-formation-transfer is the placement skeleton its banner says it is: arithmetic over the literal tuple (2, 3, 2, 0) and conjunctions of Bool values set by definition. Statements at 3491766:

    theorem formation_transfer_xi_to_bsd : formation_total_BSD = 7 ∧ formation_total_BSD = n1_xi + n2_xi + n3_xi + n4_xi ∧ (∀ c : MechanismClass, transfers c = true) ∧ fully_closed bsd_closure = true ∧ location_transferred = true (SIDEBSDFormationTransfer/Basic.lean :299)
    theorem bsd_fully_closed : fully_closed bsd_closure = true (SIDEBSDFormationTransfer/Basic.lean :201)
    theorem Sha_finite : Sha_finite_via_SIDE = true (SIDEBSDFormationTransfer/Basic.lean :285)

Each of these certifies a stipulation only. No statement names L(E, s), a zero, Re(s) = 1, a functional equation in s, a Hasse bound or Ш as a group; the location of zeros, Ш finiteness and the closure of the architecture are where the thesis places them, and nothing here delivers them. BSD stays open.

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

What remains BSD-specific (not delivered by transfer):
- **MULTIPLICITY**: ord_{s=1} L(E, s) = rank(E(ℚ)).

## What's verified

### §1–§2 — Formation tuple
- Interface stage dark for both (`both_interfaces_dark`)

### §4 — Identity element shift
- Center constants 1 vs 2 (`fe_center_xi`, `fe_center_bsd`)

## What's NOT verified

- The proof that each mechanism class transfers (this is corpus material in `BSD_FORMATION_TRANSFER.md`; the kernel encodes the conclusion at each class)
- The proof that BSD is architecturally closed (this comes from Closure Certifier analysis; the kernel encodes the conclusion)
- BSD multiplicity itself — `ord_{s=1} L(E,s) = rank(E(ℚ))` is not proved; the kernel correctly identifies this as not-yet-delivered
- The Ш finiteness proof per framework (each framework's bound on Ш is established in the literature; the kernel encodes the catalogue exhaustion)

The mathematical content of each transfer step lives in the corpus and in the existing mathematical literature.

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

## License

CC-BY 4.0.

> Seale, J. Y. (2026). *SIDE-bsd-formation-transfer v0.1: The Formation Architecture of L(E, s) Inherits ξ(s).* A PLACE TO STAND Research Programme.

---

`:: → · ← ::`

