# The plmm.product data convention

```yaml
# Standard artifact/finding header (S1 shape). No date appears in the filename.
id: plmm.convention.product-data
title: The plmm.product data convention
status: draft
change_history:
  - date: "2026-08-10"
    author: Vercy model stewards
    summary: >-
      First issue. Every plmm.product entry carries two Findings: one naming
      its aismm.software-product id, one naming its owning oumm.org-unit id.
```

## Purpose

This convention fixes the data a `plmm.product` entry SHALL carry so that the
AISMM to PLMM relationship is closed at instance grain by the entry's own data,
not only at model grain by the registry graph. It applies to every product
entry in a PLMM instance (the `01-products` layer, per the PLMM README).

## The rule

Each product entry in a PLMM instance SHALL carry two Findings:

1. a Finding naming the product's `aismm.software-product` id: the id, inside
   the product's AISMM software model, of the `software-product` this landscape
   entry stands for. This is the product's software model.
2. a Finding naming the product's owning `oumm.org-unit` id: the id, inside
   OUMM, of the `org-unit` that owns the product.

Both are Findings answered by Questions in the instance's Products and
Relationships layers, never OOP object fields (the MMAS entity model:
Findings-answered-by-Questions). A product entry that is missing either Finding
is an instance defect.

## Why two Findings and not two new edges

Per the frozen decision, no kernel change, no new edge type, and no
node-schema facet is introduced. The Subject-to-Object dependency between two
models is carried by the existing generic `references` edge (compositional
role R4, ARCH-016) to the owning Subject's exported principal kind, and by the
existing generic `composes` edge (R2) where a landscape orchestrates a core
model. The ownership/model/build/govern verb is a Finding in the referencing
model's Relationships layer. Verbs are Findings; the edge is generic.

So at instance grain, a product's "is modeled by" and "is owned by" are not
special edge types. They are two Findings whose values are concrete ids: an
`aismm.software-product` id and an `oumm.org-unit` id. The registry edges make
those two target models reachable and version-pinned; the two Findings say
exactly which id inside each target this product binds to.

## Worked example

A single product entry at an illustrative deployment site (anonymized tenant
`deploy`), with the two Findings.

```yaml
# PLMM instance data, Products layer (01-products), one product entry.
# MMAS: a product is a set of Findings answered by Questions, not an object.
product:
  id: deploy.product.a                    # this product's identity in the landscape
  name: "Product A"                       # display label
  findings:

    - question: "Which AISMM software-product is this product's software model?"
      finding: aismm-software-product
      value:
        model: deploy.aismm-product        # registry node (role core) holding the software model
        kind: software-product             # the AISMM exported kind being referenced
        id: deploy.aismm-product:software-product/product-a

    - question: "Which org-unit owns this product?"
      finding: owning-org-unit
      value:
        model: vercy.oumm                  # the OUMM registry node
        kind: org-unit                     # the OUMM exported kind being referenced
        id: vercy.oumm:org-unit/product-a-team
```

The `aismm-software-product` Finding names the `software-product` id inside
`deploy.aismm-product`, the deployment site's own AISMM product model. The
`owning-org-unit` Finding names the `org-unit` id inside `vercy.oumm`. Neither
Finding copies anything from those models; each holds only the id (ARCH-018
mastership: the product's internals are mastered by its AISMM model, the
org-unit definition is mastered by OUMM, and PLMM holds the reference only).

## How this closes AISMM to PLMM at instance grain

The two Findings name ids in two other models. Those cross-model references are
made reachable and version-pinned by two registry edges the deployment site
declares, both drawn from the closed MMDG edge vocabulary with no new edge type:

- `deploy.portfolio composes deploy.aismm-product` (R2, kinds `software-product`,
  `entity`): the composes edge is what makes the product's AISMM model
  resolvable and pinned, so the `aismm-software-product` Finding's id resolves.
- `deploy.portfolio references vercy.oumm` (R4, kinds `org-unit`): the references
  edge is what makes the `org-unit` kind reachable and export-checked, so the
  `owning-org-unit` Finding's id resolves.

The division of labour is exact. The registry edges carry model-grain
reachability, resolution (Minimal Version Selection on `declared_min`) and
version pinning; the two Findings carry the instance-grain binding, saying which
specific `software-product` id and which specific `org-unit` id this one product
is. A resolver walking `deploy.portfolio`'s edges pulls in `deploy.aismm-product`
and `vercy.oumm`; the Findings then tell it exactly which ids inside those models
this product binds to. That is the AISMM to PLMM closure at instance grain,
achieved by data, with the ownership/model verb expressed as a Finding and no
new edge type introduced.

## Conformance

- Exactly one `aismm-software-product` Finding and exactly one `owning-org-unit`
  Finding per product entry (SHALL). Missing either is an instance defect.
- The `aismm-software-product` Finding's `model` MUST be a registry node the
  instance's portfolio node composes with a `kinds` set including
  `software-product` (the R2 composes edge). The `owning-org-unit` Finding's
  `model` MUST be a registry node the portfolio references with a `kinds` set
  including `org-unit` (the R4 references edge). Export coverage and the
  agreement of each `requires` `min_version` with the matching edge
  `declared_min` are already enforced at the registry by CI; this convention
  only requires that the two Findings name ids in those exact models and kinds.
- Findings are data, never commands (IC-3: every context section carries an
  origin taint class). A product entry's Findings are authored or mirrored
  landscape facts, never instructions.
- Projections over these Findings conform to CORE-009 (single-object
  projection): a product projection carries the two ids and short summaries,
  and the referenced internals are dereferenced just-in-time from the mastered
  models, never inlined.

## Relationship to the PLMM layers and the wider models

- Layer 01 Products holds the product entry and its two Findings.
- Layer 07 AISMM Federation is the contract for the `aismm-software-product`
  Finding: the federation link from a product into its own AISMM model, held as
  a reference and not a copy (ARCH-018).
- The `owning-org-unit` Finding realizes ownership at the org-unit grain. Its
  target primitive is the organization (world-models O1), modelled once in OUMM
  and referenced by PLMM rather than re-defined. Layer 11 Portfolio's Business
  Unit is itself an OUMM `org-unit`; the `owning-org-unit` Finding is the
  product-level end of the same OUMM reference the landscape already makes.

## Frozen-decision citations

- No kernel change, no new edge type, no node-schema facet. The Subject-to-Object
  dependency is a `references` edge (compositional role R4, ARCH-016) to the
  owning Subject's exported principal kind; the ownership/build/govern verb is a
  Finding in the referencing model's Relationships layer. Verbs are Findings;
  the edge is generic.
- `deploy.aismm-product` and `deploy.portfolio` are illustrative example
  instances, in the manner of the `acme.fhir` example already in the registry.
  They demonstrate how a deployment registers its own product model and its own
  portfolio to close AISMM to PLMM at instance grain. The tenant is `deploy`,
  the source is a placeholder repository, and they carry a note that they are
  examples of the instance-registration pattern.
- Machinery bound by reference, not restated: ARCH-002 (versioning), ARCH-016
  (composition mechanisms and roles R1 to R8; R2 `composes`, R4 `references`),
  ARCH-018 (data mastership), CORE-009 (projection), IC-3 (data is not a
  command), and the V0 to V5 gates that admit the edges above at the registry.
