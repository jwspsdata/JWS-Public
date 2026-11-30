# RAG Architecture: Retrieval-Augmented Procedure Retrieval for Technical Manuals

*The live proof of concept described here is running at [jws-ai-portfolio.streamlit.app](https://jws-ai-portfolio.streamlit.app/), under "TechGuides."*

## The Problem

A technician asks a question about a specific maintenance step on a military ground vehicle — a HMMWV, in this case — over a corpus of dense technical manuals (the Operator's Manual plus all th[...]

That constraint shaped every layer below. The build followed a staged strategy brief's own tiered structure; what follows is what actually shipped at each tier, not the plan.

## Foundation — Ingestion

```mermaid
flowchart LR
    PDF["HMMWV manuals (PDF)"] --> PARSE["Structure-aware parse\n(steps + safety blocks)"]
    PARSE --> TAG["Tag metadata\nprocedure_id, step_index, kind"]
    TAG --> EMB["Embed chunks\n(title-prefixed)"]
    TAG --> BM["BM25 index"]
    EMB --> IDX[("Chunk store")]
    BM --> IDX
```

Parsing that understands procedure structure, not token windows. The ingestion parser reads the manuals' own convention (numbered/lettered steps, bound safety blocks) instead of chunking on a fixe[...]

## Retrieval & Verification — Per Query

```mermaid
flowchart LR
    Q["User query"] --> EQ["Embed query"]
    EQ --> HYB["Hybrid retrieve\ndense + BM25"]
    HYB --> EXP["Expand to full procedure\nforce-fetch every sibling chunk"]
    EXP --> RR["Rerank"]
    RR --> JUDGE{"Corrective RAG judge"}
    JUDGE -->|"weak match, retry ≤1"| HYB
    JUDGE -->|"ambiguous"| DIS["Disambiguate:\nshow real candidates"]
    JUDGE -->|"confident"| CHECK{"Complete?\nsteps + safety blocks"}
    DIS -->|"user picks one"| CHECK
    CHECK -->|"no, retry once"| FIX["Corrective retry"] --> CHECK
    CHECK -->|"yes"| GEN["Generate the\nverbatim procedure"]
    GEN --> UI["Chat answer + source pages\n+ live trace panel"]
```

Four mechanisms work together here, each catching a different way the completeness guarantee could fail silently:

- **Procedure expansion** — the moment any chunk from a procedure is retrieved, every sibling chunk is force-fetched by ID. This is deterministic, not similarity-based — a procedure's safety w[...]
- **Hybrid search** — dense embeddings alone miss exact-match queries (part numbers, nomenclature); BM25 lexical scoring is fused in alongside it.
- **A Corrective RAG judge** — a lightweight model scores whether the retrieved candidates are actually relevant, and separately flags genuine ambiguity (two real, different procedures a query c[...]
- **A deterministic, code-level completeness check on the generated response itself** — every step and every bound block is checked for verbatim presence before the response is accepted. One cor[...]

The chat UI, rendered source-page images, and a live trace panel sit downstream of this pipeline (the "tie-in" box above) — worth noting, but a separate concern from the RAG mechanics themselves[...]

## Deliberately Not Built

An agentic retrieval loop or query-decomposition step — this is a two-hop problem (retrieve, then possibly re-retrieve once), not a multi-hop reasoning one. And GraphRAG — no entity-relationsh[...]

## Built to Run Disconnected

Technical manuals for field-deployed equipment often need to be usable somewhere without reliable network access — a maintenance bay with spotty connectivity, or fully air-gapped. Every model ro[...]

## What's Distinctive About This

Most RAG write-ups treat retrieval quality as a ranking problem — get the right chunks near the top. This one treats correctness as a **provable, code-verified property**, with the model doing o[...]
