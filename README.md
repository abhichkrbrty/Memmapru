# MemMapRu

**Application memory, context selection, and continuity across conversations**
Research and engineering by [Abhi Chakraborty](https://github.com/abhichkrbrty).

A long conversation can contain useful preferences, corrections, and decisions without giving an application a dependable way to use them later. Saving more messages does not solve that problem by itself. The application still has to decide what to retain, how to scope it, and when to apply it.

I began MemMapRu by exploring that gap in a browser extension: capture conversation turns, persist them locally, expose memory and context controls, and make selected context visible in the next message. The work made continuity an explicit application responsibility. It also provides an early example of the history/context/authority distinctions that matter in the later KalRu and Ruru architecture.

[Memory engineering case study](docs/memory-engineering.md) · [Implementation history and status](docs/implementation-status.md) · [KalRu/Ruru persistent context](https://github.com/abhichkrbrty/Kala-Engine/blob/main/docs/memory-and-context.md).

<a id="memmapru--historical-memory-system-design"></a>
<a id="verified-related-implementation"></a>

## From a conversation log to usable context

The original proposal separated raw conversation capture from candidate memories and from the context a user chose to apply. The committed prototype developed that into distinct persisted state: turns, memory selections, suggested context, active context, and dismissed candidates. A visible context block could then be inserted into the composer on send.

That separation matters when information changes. A suggestion can be dismissed without deleting the conversation that produced it. An active item can be removed without pretending the earlier message never existed. The source also contains initial default memory selection, so the design should not be read as a guarantee that every retained item always required an individual approval click.

```mermaid
flowchart TB
    T[Conversation turns captured from the page] --> L[Browser-local session storage]
    L --> M[Memory candidates and selection state]
    L --> X[Context extraction]
    X --> S[Suggested context]
    S --> A[Active context]
    S --> D[Dismissed suggestions]
    M --> C[Visible context block on send]
    A --> C
    U[User controls] --> M
    U --> A
    U --> D
```

*The browser prototype stores turns, selections, and context states separately. This is a local extension flow, not a diagram of a deployed shared memory service.*

Later work added browser-local model extraction using WebLLM, with a rule-based fallback in the extraction path. This explored a useful division of responsibility: a model could propose context, while explicit state and interface controls governed how that context was retained and applied.

## How this connects to KalRu and Ruru

The later runtime addresses continuity inside an authenticated application rather than a page extension. Ruru stores canonical conversations and structured personal context in PostgreSQL, records provenance and corrections, and separates inferred candidates from direct user statements. A bounded learner can update context after response delivery without making that update a prerequisite for the answer.

These are **separate implementations with different storage and trust boundaries**. The extension is not asserted to have been migrated into, or deployed as a service within, KalRu. Their architectural connection is the treatment of memory as managed application state rather than an unstructured transcript or a claim of model training.

[Explore the memory case study](docs/memory-engineering.md) for the design progression, or [follow an application request through KalRu/Ruru](https://github.com/abhichkrbrty/abhichkrbrty/blob/main/docs/software-engineering.md).

## Scope and current status

The original [research repository](https://github.com/abhichkrbrty/MeMMapruResearch) contains proposals. A separate private Manifest V3 extension contains the later capture/storage/context implementation. Its January–February 2026 development notes report local functionality, including context insertion and browser-model extraction. Those are historical development milestones, not a current browser compatibility test, Chrome Web Store release, or operational service qualification. Browser-local inference can require model downloads and supported hardware.

This public repository contains newly written explanations and diagrams, not the private extension source, extraction prompts, selection heuristics, conversation data, or hosted infrastructure. [Status and source map](docs/implementation-status.md) retains the precise distinctions; [license scope](LICENSE) applies only to intentionally published content and public validation tools.
