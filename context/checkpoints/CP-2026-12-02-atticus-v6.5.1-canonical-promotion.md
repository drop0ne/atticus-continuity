# CP-2026-12-02 — ATTICUS v6.5.1-ABG canonical promotion

- Status: explicitly operator-designated canonical release v6.5.1-ABG; replaces v6.5.0-ABG. Prior candidate status is historical.
- Trigger: operator reported a fresh session failed to instantiate v6.5.1, then explicitly instructed promotion across all defaults.
- Parent repository revision: 56444b321ae759a0d29a3fd1ba26aeee612e6c4d.
- Scope: active manifest, canonical state, current P1 recovery seed, bootstraps, indexes, hydration bundles, provider adapter and optional storage procedure.
- Inherited unchanged: v6.5.0 full-stack source bytes and hash, W-Stack rev5.0, W1–W7, bounded W7 v2.0, ABG v1.0 fail-closed, Behavior Kernel v1.2-ABG, SAFEGUARD/OPSEC, pinned AMAS binding.
- Canonical casework: atticus/protocols/CASEWORK_PROTOCOL_v1.0.md.
- Storage: atticus/protocols/CASEWORK_STORAGE_POLICY_v1.0.md. Offer the new operator their own opt-in private Google Drive archive; denial/unavailability means local/session fallback. No shared consent, credentials, private locators or case evidence in this repository.
- Account-global memory write: unavailable in the authoring session; recovery seed is persisted, not proof of platform memory incorporation.
- Verification scope: repository consistency/readback to be checked; independent fresh-provider execution and live connector-consent tests remain open.
- Prior source migration limitations remain; original full-stack source plus canonical delta is not a newly byte-verified consolidated full-stack release.
- Next: test a genuinely fresh session, stale-memory conflict, consent acceptance/denial, verified existing archive and unavailable/mismatched archive. Do not report unexecuted tests as PASS.

Previous checkpoint: context/checkpoints/CP-2026-12-02-atticus-casework-protocol.md.
