# Best practices for solvers and biocompiler suites

How a solver, proof checker, or biocompiler VM is added, what it is allowed to
claim, how it is checksummed and emitted as a versioned nanopub, and how designs
pass from Lean laws through verified STLs to outside-end fabrication hardware.

The registry that enforces this is `catalog.json`, `bodies.json`,
`fab_targets.json`, and the single-command pipeline
`PYTHONPATH=studio python3 -m engineering.solvers.run_pipeline`. This file is
the practice. The [README](README.md) is how to regenerate every receipt and
draft.

A solver computes. A prover shows that a stated law holds. A fabrication gate
checks that the geometry is watertight and fits a real machine. They meet only
when a checksummed receipt names the law and the artifact.

## The short version

1. **Multiple named, checksummed VMs and software suites.** Do not treat the
   biocompiler as one black box. Every VM or software suite — Lean 4 proof
   kernel, exact-fraction solver referee, SPEC-014 biodesign compiler,
   PhysiCell bioelectric replay checker, Z3 constraint solver, STL manifold
   gate, fluid/aero/structural solvers, and red-team fixtures — has a stable
   name, declared runtime, and a live `suite_sha256` computed over its pinned
   source and receipt files.
2. **One suite, one receipt.** A suite is a pinned program that reads a case
   and writes one receipt. A container that exited is not a passed control.
3. **Name the body of work and pin the lawset.** A body is the law ids that
   share one premise, pinned to `lean/registry/lawsets/current.json` (currently
   lawset `1.8.1`). A lawset version is a snapshot of every law, not a subject
   such as aerodynamics.
4. **A suite tests a law only when the receipt names it.** `checked` counts
   only if the receipt text contains the law id or its Lean theorem. `assumed`
   and `outside` are not tests.
5. **Keep the five dimensions apart.** Controls, mutant, refinement,
   certificate, and empirical anchor. Do not average them into a confidence
   score.
6. **A force or motion result requires controls, mutant, and refinement all
   pass.** Only a motion solver may move a body.
7. **Freeze the gates before the run.** A fail stays a fail. Do not edit a
   band after seeing the number.
8. **Version every nanopub and keep unsigned drafts distinct from signed
   records.** Every suite receipt emits a `solver-nanopub/2` TriG draft carry­ing
   `solv:suiteName`, `solv:suiteSha256`, `solv:nanopubSchemaVersion`, and the
   draft's own SHA-256. Drafts stay `unsigned-draft` until the ORCID key owner
   signs them. Downstream production nanopubs (trusty URIs already signed on the
   registry) are linked explicitly, never conflated with an unsigned solver
   draft.
9. **Geometry is a verified door into real hardware.** STLs are checked for
   closed oriented 2-manifoldness, Euler characteristic, positive signed volume,
   canonical geometry SHA-256, and target printer envelope fit — plus deliberate
   mutants (flipped winding, boundary hole, oversized envelope) that must be
   rejected — before entering any fab lab, bioprinter, or wet-lab target.
10. **Label outside-end hardware honestly.** Formlabs SLA resin casts, desktop
    FFF hygromorphs, hydrogel bioprinters, living-machine wet labs, and Fab Lab
    digital fabrication are tracked in `fab_targets.json` with separate status
    and explicit `not_established` boundaries. A static resin cast of a xenobot
    is never called a living xenobot.
11. **Prove upstream-simulator equivalence by source checksum OR Lean 4
    formalization.** Any suite that runs, wraps, or claims parity with an
    external simulator (such as PhysiCell or BETSE) must satisfy either
    `source-checksum` (checksummed upstream source/lockfile followed verbatim,
    with any local patch diff hashed separately) or `lean-formalized` (Lean 4
    formalization of the simulator's governing equations plus a frozen
    differential parity receipt against the upstream reference), or `both`.
    Otherwise it must be labelled `homebrew` and cannot claim upstream parity.

## 1. Multi-VM and multi-suite biocompiler architecture

No single software stack proves biology end-to-end. The architecture splits
verification into independent, named suites across four sides (`side` field in
`catalog.json`):

