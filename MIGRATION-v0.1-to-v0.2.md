# Migrating PLMM from v0.1 to v0.2

This note is for maintainers of PLMM instances created on the v0.1.0 layer
layout, and for readers of the v0.1.0 spec text. The short version: **the
layer set is unchanged, v0.1 instances remain valid as they are**, and the
changes are positional and declarative, not structural.

The eleven layer documents, `LICENSE` and `NOTICE` are pre-existing v0.1.0
files carried forward unchanged; the v0.2.0 drop adds only the two manifests,
this note and the changelog entry.

## What changed

### 1. Family home: Vercy

PLMM v0.2.0 is published as part of the **Vercy meta-model family**. The spec
now binds to the Vercy Meta-Universe machinery by exact reference (ARCH-002
versioning, ARCH-003 naming, ARCH-009 semantic fingerprint, ARCH-014 policy
consistency, ARCH-016 composition, ARCH-017 traversal and layout, ARCH-018
data mastership, FED-011 through FED-014 federation, CORE-009 and CORE-012
projections, V0-V5 validation) instead of restating any of it. "PLMM" is a
display alias; the normative identity is the publisher-prefixed registry id
`vercy.plmm` plus the Canonical Semantic Name and Namespace.

### 2. Landscape reframe: PLMM is a Level-2 Landscape model

PLMM is now explicitly a **Landscape (Level-2) model** in the three-level
architecture of ELMM, the semantic composition kernel of the enterprise
landscape: Core models (Level 1) own domain knowledge, Landscape models
(Level 2) compose Core models around one business area, and the kernel
(Level 3) governs the graph and resolves compositions; the kernel holds no
`composes` edges of its own. PLMM is the Landscape model of the product
business area. Its substance (the five core entities, the eleven layers, the
federated-graph idea) is unchanged by the reframe.

### 3. The strict hierarchy line is replaced by the MMDG statement

v0.1.0 framed the architecture as one strict chain:

```text
Enterprise Landscape -> PLMM -> Product -> AISMM   (superseded)
```

v0.2.0 replaces that cross-model chain with the **Meta-Model Dependency Graph
(MMDG)** statement: PLMM's position among other models is a set of typed,
versioned edges (`composes`, `references`, `masters-link`,
`deprecated-in-favor-of`), declared in `composition.yaml`, not a fixed
hierarchy.

Note the scope of this change carefully: the **business hierarchy inside the
landscape** (Business Unit -> Product Group -> Product -> AISMM) is a fact
about the portfolio and is retained unchanged in layer 11
(`11-portfolio/portfolio-landscape.layer.md`). Only the *cross-model*
architectural chain is superseded.

### 4. MMDG composition manifest added

A new file, [`composition.yaml`](./composition.yaml), declares PLMM's MMDG
edges as the model-side declaration from which the registry's edge records
are derived at registration. It **composes** `orkestron.aismm` (with
`declared_min: "3.1.0"` and `compositional_role: R2` per ARCH-016) and
**references** `vercy.apmm` (referenced kinds `role` and `task`,
`declared_min: "0.1.0"`). Each edge record carries
`{from, to, edge_type, declared_min, version_range?, compositional_role,
contract_ref?, fingerprint_at_registration, declared_by, observed_at}`.
Anticipated bindings to adjacent Core domains (placeholder aliases `vmm`,
`kmm`, `smm`) are recorded as **non-normative commentary only**, never as
edge records, because the admission gate rejects dangling endpoints and those
models are not yet registered. Version resolution is Minimal Version
Selection over declared minimums; declared version ranges act only as
publish-time validation predicates enforced by the V-gates, and major
versions are distinct registry identities.

### 5. Traversal manifest added

A new file, [`manifest.yaml`](./manifest.yaml), is the ARCH-017 traversal
manifest: it lists the eleven layer directories in canonical order, declares
kind rules for `*.layer.md` documents, and names the bootstrap entry point.

### 6. Semantic routing repositioned as hint publishing

The Semantic Routing layer (layer 10) no longer claims to *be* the router.
Task-to-context resolution belongs to the kernel resolver; layer 10 publishes
the **declared routing hints**: the `routing_hints` trigger predicates on
PLMM's Model Registration Record, plus the entry points, expansion rules and
traversal policies the resolver consumes, and the resolver emits the context
pack. The layer document itself is unchanged; only its positioning in the
spec text is.

## What did NOT change

- The **eleven layers**, their directory names (`01-products/` through
  `11-portfolio/`), their purposes and their questions.
- The **layer document shape** (Purpose / Questions / Blocks or Structure).
- The **five core entities**: Product, Product Relationship, Capability,
  Cross-Product Process, AISMM Reference.
- The **federation rule**: PLMM holds landscape facts and references into each
  product's AISMM, never copies.
- The **license**: Apache-2.0.

## What an instance maintainer must do

Nothing is mandatory. A v0.1.0 instance is a valid v0.2.0 instance as it
stands, because the layer set and document shape did not change.

Recommended, when convenient:

1. Copy `manifest.yaml` into the instance and adjust the model id (instances
   register under their own publisher-prefixed registry ids).
2. Add a `composition.yaml` scoped to the instance, declaring which AISMM
   versions the instance actually composes (its `declared_min` values).
3. When the registry accepts instance records, file a Model Registration
   Record so the instance becomes a resolvable MMDG node.

Both known public-shape instances are on the v0.1.0 layout and migrate this
way, with no content changes.
