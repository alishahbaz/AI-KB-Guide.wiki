# 🔍 RAG: Retrieval-Augmented Generation

RAG transforms an LLM from a "Closed-Book" student (relying on memory) to an "Open-Book" student (relying on a library).

## The Vector Pipeline
1. **Chunking**: Break a 100-page PDF into 500-word pieces.
2. **Embedding**: Use a model (like `text-embedding-3-small`) to turn that text into a vector (e.g., `[0.12, -0.05, 0.88...]`).
3. **Indexing**: Store that vector in a database (Pinecone, Weaviate, Milvus).
4. **Querying**: When a user asks a question, embed the question and find the closest vectors in the DB.

## Hallucination Mitigation
RAG reduces hallucinations by forcing the model to use **grounding**.
**The "Grounding" Prompt:**
> "Answer the question using ONLY the provided context. If the answer is not in the context, say 'I do not know'. Do not use your internal knowledge."

## Advanced RAG Patterns
- **Hybrid Search**: Combining Keyword search (BM25) with Semantic search (Vectors).
- **Reranking**: Retrieving 20 documents, but using a second, smaller model to pick the best 3.