| Side | Role in the pipeline | Example named suites |
|---|---|---|
| `biocompiler` | Proves laws, checks formal constraints, verifies multi-scale biological replays, and compiles pinned design specs with refusal logic. | `leanbio-kernel` (Lean 4.24.0 / Mathlib), `solver-benchmark-lean` (Node + Lean 4 `SolverCert`), `biodesign-compiler` (SPEC-014 Python), `spheroid-bioelectric-replay` (PhysiCell + Node), `constraint-z3` (Z3 + Lean 4) |
| `fabrication-gate` | Deterministic geometry & build-envelope gate for real STL outputs before any physical machine sees them. | `stl-fabrication-gate` (Python stdlib binary/ASCII STL manifold & mutant gate) |
| `physics-solver` | Continuum fluid, aerodynamics, flight kinematics, material limit, and structural limit solvers. | `vortex-lattice`, `windtunnel-d2q9`, `waterlily`, `glide-pointmass`, `hat-frame`, `hat-limit-wind`, `material-limit`, `motion-rigid-body`, `ground-contact` |
| `red-team` | Deliberately broken receipt fixtures proving the registry refuses false `PASS` labels and uncited laws. | `red-team-bad` |

Every suite entry declares a `suite` block (`name`, `kind`, `runtime`,
`provenance`, `pinned_files`). On every run, `build.py` hashes every pinned file
on disk and computes a canonical `suite_sha256` over `(path, sha256)` pairs plus
provenance metadata. If any code file or receipt changes, `suite_sha256` changes
immediately; if any pinned file is absent from the checkout,
`all_pinned_present` becomes `false` and the gap is visible in both
`reliability.json` and the public status table.

### Explicit provenance: homebrew vs. upstream-pinned vs. vendored

Every suite — especially every `physics-solver` — must state plainly whether
Delphi wrote the solver in-repo or pinned/vendored an upstream package:

| `provenance.origin` | Meaning | Current examples in `catalog.json` |
|---|---|---|
| `homebrew` | Solver math and code written in-repo by Delphi and checksummed via `suite_sha256`. Any external tensor/array runtime (NumPy, SciPy, PyTorch) is listed explicitly as not vendored. | `biodesign-compiler`, `stl-fabrication-gate`, `windtunnel-d2q9` (~110-line D2Q9 LBM on PyTorch), `vortex-lattice` (Katz–Plotkin VLM on NumPy), `glide-pointmass`, `material-limit`, `hat-frame`, `hat-limit-wind`, `red-team-bad` |
| `upstream-pinned` | Core solver or kernel is an external upstream project pinned to an exact commit, version, or UUID in repo lockfiles (`lean-toolchain`/`lake-manifest.json`, Julia `Project.toml`/`pins.tsv`), with `vendored: false` unless its source tree is actually checked in. | `leanbio-kernel` (Lean 4 `v4.35.0` + Mathlib `56a00585`), `waterlily` (`WaterLily.jl` `1.10.0`, UUID `ed894a53-35f9-47f1-b17f-85db9237eebd`) |
| `hybrid-homebrew-upstream` | Homebrew wrapper, search, or replay checker written in-repo paired with an external solver/simulator (which is noted as pinned or unvendored). | `solver-benchmark-lean` (homebrew JS + pinned Lean 4), `spheroid-bioelectric-replay` (homebrew JS + unvendored PhysiCell), `constraint-z3` (homebrew Python + unvendored Z3 + Lean 4) |
| `unbuilt` | Declared slot with no implementation yet. | `motion-rigid-body`, `ground-contact` |

Do not let a reader assume a `physics-solver` is a vendored commercial or
upstream CFD/FEA package when it is actually a homebrew Python script. Both
`solv:origin` and `solv:vendored` are written into every `solver-nanopub/2`
receipt draft.

### Upstream-simulator equivalence: source checksum OR Lean 4 formalization

Declaring `origin` tells a reader *where* the code came from; declaring
`suite.equivalence` tells a reader *why we are allowed to claim our run matches
that simulator's equations*. Every suite in `catalog.json` must carry an
`equivalence` block (`route`, `status`, `basis`) which `build.py` validates,
hashes into `suite_sha256`, and writes as `solv:equivalenceRoute` /
`solv:equivalenceStatus` in every `solver-nanopub/2` draft:

