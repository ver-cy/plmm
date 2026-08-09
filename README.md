# PLMM: the Product Landscape Meta-Model

<p align="center">
  <a href="./LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/License-Apache_2.0-blue.svg"></a>
  <img alt="PLMM version 0.2.0" src="https://img.shields.io/badge/PLMM-v0.2.0-1f6feb.svg">
  <img alt="Spec status: draft" src="https://img.shields.io/badge/status-draft-orange.svg">
  <a href="https://github.com/orkestron-ai/software-meta-model"><img alt="Composes AISMM" src="https://img.shields.io/badge/composes-AISMM-7c5cff.svg"></a>
</p>

<p align="center">
  <em>A Landscape (Level-2) meta-model of the whole product landscape, in the Vercy meta-model family.</em>
</p>

## Contents

- [What is PLMM?](#what-is-plmm)
- [Position in the three-level architecture](#position-in-the-three-level-architecture)
- [What PLMM answers, what AISMM answers](#what-plmm-answers-what-aismm-answers)
- [The key idea: a federated graph](#the-key-idea-a-federated-graph)
- [The eleven layers](#the-eleven-layers)
- [Hierarchy inside, edges outside](#hierarchy-inside-edges-outside)
- [Composition: the MMDG manifest](#composition-the-mmdg-manifest)
- [Semantic routing: the landscape's contribution to kernel routing](#semantic-routing-the-landscapes-contribution-to-kernel-routing)
- [Layer document model](#layer-document-model)
- [Instantiating PLMM](#instantiating-plmm)
- [What PLMM is not](#what-plmm-is-not)
- [Status and versioning](#status-and-versioning)
- [License](#license)

## What is PLMM?

**PLMM (Product Landscape Meta-Model)** is a structured, Git-native,
human-readable and machine-readable way to describe an entire **portfolio of
products** as one connected system.

Where [AISMM](https://github.com/orkestron-ai/software-meta-model) models a
*single* software product in full context, PLMM models the **landscape between
products**: which products exist, who owns them, which teams develop them,
which business processes cross several systems, which dependencies exist
between products, which AISMM models must be loaded for a given analysis, and
how changes propagate across the landscape.

In simple terms:

```text
AISMM = full structured context of ONE product
PLMM  = full structured context of the PRODUCT LANDSCAPE (many products + how they relate)
```

PLMM does not replace AISMM and does not duplicate a product's internal
description. It is designed to be stored in Git, reviewed like code, used by
humans, and traversed by AI agents that need to know *which* products and
*which* product models a task touches.

"PLMM" is a display alias. The normative identity of this model is its
publisher-prefixed registry id (`vercy.plmm`) plus its Canonical Semantic
Name and Namespace per ARCH-003, versioned per ARCH-002, with a Semantic
Fingerprint computed per ARCH-009.

---

## Position in the three-level architecture

PLMM is a **Landscape model**: a Level-2 meta-model in the three-level
architecture defined by ELMM, the semantic composition kernel of the
enterprise landscape.

```text
Level 3  ELMM      the kernel: identity, the composition graph (MMDG),
                   write-path governance, task-to-context resolution,
                   integration, navigation. It governs the graph and
                   holds no composes edges of its own.
Level 2  PLMM      a Landscape model: composes Core models around ONE
                   business area, here the product landscape
Level 1  AISMM,    Core models: independently owned, independently
         others    versioned domain knowledge
```

The kernel governs the graph and resolves compositions; Landscape models
compose Core models; Core models own their domain facts. The kernel itself
holds no `composes` edges toward any domain model. PLMM's place among other
models is therefore not a fixed hierarchy but a set of typed, versioned edges
in the **Meta-Model Dependency Graph (MMDG)**, declared in
[`composition.yaml`](./composition.yaml) and explained
[below](#composition-the-mmdg-manifest).

Any list of Core or Landscape models in this document is **illustrative and
non-normative**. The normative set is whatever the registry holds.

---

## What PLMM answers, what AISMM answers

AISMM answers: **"how is one specific product built?"**

PLMM answers: **"how is the company's product ecosystem built, and how do the
products interact?"**

Concretely, PLMM gives you:

- which products exist, and who owns them
- which teams develop them
- which business processes cross several systems
- which dependencies exist between products
- which AISMM models must be loaded for an analysis
- how changes propagate across the landscape

A single product is well described by AISMM. But an organization rarely has
one product; it has a landscape: many products owned by different teams,
dependencies and data flows between them, capabilities that are shared,
duplicated or missing, processes that span several products at once, and
products replacing or deprecating one another over time. Without a landscape
model this knowledge lives in people's heads, slide decks and stale diagrams.
PLMM makes it explicit, versioned and queryable, the same way AISMM does for a
single product.

Everything in PLMM is expressed with five core entities:

| Entity | What it represents |
|--------|--------------------|
| **Product** | A business and technical asset in the landscape (identity, lifecycle, ownership). |
| **Product Relationship** | A typed edge between products: dependency, integration, event or data flow. |
| **Capability** | A business capability, mapped to the product(s) that realize or share it. |
| **Cross-Product Process** | A process that spans several products and the models it needs. |
| **AISMM Reference** | A federation link from a product into its own AISMM model. |

---

## The key idea: a federated graph

PLMM is not just a product registry. It is the **federated graph** of the
company's product landscape. AISMM covers a product's internals; PLMM covers
the links between products, processes and business capabilities, and the
routing of context for Full-Context Development (FCD).

```text
        +----------------------------- PLMM -----------------------------+
        |  product registry . relationship graph . capabilities .        |
        |  processes . operations . governance . routing . portfolio     |
        +-------+-------------------+-------------------+----------------+
                | federates         | federates         | federates
            +---v---+           +---v---+           +---v---+
            | AISMM |           | AISMM |           | AISMM |   <- one per product
            | prod A|           | prod B|           | prod C|
            +-------+           +-------+           +-------+
```

Federation follows the data-mastership rule of ARCH-018: each product's AISMM
is the source of truth for that product's internals, and PLMM holds only
landscape-level facts and **references** into each AISMM, never a copy. The
[AISMM Federation layer](./07-federation/aismm-federation.layer.md) is the
contract for those references.

---

## The eleven layers

PLMM is organized as **eleven layers**, each answering a distinct set of
questions about the landscape. Layers are folders; each holds one or more
`*.layer.md` documents. The layer set is unchanged since v0.1.0.

| # | Layer | Purpose |
|---|-------|---------|
| 01 | [Products](./01-products/product-profile.layer.md) | Catalog of the company's products: name, purpose, product type, group, lifecycle, criticality, runtime environments, owners. Answers: what is this product, why does it exist, who owns it. |
| 02 | [Relationships](./02-relationships/product-relationships.layer.md) | The dependency graph between products: integrations, dependencies, data flows, events. Enables change-impact and failure-impact analysis. |
| 03 | [Capabilities](./03-capabilities/capability-landscape.layer.md) | Catalog of business capabilities: which products realize which capabilities and how they relate. |
| 04 | [Processes](./04-processes/cross-product-processes.layer.md) | Processes crossing several products: the full path of a business process through the system landscape. |
| 05 | [Operations](./05-operations/operations.layer.md) | Infrastructure, FQDN, VLAN, data centers, monitoring, incidents, backup, SLA: the operational picture of each product. |
| 06 | [Governance](./06-governance/governance.layer.md) | Responsibility and management: Product Owner, Business Owner, Engineering Owner, teams, risks, compliance requirements. |
| 07 | [AISMM Federation](./07-federation/aismm-federation.layer.md) | Links a product to its AISMM: versions, repositories, exported projections, meta-model coverage. |
| 08 | [Change and Evolution](./08-change/change-evolution.layer.md) | History of significant changes, migrations, product replacements, decommissioning management. |
| 09 | [Consistency and Trust](./09-consistency/consistency-trust.layer.md) | Coverage, reliability, data sources, validation results: how much the information can be trusted. |
| 10 | [Semantic Routing](./10-semantic-routing/semantic-routing.layer.md) | The key mechanism for AI agents: publishes the declared routing hints that determine which AISMM models must be loaded to answer a specific question or analyze a process. |
| 11 | [Portfolio Landscape](./11-portfolio/portfolio-landscape.layer.md) | The hierarchy Business Unit -> Product Group -> Product -> AISMM: landscape analysis at the business-direction level. |

The machine-readable index of these layers, with kind rules for layer
documents, is the repository traversal manifest
[`manifest.yaml`](./manifest.yaml), conformant to ARCH-017.

The eleven layer documents themselves, together with `LICENSE` and `NOTICE`,
are pre-existing v0.1.0 files carried forward unchanged; the v0.2.0 drop adds
only the manifests and the migration note.

---

## Hierarchy inside, edges outside

Two different structural statements coexist in PLMM, and it matters which one
you are reading:

**Inside the landscape**, the Portfolio layer keeps the business hierarchy:

```text
Business Unit
 â””â”€ Product Group
     â””â”€ Product
         â””â”€ AISMM   (the product's own full-context model)
```

This hierarchy is a *fact about the portfolio* and it is retained in
[layer 11](./11-portfolio/portfolio-landscape.layer.md) exactly as before.

**Across models**, PLMM's position is **not** a fixed hierarchy. Earlier
drafts framed the architecture as one strict chain,
`Enterprise Landscape -> PLMM -> Product -> AISMM`. That chain is superseded:
the cross-model position of PLMM is expressed as typed, versioned **MMDG
edges** declared in [`composition.yaml`](./composition.yaml). PLMM composes
AISMM; other Landscape models may compose the same Core models; the kernel
resolves whatever the graph actually declares. Nothing about PLMM's internal
substance changed under this reframe.

---

## Composition: the MMDG manifest

PLMM declares its dependencies as MMDG edge records in
[`composition.yaml`](./composition.yaml). This file is the model-side
declaration; the registry's edge records are derived from it at registration.
The vocabulary and record shape are fixed by the kernel profile as a delta
over ARCH-016 (composition mechanisms and compositional roles):

- **Edge types**: `composes`, `references`, `masters-link` (always by
  reference to the ARCH-018 mastership register, never as a free graph edge),
  `deprecated-in-favor-of`.
- **Record shape**: `{from, to, edge_type, declared_min, version_range?,
  compositional_role, contract_ref?, fingerprint_at_registration,
  declared_by, observed_at}`. `declared_min` is the sole resolver input;
  `version_range` is an optional publish-time validation predicate;
  `compositional_role` binds to the ARCH-016 role vocabulary (R1-R8), is
  required on `composes` edges, and never repeats the edge type. A
  `references` edge additionally names the exported `kinds` it references,
  so export coverage is mechanically checkable.
- **Node identity**: publisher-prefixed registry id plus Canonical Semantic
  Name plus Namespace (ARCH-003) plus version (ARCH-002); the semantic pin is
  the Semantic Fingerprint per ARCH-009, never a byte hash.
- **Node role**: `landscape`, from the triad `core | landscape | kernel`.
  The node-level `role` triad and the edge-level `compositional_role` answer
  different questions and both exist, reconciled.

What PLMM v0.2.0 declares:

| Edge | Target | Notes |
|------|--------|-------|
| `composes` | `orkestron.aismm` | The product-internals Core model. `declared_min: "3.1.0"`, `compositional_role: R2` (ARCH-016). |
| `references` | `vercy.apmm` | The public Core meta-model for professional intelligence; referenced kinds `role` and `task`; `declared_min: "0.1.0"`. Its restricted-access source specification is recorded as provenance in its registry entry. |
| anticipated (no edge) | adjacent Core domains | Placeholder aliases (`vmm`, `kmm`, `smm`) are recorded as **non-normative commentary** in `composition.yaml`, never as edge records: the admission gate rejects dangling endpoints, and these ids carry no meaning until their Model Registration Records exist. Their expansion and scope are fixed by the registry, not by this document. |

Two rules govern how these declarations are consumed:

1. **Resolution is Minimal Version Selection.** The resolver input is
   `declared_min` only; the resolved version of each model is the per-model
   maximum of declared minimums across the composition. Major versions are
   distinct registry identities (`aismm@4` beside `aismm@5`), so a landscape
   under migration can compose both side by side.
2. **Ranges are validation predicates, not resolver inputs.** A declared
   `version_range` is enforced at publish time by the validation gates
   (V0-V5): a violated range blocks registration or composition. It never
   steers resolution.

A resolved composition is pinned by a **Twin Composition Snapshot**: per
resolved model, `{registry id, version, Semantic Fingerprint}`. Consumers hold
the snapshot, not the graph.

---

## Semantic routing: the landscape's contribution to kernel routing

The [Semantic Routing layer](./10-semantic-routing/semantic-routing.layer.md)
is where PLMM plugs into the kernel's runtime. Task-to-context resolution is
owned by the ELMM resolver, not by PLMM; what PLMM contributes is **declared
routing hints**: the trigger predicates published in the `routing_hints`
field of PLMM's Model Registration Record, together with the entry points,
expansion rules and traversal policies documented in this layer, which tell
the resolver which products, and therefore which AISMM models, a question or
process touches.

The flow, end to end:

1. A task descriptor (purpose, requester identity, referenced entities,
   budget) reaches the resolver.
2. The resolver matches the descriptor against the `routing_hints` trigger
   predicates declared on registered nodes, consults the entry points and
   traversal policies this layer publishes, walks the MMDG and the product
   relationship graph, and follows AISMM Federation references.
3. It emits a **context pack**: `task_ref`, `member_projections[]`,
   `coverage_statement`, `version_pins` as
   `[{id, version, semantic_fingerprint}]`, `provenance`, `observed_at`,
   `max_tokens`, `exclusions`, `requester_identity`, `purpose`.

Member projections conform to CORE-009 (projection) and CORE-012 (virtual
projection); multi-model views are composite assemblies of individually
conformant member projections. Seven context rules bind the pack: single
anchor, minimal-sufficient, projections not objects, provenance plus pins,
least privilege, no secrets, and just-in-time dereference (identifiers plus
short summaries, detail pulled on demand).

This keeps agent context scoped and explainable: the landscape declares what
can be reached, the kernel decides what is loaded, and you can trace why.
Policy conflicts across composed models are adjudicated per ARCH-014.

---

## Layer document model

Every layer document is plain Markdown and follows the same shape, so humans
and parsers read it the same way:

```markdown
# <Layer name>

## Purpose
<what this layer captures, in one or two sentences>

## Questions
<the concrete questions this layer answers>

## Blocks / Structure
<the named blocks or fields the layer is composed of>
```

Keep landscape *facts and references* here; keep product *internals* in that
product's AISMM (that boundary is the ARCH-018 mastership rule applied to this
repository). When a layer is intentionally not filled yet, say so explicitly
rather than leaving it blank.

---

## Instantiating PLMM

PLMM is a **specification**, not a package to install. A company instantiates
it as a Git repository:

1. **Create a repository** with the eleven layer folders (`01-products/`
   through `11-portfolio/`) and copy the layer document skeletons.
2. **Fill the Products layer first.** A registry of products with owners is
   already useful on its own; every other layer attaches to it.
3. **Add Relationships and AISMM Federation next.** These two layers turn the
   registry into a graph and connect it to the product models.
4. **Add the manifests**: a `manifest.yaml` (ARCH-017 traversal) and a
   `composition.yaml` (MMDG edges) scoped to your instance.
5. **Register the instance** with a Model Registration Record in the registry
   repository, under its own publisher-prefixed registry id (the form
   `vercy.plmm` uses), with discovery metadata per FED-013 and mastership
   declared per ARCH-018. Registration is validated by the V0-V5 gates; the
   federation handshake and boundary threat model are FED-011 and FED-012.
6. **Operate it Git-natively.** Synchronization in v0.x is `git pull`; there
   are no long-running services. The default write path into the landscape is
   propose-only: changes arrive as governed change requests (pull requests)
   routed to the owners the Governance layer names.

Folders are layers, documents are Markdown, references into product AISMM
repositories are links rather than copies, and history is the landscape's
evolution. This makes the landscape model versioned, auditable and mergeable,
the same properties AISMM gives a single product.

Two instances of PLMM in the public shape exist today, both on the v0.1.0
layer layout, which migrates to v0.2.0 without content change (see the
[migration note](./MIGRATION-v0.1-to-v0.2.md)).

---

## What PLMM is not

- It is **not** a replacement for AISMM: it composes and references it.
- It is **not** a copy of product internals: only landscape facts and links,
  per ARCH-018 mastership.
- It is **not** the kernel: identity, the composition graph, write-path
  governance and task resolution are ELMM's responsibilities; PLMM is one
  Landscape node in that graph.
- It is **not** a CMDB lock-in or a diagramming tool: it is a Git-native,
  AI-readable knowledge model.
- It is **not** a runtime: execution lives in the products themselves.

---

## Status and versioning

PLMM is a **draft (v0.2.0)**. The v0.2.0 reframe positions PLMM as a Level-2
Landscape model in the Vercy family and adds the MMDG composition manifest;
the eleven layers and their questions are unchanged from v0.1.0, so existing
instances remain valid. See [CHANGELOG.md](./CHANGELOG.md) and
[MIGRATION-v0.1-to-v0.2.md](./MIGRATION-v0.1-to-v0.2.md).

Versioning follows ARCH-002. Field-level schemas for layer blocks, an instance
registry format, consistency rules and validation tooling are the next steps,
gated on real consumers rather than dates. Feedback and proposals are welcome
via issues and pull requests.

---

## License

Licensed under the [Apache License 2.0](./LICENSE). See [NOTICE](./NOTICE).

PLMM is part of the Vercy meta-model family: a Landscape model that composes
[AISMM](https://github.com/orkestron-ai/software-meta-model) (per product) and
supplies routing hints to the enterprise composition kernel. The machinery it
binds to (ARCH-002, ARCH-003, ARCH-009, ARCH-014, ARCH-016, ARCH-017,
ARCH-018, FED-011 through FED-014, CORE-009, CORE-012, V0-V5) is defined by
the Vercy Meta-Universe standard and adopted here by reference.
