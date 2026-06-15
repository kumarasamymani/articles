# RAG Demystified: Vector, Graph, Multi-Source & Beyond

*A practical guide for teams building knowledge assistants.*

---

Most LLM apps don't fail because the model is weak. They fail because the model never sees the right context. That's what RAG fixes — but not all RAG is the same.

This guide walks through vector RAG, multi-source setups, graph RAG for survey data, vectorless alternatives, and how to choose between them.

---

## 1. What Actually Happens in Vector RAG?

**RAG** = **R**etrieve context → **A**ugment the prompt → **G**enerate a grounded answer.

### Indexing (offline — do once)

**Documents** — PDFs, Word files, wikis, policies. Your source material.

**Chunk** — Split into smaller pieces (500–1000 tokens) with overlap so ideas aren't cut mid-sentence.

**Embed** — Turn each chunk into a numeric vector that captures meaning.

**Index** — Store vectors in a vector DB (Azure AI Search, Pinecone, etc.) for fast lookup.

### Querying (online — every user question)

**Embed query** — Convert the user's question into the same vector space.

**Similarity search** — Find chunks whose vectors are closest to the query (cosine similarity).

**Retrieve top-K** — Pull the best 3–10 chunks as context.

**LLM generation** — Send question + retrieved chunks to the LLM → grounded answer.

> **Key idea:** The LLM doesn't "know" your documents. RAG gives it the right excerpts at question time.

*[INSERT IMAGE: rag-pipeline-hd.png]*

---

## 2. Multi-Source RAG (Docs + SQL + Cosmos/Mongo)

Real systems rarely have one data type. A production RAG stack routes each question to the right store.

**Flow:**

User Question → Router / Agent → parallel retrieval → Merge & Rank → LLM Answer

**How each source is queried:**

**Files / PDFs** — Chunk → embed → vector search
*Example: "What is our leave policy?"*

**SQL** — Text-to-SQL or predefined queries
*Example: "How many surveys completed in Q1?"*

**Cosmos / MongoDB** — Metadata filters + vector or full-text search
*Example: "Find responses where NPS < 6 in retail segment"*

**Development pattern:**

1. **Unified orchestrator** (LangChain, Semantic Kernel, or custom agent) routes the question
2. **Source-specific retrievers** — each knows its own API/query language
3. **Context fusion** — dedupe, rank, and trim to fit the LLM context window
4. **Single answer** — LLM synthesizes across sources with citations

*[INSERT IMAGE: multi-source-rag-hd.png]*

---

## 3. When Vector RAG Fails

**Wrong chunks retrieved** — Similar wording ≠ same meaning; embeddings miss nuance.

**Chunk boundary cuts context** — Answer spans two chunks; neither ranks high alone.

**No relational reasoning** — "Who manages the team that owns Product X?" needs hops, not one paragraph.

**Stale / duplicate content** — Index not refreshed; multiple versions confuse retrieval.

**Exact match needed** — SKUs, legal clauses, IDs — semantic search is fuzzy.

**Tabular / aggregate questions** — "Average score by region" belongs in SQL, not chunk search.

**Small or highly structured corpus** — Embeddings add cost with little gain over keyword search.

---

## 4. Graph RAG — Why It Helps with Survey Data

Survey data is inherently **relational**: respondents → answers → themes → segments → time periods.

**Graph RAG** builds a knowledge graph (entities + relationships), then retrieves **subgraphs** or **paths** relevant to the question.

**Example graph:**

[Respondent] → answered → [Question Q12: NPS]
[Respondent] → belongs_to → [Segment: Enterprise]
[Q12] → correlates_with → [Theme: Onboarding]
[Theme] → mentioned_in → [Open-text response chunk]

**Questions graph RAG handles well:**

- "Which themes drive low NPS in Enterprise vs SMB?"
- "How did sentiment on onboarding change after we launched Feature X?"
- "Show the path from detractor responses to recurring complaint topics"

**Flow:** Query → identify seed entities → traverse graph (1–3 hops) → retrieve linked text + metadata → LLM summarizes with relationships intact.

---

## 5. Where Graph RAG Fails

**Graph construction cost** — Entity extraction from raw surveys is hard and error-prone.

**Sparse or messy data** — Open-ended text without clear entities → weak graph.

**Simple factual lookup** — "What is question 5?" — overkill; vector or DB query is faster.

**Maintenance burden** — Graph must stay in sync as new surveys arrive.

**Long unstructured narratives** — Full policy documents don't map cleanly to nodes/edges.

**Scale on very large graphs** — Multi-hop traversal can become slow without careful design.

---

## 6. Vectorless RAG

**Vectorless RAG** skips embeddings. Retrieval uses:

- **BM25 / keyword search** (Elasticsearch, Azure AI Search full-text)
- **Metadata filters** (date, region, survey ID)
- **Structured queries** (SQL, MongoDB aggregation)
- **LLM-as-retriever** (agent reads indexes, file trees, or runs tools directly)

**When it shines:** Exact terminology, small corpora, compliance text, code/SKU lookup, or when embedding infrastructure isn't justified.

Question → Keyword / Filter / SQL → Ranked passages → LLM *(no vector step)*

---

## 7. Where Vectorless RAG Doesn't Help

**Paraphrased questions** — "time off" vs "leave policy" — BM25 misses unless synonyms are curated.

**Cross-language** — Embeddings handle multilingual similarity better.

**Conceptual similarity** — "refund process" vs "money back" — low keyword overlap.

**Large unstructured libraries** — Keyword search returns noise at scale.

**Relationship-heavy analytics** — Still need SQL or graph for joins and hops.

---

## 8. Decision Matrix — What to Use When

**FAQs & policies** → Use **Vector RAG**. Avoid graph-only for simple docs.

**Survey insights & correlations** → Use **Graph RAG** (+ vectors for open text). Avoid vector-only for multi-hop "why" questions.

**Exact IDs, codes, legal clauses** → Use **Vectorless** (BM25 + filters). Avoid pure semantic search.

**Metrics, counts, aggregations** → Use **SQL / structured queries**. Avoid chunk retrieval.

**Docs + SQL + document DB** → Use **Multi-source orchestrator**. Avoid a single retriever for all.

**Production at scale** → Use **Hybrid** (vector + keyword + graph + SQL). Avoid one-size-fits-all.

*[INSERT IMAGE: rag-decision-matrix-hd.png]*

---

## Bottom Line

**Vector RAG** = chunk → embed → index → similarity search → LLM. Great for documents.

**Multi-source RAG** = router sends questions to the right store, then merges context.

**Vector RAG fails** when you need relationships, exact matches, or aggregates.

**Graph RAG** shines on survey data — but costs more to build and maintain.

**Vectorless RAG** uses keywords and filters — fast and precise, but weak on paraphrases.

**Choose hybrid in production** — match the retrieval method to the question, not the other way around.

---

*Tags for Medium: Artificial Intelligence, RAG, Machine Learning, Data Engineering, LLM*
