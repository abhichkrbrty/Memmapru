# MemMapRu

MemMapRu is a memory and context system for persistent, structured AI interaction.

---

## Why This Exists

Most AI systems are stateless and do not retain meaningful context across interactions.

MemMapRu introduces memory as a core system layer, enabling:

- persistent context  
- structured recall  
- continuity across interactions  
- memory-aware system behavior  

---

## System Position

Input Sources
↓
MemMapRu
↓
Kāla
↓
MemMapRu UI


---

## Memory Flow

![MemMapRu Memory Flow](./assets/memmapru-architecture.png)

---

## Core Responsibilities

### Input Capture
Receives interaction data from:
- MemMapRu UI  
- external systems and integrations  
- extension-based inputs  

### Storage Decision (via Kāla)
Routes incoming data through Kāla to determine:
- what should be stored  
- what should be ignored  
- how it should be structured  

### Storage
Persists approved memory in a structured format for long-term retention.

### Indexing
Organizes stored memory to enable efficient and relevant retrieval.

### Context Retrieval
Fetches relevant memory based on current queries, interaction state, or system requirements.

### Context Integration (via Kāla)
Sends retrieved memory back through Kāla where it is:
- interpreted alongside current inputs  
- combined with live system signals  
- routed across appropriate output channels  

### UI Delivery
Surfaces context-aware outputs through the MemMapRu interface.

---

## Execution Flow

1. Input is received from UI or connected external systems  
2. Kāla evaluates what should be stored  
3. Approved memory is persisted  
4. Stored memory is indexed  
5. Relevant context is retrieved when needed  
6. Retrieved context is sent to Kāla for integration  
7. Context-aware output is delivered to the MemMapRu UI  

---

## System Boundaries

MemMapRu does NOT:
- generate core intelligence  
- perform orchestration decisions independently  
- act as a standalone product logic layer  

MemMapRu ONLY:
- captures structured memory inputs  
- stores and indexes memory  
- retrieves relevant context  
- enables context-aware outputs via orchestration  

---

## Relationship with Other Systems

- **Kāla Engine**  
  - decides what gets stored  
  - integrates retrieved context  
  - routes outputs across system channels  

- **Kinetru**  
  - can utilize memory-aware signals for decision workflows  

- **Runtime Systems**  
  - may interface for structured context delivery  

---

## Architecture Direction

- memory as a first-class system layer  
- structured storage and indexing  
- context-driven retrieval  
- orchestration-linked memory processing  
- long-term persistence with usable recall  

---

## Repository Purpose

This repository documents:

- memory system architecture  
- context lifecycle and flow  
- interaction with orchestration layers  
- public-facing system design  

---

## Current Focus

- defining memory schemas  
- improving retrieval logic  
- refining storage decision flow through Kāla  
- enabling scalable context-aware delivery  

---

## Code Access

Core memory implementations may be maintained in private repositories.

This repository exists to expose system design and architecture.

---

## Status

Active development and system design in progress.

---

## Memory Flow

![MemMapRu Memory Flow](./assets/memory-flow.png)

---

## Core Responsibilities

### Input Capture
Receives interaction data from:
- MemMapRu UI  
- external systems and integrations  
- extension-based inputs  

### Storage Decision (via Kāla)
Routes incoming data through Kāla to determine:
- what should be stored  
- what should be ignored  
- how it should be structured  

### Storage
Persists approved memory in a structured format for long-term retention.

### Indexing
Organizes stored memory to enable efficient and relevant retrieval.

### Context Retrieval
Fetches relevant memory based on current queries, interaction state, or system requirements.

### Context Integration (via Kāla)
Sends retrieved memory back through Kāla where it is:
- interpreted alongside current inputs  
- combined with live system signals  
- routed across appropriate output channels  

### UI Delivery
Surfaces context-aware outputs through the MemMapRu interface.

---

## Execution Flow

1. Input is received from UI or connected external systems  
2. Kāla evaluates what should be stored  
3. Approved memory is persisted  
4. Stored memory is indexed  
5. Relevant context is retrieved when needed  
6. Retrieved context is sent to Kāla for integration  
7. Context-aware output is delivered to the MemMapRu UI  

---

## System Boundaries

MemMapRu does NOT:
- generate core intelligence  
- perform orchestration decisions independently  
- act as a standalone product logic layer  

MemMapRu ONLY:
- captures structured memory inputs  
- stores and indexes memory  
- retrieves relevant context  
- enables context-aware outputs via orchestration  

---

## Relationship with Other Systems

- **Kāla Engine**  
  - decides what gets stored  
  - integrates retrieved context  
  - routes outputs across system channels  

- **Kinetru**  
  - can utilize memory-aware signals for decision workflows  

- **Runtime Systems**  
  - may interface for structured context delivery  

---

## Architecture Direction

- memory as a first-class system layer  
- structured storage and indexing  
- context-driven retrieval  
- orchestration-linked memory processing  
- long-term persistence with usable recall  

---

## Repository Purpose

This repository documents:

- memory system architecture  
- context lifecycle and flow  
- interaction with orchestration layers  
- public-facing system design  

---

## Current Focus

- defining memory schemas  
- improving retrieval logic  
- refining storage decision flow through Kāla  
- enabling scalable context-aware delivery  

---

## Code Access

Core memory implementations may be maintained in private repositories.

This repository exists to expose system design and architecture.

---

## Status

Active development and system design in progress.