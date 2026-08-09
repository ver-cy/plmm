# Changelog

All notable changes to the PLMM specification. Versioning follows ARCH-002.

## 0.2.0 - 2026-08-09

The Vercy Landscape reframe. Draft status retained.

### Changed
- PLMM repositioned as a **Landscape (Level-2) model** in the ELMM three-level
  architecture (Core models, Landscape models, kernel), published in the
  Vercy meta-model family. The kernel governs the graph and resolves
  compositions; it holds no composes edges of its own.
- Normative identity fixed as the publisher-prefixed registry id
  `vercy.plmm` plus Canonical Semantic Name and Namespace (namespace `plmm`);
  "PLMM" is a display alias.
- The strict cross-model chain `Enterprise Landscape -> PLMM -> Product ->
  AISMM` replaced by the MMDG statement: PLMM's cross-model position is a set
  of typed, versioned edges, not a fixed hierarchy. The business hierarchy
  Business Unit -> Product Group -> Product -> AISMM is retained unchanged
  inside layer 11 (Portfolio Landscape).
- The Semantic Routing layer repositioned as the landscape's contribution to
  kernel routing: it publishes declared routing hints (the `routing_hints`
  trigger predicates on the Model Registration Record plus this layer's entry
  points and traversal policies); task-to-context resolution and context-pack
  emission belong to the kernel resolver.
- Spec text now binds to the Vercy Meta-Universe machinery by exact reference
  (ARCH-002, ARCH-003, ARCH-009, ARCH-014, ARCH-016, ARCH-017, ARCH-018,
  FED-011..014, CORE-009, CORE-012, V0-V5) instead of restating it.
- README fully rewritten; all Core and Landscape enumerations declared
  illustrative and non-normative (the normative set is the registry).

### Added
- `composition.yaml`: the MMDG composition manifest, the model-side
  declaration from which registry edge records are derived at registration.
  Composes `orkestron.aismm` (`declared_min: "3.1.0"`,
  `compositional_role: R2` per ARCH-016); references `vercy.apmm`
  (referenced kinds `role` and `task`, `declared_min: "0.1.0"`). Edge records
  carry `{from, to, edge_type, declared_min, version_range?,
  compositional_role, contract_ref?, fingerprint_at_registration,
  declared_by, observed_at}`. Anticipated bindings to adjacent Core domains
  (`vmm`, `kmm`, `smm`) are recorded as non-normative commentary only, never
  as edge records, until those models register. Minimal Version Selection
  resolution over `declared_min`; declared ranges act only as publish-time
  V-gate predicates.
- `manifest.yaml`: the ARCH-017 traversal manifest (bootstrap pointer, the
  eleven layer directories in canonical order, kind rules for `*.layer.md`).
- `MIGRATION-v0.1-to-v0.2.md`: migration note for spec readers and instance
  maintainers.

### Unchanged
- The eleven layers, their directory names, purposes, questions and document
  shape; the five core entities; the federation rule (references, never
  copies). The layer documents, LICENSE and NOTICE are pre-existing v0.1.0
  files carried forward unchanged. v0.1 instances remain valid without
  content changes.

## 0.1.0 - 2026-06-22

Initial public draft.

### Added
- The eleven-layer structure (`01-products/` through `11-portfolio/`) with one
  `*.layer.md` document per layer (Purpose / Questions / Blocks or
  Structure).
- The five core entities: Product, Product Relationship, Capability,
  Cross-Product Process, AISMM Reference.
- The federated-graph framing: AISMM covers a product's internals, PLMM
  covers the links between products, processes, capabilities and context
  routing.
- README describing the layer model, the repository-native design and the
  agent entry flow.
- Apache-2.0 license and NOTICE.
