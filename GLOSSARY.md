# Glossary

What Project Delphi means by its own words. Each entry is that meaning in a sentence or two, shortened from the file named under it. Edit this file directly on GitHub to refine definitions or add terms.

**Jump to:**
[assessor](#assessor) ·
[claim](#claim) ·
[evidence](#evidence) ·
[faithfulness](#faithfulness) ·
[formalization](#formalization) ·
[holdout](#holdout) ·
[kernel](#kernel) ·
[law](#law) ·
[lawset](#lawset) ·
[Lean 4](#lean-4) ·
[nanopublication](#nanopublication) ·
[pre-registration](#pre-registration) ·
[proof system](#proof-system) ·
[prover](#prover) ·
[queen](#queen) ·
[receipt](#receipt) ·
[registry](#registry) ·
[solver](#solver) ·
[solver architecture](#solver-architecture) ·
[sorry](#sorry) ·
[swarm](#swarm) ·
[testability](#testability) ·
[Test an organism](#test-an-organism) ·
[theorem](#theorem)

---

## assessor

A model that scores a claim, or scores whether a finished test measures the claim. The model that built the thing does not score it, and a score from one model is an opinion, not a promotion of the claim.

*Source: `README.md` (the pipeline table); short form "assessor != builder" in `dashboard/public/glossary.js`.*

## claim

One proposition taken from a book or a paper, kept with the exact quote and the place it was found. A test, a proof and a nanopublication attach to a claim. They do not replace it.

*Source: `dashboard/public/glossary.js`; `README.md` ("How it works").*

## evidence

A data-test verdict that has passed the faithfulness gate. In `docs/claims.json` that verdict is the field `evidence`. A test that has not passed the gate is a raw verdict, not yet evidence. A proof shows that a statement follows from its assumptions; it is not evidence that organisms satisfy those assumptions.

*Source: `README.md` (goal and counts table); `theorems.template.html`.*

## faithfulness

Whether a finished data test measures what the claim asserts: the quantities, the kind of data, and assumptions that fit how the data were collected. A verdict of `not-representative` means the number does not count, whatever the number said. The assessor is not the builder, and does not re-run the test.

*Source: `test-data/claim-tests/FAITHFULNESS.md`; `README.md` (pipeline test row).*

## formalization

Which reading of a claim the mathematics is about. The tag is one of: a single agreed formalization, several readings that are not equivalent, an identity that follows from the model's own bookkeeping, a contingent claim a dataset can touch, or not mathematical. A Lean file is written against one named reading.

*Source: `AGENTS.md` ("Theorem is a proof status"); `README.md` (pipeline formalize row).*

## holdout

Organisms set aside before building, and used once to see whether a law still holds off the organisms it was fitted to. The frozen exam is the class Aves. Builders work on the other organisms.

*Source: `holdout/README.md`; `dashboard/public/glossary.js`.*

## kernel

Lean's proof checker, the program that accepts or rejects a module. On the laws registry, `kernel-checked` lists statements that checker has accepted; some of those statements also say the kernel evaluated one recorded example. The Wright–Fisher binomial kernel, in a population-genetics law, is a probability model. The one-month blog uses `tracks/kernel/` for a separate program, which checks cause, bounds, controls and a holdout. `BEST_PRACTICES.md` sets `leanVerified` only when Lean's checker has accepted the module, with no `sorry` and no added axioms.

*Source: `lean/registry/laws/` (`scope.kernelChecked`); `docs/blog/one-month-in.md`; `BEST_PRACTICES.md` (`leanVerified`); `scripts/site/jobs.json`.*

## law

A versioned statement in the law registry, with a scope and a status, that a design can be judged against. It is this project's own statement. A pointer to a Rhea reaction, an enzyme class, a Reactome pathway or an INDRA statement is not itself a law. The law cites the pointer.

*Source: `lean/registry/README.md`; `scripts/site/jobs.json`.*

## lawset

A snapshot that pins every law's version, status and content hash, so an older verdict can be re-run. It is not a subject area. Aerodynamics is not a lawset.

*Source: `lean/registry/README.md`; `studio/engineering/solvers/BEST_PRACTICES.md` ("Name the body of work").*

## Lean 4

The proof assistant this project uses. A claim's mathematics is machine-checked when its module compiles with no `sorry` and only Lean's standard axioms. Compiling shows that the statement follows from those assumptions.

*Source: `dashboard/public/glossary.js`; `theorems.template.html`.*

## nanopublication

A small signed record of one assertion and of where it came from. It is not edited in place. A change is a new record that supersedes or retracts the old one. A record is published to the test registry first. Production is signed by the key owner.

*Source: `dashboard/public/glossary.js`; `README.md` (pipeline publish row).*

## pre-registration

The hypothesis, the pass and fail criteria, and the planned datasets, committed before any of that data is downloaded. A disappointing result is the result. It is not a reason to rewrite the criteria.

*Source: `dashboard/public/glossary.js`; `README.md` (pipeline test row).*

## proof system

Lean's checker, as this project uses the phrase: the kernel, and the axioms it takes as starting points. A proof counts here only when the kernel accepts the module with no `sorry` and no axioms beyond Lean's standard ones.

*Source: `BEST_PRACTICES.md` (`leanVerified`); `theorems.template.html`; `tracks.json`.*

## prover

A program that shows a stated law holds. A solver computes. The two meet only when a receipt names the law.

*Source: `studio/engineering/solvers/BEST_PRACTICES.md` (published as `docs/jobs/solver-architecture.html`).*

## queen

In the swarm, a queen owns one sub-domain and spawns workers. Each worker does one checkable piece of work. The chain is emperor, then kings, then queens, then workers. Queens decide what to explore; the emperor only sets the structure.

*Source: `AGENTS.md` ("The swarm model").*

## receipt

The one record a solver writes for one run. A law counts as tested only when the receipt names that law, by its id or by its Lean theorem. Assumed and outside are not tests.

*Source: `scripts/site/jobs.json`; `studio/engineering/solvers/BEST_PRACTICES.md`.*

## registry

Two lists share the word. The law registry (`lean/registry/` in [`fractastical/leanbio`](https://github.com/fractastical/leanbio)) holds the versioned laws. The nanopublication registries are the test registry, where a record is published first, and the production registry, which the key owner signs.

*Source: `lean/registry/README.md`; `dashboard/public/glossary.js`; `README.md`.*

## solver

A pinned program that reads a case and writes one receipt. A container that has exited is not, by itself, a passed check.

*Source: `studio/engineering/solvers/BEST_PRACTICES.md` ("One solver, one receipt").*

## solver architecture

How a computation is tied to a law. One solver writes one receipt, and five checks stay separate: controls, a mutant, refinement, a certificate, and an empirical anchor. See [`studio/engineering/solvers/BEST_PRACTICES.md`](studio/engineering/solvers/BEST_PRACTICES.md).

*Source: `scripts/site/jobs.json`; `studio/engineering/solvers/BEST_PRACTICES.md`.*

## sorry

Lean's mark that a proof step is missing. A file that still contains it has not proved that step, even if the rest of the file compiles. Every accepted theorem requires that none remain.

*Source: `dashboard/public/glossary.js`; `scripts/site/jobs.json`.*

## swarm

The grouping of agents used for this work. An emperor sets how many kings there are and which queens may talk. Kings manage domains. Queens own sub-domains and spawn workers. A file under `swarm/` that says its numbers are a simulation is not a measurement.

*Source: `AGENTS.md` ("The swarm model").*

## testability

The score on the claim graph for how far today's open data could settle a claim. Two assessors from different providers answer a fixed rubric, and the page shows that result from 0 to 1. It is an opinion about whether a test is possible. The dashboard glossary calls the same rubric `dataset-resolvability`, and the claim graph calls the score `testability`.

*Source: `scripts/site/templates/claim-graph.template.html`; `dashboard/public/glossary.js`; `README.md`.*

## Test an organism

A form (archived from the v1 site) that checked a species name against the inventory of taxa the source books mention and opened a GitHub issue. It did not add a taxon and did not run a test.

*Source: `archive/site-v1/test-organism.html`.*

## theorem

A claim whose mathematics has been proved. Either the module was machine-checked in Lean 4, or the literature record says the result is proved. A formula, a high assessor score, or the author's own use of the word is not enough. The proof shows that the statement follows from its assumptions. It does not show that living systems satisfy them.

*Source: `README.md` (goal); `AGENTS.md` ("Theorem is a proof status").*
