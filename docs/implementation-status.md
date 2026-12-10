# Memory implementation history and status

[Overview](../README.md) · [Engineering case study](memory-engineering.md)

Read-only source/history review: **9 December 2026**. This ledger preserves distinctions that the narrative depends on. No private source repository, extension installation, provider, browser model, or user conversation was modified or executed for this publication.

## Evidence layers

| Layer | Inspected source | What it supports |
| --- | --- | --- |
| Original concept | Public `MeMMapruResearch` proposal documents | Capture, candidate review, local-first storage and user-control design intent; not executable evidence |
| Context-insertion milestone | Private `MemMapRuExtension` commit `5ff31ba`, 30 January 2026 | Committed context-insertion implementation and historical development milestone |
| Later extension snapshot | Private `MemMapRuExtension` commit `ff33397`, 1 February 2026 | Manifest V3 capture/storage/context modules and browser-local model integration |
| Development notes | Phase 3 implementation notes and Phase 4 conclusion/plan at that snapshot | Historical reports of local suggested/active context, persistence, extraction, and on-send operation |
| Server-side application | Published KalRu source-backed architecture and implementation ledger | Ruru canonical conversations, structured context, provenance, corrections, and bounded learning; a separate implementation |

## Implemented extension surfaces

- `manifest.json`: storage permission and content-script module composition.
- `store.js`: normalized turn merging, stable identities, thread/origin scope, session persistence/clearing, storage/runtime failure handling.
- `memoryState.js`: separately persisted selected-item identifiers and metadata.
- `contextState.js`: suggested, active, and dismissed context operations and persistence.
- `captureOnSend.js`: send-cycle coordination, capture finalization, candidate/context updates; includes initial default memory selection in some states.
- `contextInBoxOnSend.js`: context-block composition/insertion and duplicate-block protection.
- `contextExtract.js`, model and rule extractors: model-first extraction with rule fallback.
- `webllm.js`: lazy browser-model initialization; supported hardware and model acquisition remain dependencies.

These are source selectors, not copied implementation. Exact extraction instructions, scoring heuristics, private constants, and conversation content are excluded.

## Qualification and architectural boundaries

The Phase 4 README's “released” wording is treated here as a local development milestone. A Chrome Web Store release, current browser compatibility pass, maintained hosted service, shared memory backend, and current operational deployment were not established. Historical notes are reports, not a new test run.

The first proposal avoided automatic injection, while later source contains on-send insertion. The existence of user controls does not imply an individually approved retention decision for every item; the default-selection behavior is retained above. Browser-local model inference is not a claim of offline operation from installation.

The extension and KalRu/Ruru use separate stores and trust boundaries. Similar design principles do not establish source migration or end-to-end integration. Optional vector interfaces and model-backed extraction in the broader runtime are documented at their actual implementation/deployment scope in [KalRu's status ledger](https://github.com/abhichkrbrty/Kala-Engine/blob/main/docs/implementation-status.md).

## Reproducibility and public checks

No extension source is distributed, so this repository is not an installation package. The published diagrams and documentation can be checked with `python3 tools/check_docs.py`; CI also renders Mermaid in light/dark themes and scans the public content/history for secrets. Those checks validate this publication, not the private extension's runtime behavior.