| `equivalence.route` | Requirement to claim `status: "verified"` |
|---|---|
| `source-checksum` | Pin the exact upstream repository, tag/commit SHA or wheel lockfile, and compute SHA-256 checksums over the pinned upstream source/lockfile plus every local patch or add-on kept strictly separate from upstream core. Follow the checksummed source verbatim; record `(upstream_commit, source_sha256, patch_sha256, config_sha256)` on every run receipt. |
| `lean-formalized` | Formalize the governing discrete/continuous equations in Lean 4 (0 `sorry`, standard axioms only) so the mathematical equivalence between upstream and our implementation is kernel-checked, **and** attach a frozen differential parity receipt (`max_abs_err <= tol`) against the checksummed upstream reference binary. |
| `both` | Both `source-checksum` and `lean-formalized` are maintained together — the gold standard for biological tissue simulators. |
| `homebrew-only` | In-repo Delphi solver claiming no equivalence to an external simulator (`status: "not-applicable"`). Must never be named after an upstream engine (e.g. "BETSE" or "PhysiCell"). |
| `unbuilt` | Placeholder slot with no code yet (`status: "unverified"`). |

`build.py` refuses any catalog entry without a valid `equivalence` block, and
refuses `status: "verified"` whenever any pinned file is missing from the
checkout. Partial coverage is recorded honestly as `status: "partial"` with the
exact gap named in `basis`:

| External bio-simulator | Suite id | Current route & status | What is verified today | Remaining gap to `verified` |
|---|---|---|---|---|
| **PhysiCell** (`1.14.2` + `PhysiVolt @ 5c49f817`) | `spheroid-bioelectric-replay` | `both` · **`partial`** | Replay SHA-256 checker (`check-replay.mjs`); Lean 4 `PassiveRCNetwork.lean` (`d0773194`) & `BioelectricMemory.lean` (`37b99b5b`); C++ `PhysiVolt` vs SciPy parity (`5.2e-4 mV` across 347,036 cell-frames). | Upstream PhysiCell 1.14.2 C++ core is unvendored (not checksummed file-by-file in this repo); live CBHG/motility rules are outside current Lean 4 formalization. |
| **BETSE** (`1.5.0` / `1.5.1`) | `betse-membrane-compare` | `both` · **`partial`** | Pinned lockfile (`requirements-betse.txt`, `betse==1.5.0`); Lean 4 `RestingPotential.lean` (6 theorems, standard axioms, GHK resting window & outward pump ceiling matching BETSE 1.5.0 to `0.03 mV`). | Upstream BETSE source tree is unvendored; `RestingPotential.lean` is not yet promoted to `lean/Delphi/` & `lean/registry/`, and tissue-level electrodiffusion/gap-junction equations are not yet formalized in Lean 4. |

## 2. Register the suite before quoting it

Add a row to `catalog.json`: an id, a `side`, a `suite` identity block, a role
(`proof-kernel`, `biocompiler`, `bioelectric-replay`, `fabrication-gate`,
`constraint`, `force`, `kinematic`, `motion`, `contact`, `limit`), the code
path, the envelope, and a pointer to each receipt field the five dimensions
read. A solver with no receipt is `missing` on every dimension. That is a
finding, and it is how `motion-rigid-body`, `ground-contact`, and an
unreproduced `material-limit` checkout are recorded.

Quote a result from the report, not from a notebook. The report records both the
`suite_sha256` and the receipt SHA-256. When a receipt changes, rebuild.

## 3. Group laws into bodies, and pin the lawset

Put each coherent group in `bodies.json`: an id, one premise in a sentence, and
the law ids that share that premise. `bodies.json` pins `lawset_version` against
`lean/registry/lawsets/current.json` (currently `1.8.1`). Superseded law
versions are resolved explicitly via `lean/registry/law-versions/` when needed;
candidate laws not yet accepted into the lawset are marked `in_lawset: false`
rather than silently treated as accepted.

Bodies cover both physics and biological mechanisms:

