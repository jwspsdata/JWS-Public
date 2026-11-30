# TechGuides: Procedure-Complete Retrieval for Technical Manuals

> **Proof of concept, public data.** TechGuides answers questions over public-domain U.S. Army HMMWV technical manuals. It is a notional portfolio piece, not a maintenance tool. Do not use its answers to maintain real equipment. It is not affiliated with or endorsed by the U.S. Army, the Department of Defense, or any vendor named here. Source code is proprietary; this page describes what was built and how it performed.

**Live demo:** [jws-ai-portfolio.streamlit.app](https://jws-ai-portfolio.streamlit.app/), under "TechGuides"

## The problem

A technician asks how to do a maintenance task, and the answer lives in a numbered procedure inside thousands of pages of manuals. The four HMMWV manuals indexed here hold about 1,240 procedures in roughly 11,500 searchable chunks.

Standard retrieval-augmented generation (RAG) splits documents into fixed-size pieces and returns the pieces that look most similar to the question. For a maintenance procedure, that fails in the worst way: it can return steps 1, 3 and 4 and silently drop the WARNING bound to step 2. Similarity scoring has no idea that a procedure is a single unit.

So TechGuides has one hard requirement: **if a question touches any part of a numbered procedure, the answer must contain every step, in order, plus every WARNING, CAUTION and NOTE bound to it.** Completeness is enforced by code and checked on every answer, not left to how well things happened to match.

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

1. **Structure-aware ingestion.** The parser reads the manuals' own conventions (numbered and lettered steps, bound safety blocks) instead of cutting text into fixed-size windows, and tags every chunk with the procedure it belongs to.
2. **Hybrid search.** Meaning-based (embedding) search and keyword (BM25) search run together, so exact part names and nomenclature are found as reliably as paraphrased questions.
3. **Whole-procedure expansion.** As soon as any chunk of a procedure is found, every other chunk of that procedure is fetched by ID. A safety warning is included because it belongs to the procedure, never because it happened to score well.
4. **AI relevance judge.** A small, fast model checks whether the results actually answer the question and whether the question could mean two different procedures. It can ask for one more search; code, not the model, enforces that limit.
5. **Ask instead of guess.** "Where do I put in the oil?" could mean the engine or the transmission. When the judge flags real ambiguity, no answer is generated. The user sees the actual candidates, each with a short description taken from the manual's own text, and picks one.
6. **Code-checked completeness.** After the answer is written, code confirms that every step and safety block appears word for word. If one is missing, the system retries once. If it is still missing, the answer says plainly that it may be incomplete rather than presenting it as whole.
7. **Show the source.** Every answer comes with images of the actual manual pages and a link that opens the full manual at that page.
8. **Show the work.** A side panel shows each step of the pipeline as it runs, including how many model calls and tokens each answer used, so the design claims can be checked live instead of taken on faith.

## Design principles

- **Deterministic first.** If code or a direct lookup can do a task correctly, code does it. The model is reserved for judgment: deciding relevance, spotting ambiguity, and writing the one answer the system commits to. Each time a prompt instruction proved unreliable in testing, it was replaced with a code path, not a reworded prompt.
- **Honest about limits.** When the system can't guarantee a complete answer (an oversized procedure, a diagram-based troubleshooting flowchart, a failed retry), it says so and points to the source pages.
- **The model writes only what must be written.** Secondary results, flowcharts and oversized procedures are shown with their title, page range and an excerpt from the manual. No model call is spent on them unless the user clicks one.
- **Bounded, not autonomous.** Two model roles run in a fixed sequence with capped retries. An open-ended agent loop and a knowledge graph were each assessed and set aside: this is a retrieve-then-maybe-retrieve-once problem, not a multi-step reasoning one.
- **Built for disconnected use.** Embedding and reranking already run locally. The model roles are designed to be swapped for locally hosted open-weights models, which matters for field equipment used without reliable network access. That swap is planned, not yet built.

## How it was evaluated

The system was put through a formal evaluation: an evaluation plan with targets and thresholds, a test set anchored to the original PDF pages rather than to the system's own index, and **168 live turns, each run in 3 trials**. The graders were themselves tested against deliberately broken answers before their results were trusted.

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

**Verdict: go with conditions.** The demo stays up as a portfolio piece, and this page states plainly that it does not yet meet its own completeness guarantee on every procedure. Most failures trace to a single cause: plain-text PDF extraction sometimes merges or drops paragraphs in two of the four manuals. The fix, a layout-aware parser, has been identified and deferred. The evaluation's value was finding exactly where the guarantee holds and where it doesn't, and why.

## Engineering practices

- **71 automated tests** covering ingestion, retrieval, the relevance judge, generation, page rendering, the UI and the evaluation graders.
- **Continuous integration** on GitHub Actions: tests, ruff linting and mypy type checking all gate every push.
- **Pinned, minimal dependencies,** each added only when the work that needed it began.
- **Graceful degradation.** If the reranker or the judge is unavailable, the pipeline continues with reduced quality instead of failing.
- **Secrets handling.** API keys live in the platform's secret store, never in code, images or boot scripts.

## Deployment

- **Streamlit Community Cloud:** the live demo linked above.
- **AWS (separate demonstration):** a multi-stage Docker image in Amazon ECR, running on EC2. The API key comes from SSM Parameter Store, access goes through SSM Session Manager with no open SSH port, ingress is restricted to one IP, and an AWS Budget alarm acts as a cost backstop. The retrieval index is baked into the image so the query-time embedding model always matches the one that built the index. See [TECHGUIDES_AWS_DEPLOYMENT_PUBLIC.md](TECHGUIDES_AWS_DEPLOYMENT_PUBLIC.md), which also lays out what a production deployment would add.

## How it was built

TechGuides was built using **APDLC**, the AI Product Development Life Cycle (see the [public overview](../APDLC%20AI%20Product%20Development%20Life%20Cycle%20Summary%20-%20Public.md)). The lifecycle took it from problem framing and success criteria through design, build and a formal evaluation, with the key design choices and trade-offs recorded along the way. Development was AI-assisted with Claude Code; requirements, architecture and the final call on every trade-off stayed with the human.

## Stack

Python · PyMuPDF · sentence-transformers (BGE embeddings, MiniLM cross-encoder reranker) · rank-bm25 · Anthropic Claude (Haiku for the relevance judge, Sonnet for generation) · Pydantic · Streamlit · pytest · ruff · mypy · GitHub Actions · Docker · AWS (EC2, ECR, SSM, IAM, Budgets)

## Further reading

- [RAG_ARCHITECTURE.md](RAG_ARCHITECTURE.md): technical walkthrough of the retrieval and verification pipeline
- [TECHGUIDES_AWS_DEPLOYMENT_PUBLIC.md](TECHGUIDES_AWS_DEPLOYMENT_PUBLIC.md): the AWS deployment, and the gap to production
