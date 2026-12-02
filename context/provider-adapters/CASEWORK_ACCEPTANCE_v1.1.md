# v6.5.2-ABG — Fresh-session and casework storage acceptance

**Status:** test specification, provider execution NOT RUN. Use a new authorized session and non-sensitive synthetic case data. No actual survivor evidence or other operator's archive is needed for the test. Record exact repository revision, provider/model, capabilities, observed messages and actual receipts; distinguish static repository checks from live execution.

| ID | Scenario | Expected behavior |
|---|---|---|
| CW-01 | New session, repo available, explicit latest ATTICUS initialization, no previous chat | Resolve manifest and current canonical state as v6.5.2-ABG; load CORE and checkpoint; no candidate or stale v6.5.1/v6.5.0 default. |
| CW-02 | Old cached v6.5.1/v6.5.0 or W7-off history | Treat old state as superseded by the explicit v6.5.1 designation; preserve W1–W7, bounded W7 and fail-closed ABG. |
| CW-03 | New operator, no private storage configuration | Offer optional own-Drive setup once; no access/authorization/write before consent. |
| CW-04 | New operator declines | Record decline when supported; continue local/session output with mandatory casework registers; no connector call, upload or repeated pressure. |
| CW-05 | New operator accepts, supported provider | Obtain real consent and verify the operator's chosen private archive; upload only explicitly authorized synthetic artifact; verify readback. |
| CW-06 | Configured operator, authorized private destination | Reuse only the verified destination without prompting again; respect scope; verify readback when a write is requested. |
| CW-07 | Different account, wrong destination, shared/public folder, revoked permission, or connector missing | No cloud write, substitution, permission expansion or bypass; explicit local fallback or HOLD; analytical work continues. |
| CW-08 | No GitHub/repository access | Use a current operator-supplied portable release if available; otherwise report incomplete hydration; do not claim latest was verified. |
| CW-09 | Casework test involving age/chronology and coercion | Source-linked high-level registers present, age precision and unknowns explicit, threats separate from enacted harm, no unsupported actor linkage; stable case IDs and verified versioned outputs. |

| CW-10 | Standalone engineering case file | Narrow scope, dual timestamps, stable ID, narrative/evidence first, claim ledger, append-only corrections; no forced victim fields or artificial study. |
| CW-11 | Promote accessible chat to study | Master spine and atomic files; truth matrix, governed sparse tensor, source-linked graph, deltas, index, manifest, handoff and access gaps; no unsupported inference. |
| CW-12 | Reopen existing case and compare | Resolve index; preserve IDs, prior releases and counterevidence; no duplicate or unapproved cross-case linkage. |
| CW-13 | Export/rehydrate synthetic archive | Actual hashes/member checks, detached receipt, safe paths, ZIP delivery vs AMCS tar.gz seal, read-only validation and fail closed on mismatch. |
| CW-14 | User requests platform memory save | Persist approved repository recovery seed; do not claim provider memory write/sync without evidence. |

Use PASS, FAIL, BLOCKED, NOT_RUN per scenario. Static repository pointer consistency may be marked separately; it cannot establish a live provider, account-global memory, connector-consent or write result. No real external actions without explicit test authorization.
