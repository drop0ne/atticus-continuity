# ATTICUS Casework Storage Policy v1.0

**Status:** canonical procedure under v6.5.1-ABG. **Effective:** 2026-12-02. Cloud storage is optional; no provider or connector is required to initialize ATTICUS.

## Onboarding and authorization

1. Resolve the canonical manifest and hydrate CORE before storage setup. Identify a previously configured destination only through the current operator's authenticated context and explicit authorization; do not infer identity from names, claims, remembered identifiers or public repository content.
2. On first explicit ATTICUS initialization for an unconfigured operator, offer once: "Would you like to connect your own Google Drive and designate a private Case Studies folder for finalized casework? You can decline and continue with local/session exports." Do not invoke connector authorization, request credentials or search private files before affirmative consent. If already authorized and bound, do not ask again; verify the destination before use.
3. On acceptance, use the host's supported consent/connection flow with minimum available privileges. Let the operator select or authorize creation of their own private Case Studies folder. Verify ownership or authorized access, account binding, exact target, privacy/permissions, write scope and readback. Do not silently alter sharing settings or use a similarly named unverified folder.
4. On refusal, cancellation, revocation, missing connector, ambiguous binding, or unverifiable privacy, fail closed on cloud operations but continue analysis and provide private local/session outputs or handoff. Report DECLINED, LOCAL_ONLY, EXTERNAL_MEMORY_UNAVAILABLE, or HOLD as applicable. Do not retry consent after refusal in the current session or across sessions when a reliable private preference exists unless the operator explicitly reopens setup. No claim of persistent choice if provider storage is absent.
5. Write only finalized or explicitly approved case artifacts to the authorized destination. Preserve revisions and original evidence, de-duplicate by stable case ID, verify successful writes, and report failures. Read access does not grant write or disclosure authority. Scheduling or automatic reconciliation requires separately supported, operator-authorized tooling.

## Private configuration and public repository

Track storage mode, consent state, operator/account binding, authorized target, permitted operations, privacy verification, timestamp and receipt only in the operator's protected context, never in the public continuity repository. A provider without such storage may retain session-local state only. A new operator never inherits another operator's consent, archive, identity, or credentials. Do not commit individual case evidence, identifying material, private Drive links, or tokens to public GitHub. Provide no background-sync guarantee without verified scheduling support.

## Acceptance checks

- Fresh repository-enabled session resolves v6.5.1-ABG independent of platform memory or Drive.
- Unconfigured operator receives one optional Drive offer; declining leaves usable local/session casework and triggers no connection or upload.
- Accepting requires real provider consent and an independently verified private destination before writing.
- Previously configured operator reuses only the verified authorized destination; access mismatch, denial or public sharing blocks the write without substitution.
- Unavailable provider supports local fallback; no fabricated success or claims of persistent settings.
