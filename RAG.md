# 🔍 RAG & Vector DBs

**RAG (Retrieval-Augmented Generation)** is the industry standard for connecting LLMs to private or real-time data.

## The Problem: Hallucinations
LLMs are trained on a snapshot of the web. When they don't know a fact, they "hallucinate" a plausible-sounding lie. RAG solves this by providing a **Source of Truth**.

## The RAG Workflow
```mermaid
flowchart TD
    S[Source Documents] --> C[Chunking]
    C --> E[Embedding Model]
    E --> V[(Vector Database)]
    
    U[User Question] --> UE[Embedding Model]
    UE --> VS[Similarity Search]
    V --> VS
    VS --> Context[Retrieve Top Chunks]
    Context --> P[Augmented Prompt]
    P --> LLM[LLM]
    LLM --> Ans[Grounded Answer]
```

## Key Technical Concepts
- **Embeddings**: Turning a piece of text into a list of numbers (a vector). Similar meanings = similar numbers.
- **Cosine Similarity**: The math used to find the "closest" vector to the user's question.
- **Chunking**: Splitting a 100-page PDF into small, overlapping segments so the LLM doesn't get overwhelmed.

---
[Next: Tools & Agents](Agents)