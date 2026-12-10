# MemMapRu — making persistent intelligence observable

[Project](../README.md) · [Related research](research-context.md) · [History and status](implementation-status.md)

<a id="engineering-continuity-from-conversation-capture-to-managed-context"></a>

## The motivating question

A useful assistant needs continuity, but continuity is more than access to old text. What should survive an interaction? What becomes obsolete? How should a correction change future behavior? And how can the person see and govern those changes?

MemMapRu's original proposal investigated externalized, user-governed memory. It also proposed studying acceptance/rejection/editing as signals about retention preferences. The browser setting was a research instrument: it placed candidate memory, selection, persistence, and context application beside a real conversation so those operations could be examined together.

The implemented prototype made that hypothesis concrete. Separate stored turns, memory selections, and context states allow a suggestion to be dismissed without rewriting the source conversation. A context item can be applied visibly rather than becoming an unexplained hidden influence. Later local extraction changed the candidate-generation mechanism while retaining application control over state.

This is a demonstrated separation of operations, not a completed study of trust, recall, or long-term usefulness. The founding governance ambition is also stronger than a universal approval guarantee: current source includes initial default memory selection in some states. [Comparative context](research-context.md) places the work beside existing memory research and frameworks without inventing a quality advantage.

## Connection to KalRu and Ruru

The related application work asks the same continuity questions at a different trust boundary. Ruru retains structured personal context with ownership, provenance, source classes, and corrections; bounded updates pass validation. KalRu's memory/knowledge/learning separation provides an architectural place for those different responsibilities.

The browser prototype, core memory/adapter, and Ruru product context are separate implementations. Their relationship is a shared architectural concern, not evidence of direct migration or a deployed combined memory service. The following sections describe how the ideas were translated into specific mechanisms and where that translation remains incomplete.

## Four things that should not be collapsed into one prompt

**Conversation history** records what happened. It can include mistakes, changing intentions, and text quoted from someone else. Its value as an audit trail does not make every sentence a current fact.

**Candidate memory** is a proposal about what might be useful later. Extracting it, whether by rules or a model, introduces interpretation. A candidate needs its own lifecycle rather than silently inheriting the authority of the original speaker.

**Active context** is the material selected for a particular application interaction. Relevance is scoped: useful context for one conversation or product may be inappropriate in another.

**Model parameters** are learned through training. Persisting a preference, retaining a conversation, or adding context to a prompt does not mean the language model's weights have changed. Keeping these concepts separate makes the system easier to reason about and its behavior easier to explain.

## The first design: make selection visible

The original public proposal described a Manifest V3 overlay, DOM-based capture, local storage, candidate extraction, and save/discard/edit controls. It intentionally began without accounts, a backend memory service, vector search, or fine-tuning. The proposed first version also avoided automatic context injection; applying context was an explicit future or optional interaction.

The later committed extension went further. It persisted normalized turns and merged captures with stable identifiers, reducing duplicate state when the page was read again. Session identity incorporated the thread and origin. Memory selection and its metadata lived separately from the turns themselves; suggested, active, and dismissed context had another explicit state structure.

Those choices gave different operations different meanings. Dismissing a suggestion changed candidate state. Removing active context changed what would be applied. Clearing a session had a different scope from toggling a memory item. These distinctions are mundane at the storage layer and essential at the product layer.

## Crossing the page boundary

A page extension observes an interface it does not own. The implementation therefore had to coordinate DOM capture with the send cycle, distinguish in-progress content from finalized turns, merge repeated captures, and deal with storage/runtime invalidation. The storage wrapper contains explicit failure handling rather than assuming every extension API call remains available forever.

The later on-send path builds a visible context block from active context and selected memory, inserts it into the composer, and guards against duplicating the same block. This is a different stage from the original no-automatic-injection proposal. The source also initializes selected memory defaults in some states. Historical intent, implemented behavior, and a fully qualified consent policy should therefore be discussed separately.

This was useful engineering work because it exposed where a conceptual memory system meets an actual application boundary. Retention is not enough; the application must coordinate when context is captured, when it becomes active, and when it affects a request.

## Local extraction: proposals still need a state machine

Later work integrated WebLLM through lazy browser-engine initialization. The extraction wrapper tries the local model path and can fall back to rule-based extraction. This lets richer interpretation remain optional rather than turning model startup or inference into the only way to maintain context.

Running extraction in the browser avoids an added remote extraction step. Selected context inserted into an outbound message still follows the chat application’s provider boundary. Local inference also does not imply zero installation-time downloads or universal offline operation. Model availability, WebGPU support, page behavior, and extension compatibility still need qualification. Historical notes report successful local extraction and context application; this publication did not rerun the extension in a current browser.

The more general lesson is independent of the extractor. A model-generated suggestion is still a suggestion. It needs explicit storage, lifecycle, and application rules after inference has finished.

## The server-side counterpart in KalRu and Ruru

Ruru's application boundary solves a different trust problem. A trusted server-side BFF resolves identity before calling the backend; canonical conversations and user context belong to authenticated scopes. PostgreSQL holds durable state, while Redis coordinates bounded work rather than acting as the authoritative memory store.

Structured personal context records provenance, status, and correction behavior. Inferred candidates remain distinguishable from direct user statements and deterministic source artifacts. The default extraction path is rule-based; a model-backed extractor also exists. A bounded post-response learner is isolated so its failure does not retroactively fail the user's completed answer.

```mermaid
flowchart TB
    subgraph B[MemMapRu browser prototype]
      direction TB
      BT[Page turns and thread identity] --> BS[Local turns, selections and context state]
      BS --> BC[Visible composer context]
    end
    subgraph R[KalRu and Ruru application]
      direction TB
      ID[Authenticated principal and canonical conversation] --> PG[PostgreSQL messages and structured context]
      PG --> RC[Scoped response context]
      RC --> OUT[Persisted response and delivery]
      OUT -. bounded learning .-> CA[Candidate context with provenance]
      CA --> PG
    end
```

*Two implementations of the same design concern, with separate trust and storage boundaries. There is no claimed extension-to-runtime integration arrow.*

This separation also explains why retrieval and learning should not be used as interchangeable words. Selecting stored context is retrieval. Updating a structured context record is application learning in a limited sense. Neither implies online model training, and an optional vector interface does not establish a deployed semantic-memory service.

## Where the design applies

The same problems occur in enterprise assistants, support workflows, research tools, and applications that maintain user preferences over time. A useful memory layer needs identity, scope, provenance, change handling, and a defined place in the request lifecycle. The choice between local storage and a server database changes the trust and operational model; it does not remove those responsibilities.

For the server implementation, [KalRu's memory and context document](https://github.com/abhichkrbrty/Kala-Engine/blob/main/docs/memory-and-context.md) provides the detailed contracts. The [Ruru case study](https://github.com/abhichkrbrty/Kala-Engine/blob/main/docs/case-studies/ruru.md) shows how they fit with conversations, inference, and delivery.

## Limits and publication boundaries

The original proposals, historical extension, and current application architecture are different evidence layers. The public research documents alone do not establish executable functionality; the private extension source establishes implementation, and its notes report historical local demonstrations. Neither establishes a presently supported extension release or deployed standalone memory service.

This case study publishes architecture and lessons only. It excludes private prompts, candidate-ranking heuristics, source code, user messages, endpoints, and business-planning material. No browser compatibility, security certification, standalone product deployment, direct code migration, or universal user-approval guarantee is inferred. The [implementation ledger](implementation-status.md) records the sources and their scope.
