# Persistent intelligence: memory, retrieval, and user authority

[Project](../README.md) · [Memory engineering](memory-engineering.md) · [Implementation history](implementation-status.md)

## The original hypothesis

The founding MemMapRu proposal treats memory as an observable layer outside a chat model. Selecting, rejecting, correcting, and applying remembered information should be explicit operations. Selection itself could become a research signal about what users consider stable, useful, or inappropriate to retain.

This is more specific than saving a transcript and more modest than claiming a model that continuously improves its own intelligence. The prototype makes the operations available; the proposed effects on trust, usefulness, and longitudinal interaction need separate experiments.

## Related research and systems

[RAG](https://arxiv.org/abs/2005.11401) supplies context for accessing information outside model parameters. Retrieval answers which records to bring into a computation; it does not by itself decide whether an extracted personal statement remains current or should supersede an earlier one.

[MemGPT](https://arxiv.org/abs/2310.08560) studies explicit management of information across memory tiers under limited model context. [Generative Agents](https://arxiv.org/abs/2304.03442) combines stored experience with retrieval and reflection in a simulated social setting. Both establish that persistent agent memory is an existing research area; MemMapRu does not claim to originate it or reproduce their experimental results.

[Mem0](https://github.com/mem0ai/mem0) offers an established memory layer with add/search operations and user scope. [LangGraph's memory model](https://docs.langchain.com/oss/python/concepts/memory) distinguishes thread state from cross-thread stored information. These are relevant engineering comparators. No benchmark against either was conducted, and neither should be caricatured as only a transcript store.

MemMapRu's particular priority was visible governance in an existing conversation interface. The later KalRu/Ruru design makes source authority, identity, corrections, and candidate status explicit inside an application. Those are independent design choices within an established field, not a claim of exclusive capabilities.

## What was built

The private browser prototype implements capture, local turn persistence, separate memory selection, suggested/active/dismissed context, and visible context applied on send. Later source includes browser-local model extraction with a rule fallback. The broader application implementation has structured personal context and validated updates with provenance and correction semantics.

These are separate implementations. A KalRu adapter named MemMapRu also exists in the core history; that does not establish integration with the browser extension or a deployed shared memory service.

## Demonstrated and proposed advantages

The implemented state separation makes retained context inspectable and removable through explicit operations. Local extraction can avoid adding a remote extraction service. However, context inserted into an outbound chat message follows that application's provider boundary; browser-local extraction is not a guarantee that selected context never leaves the browser.

Potential benefits include better user control, more appropriate continuity, and improved correction handling. No controlled study establishes improved trust, answer quality, long-term recall, privacy outcomes, or lower cost than competing systems. The proposal's user-study/instrumentation ambition remains a research direction, not a completed human-subject result.

## What needs testing next

A useful study would distinguish extraction precision, retention choices, correction success, retrieval relevance, and actual response effects. It would include conflicting facts, obsolete context, sensitive information, and user attempts to forget. A comparison should give each system equivalent source information and evaluate its complete policy, including defaults—not merely compare a retrieval score.

The prototype contains initial default selection in some states. Its user-control goal therefore exceeds an unconditional “every item explicitly approved” claim. Historical local demonstrations and current qualification remain distinct in the [status ledger](implementation-status.md).
