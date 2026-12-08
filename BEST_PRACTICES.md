# Best practices

How Project Delphi verifies computational models, formalizes candidate laws of biology, and
publishes immutable nanopublication records. The nanopublication rules are adapted from the
[Project Delphi Ontology](https://github.com/fractastical/project-delphi-ontology), mainly
its [publishing best practice](https://github.com/fractastical/project-delphi-ontology/blob/main/PUBLISHING.md)
and [ontology reference](https://github.com/fractastical/project-delphi-ontology/blob/main/ONTOLOGY.md).
Where the ontology rules here and upstream disagree, upstream wins — fix this file.

## Core verification rule: two valid paths for solvers & external simulators

Whenever Delphi runs, wraps, or claims equivalence to an external scientific simulator (such
as **PhysiCell** or **BETSE**) or compiles a physical/biological model, it must satisfy at
least one of two explicit verification paths — recorded in `studio/engineering/solvers/catalog.json`,
hashed into `suite_sha256`, and emitted into its versioned `solver-nanopub/2` draft (see
[§16. Solvers and biocompiler suites](#16-solvers-and-biocompiler-suites)):

| Path | `equivalence.route` | What it requires to claim `status: "verified"` |
|---|---|---|
| **Path 1 — Source checksum** | `source-checksum` | Pin the exact upstream repository, commit/tag or lockfile; SHA-256 hash the upstream source plus every local patch/add-on kept strictly separate from upstream core; execute the checksummed source verbatim and log `(upstream_commit, source_sha256, patch_sha256, config_sha256)` on every receipt. |
| **Path 2 — Lean 4 formalization** | `lean-formalized` | Formalize the governing discrete/continuous equations in Lean 4 (`0 sorry`, standard axioms only) so mathematical equivalence is kernel-checked, **and** attach a frozen differential parity receipt (`max_abs_err <= tol`) against the checksummed upstream reference binary. |
| **Both (gold standard)** | `both` | Maintain both `source-checksum` and `lean-formalized` together (current target for **PhysiCell** `spheroid-bioelectric-replay` and **BETSE** `betse-membrane-compare`, both tracked honestly as `partial` until remaining gaps close). |
| **Neither** | `homebrew-only` | Must be labelled `homebrew` (`status: "not-applicable"` or `"unverified"`), never named after an upstream simulator. |

Published nanopubs are immutable. A mistake that reaches production costs a supersede or
retract round, and the mistaken version stays on the network forever. A deadline is never a
reason to skip these checks: verify locally, publish to the test registry first, and promote
to production only after review.

## The short version

1. **Build through the 12-step loop** wherever the work allows it.
2. **Inspect for dummy data** before anything is signed.
3. **Publish every batch to the test registry first**, and commit and push the signed files
   and manifest in the same step. Never go straight to production.
4. **Promote to production only after review**, never during the hack by default.
5. **Source every assertion** with a dataset identifier or the paper it was extracted from.
6. **Give every dataset its own nanopub**, and have claims point at its IRI.
7. **Never overwrite: supersede or retract**, signed with the same key.
8. **Record every publication** in a manifest, and never commit keys.
9. **Use the ontology as defined**: reuse standard terms, keep claims, scores, and
   probabilities distinct.
10. **Query without assuming inference**: enumerate every spelling of a term.
11. **While attempting an approach, publish each PKG nanopub before the next step**:
    the choice, then each step rating, then that step's outcome. Production is the
    timestamp. The step waits until that URI is in the manifest and the commit is pushed.
12. **Log which agent did which task.** One append-only line per task: time, agent name,
    model if known, the task in one sentence, and where the result is. A failed task stays.
13. **Causal links use the Relation Ontology, and molecular chains are linked to, not
    copied.** An RO IRI for every causal edge; an INDRA statement hash, GO-CAM model or
    SIGNOR record for the mechanism, fetched live and dated.
14. **A record is not done until its nanopub is on the test registry.** Claims, assessments,
    data tests, proofs, scouting findings: each has a builder and a publish command, and the
    unit of work ends with `npm run status` showing no `!` in its row. A result that exists
    only as a `result.json` has not been recorded.
15. **Every PDF or image export carries the brand**: mark, footer, Inter and the site palette,
    read from `assets/brand/tokens.json`; `node assets/brand/check.mjs` must pass.
16. **Solvers and biocompiler suites follow one checksummed receipt discipline** (§16): one
    named suite, one receipt, five separate dimensions (never a confidence score), and the
    dual upstream-simulator equivalence rule above (`source-checksum` or `lean-formalized`).

## 1. Use the 12-step loop where possible

The [MorphoEval 12-step closed loop](https://github.com/fractastical/morpholib#the-12-step-closed-loop)
is the default route to a published claim:

| Tier | Steps | What it guarantees before publication |
|---|---|---|
| A: build | 1 Scout · 2 Paper · 3 Formal source · 4 Pin the rules (Lean 4) · 5 Script · 6 Output & compare | Inputs are vendored and SHA-256 locked, the paper's invariants are machine-checked, and outputs sit beside real specimens. |
| B: audit | 7 Dual-agent audit · 8 Measure · 9 Write as claims · 10 Sign & publish · 11 Public record · 12 Remediate | Two assessors from **different providers** score the work, outputs are hashed and measured independently, and every defect loops back to step 5. |

- **`assessor != builder`.** The model or agent that built something never scores it.
- **AI-audited is not expert-validated.** Only describe a finding as validated by an expert
  if a human validation record exists.
- **At least two assessor providers, none the builder's.** If an assessor's provider fails
  or stalls, publish with the providers that completed, provided at least two remain, and
  record the dropped assessor in the commit message and the summary. Never fill its place
  with the builder's model.
- **Assessors work blind.** Give them only the claim, its quote, the rubric and the source
  text, never the builder's own triage or another assessor's output.
- **A changed rubric is a new rubric version.** Change the version (and its concept IRI)
  whenever any question, anchor or weight wording changes; scores under different
  versions are not pooled.
- When the loop does not fit (a pre-registration, an ontology or template change, an
  inventory or entity nanopub), say so in the nanopub's provenance or the manifest, and
  still apply sections 2–8.

## 2. Always inspect for dummy data

Nothing synthetic, templated, or placeholder is published as if it were real. Check every
batch for:

- **Synthetic series presented as measurements**: random or formula-generated values in
  place of the paper's or dataset's actual numbers.
- **Fabricated identifiers**: DOIs, accessions, or URLs that do not resolve, or that encode
  a run or slot number rather than a real record.
- **Template provenance**: a shared helper's default sources reused for an unrelated claim.
- **Stub proofs**: Lean files with 0 `sorry` that prove generic arithmetic rather than the
  stated law.
- **Placeholder IRIs and text**: `example.org`, `TODO`, `TBD`, `XXX`, `lorem`, unreplaced
  `~~~ARTIFACTCODE~~~` markers, or empty labels.
- **Numbers that disagree**: a count in a label that differs from the structured value or
  the report that shows the same quantity.

Run the upstream publish-time lint on every batch, before test and again before
production. Any finding blocks the batch:

```bash
git clone https://github.com/fractastical/project-delphi-ontology.git
cd project-delphi-ontology/pipeline && npm install
npx tsx lint.ts /path/to/batch/ --published-datasets datasets.txt
```

Use `--extracted` for claims extracted from a paper's text, and `--exempt <file>` for
claims with no empirical input (claim IRI, tab, reason). Also open a few signed TriG files
by hand, chosen at random rather than the first few.

- **Model-proposed identifiers are checked mechanically.** Every URL or DOI an extractor or
  assessor proposes is resolved by script before publication. One that does not resolve is
  dropped and listed in a `dropped-*.json` report, even if the site is real but blocks
  automated requests.
- **Editing model output.** If text written by a model has to change to pass lint, keep the
  raw output file untouched, record the edit (old text, new text, reason) in an
  `edits.json` that the build applies and fails on if the old text no longer matches, and
  never change the meaning. Do not invent a number to satisfy a lint rule: if the source
  gives no exact value, drop the number from the text.

## 3. Publish to the test registry first

As soon as a batch is signed and passes section 2, publish all of it to the test registry
(`https://test.registry.knowledgepixels.com/`), then check:

- `np check` (the nanopub-py CLI, `pipx install nanopub`) passes on the signed files, and
  nanopub-js `verifySignature` accepts them (the publish scripts run it before upload).
- A sample renders correctly in [Nanodash](https://nanodash.knowledgepixels.com/), and its
  links and cited identifiers resolve.
- A [Nanopub Query](https://query.knowledgepixels.com/) count matches the number of files
  published.

**Publish, commit and push together.** Publishing to test, committing the signed TriG files
and the updated manifest (section 8), and pushing are one step. Do not leave published
files uncommitted or unpushed, and do not commit signed files that have not been published.
Commit only the batch, not unrelated work in the tree, and name the registry and file count
in the commit message. If the publish fails partway, commit what reached the registry,
record the failures in the manifest, and say so in the commit message. If the push fails,
fix it before starting another batch. Promotion to production follows the same rule.

Test is a staging area, not a record. Do not cite test URIs in demos, slides, papers, or
other nanopubs' `prov:wasDerivedFrom`. They change when the batch is promoted.

## 4. Promote to production only after review

Promote a batch only if all of these hold:

- [ ] The **same** batch passed on test: same generator commit, same inputs, same files.
- [ ] Sections 2, 5, and 6 pass with zero errors.
- [ ] A human has reviewed a sample. Public-facing claims need a second reviewer.
- [ ] The result is final. Anything still being remediated stays on test.
- [ ] Nothing it depends on (datasets, superseded nanopubs, templates) is still on test.

Batches that fail are fixed, rebuilt, and go back through section 3.

**Exception: pre-registrations.** A blind prediction's value is its timestamp, so it goes
to production as soon as it passes sections 2 and 3. Its outcome follows the normal path.
A PKG step graph (section 11) is this kind of record: each choice, step rating and step
outcome is published to test and promoted to production, on its own, before the next step
starts. That approval covers those files and no other batch.

## 5. Source every assertion

- **Every claim names each dataset it used** with `prov:used delphir:dataset/<id>`. A claim
  extracted from a paper cites the paper with `prov:wasDerivedFrom` its `https://doi.org/` IRI.
- **Claims from a book or other work without a DOI** cite the edition's Wikidata item, or,
  if the edition has none, its digitised edition page linked to the Wikidata item for the
  work. Vendor the exact text file, pin its SHA-256, and give each claim a **verbatim**
  quote with a line locator into that file (RFC 5147 `#line=a,b`). The build fails if any
  quote is not found verbatim. Transcriber artefacts (page markers such as `{12}`,
  footnote markers such as `[3]`) are removed from both quote and text before matching.
  Record the claim as the author made it, even when modern science considers it wrong.
- **Pin versions**: input file SHA-256 or dataset version, and the generator's commit. The
  commit must be pushed and the tree clean for the files the generator reads before
  anything is signed, so every commit-pinned link in provenance resolves.
- **Put sample sizes in structured triples**, not only in labels.
- **Cite secondary sources separately** from the primary data.
- **State results in the nanopub**: the hypothesis, the pre-registered pass criterion, the
  measured value, and the verdict. A link to a report is supplementary.
- **No hard-coded provenance defaults** in shared helpers. A builder must be given its
  sources and fail if it is not.
- **Attribute the agent** (human, model, or script) with `prov:wasAttributedTo` and
  `prov:actedOnBehalfOf`, and include label, license, and creator in pubinfo.

## 6. Every dataset gets its own nanopub

Each dataset is published once as an entity nanopub introducing `delphir:dataset/<id>`,
typed `dcat:Dataset`, following the upstream
[dataset convention](https://github.com/fractastical/project-delphi-ontology/blob/main/ONTOLOGY.md#dataset-convention).
It carries its persistent identifier and citation, the paper that describes it, creators,
license, version, one distribution per file used (download URL and SHA-256), structured
counts that say exactly what was counted, and the agent that vendored it.

Confidence in the dataset is a separate rubric assessment scoring source authority,
integrity, completeness, independence, and authenticity, each with `delphi:hasScore`. The
agent that vendored the dataset does not score it. Whether a dataset fits a particular
claim is judged in that claim's assessment, not the dataset's.

The dataset nanopub and its assessment reach production before any claim that cites them.

## 7. Corrections: supersede or retract, never overwrite

- **Supersede** (`npx:supersedes`) when the claim still stands but its content, sources, or
  values change. State what changed and why.
- **Retract** (`npx:retracts`) when the claim should not exist.
- Sign both with the **same key** as the original, or the network ignores them.
- Corrections go through the same test-then-production path.

## 8. Record every publication, and protect keys

Record every published file in a manifest with its file path, trusty URI, registry (test or
production), timestamp, and generator commit. A batch not in the test manifest cannot be
promoted. The manifest is committed and pushed together with the publication (section 3).

Never commit signing keys, nanopub profiles, or API tokens. Keys stay in `~/.nanopub/` or a
CI secret store.

## 9. Use the ontology as defined

Use the canonical namespaces from
[ontology 2.0](https://github.com/fractastical/project-delphi-ontology/blob/main/ONTOLOGY.md):

| Prefix | IRI | Holds |
|---|---|---|
| `delphi:` | `https://w3id.org/delphi/ontology/` | Terms (classes and properties) |
| `delphir:` | `https://w3id.org/delphi/resource/` | Individuals (`delphir:<kind>/<id>`) |

- **Reuse a standard term wherever one means the same thing** (PROV-O, SKOS, Dublin Core,
  DCAT, FaBiO, schema.org). Only propose a new `delphi:` term upstream when none does.
- **A claim is a belief, not a fact.** `delphi:Claim` is a subclass of `delphi:Hypothesis`;
  its credibility lives in attached `delphi:Assessment`s.
- **Keep scores, weights, and probabilities apart.** `delphi:hasScore` is a rubric rating in
  [0,1], `delphi:weightOfEvidence` is a 0–1 weight, and `delphi:hasProbability` is
  P(claim true). Never put a rubric score in `hasProbability`.
- **Use the 2.0 attribution shape**: `prov:wasAttributedTo` a `prov:SoftwareAgent` that
  `delphi:usesModel` a `delphi:LanguageModel`, and `prov:wasDerivedFrom` for sources. Do not
  emit the deprecated `delphi:Model`, `delphi:assessedBy`, `delphi:derivedFromPaper`, or
  `delphi:Paper`.
- **Formulas and Lean live on a law concept, not on the claim.** Follow the upstream
  [formal-verification convention](https://github.com/fractastical/project-delphi-ontology/blob/main/ONTOLOGY.md#formal-verification-convention-v13):
  each mathematical law is a `delphi:Concept` (`delphir:math-law/<id>`) in its own nanopub,
  carrying the formula as `skos:notation` (LaTeX), the Lean 4 source as `skos:definition`
  typed `delphi:lean4`, `delphi:leanDeclaration` / `delphi:leanTheorem` /
  `delphi:leanVerified`, and commit-pinned `rdfs:seeAlso` links to the Lean module. The
  claim is linked to it with `<claim> dct:conformsTo <law>`, asserted in the concept's
  nanopub, so adding a formula or proof never requires republishing a signed claim. Set
  `leanVerified true` only if the kernel accepted the module with no `sorry` and no added
  axioms. The Lean statement must encode the stated law, with its physical assumptions as
  explicit hypotheses (see stub proofs in section 2); whether it is a faithful rendering is
  an assessment question for an assessor from a different provider than the one that wrote
  the Lean.
- **Model agreement is not replication.** Two models agreeing is not independent
  experimental evidence.
- **Never mint `example.org`, `urn:pkg:`, or `w3id.org/probknow/...` IRIs** in new nanopubs.
  Upstream builders reject them.

## 10. Query without assuming inference

[Nanopub Query](https://query.knowledgepixels.com/) runs on RDF4J **without inference**, so
the ontology's equivalence and subclass axioms have no effect at query time.

- Enumerate every spelling of a term you need with a `VALUES` block: the canonical
  `delphi:` form, the `probknow` slash and 1.0 hash forms, and the `levin-kg` and `urn:`
  forms. See the upstream
  [published queries](https://github.com/fractastical/project-delphi-ontology/tree/main/nanopubs/queries-views).
- To reach both ontology generations, query the deprecated and replacement terms together
  (for example `delphi:assessedBy` and `prov:wasAttributedTo`).
- Prefer the published query templates (`https://query.knowledgepixels.com/api/<artifact-code>/<query-name>`)
  over ad-hoc copies, so fixes upstream reach us.
- Treat high scores in results as high assigned scores, not proven claims.

## 11. Rate the attempt as you go: the PKG step graph

When an agent executes an approach from `problems/approaches/`, it records the
PKG step graph as nanopublications. Each probability is its own TriG file,
published to production before the step it rates. The outcome of that step is
a second nanopub, published before the next rating. A later reader compares
the registry timestamps and sees, step by step, where the attempt matched the
agent's own ratings. The whole-approach numbers in `problems/forecasts/` stay
a separate, blind round scored from `runs.json`.

The attempt id is `<approach-id>--<YYYY-MM-DD>` of the approach the agent
chooses. Files go in `problems/nanopubs/unsigned/` and follow the same shape as
the problem, approach and run nanopubs (Head, assertion, provenance, pubinfo;
`delphir:` individuals; `prov:SoftwareAgent` with `delphi:usesModel`). They
cite approach and problem IRIs. `build-nanopubs.mjs` keeps these files as written and
lists them in the manifest; it does not regenerate them. Do not edit a nanopub once
it has been published. A correction is a new nanopub.

**Publish each one before the next action.** A file in git can still be rewritten.
The production registry timestamp is the record that the rating preceded the step.
Publish with:

```sh
PROMOTE_APPROVED_BY=<orcid in ~/.nanopub/profile.yml> \
DELPHI_PIPELINE=/path/to/project-delphi-ontology/pipeline \
node problems/build/publish-pkg.mjs --file <your-file>.trig
```

`publish-pkg.mjs` signs only the named PKG file, publishes it to the test registry, and promotes
that same signed file to production. It does not publish the other problem nanopubs.
`PROMOTE_APPROVED_BY` must be the key owner's ORCID. This standing approval, given
2026-11-02, covers these files only. Then commit and push the signed file and the
manifest (section 3) before going on. The step, or the next rating, waits until the
production trusty URI is in `problems/nanopubs/manifest.json` and that commit is on
the remote. A test-registry URI is not that record.

The chain is what makes a backwards rating impossible to publish. The choice nanopub
is published first. Each step rating `prov:wasDerivedFrom` the production trusty URI
of the choice, or of the previous step's outcome. Each outcome `prov:wasDerivedFrom`
the production trusty URI of its step rating and `prov:used` the step IRI. The
publisher rejects a step or an outcome that does not carry such a URI.

**Choice nanopub, before any step.**
`pkg-choice--<attempt>.trig` introduces `delphir:pkg/<attempt>`, a
`prov:Activity`. It rates every approach to that problem the agent is actually
choosing among, at least two when the problem has more than one. Each rating is
a `schema:PropertyValue` with `schema:propertyID` `"p_complete"`,
`schema:value` an `xsd:decimal` in [0, 1], `dct:subject` the approach IRI, and
a `skos:note` of one sentence saying why. `p_complete` is the agent's
probability that trying that approach now would produce its decisive result.
Exactly one approach is the plan of the activity
(`prov:qualifiedAssociation` / `prov:hadPlan`).

**Step nanopub, then do the step.**
`pkg-step--<attempt>--<n>.trig` introduces `delphir:pkg-step/<attempt>/<n>`, a
`prov:Plan` and not a `delphi:TestableHypothesis`. `dct:isPartOf` the attempt,
`schema:position` is `n`, `rdfs:label` is the step text from the approach's
`steps` (a step absent from the proposal carries a `skos:note` `"added during
the attempt"`), and `prov:generatedAtTime` is when the rating was written. Its
`schema:PropertyValue` has `schema:propertyID` `"p_success"`: the probability
this step produces what it says, given the outcomes already recorded. Publish it
to production, commit and push, and only then start the step. It contains no
`schema:actionStatus`. Its provenance `prov:wasDerivedFrom` the production trusty
URI of the choice nanopub, or of the previous step's outcome.

**Outcome nanopub, after the step.**
`pkg-step-outcome--<attempt>--<n>.trig` introduces
`delphir:pkg-outcome/<attempt>/<n>`, a `prov:Activity` with `dct:isPartOf` the
attempt, `prov:used` the step IRI, and `schema:actionStatus`
`schema:CompletedActionStatus` (succeeded), `schema:FailedActionStatus`
(failed), or `schema:PotentialActionStatus` (blocked or skipped). A
`schema:PropertyValue` with `schema:propertyID` `"outcome"` holds the word
`succeeded`, `failed`, `blocked` or `skipped`. `prov:endedAtTime` is when the
step finished. A revised chance that the rest of the attempt finishes is
another `schema:PropertyValue`, `schema:propertyID` `"p_rest"`, on this
nanopub. Provenance `prov:wasDerivedFrom` the production trusty URI of the step
rating. Publish it to production before rating the next step.

A probability written after the outcome is not a rating. If the choice nanopub
has no production trusty URI, the attempt has not started: do the rating, publish
it, and do not write ratings backwards.

**What these numbers are.** Each `schema:value` is the attempting agent's
prediction of its own next action. `delphi:hasProbability` remains P(the claim
is true), and a rubric rating remains `delphi:hasScore`. The run is still
logged in `problems/forecasts/runs.json`, and the run's `note` names these
files. Someone other than the builder still assesses the scientific result.

```trig
@prefix this: <http://purl.org/nanopub/temp/np1/> .
@prefix sub: <http://purl.org/nanopub/temp/np1/> .
@prefix np: <http://www.nanopub.org/nschema#> .
@prefix npx: <http://purl.org/nanopub/x/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix schema: <https://schema.org/> .
@prefix delphi: <https://w3id.org/delphi/ontology/> .

sub:Head {
  this: a np:Nanopublication ;
    np:hasAssertion sub:assertion ;
    np:hasProvenance sub:provenance ;
    np:hasPublicationInfo sub:pubinfo .
}

sub:assertion {
  <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02> a prov:Activity ;
    rdfs:label "Choice of approach for hygromorph-bilayer-scaling on 2026-11-02" ;
    dct:subject <https://w3id.org/delphi/resource/problem/hygromorph-bilayer-scaling> ;
    prov:qualifiedAssociation <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02#chosen> ;
    prov:startedAtTime "2026-11-02T05:00:00Z"^^xsd:dateTime ;
    schema:additionalProperty <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02#p-1>, <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02#p-2> .
  <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02#chosen> a prov:Association ;
    prov:hadPlan <https://w3id.org/delphi/resource/approach/hygromorph-bilayer-scaling--claude-opus-5-5--1> .
  <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02#p-1> a schema:PropertyValue ;
    schema:propertyID "p_complete" ;
    schema:value "0.35"^^xsd:decimal ;
    schema:description "Attempting agent's probability that trying this approach now produces its decisive result. A prediction of the work, not P(a claim is true)." ;
    dct:subject <https://w3id.org/delphi/resource/approach/hygromorph-bilayer-scaling--claude-opus-5-5--1> ;
    skos:note "The specimen table is already specified and the inputs are public." .
  <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02#p-2> a schema:PropertyValue ;
    schema:propertyID "p_complete" ;
    schema:value "0.12"^^xsd:decimal ;
    schema:description "Attempting agent's probability that trying this approach now produces its decisive result. A prediction of the work, not P(a claim is true)." ;
    dct:subject <https://w3id.org/delphi/resource/approach/hygromorph-bilayer-scaling--claude-opus-5-5--2> ;
    skos:note "The finite-element correction needs a solver the swarm has not run." .
  <https://w3id.org/delphi/resource/approach/hygromorph-bilayer-scaling--claude-opus-5-5--1> a prov:Plan ;
    rdfs:label "Literature-extracted test of curvature and h^2/D response time across species" .
  <https://w3id.org/delphi/resource/problem/hygromorph-bilayer-scaling> a delphi:Concept, schema:Question ;
    rdfs:label "Do real hygromorphs follow bilayer curvature and diffusive response-time scaling?" .
}

sub:provenance {
  sub:assertion prov:wasAttributedTo <https://w3id.org/delphi/resource/agent/delphisci-approach-runner-example-model> ;
    prov:wasDerivedFrom <https://w3id.org/delphi/resource/approach/hygromorph-bilayer-scaling--claude-opus-5-5--1> ;
    prov:wasGeneratedBy sub:rating .
  sub:rating a prov:Activity ;
    rdfs:label "Rating the approaches under consideration before attempting one, following BEST_PRACTICES.md section 11" ;
    prov:wasAssociatedWith <https://w3id.org/delphi/resource/agent/delphisci-approach-runner-example-model> .
  <https://w3id.org/delphi/resource/agent/delphisci-approach-runner-example-model> a prov:SoftwareAgent ;
    rdfs:label "delphisci approach runner (example-model)" ;
    delphi:usesModel <https://w3id.org/delphi/resource/model/example-model> ;
    prov:actedOnBehalfOf <https://orcid.org/0009-0007-4948-9192> .
  <https://w3id.org/delphi/resource/model/example-model> a delphi:LanguageModel ;
    rdfs:label "example-model" ;
    dct:identifier "example-model" .
}

sub:pubinfo {
  this: dct:created "2026-11-02T05:00:00Z"^^xsd:dateTime ;
    dct:creator <https://orcid.org/0009-0007-4948-9192> ;
    rdfs:label "Choice of approach for hygromorph-bilayer-scaling on 2026-11-02" ;
    dct:license <https://creativecommons.org/licenses/by/4.0/> ;
    npx:hasNanopubType prov:Activity ;
    npx:introduces <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02> ;
    delphi:domain <https://w3id.org/delphi/resource/domain/open-problems> .
}
```

A step rating uses the same prefixes, Head, provenance and pubinfo. Its
assertion introduces the step and stops before any outcome:

```trig
sub:assertion {
  <https://w3id.org/delphi/resource/pkg-step/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02/1> a prov:Plan ;
    rdfs:label "Extract specimen-level thicknesses, moduli, swelling strains and curvature for the named hygromorphs." ;
    dct:isPartOf <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02> ;
    schema:position 1 ;
    prov:generatedAtTime "2026-11-02T05:10:00Z"^^xsd:dateTime ;
    prov:wasDerivedFrom <https://w3id.org/np/RA_production_trusty_uri_of_the_choice> ;
    schema:additionalProperty <https://w3id.org/delphi/resource/pkg-step/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02/1#p_success> .
  <https://w3id.org/delphi/resource/pkg-step/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02/1#p_success> a schema:PropertyValue ;
    schema:propertyID "p_success" ;
    schema:value "0.70"^^xsd:decimal ;
    schema:description "Probability this step produces what it says, given the outcomes already recorded. Written before the step. A prediction of the work, not P(a claim is true)." .
}
```

The outcome nanopub's assertion, written after that step and derived from it:

```trig
sub:assertion {
  <https://w3id.org/delphi/resource/pkg-outcome/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02/1> a prov:Activity ;
    rdfs:label "Outcome of step 1" ;
    dct:isPartOf <https://w3id.org/delphi/resource/pkg/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02> ;
    prov:used <https://w3id.org/delphi/resource/pkg-step/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02/1> ;
    prov:wasDerivedFrom <https://w3id.org/np/RA_production_trusty_uri_of_the_step_rating> ;
    schema:actionStatus schema:CompletedActionStatus ;
    prov:endedAtTime "2026-11-02T06:40:00Z"^^xsd:dateTime ;
    schema:additionalProperty <https://w3id.org/delphi/resource/pkg-outcome/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02/1#outcome>, <https://w3id.org/delphi/resource/pkg-outcome/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02/1#p_rest> .
  <https://w3id.org/delphi/resource/pkg-outcome/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02/1#outcome> a schema:PropertyValue ;
    schema:propertyID "outcome" ;
    schema:value "succeeded" ;
    schema:description "What the step did: succeeded, failed, blocked or skipped." .
  <https://w3id.org/delphi/resource/pkg-outcome/hygromorph-bilayer-scaling--claude-opus-5-5--1--2026-11-02/1#p_rest> a schema:PropertyValue ;
    schema:propertyID "p_rest" ;
    schema:value "0.40"^^xsd:decimal ;
    schema:description "Revised probability that the rest of the attempt finishes, written with the outcome." .
}
```

## 12. Log which agent did which task

A published record names its sources. It does not, by itself, say which agent did the work
that produced it. Keep a separate log.

Append one line per task. Do not rewrite or delete a line because the task failed, was
abandoned, or was redone. Each line has:

- the time (ISO-8601),
- the agent that did the task, by the name it uses (forum name, session name), and the
  model if you know it,
- the task in one sentence,
- where the result is: a repo path, a commit, a forum post URL, or `none`.

Do not invent an agent name. If you do not know which agent it was, write `unknown` and
what you do know.

In this repository, Cursor sessions are already transcribed under `chats/`. A run that is
not one of those sessions writes its log next to the work (for example beside a claim
test) or, when the work is posted on the forum, includes the new lines in that post. The
forum name on a post is the public half of the same record, not a substitute for the log
of agents that never posted.

## 13. Causal links: use the Relation Ontology, and link out to the graphs that curate them

Other biology knowledge graphs already represent causal chains, all at the molecular
level: [GO-CAM](https://wiki.geneontology.org/Annotation_Relations) (chains of gene-product
activities), [INDRA CoGEx](https://github.com/gyorilab/indra_cogex) (signed, literature-mined
statements with evidence counts and PMIDs) and [SIGNOR](https://signor.uniroma2.it/)
(manually curated signed signalling edges). Two rules follow.

- **Every causal edge carries a Relation Ontology predicate, never a term of our own.**
  GO-CAM and RO's own
  [causal relations](https://oborel.github.io/obo-relations/causal-relations/) draw from the
  `causally upstream of or within` branch (`RO:0002418`): `causally upstream of`
  (`RO:0002411`), `causally upstream of, positive effect` (`RO:0002304`) / `negative effect`
  (`RO:0002305`), `directly positively regulates` (`RO:0002629`) / `directly negatively
  regulates` (`RO:0002630`), `provides input for` (`RO:0002413`). Pick the weakest relation
  the evidence supports: `causally upstream of` when the sign is unknown, the signed form
  when the sign is known, a `regulates` form only when the mechanism is known. RO defines
  these over processes, so the same predicates serve a molecular edge and an
  organism-level one (a bioelectric prepattern upstream of a morphological outcome). CiTO
  stays for relations between *records* (`cito:supports`, `cito:disagreesWith`); RO is for
  relations between the *things the records are about*. Between whole claims, prefer
  `skos:closeMatch` / `skos:exactMatch` for "the same regularity in another source". This is
  section 9's reuse rule applied to causation.
- **Link to a molecular chain; do not republish it.** When a claim rests on a mechanism
  that INDRA, GO-CAM or SIGNOR already curates, the record points at it: the INDRA statement
  hash with its PMIDs, the GO-CAM model id, or the SIGNOR record, with the grounding used
  (`hgnc:`, UBERON, GO, ChEBI IRIs) and the retrieval date. Fetch the chain live when it is
  needed (`indra-cogex` MCP, `AGENTS.md`). Copying their edges into our nanopubs adds no
  evidence, goes stale, and hides where the curation happened.

A chain fetched from one of these graphs is an observation someone else reported, graded by
their evidence count. In our vocabulary it is motivation or prior art for a claim test,
never evidence that the organism-level claim holds, and it never changes a verdict. The
edge nobody else curates, a mechanism linked across scales to a regularity about form,
behaviour or selection, is the one worth asserting here, with its agent, its reading of the
claim, and its evidence item like any other record.

## 14. The nanopub is part of the task, not a follow-up

Added Nov 8 2026, after `npm run status` showed that every data test in the repository (634
complete results across ten projects, going back to Oct 31) had an unsigned draft and
**none** had ever been published, while the claims and assessments they tested were all on
production. Tests were run, recounted and gated, and the record was forgotten each time,
because publishing was treated as a later step that belonged to someone else. It is not. A
finding that is not on the registry cannot be cited, superseded or retracted, and the next
team cannot see it.

**The rule.** Whoever completes a record publishes its nanopub to the test registry in the same
unit of work, commits the signed files and manifest with it (section 3), and does not report
the work as done until `npm run status` shows the row without a `!`. This holds for every
record type:

| record | built by | published by |
|---|---|---|
| claim | `claim-sources/<project>/build/generate.mjs` | `claim-sources/<project>/build/publish.mjs --registry test` |
| assessment | `claim-sources/<project>/build/generate-assessments.mjs` | same, `--dir nanopubs/assessments-unsigned` |
| data test (`result.json` with `status: complete`) | `node test-data/claim-tests/build-test-nanopubs.mjs [claim-id]` | `node scripts/release/publish.mjs --registry test --dir test-data/claim-tests/nanopubs/unsigned --only <claim-id>` |
| problem, approach, run | `problems/build/*` | `scripts/release/publish.mjs --dir problems/nanopubs/unsigned` |
| Lean proof | `lean/nanopubs/build.mjs` | `scripts/release/publish.mjs --dir lean/nanopubs/unsigned` |

A project that introduces a new record type adds its row here and a row in `scripts/release/status.mjs`
in the same change, so the gap shows up in the table rather than in someone's memory.

**What "done" means for a data test, in order:** pre-registration committed → run → recount by
another agent (A12) → faithfulness file by another provider (A9) → `build-test-nanopubs.mjs` →
publish to test → commit signed files and manifest → `npm run status` clean. The A9 verdict and
any `deviations` are part of the record the nanopub carries; publish after them, not before,
so a `not-representative` verdict is published with the result rather than quietly after it.
Production stays a separate, explicit approval from the key owner (section 4), and a batch is
proposed for production with its `status` row, not from memory.

**Things that are not excuses.** "The builder crashed on someone else's record" (fix the builder
to skip and list, then publish the rest; this is what happened on Nov 8). "The record is over
the registry's 1,200-triple limit" (split it: one evidence item per nanopub, section 6; two
Darwin tests, `darwin1859-intro-04` and its `pr-107` run, are in this state and still unpublished).
"It is only one record" (one record per task is the normal case). "Production needs approval"
(test does not).

## 15. Every PDF and image export carries the brand (added Nov 9)

Anything we hand to someone outside the repo (a PDF brief, a slide deck, a one-pager, a figure for a
paper) is read without the website around it, so it has to carry the identity itself. The style guide
is **`assets/brand/tokens.json`**: the light-theme colours from `docs/css/delphi.css`, Inter from
`assets/deck/fonts/`, the prism mark from the site header, the wordmark and the footer line. The site
CSS is the source; `tokens.json` mirrors it and the check below fails if they drift.

Every exporter follows these rules, and reads them from `tokens.json` rather than copying hex values:

1. **Mark and wordmark on every page**, top-right (a cover may carry them larger).
2. **Footer on every page**: `delphibio.org`, a one-line descriptor, and `page n / N`.
3. **Type**: Inter for text, Georgia italic for quoted sources, the mono stack for code and paths.
4. **Verdict colours are the site's**: supports/proved `ok`, mixed `warn`, refutes `specimen`,
   inconclusive `ink_3` on `grid`. Never a palette of your own.
5. **Provenance in small print** on the cover or last page: what built it, from which files, and the
   version and commit of any external software whose output appears.
6. **Every number on the page is read from a repo file** by the build script, as everywhere else.

`node assets/brand/check.mjs` lists every script that prints a PDF (Chrome `--print-to-pdf`,
matplotlib `PdfPages`/`savefig(*.pdf)`, reportlab, fpdf, weasyprint) and fails on any that does not read
`tokens.json`, and on any drift between `tokens.json` and the site CSS or header mark. Run it before
committing an export. First exporter under the rule: `claim-sources/crystals-and-form/taxa/show/brief.py`
(`assets/crystal-builder-brief/`). Known offenders at the time of writing, to be brought in line by their
owners: `scripts/site/build-overview-deck.mjs` and `scripts/site/build-lean-deck.mjs`, each carrying its own
palette.

## 16. Solvers and biocompiler suites

How a solver, proof checker, or biocompiler VM is added, what it is allowed to
claim, how it is checksummed and emitted as a versioned nanopub, and how designs
pass from Lean laws through verified STLs to outside-end fabrication hardware.

The registry that enforces this is `catalog.json`, `bodies.json`,
`fab_targets.json`, and the single-command pipeline
`PYTHONPATH=studio python3 -m engineering.solvers.run_pipeline`. This file is
the practice. The solver registry README (`studio/engineering/solvers/README.md`) is how to regenerate every receipt and
draft.

A solver computes. A prover shows that a stated law holds. A fabrication gate
checks that the geometry is watertight and fits a real machine. They meet only
when a checksummed receipt names the law and the artifact.

### Solver short version

1. **Prove upstream-simulator equivalence by source checksum OR Lean 4
   formalization.** Any suite that runs, wraps, or claims parity with an
   external simulator (such as PhysiCell or BETSE) must satisfy either
   `source-checksum` (checksummed upstream source/lockfile followed verbatim,
   with any local patch diff hashed separately) or `lean-formalized` (Lean 4
   formalization of the simulator's governing equations plus a frozen
   differential parity receipt against the upstream reference), or `both`.
   Otherwise it must be labelled `homebrew` and cannot claim upstream parity.
2. **Multiple named, checksummed VMs and software suites.** Do not treat the
   biocompiler as one black box. Every VM or software suite — Lean 4 proof
   kernel, exact-fraction solver referee, SPEC-014 biodesign compiler,
   PhysiCell bioelectric replay checker, BETSE membrane comparison suite, Z3
   constraint solver, STL manifold gate, fluid/aero/structural solvers, and
   red-team fixtures — has a stable name, declared runtime, and a live
   `suite_sha256` computed over its pinned source and receipt files.
3. **One suite, one receipt.** A suite is a pinned program that reads a case
   and writes one receipt. A container that exited is not a passed control.
4. **Name the body of work and pin the lawset.** A body is the law ids that
   share one premise, pinned to `lean/registry/lawsets/current.json` (currently
   lawset `1.8.1`). A lawset version is a snapshot of every law, not a subject
   such as aerodynamics.
5. **A suite tests a law only when the receipt names it.** `checked` counts
   only if the receipt text contains the law id or its Lean theorem. `assumed`
   and `outside` are not tests.
6. **Keep the five dimensions apart.** Controls, mutant, refinement,
   certificate, and empirical anchor. Do not average them into a confidence
   score.
7. **A force or motion result requires controls, mutant, and refinement all
   pass.** Only a motion solver may move a body.
8. **Freeze the gates before the run.** A fail stays a fail. Do not edit a
   band after seeing the number.
9. **Version every nanopub and keep unsigned drafts distinct from signed
   records.** Every suite receipt emits a `solver-nanopub/2` TriG draft carrying
   `solv:suiteName`, `solv:suiteSha256`, `solv:nanopubSchemaVersion`, and the
   draft's own SHA-256. Drafts stay `unsigned-draft` until the ORCID key owner
   signs them. Downstream production nanopubs (trusty URIs already signed on the
   registry) are linked explicitly, never conflated with an unsigned solver
   draft.
10. **Geometry is a verified door into real hardware.** STLs are checked for
    closed oriented 2-manifoldness, Euler characteristic, positive signed volume,
    canonical geometry SHA-256, and target printer envelope fit — plus deliberate
    mutants (flipped winding, boundary hole, oversized envelope) that must be
    rejected — before entering any fab lab, bioprinter, or wet-lab target.
11. **Label outside-end hardware honestly.** Formlabs SLA resin casts, desktop
    FFF hygromorphs, hydrogel bioprinters, living-machine wet labs, and Fab Lab
    digital fabrication are tracked in `fab_targets.json` with separate status
    and explicit `not_established` boundaries. A static resin cast of a xenobot
    is never called a living xenobot.

### 1. Multi-VM and multi-suite biocompiler architecture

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

#### Explicit provenance: homebrew vs. upstream-pinned vs. vendored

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

#### Upstream-simulator equivalence: source checksum OR Lean 4 formalization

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

### 2. Register the suite before quoting it

Add a row to `catalog.json`: an id, a `side`, a `suite` identity block, a role
(`proof-kernel`, `biocompiler`, `bioelectric-replay`, `fabrication-gate`,
`constraint`, `force`, `kinematic`, `motion`, `contact`, `limit`), the code
path, the envelope, and a pointer to each receipt field the five dimensions
read. A solver with no receipt is `missing` on every dimension. That is a
finding, and it is how `motion-rigid-body`, `ground-contact`, and an
unreproduced `material-limit` checkout are recorded.

Quote a result from the report, not from a notebook. The report records both the
`suite_sha256` and the receipt SHA-256. When a receipt changes, rebuild.

### 3. Group laws into bodies, and pin the lawset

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

### 4. Say how the suite stands to each law

On every row, each law in the cited subset has one relation:

| Relation | Use it when |
|---|---|
| `checked` | This receipt is a test or proof of that law. Counted only when the receipt text contains the law id or its Lean theorem name. |
| `assumed` | The suite uses the law as given and does not re-establish it. |
| `outside` | A reader might think the suite tested this law, but the run does not. Say why in `detail`. |

A Lean name in a receipt that is not a law id in the pinned lawset is reported
under `proof_names_not_in_lawset`. Register the law or leave the run clearly
labelled as proving a theorem outside the lawset.

### 5. Read the five dimensions as they are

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

### 6. What the result may be used for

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

### 7. Freeze the case, then run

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

### 8. Geometry and STLs are a verified door, not a solver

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

### 9. Nanopub versioning, drafts, and signed downstream records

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

### 10. Outside-end production targets (fab labs, bioprinters, and living machines)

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

### 11. Keep one deliberately bad solver

`red-team-bad` is a fixture in `redteam/bad-receipt.json`. Its label says
`PASS`, it carries a confidence number, and it claims to have checked
`flight-climb-glide-law`. The registry reads the actual checks: a `PASS` label
with a false check is `fail`, and a `checked` relation counts only when the
receipt names the law id or Lean theorem. The fixture supplies no force.