- `steady-glide`, `flight-at-altitude`, `isometric-scaling`, `named-not-formalised`
- `bioelectric-network` (`passive-rc-network`, `bioelectric-bistable-memory`)
- `hygromorph-mechanics` (`bilayer-curvature`, `bilayer-curvature-wide-strip`)
- `biodesign-multi-scale`, `mesh-fabrication-door`, `continuum-flow`,
  `quasi-static-perforation`, `linear-frame-statics` (empty law lists where the
  lawset does not yet state continuum, whole-organism bridge, or mesh theorems;
  runs test frozen protocols and controls).

## 4. Say how the suite stands to each law

On every row, each law in the cited subset has one relation:

| Relation | Use it when |
|---|---|
| `checked` | This receipt is a test or proof of that law. Counted only when the receipt text contains the law id or its Lean theorem name. |
| `assumed` | The suite uses the law as given and does not re-establish it. |
| `outside` | A reader might think the suite tested this law, but the run does not. Say why in `detail`. |

A Lean name in a receipt that is not a law id in the pinned lawset is reported
under `proof_names_not_in_lawset`. Register the law or leave the run clearly
labelled as proving a theorem outside the lawset.

## 5. Read the five dimensions as they are

| Dimension | Pass means |
|---|---|
| `controls` | The frozen analytic, formal, or suite check in the receipt passed. |
| `mutant` | Deliberately broken variants (flipped winding, sign error, perturbed time constant, broken proof) were rejected. |
| `refinement` | The declared grid, mesh, or time pair stayed inside its bound. |
| `certificate` | An independent checker (such as the Lean 4 kernel) accepted a proof object (`independent` or `partial`). |
| `empirical` | A measurement, or a reference band frozen beforehand, was met. |

`partial` is a real status. On `biodesign-compiler`, `controls` is `partial`
because the pipeline executes cleanly and refuses missing biological bridges
while honestly retaining an unconverged VLM case (`v3b`). On `constraint-z3`,
`certificate` is `partial` because Lean checks one recorded conflict pattern
while general UNSAT cores remain Z3 checking Z3.

`missing` means the receipt has no such check. `no-claim` means the receipt
explicitly states no calibrated empirical claim. `not-applicable` means that
dimension does not apply to this kind of solver (such as a spatial grid check on
an exact Lean proof or a deterministic STL manifold test).

## 6. What the result may be used for

`may_supply_force` is true only for a force solver whose `controls`, `mutant`,
and `refinement` are all `pass`, and only inside the envelope on the row
(currently `vortex-lattice` for steady thin-wing lift, with no fish polar).

`may_move_body` is true only for a motion solver on the same three passes. A
force — including an eligible one — does not move a body. Feeding a failed
control into a motion integrator is refused.

A biocompiler proof kernel (`leanbio-kernel`, `solver-benchmark-lean`) proves
mathematical consequences of stated assumptions; it does not prove that a real
organism or printed part satisfies those assumptions. That requires an empirical
test (`test-data/claim-tests/`) or physical fabrication + bench measurement.

## 7. Freeze the case, then run

The case file holds the bounds, end time, reference geometry, and pass/fail
criteria. Write it before the output exists. Mutants are part of the freeze: a
control that cannot fail is not a control.

Run the full biocompiler + STL + solver-reliability pipeline in one command:

```bash
PYTHONPATH=studio python3 -m engineering.solvers.run_pipeline
```

This executes `stl_gate.py`, `suite_receipts.py`, and `build.py` in sequence,
updating `studio/artifacts/solvers/stl-pipeline-receipt.json`, all suite
receipts, `studio/artifacts/solvers/reliability.json`, and every unsigned
nanopub draft under `studio/engineering/solvers/nanopubs/unsigned/`.

## 8. Geometry and STLs are a verified door, not a solver

`stl_gate.py` is the fabrication door between design/biocompiler outputs and
outside-end hardware. Every STL file is parsed directly from disk (binary or
ASCII) and must pass all of:

1. **Closed oriented 2-manifold:** every undirected edge has exactly 2 incident
   triangles with opposite directed half-edges (zero boundary holes, zero
   non-manifold edges, zero inverted local orientations).
2. **Euler characteristic and positive signed volume:** computed directly from
   vertex/edge/face topology and tetrahedral signed volume sum.
