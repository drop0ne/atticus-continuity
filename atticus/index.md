# ATTICUS Index

This index makes the canonical ATTICUS framework addressable without treating a summary as a replacement for the full source.

## Current canonical release

- Canonical state record: `canonical/ATTICUS_v6.5.3-ABG_CANONICAL.md`
- Canonical AMAS component binding: `canonical/AMAS_v2.0_CANONICAL_BINDING.md`
- Stable source/module map: `source/ATTICUS_v6.5.0-ABG-source-map.yaml`
- Full source migration ledger: `../migration/source-ledgers/ATTICUS-v6.5.0-ABG-source-discovery.md`

The canonical AMAS binding pins `drop0ne/amas-spec` at commit `c997fa75981e3ccfe921ef7fbd6d3cae46913425`. Newer upstream commits do not automatically change the ATTICUS baseline.

## Source status

The complete v6.5.0-ABG specification has been located in the user-controlled Library as two Markdown and two DOCX candidates. Sampled sections strongly support textual equivalence, but exact byte identity and a full Library-to-repository diff remain unresolved.

Therefore:

```text
located source text != verified byte-identical archive
canonical summary != complete source preservation
sampled equivalence != complete diff
external upstream recency != canonical ATTICUS authority
```

## Stable section IDs

`ATTICUS-S01` through `ATTICUS-S31` map directly to the 31 documented sections of the v6.5.0-ABG full-stack specification. The source map is the machine-readable registry.

These IDs are retrieval addresses. They do not rewrite, reorder, or silently canonicalize the underlying source.

## Retrieval rule

For ordinary continuity, load the compact canonical state, the canonical AMAS binding, and `CORE` bundle.

For framework-level work, load the relevant source map and task-specific material. Retrieve the relevant full source section only when the task depends on exact wording or implementation detail.

For AMAS/AAB/AMCS implementation details, resolve the immutable external revision recorded by `canonical/AMAS_v2.0_CANONICAL_BINDING.md`; do not silently follow `amas-spec/main`.

For historical questions, use historical lineage records separately; older versions must not be allowed to silently override v6.5.3-ABG.

## Verification boundary

Do not mark ATTICUS source migration complete until:

1. exact source bytes are materialized;
2. SHA-256 hashes are recorded;
3. duplicate Markdown candidates are completely diffed;
4. DOCX package/text differences are classified;
5. the selected Markdown source is completely diffed against the repository representation;
6. any omissions or semantic deltas are explicitly reconciled.

The AMAS component binding is independently version-pinned and does not resolve the outstanding full ATTICUS source-migration verification boundary.

## Canonical casework and portable storage (2026-12-02)

- [Unified Casework Protocol v1.2](protocols/CASEWORK_PROTOCOL_v1.2.md) — canonical under v6.5.3-ABG.
- [v6.5.3-ABG canonical state](canonical/ATTICUS_v6.5.3-ABG_CANONICAL.md) — explicitly designated 2026-12-02.
- [Optional operator-scoped casework storage policy](protocols/CASEWORK_STORAGE_POLICY_v1.0.md).
- [Current global memory recovery seed](../context/memory/ATTICUS_P1_GLOBAL_MEMORY_SEED_v6.5.3-ABG.md).
- The v6.5.0 full-stack source map and byte-verified Markdown remain inherited source lineage; they are not current canonical selectors.
- [P1 memory recovery supplement](../context/memory/ATTICUS_P1_CASEWORK_SUPPLEMENT_v1.2.md).

- [Inherited Coercion, Control and Continuity v1.0](protocols/CASEWORK_PROTOCOL_v1.0.md) — mandatory domain supplement; unchanged.
- [Unified archive data contract](../schemas/casework-archive-v1.2.yaml).

- [Q-Stack casework continuity v1.0](protocols/CASEWORK_QSTACK_CONTINUITY_v1.0.md).
- [Continuity contract v1.0](../schemas/casework-continuity-v1.0.yaml) and [semantic activation contract](../context/casework-activation.yaml).
- Previous unified protocol v1.1, archive contract v1.1 and canonical release v6.5.2-ABG remain historical and unchanged.
