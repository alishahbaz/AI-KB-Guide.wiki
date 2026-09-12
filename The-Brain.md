# 🧠 The LLM Brain: Deep Dive

An LLM is a **probabilistic autoregressive transformer**. To build with them, you must understand three core mechanics:

## 1. Tokenization
LLMs do not see characters. They see **Tokens**.
- `Hello` $\rightarrow$ `[15496]`
- ` la la la` $\rightarrow$ `[11, 543, 543, 543]`
- **Impact**: This is why LLMs struggle with spelling or counting letters—they aren't seeing letters, they are seeing "concept chunks."

## 2. The Autoregressive Loop
The model predicts one token, appends it to the prompt, and feeds it back into itself.

```mermaid
sequenceDiagram
    participant P as Prompt
    participant M as LLM
    P->>M: "The weather is"
    M-->>P: " sunny"
    P->>M: "The weather is sunny"
    M-->>P: " and"
    P->>M: "The weather is sunny and"
    M-->>P: " warm"
```

## 3. The Context Window
Think of the context window as the **RAM** of the AI.
- Everything (System Prompt + History + RAG Context + Current Question) must fit here.
- If the window is 128k tokens and you send 129k, the first 1k are deleted.

---
[Next: Adaptation & Tuning](Adaptation)