# MemMapRu

**Investigating persistent and evolving intelligence**

What should an intelligent application retain from experience—and how can a person understand and change what it remembers?

I began MemMapRu with the hypothesis that memory should be an observable, governed layer outside a model. A conversation can contain enduring preferences, corrections, goals, and constraints, but its transcript does not determine which remain relevant or how they should affect another interaction.

[Memory research](docs/memory-engineering.md) · [Related research and frameworks](docs/research-context.md) · [Implementation history](docs/implementation-status.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/memory-lifecycle-dark.svg">
  <img alt="MemMapRu separates experience, candidate memory, active context and corrected retained state; application controls govern what is applied" src="assets/memory-lifecycle-light.svg">
</picture>

*Memory is a lifecycle, not only a larger context window. The diagram expresses the research design; implementation and planned behavior are distinguished below.*

<a id="from-a-conversation-log-to-usable-context"></a>
<a id="how-this-connects-to-kalru-and-ruru"></a>
<a id="memmapru--historical-memory-system-design"></a>
<a id="scope-and-current-status"></a>
<a id="verified-related-implementation"></a>

## The idea: remembering should be inspectable

A transcript records an interaction. A context window supplies material for the present computation. Retrieval chooses records. Persistent structured memory adds identity, relevance, provenance, and change over time. Training changes model parameters. These mechanisms can cooperate without being interchangeable.

The original proposal also asked whether accepting, rejecting, or editing a suggested memory could reveal what users wanted an assistant to retain. That was a research hypothesis about control and longitudinal interaction; a completed user study has not been established.

## Turning the hypothesis into a prototype

The browser extension made the question tangible alongside an existing chat. I implemented turn capture and local persistence, separate memory selections, suggested/active/dismissed context, and visible context applied to an outbound message. Later work added browser-local model extraction with a rule fallback.

This showed how memory operations can be separated from inference and exposed through an interface. It did not establish better long-term recall or trust than another memory system. Initial default selection in some source paths also limits an unconditional claim that every retained item always required individual approval.

## From local memory to application continuity

The related KalRu/Ruru work applies these concerns inside an authenticated product. Structured personal context has provenance, status, confirmation/correction behavior, and validated updates. Direct user statements and inferred candidates retain different authority.

The extension, generic KalRu memory/adapter, and Ruru's product context are separate implementations with different roles. Their architectural connection is explicit state and authority, not a claimed extension-to-runtime deployment or source migration.

## Existing research and the open question

Persistent agent memory is an established field. MemGPT, generative-agent research, retrieval systems, and memory frameworks provide relevant context. MemMapRu's independent priority is visible governance and correction. [The comparative assessment](docs/research-context.md) separates those choices from unmeasured advantages.

The next question is whether the mechanisms improve real interaction: what is retained correctly, what becomes obsolete, whether corrections take effect, and whether selected context improves the next answer. Storage success is only the beginning of that evaluation.

## Scope

This public repository presents newly written architecture and case studies. The private extension's committed source and January–February 2026 notes support implemented mechanisms and historical local milestones, not a currently supported store release or hosted service. Browser-local extraction may require model downloads/hardware; context applied to a chat follows that application's provider boundary.

Private prompts, heuristics, source, conversations, and endpoints remain excluded. [Status](docs/implementation-status.md) and [license scope](LICENSE) retain the detailed boundaries.

[KalRu/Ruru context](https://github.com/abhichkrbrty/Kala-Engine/blob/main/docs/memory-and-context.md) · [Professional research portfolio](https://github.com/abhichkrbrty/abhichkrbrty)
