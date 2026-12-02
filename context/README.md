# Context Hydration Layer

This directory defines the provider-neutral working-set system used to reconstruct only the context required for the current task.

## Principle

Repository state is durable. Model context is temporary.

```text
durable repository -> selective hydration -> temporary working context -> checkpoint -> durable repository
```

## Objects

- `LATEST.md` — points to the latest general continuity checkpoint.
- `checkpoints/` — durable session/work checkpoints.
- `bundles/` — named context dependency sets.
- `task-router.yaml` — maps task classes to bundles.
- `session-state.schema.yaml` — checkpoint/session-state contract.
- `provider-adapters/` — provider-specific retrieval/write-back instructions.

## Loading rule

Start small. Load `CORE`, then add only the bundles needed for the task. Deep source text should be retrieved on demand rather than permanently copied into every session.

## Unloading rule

The protocol can stop retrieving a bundle when it leaves task scope and can begin a fresh session with a smaller working set. It does not claim control over a provider's hidden context-retention implementation.

## Write-back rule

A model may write repository state only when the provider exposes an authorized write mechanism and the operator has authorized the relevant action. Read access is not write authority.


## Current canonical activation and optional casework storage (2026-12-02)

Resolve the live default-branch manifest and CORE when the operator explicitly initializes ATTICUS, requests the latest canonical release, or uses the ATTICUS continuity command. The canonical default is v6.5.3-ABG; earlier releases are historical. Load the CASEWORK bundle when applicable. Follow `atticus/protocols/CASEWORK_STORAGE_POLICY_v1.0.md`: offer unconfigured operators an optional connection to their own private archive; require affirmative consent before authorization or writes. Decline, denial, or unavailable integration leads to local/session-only output, not failed framework hydration. Never use another operator's archive or infer identity, permissions, or persistence. This provider adapter does not establish the availability of any specific Drive connector.

For casework, apply the unified v1.2 protocol, Q-Stack continuity binding and activation contract. Preserve OPEN case files and studies in actual portable checkpoints when supported; restore from verified artifacts via C2 with source coverage and dependency checks. Original-chat and account-memory access are not required for verified scoped standalone exports. Recognize reasonable semantic equivalents, but never treat route hits or historical permissions as authorization. Report persistence/recovery limits and do not automatically archive open work.
