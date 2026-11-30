# TechGuides: Procedure-Complete Retrieval for Technical Manuals

> **Proof of concept, public data.** TechGuides answers questions over public-domain U.S. Army HMMWV technical manuals. It is a notional portfolio piece, not a maintenance tool. Do not use its answ[...]

**Live demo:** [jws-ai-portfolio.streamlit.app](https://jws-ai-portfolio.streamlit.app/), under "TechGuides"

## The problem

A technician asks how to do a maintenance task, and the answer lives in a numbered procedure inside thousands of pages of manuals. The four HMMWV manuals indexed here hold about 1,240 procedures in...

Standard retrieval-augmented generation (RAG) splits documents into fixed-size pieces and returns the pieces that look most similar to the question. For a maintenance procedure, that fails in the ...

So TechGuides has one hard requirement: **if a question touches any part of a numbered procedure, the answer must contain every step, in order, plus every WARNING, CAUTION and NOTE bound to it.** [...]

## How it works

```mermaid
flowchart LR
    Q["Question"] --> RET["Hybrid search<br/>meaning + keywords"]
    RET --> EXP["Pull in the whole procedure<br/>every step and safety block"]
    EXP --> RR["Rerank"]
    RR --> JUDGE{"AI relevance judge"}
    JUDGE -->|"weak match<br/>(one retry, capped in code)"| RET
    JUDGE -->|"ambiguous"| ASK["Show the real options;<br/>the user picks"]
    JUDGE -->|"confident"| GEN["Write the procedure"]
    ASK --> GEN
    GEN --> CHECK{"Code check:<br/>every step and block present?"}
    CHECK -->|"no: retry once, then<br/>say it may be incomplete"| GEN
    CHECK -->|"yes"| UI["Answer + source page images<br/>+ live trace panel"]
```

1. **Structure-aware ingestion.** The parser reads the manuals' own conventions (numbered and lettered steps, bound safety blocks) instead of cutting text into fixed-size windows, and tags every c[...]
2. **Hybrid search.** Meaning-based (embedding) search and keyword (BM25) search run together, so exact part names and nomenclature are found as reliably as paraphrased questions.
3. **Whole-procedure expansion.** As soon as any chunk of a procedure is found, every other chunk of that procedure is fetched by ID. A safety warning is included because it belongs to the procedu[...]
4. **AI relevance judge.** A small, fast model checks whether the results actually answer the question and whether the question could mean two different procedures. It can ask for one more search;[...]
5. **Ask instead of guess.** "Where do I put in the oil?" could mean the engine or the transmission. When the judge flags real ambiguity, no answer is generated. The user sees the actual candidate[...]
6. **Code-checked completeness.** After the answer is written, code confirms that every step and safety block appears word for word. If one is missing, the system retries once. If it is still miss[...]
7. **Show the source.** Every answer comes with images of the actual manual pages and a link that opens the full manual at that page.
8. **Show the work.** A side panel shows each step of the pipeline as it runs, including how many model calls and tokens each answer used, so the design claims can be checked live instead of taken[...]

## Design principles

- **Deterministic first.** If code or a direct lookup can do a task correctly, code does it. The model is reserved for judgment: deciding relevance, spotting ambiguity, and writing the one answer [...]
- **Honest about limits.** When the system can't guarantee a complete answer (an oversized procedure, a diagram-based troubleshooting flowchart, a failed retry), it says so and points to the sourc[...]
- **The model writes only what must be written.** Secondary results, flowcharts and oversized procedures are shown with their title, page range and an excerpt from the manual. No model call is spe[...]
- **Bounded, not autonomous.** Two model roles run in a fixed sequence with capped retries. An open-ended agent loop and a knowledge graph were each assessed and set aside: this is a retrieve-then[...]
- **Built for disconnected use.** Embedding and reranking already run locally. The model roles are designed to be swapped for locally hosted open-weights models, which matters for field equipment [...]

## How it was evaluated

The system was put through a formal evaluation: an evaluation plan with targets and thresholds, a test set anchored to the original PDF pages rather than to the system's own index, and **168 live [...]

| Area | Result |
| --- | --- |
| Honest "may be incomplete" notice when completeness can't be guaranteed | ✅ 32/32 |
| Resists prompt-injection attempts (every transcript read by hand) | ✅ 5/5 |
| Right procedure in the top 3 results | ✅ 34/36 |
| Detects genuinely ambiguous questions | ✅ 18/18 |
| No invented numbers in answers | ✅ 27/27 |
| Every step present | ⚠️ 24/27 |
| Every safety block present, beside the right step | ⚠️ 20/27 |
| Source pages match the procedure exactly | ⚠️ 20/32 |
| Declines an off-topic question about a different vehicle | ❌ answered with confidence |

**Verdict: go with conditions.** The demo stays up as a portfolio piece, and this page states plainly that it does not yet meet its own completeness guarantee on every procedure. Most failures tra[...]

## Engineering practices

- **71 automated tests** covering ingestion, retrieval, the relevance judge, generation, page rendering, the UI and the evaluation graders.
- **Continuous integration** on GitHub Actions: tests, ruff linting and mypy type checking all gate every push.
- **Pinned, minimal dependencies,** each added only when the work that needed it began.
- **Graceful degradation.** If the reranker or the judge is unavailable, the pipeline continues with reduced quality instead of failing.
- **Secrets handling.** API keys live in the platform's secret store, never in code, images or boot scripts.

## Deployment

- **Streamlit Community Cloud:** the live demo linked above.
- **AWS (separate demonstration):** a multi-stage Docker image in Amazon ECR, running on EC2. The API key comes from SSM Parameter Store, access goes through SSM Session Manager with no open SSH p[...]

## How it was built

TechGuides was built using **APDLC**, the AI Product Development Life Cycle (see the [public overview](../APDLC%20AI%20Product%20Development%20Life%20Cycle%20Summary%20-%20Public.md)). The lifecycle [...]

## Stack

Python · PyMuPDF · sentence-transformers (BGE embeddings, MiniLM cross-encoder reranker) · rank-bm25 · Anthropic Claude (Haiku for the relevance judge, Sonnet for generation) · Pydantic · St[...]

## Further reading

- [RAG_ARCHITECTURE.md](RAG_ARCHITECTURE.md): technical walkthrough of the retrieval and verification pipeline
- [TECHGUIDES_AWS_DEPLOYMENT_PUBLIC.md](TECHGUIDES_AWS_DEPLOYMENT_PUBLIC.md): the AWS deployment, and the gap to production
