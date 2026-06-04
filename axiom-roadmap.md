# AXIOM — Roadmap

> *The Arbiter of trusted knowledge.*
> No deadlines. No hype. Just direction.

---

## Where We Are Now

**Proof of Concept — Architecture Complete**

The thinking is done. The architecture has been validated to enterprise depth. The site is live. The components exist as independent operational systems within the broader Giblets Forge ecosystem.

- ✓ Architecture defined and stress-tested
- ✓ Six-lens DataCube scoring framework operational
- ✓ Leighton Weight formula defined and validated
- ✓ Semantic Capsule Protocol designed and operational
- ✓ SCRIBE / LENS / ChronoSCRIBE built and running
- ✓ Public site live — https://jamesthegiblet.github.io/Axiom/
- ✓ README and positioning complete
- ✓ Five warm contacts engaged

---

## Phase 1 — Foundation

*Making the proof of concept into something demonstrable to a serious technical audience.*

**AXIOM Justify — Rule Engine v1**
- Formalise the six-lens scoring rules as explicit, auditable code
- Implement Leighton Weight as a deterministic formula
- Deterministic Namespace Matching against a seed domain taxonomy
- Regression integration tests proving scoring boundaries are stable
- Output: a scoring function that takes a claim and returns a justified DataCube profile

**AXIOM Ingest — Pipeline v1**
- Structured source parser for regulatory PDFs and standards documents
- Schema-Driven AST generation for semi-structured sources
- Augmented Review Interface prototype — heuristic triplet extraction with Accept/Reject UI
- Control trap injection for human gate auditing
- LSM-tree local storage with batched capsule commits
- Output: a pipeline that takes a document and produces validated SCP capsules

**SCP Schema — Formalised**
- Full JSON schema published
- Cryptographic hashing of capsule chain
- Supersession edge structure defined
- Output: a schema anyone can implement against

---

## Phase 2 — The Arbiter Standalone

*AXIOM Justify and AXIOM Ingest packaged as a usable, deployable system.*

**Packaging**
- CLI interface for ingestion and scoring
- Configuration layer for domain taxonomy and scoring thresholds
- Deployment guide for Termux, Linux, and Windows
- Hardware profile documentation — mobile through mini PC through VPS

**Domain Seed — Healthcare**
- MHRA guidance ingested and validated as reference dataset
- Clinical taxonomy namespace defined
- Justitia reference implementation packaged as domain-specific deployment
- Output: a working healthcare knowledge store demonstrable under NDA

**Domain Seed — Legal**
- UK regulatory instruments as reference dataset
- Jurisdictional namespace separation implemented
- Output: a working legal knowledge store demonstrable under NDA

---

## Phase 3 — AXIOM Present

*Adding the human interface — the Extractive Semantic Translation Layer.*

**Model Selection and Quantisation**
- Evaluate 1B candidates — Llama 3.2 1B, Phi-4 Mini, Gemma 3 1B
- Quantise to INT4/INT8 via GGML or ONNX Runtime
- Validate CPU-only execution on target hardware profiles

**Constrained Decoding Implementation**
- Grammar-based sampling constraints
- Slot-filling token lookup map from validated store
- Dual-Key Retrieval Filter — semantic candidate generation + namespace boolean mask
- Null-route escape: insufficient_trusted_data response
- Output: a presentation layer that cannot hallucinate by architecture

**Conversation Interface**
- Natural language query handling
- Context window management — top-k truncation, metadata pointer linking
- Session logging as SCP capsules
- Output: a queryable interface over a validated knowledge store

---

## Phase 4 — Distributed Sovereignty

*Making AXIOM deployable across organisations and edge environments.*

**Edge Sync Architecture**
- Event-Sourced Cryptographic Ledger implementation
- CRDT conflict resolution for distributed edge devices
- Sub-graph snapshot checkpointing for cold-start recovery
- Key revocation protocol and fast-path revocation list

**Multi-Tenant Domain Support**
- Domain namespace isolation between organisations
- Taxonomy versioning across tenants
- Shared Justify engine, isolated knowledge stores

**Hardware Profiles — Validated**
- Mobile — Samsung S24 Ultra / Termux
- Tablet — ARM CPU, no NPU, legacy spec
- Mini PC — Ryzen 3300U, 16GB RAM
- VPS — Hetzner or equivalent
- Air-gapped workstation

---

## Phase 5 — The Platform

*AXIOM as infrastructure other systems build on.*

**AXIOM API**
- Ingestion endpoint
- Query endpoint
- Capsule retrieval endpoint
- Taxonomy management endpoint
- Full API schema published

**Partner Integrations**
- Content and training platforms — validated knowledge layer underneath e-learning content
- Medical communications — Justitia as reference implementation
- Legal research tools — jurisdiction-aware knowledge retrieval
- Enterprise onboarding systems — role-specific knowledge scoping

**Developer Documentation**
- Full technical brief — public version
- Rule engine specification
- SCP capsule schema
- Deployment and integration guides

---

## The North Star

AXIOM becomes the standard against which AI outputs in regulated industries are measured.

Not a product. Not a platform. A category.

**Epistemic Infrastructure. The Arbiter of trusted knowledge.**

Every organisation deploying AI in a high-stakes environment routes through something that does what AXIOM does — validates at ingestion, arbitrates claims, presents only what has been proven trustworthy.

Whether that something is AXIOM, or something AXIOM inspired, or a standard AXIOM helped define — the problem gets solved properly.

That is the north star.

---

## What Unlocks What

```
Phase 1 — Rule Engine + Ingest Pipeline
    ↓
Phase 2 — Packageable, demonstrable system
    ↓ (enables NDA conversations, pilot engagements)
Phase 3 — Human interface added
    ↓ (enables end-user demos, healthcare/legal pilots)
Phase 4 — Distributed deployment
    ↓ (enables enterprise contracts, multi-site deployments)
Phase 5 — Platform and API
    ↓ (enables partner integrations, commercial scale)
```

Each phase makes the next conversation possible.
The north star makes the whole thing worth doing.

---

*Built on a phone. Around a full-time job. From first principles.*
*I wanted it. So I forged it.*
