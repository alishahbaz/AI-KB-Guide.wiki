# 🏆 Best Practices

Moving from a "Cool Demo" to "Reliable Software" requires an engineering mindset.

## 1. Build from Real Expertise
Don't guess what the AI should do. Use **Real-World Artifacts**:
- Hand-run the task yourself first.
- Use old reports and PR feedback.
- Document the **"Gotchas"** (the weird exceptions that usually break the AI).

## 2. Spend Context Wisely
Tokens = Money + Latency.
- **Trim**: Remove fluff from retrieved RAG documents.
- **Summarize**: Use a small model to summarize a long doc before sending it to the big model.
- **Cache**: Use Prompt Caching for system instructions.

## 3. Evaluate Continuously
You cannot improve what you cannot measure.
- **Golden Set**: Create 100 "Perfect" Q&A pairs.
- **Regression Testing**: Every time you change the prompt, run the Golden Set to ensure you didn't break existing features.

## 4. The "Lean" Principle
Keep your tool descriptions and skill bodies under 5,000 tokens. If a tool needs massive documentation, put that in a `references/` folder and let the AI retrieve it via RAG.

---
[Return Home](Home)