3. **Canonical geometry SHA-256 and file SHA-256:** both the raw bytes and an
   order-independent canonical mesh hash are recorded on the receipt.
4. **Target machine build-envelope fit:** bounding box checked against the
   declared printer volume (Formlabs Form 4, Prusa MK4, Bambu X1/P1).
5. **Mutant rejection (3/3):** every run synthesizes a flipped-winding mutant,
   a deleted-triangle hole mutant, and a 10x oversized-envelope mutant, and
   fails the gate unless all three are rejected.

The same discipline applies to CAD imports (`.skp` opened in its own container
and exported as closed solids in metres; open surfaces refused with component
names).

## 9. Nanopub versioning, drafts, and signed downstream records

`build.py` emits one `solver-nanopub/2` TriG draft for every suite that has a
receipt, plus one draft per mathematical subset, into
`studio/engineering/solvers/nanopubs/unsigned/` with an `index.json` recording
the SHA-256 of every `.trig` file.

Each receipt draft records:

- `solv:suiteName`, `solv:suiteKind`, `solv:side`, `solv:suiteRuntime`
- `solv:suiteSha256` (live hash over pinned suite code + receipt)
- `solv:nanopubSchemaVersion` (`"solver-nanopub/2"`)
- `solv:mathematicalSubset` and one relation per law in that subset
- `solv:signedDownstreamNanopub` (where downstream design/fabrication artifacts
  already carry signed production trusty URIs, e.g. the 5 production nanopubs
  for `09-graded-beam` and 7 for `11-humidity-valve`).

Unsigned drafts have no trusty URI and are never sent to a registry by the build
script. Signing for the test registry, and any irreversible production
signature, waits for explicit approval by the ORCID key owner.

## 10. Outside-end production targets (fab labs, bioprinters, and living machines)

The outside end of the pipeline is documented in `fab_targets.json`. Each
hardware or wet-lab class carries a machine specification, expected input
package, build envelope, verified repo pipeline, readiness status, and explicit
`not_established` boundaries:

- **Formlabs SLA resin printers (`formlabs-sla`)** — `printed-and-verified`:
  12-body xenobot resin cast plate already printed on Form Studio 1 at the MIT
  hackathon (`Alpha Fast V1`); hygromorph bilayer PoC STLs fit Form 4. Note:
  Formlabs prints one resin per job (no native multi-material in a single SLA
  print).
- **Desktop FFF printers + paper/polymer laminates (`desktop-fff`)** —
  `stl-verified-ready`: Prusa MK4 (graded gyroid beam, 7 STLs, 5 signed
  production nanopubs) and Bambu X1/P1 (humidity-driven passive hygromorph
  valve, 2 STLs, 7 signed production nanopubs).
- **Multi-material hydrogel bioprinters (`hydrogel-bioprinters`)** —
  `interface-defined-unbuilt`: extrusion (Allevi / CELLINK BIO X) and 405 nm
  photopolymerization (PEGDMA-600 hydrogel on Formlabs SLA per Burke 2020)
  pathways specified; no live cell-laden print run in this repo yet.
- **Living-machine & bioelectric wet labs (`living-machine-wetlabs`)** —
  `simulated-external-wetlab`: PhysiCell 3D spheroid bioelectric replays checked
  against Lean 4 `passive-rc-network` & `bioelectric-bistable-memory`; 12
  xenobot voxel morphologies simulated in silico and cast as static resin.
  Living *Xenopus* microsurgery and real-time tissue Vmem experiments remain
  external wet-lab protocols, not repo-executed results.
- **Fab Lab digital fabrication (`fablab-digital-fab`)** —
  `geometry-and-bom-generated`: CNC/bending/laser-cut 150 ft phyllotaxis
  pavilion structural package checked by `hat-frame` and `hat-limit-wind`;
  licensed PE stamp and full-scale construction remain external.

## 11. Keep one deliberately bad solver

`red-team-bad` is a fixture in `redteam/bad-receipt.json`. Its label says
`PASS`, it carries a confidence number, and it claims to have checked
`flight-climb-glide-law`. The registry reads the actual checks: a `PASS` label
with a false check is `fail`, and a `checked` relation counts only when the
receipt names the law id or Lean theorem. The fixture supplies no force.
