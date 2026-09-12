---
marp: true
theme: default
paginate: true
backgroundColor: #fff
---

# 📽️ Engineering the AI Stack
## From Next-Token Prediction to Autonomous Agents

**Presenter:** [Your Name]
**Topic:** The Full-Stack AI Lifecycle

---

# 🗺️ The Big Picture: Human vs. AI
**The AI Stack is a mirror of human cognition.**

```mermaid
flowchart TD
    subgraph Human[Human Analogy]
    B[Brain] --> S[School/Training]
    B --> N[News/RAG]
    B --> R[Rules/System Prompt]
    B --> NS[Nervous System/MCP]
    NS --> H[Hands & Feet/Tools]
    end
    
    subgraph AI[AI System]
    L[LLM] --> T[Tuning/LoRA]
    L --> RG[RAG]
    L --> SP[System Prompt]
    L --> MCP[MCP Protocol]
    MCP --> TL[APIs & Tools]
    end
```

---

# 🧠 Module 1: The LLM Brain
**It' idea: Statistics, not Magic.**

- **Tokens**: AI sees numbers (tokens), not words.
- **Next-Token Prediction**: The model asks: *"What is the most likely next piece of text?"*
- **Context Window**: The "Short-Term Memory." Once a token leaves the window, it is forgotten.
- **Temperature**: 
  - `0.0` $\rightarrow$ Precise, Deterministic, Boring.
  - `1.0` $\rightarrow$ Creative, Random, Risky.

---

# ⚙️ Module 2: Adaptation
**Prompting vs. Training**

| Feature | Prompting (In-Context) | Training (Fine-Tuning) |
| :--- | :--- | :--- |
| **Analogy** | Giving a student a textbook | Sending them to medical school |
| **Speed** | Instant | Slow (Days/Weeks) |
| **Permanence** | Temporary (Session only) | Permanent (Weight change) |
| **Cost** | Token cost per request | GPU Compute cost |

**The Pro Tip: LoRA (Low-Rank Adaptation)**
Instead of training the whole brain, we add tiny "Adapter" layers. 
**Result:** 1% of the parameters, 99% of the performance.

---

# 🔍 Module 3: Grounding (RAG)
**Solving the Hallucination Problem.**

**The Problem:** LLMs lie when they don't know the answer.
**The Solution: RAG (Retrieval-Augmented Generation)**

```mermaid
flowchart LR
    Q[Question] --> E[Embedding]
    E --> V[(Vector DB)]
    V --> C[Context Chunks]
    C --> P[Augmented Prompt]
    P --> LLM[LLM]
    LLM --> A[Fact-Based Answer]
```

- **Embeddings**: Converting meaning into a coordinate in space.
- **Vector DB**: Searching by *meaning*, not keywords.

---

# 🛠️ Module 4: Agency & MCP
**From "Chatting" to "Doing."**

**Agentic Loop (ReAct):**
`Thought` $\rightarrow$ `Action` $\rightarrow$ `Observation` $\rightarrow$ `Repeat`

**The MCP (Model Context Protocol):**
A universal "USB port" for AI. Instead of building 100 custom connectors for 100 tools, we use one standard protocol to link LLMs to any database or API.

---

# 🛡️ Module 5: Production Security
**The "Shield" Layer.**

1. **Prompt Injection**: When untrusted input hijacks the system prompt.
2. **Deterministic Guardrails**: 
   - **Rule**: Never let an LLM do math or logic.
   - **Solution**: Use the LLM to *write* the script, use Python to *run* it.

```mermaid
flowchart TD
    In[User Input] --> LLM[LLM Planner]
    LLM --> Dec{Need Calculation?}
    Dec -->|Yes| Py[Run Python Script]
    Dec -->|No| Text[Generate Text]
    Py --> Out[Verified Result]
    Text --> Out
```

---

# 🏁 Summary: The AI Stack
**The Journey to Reliability**

1. **Foundations**: Understand the LLM Brain.
2. **Grounding**: Use RAG to stop hallucinations.
3. **Agency**: Use MCP and Tools to take action.
4. **Security**: Use deterministic scripts and guardrails.

**Goal:** Move from a "Cool Demo" $\rightarrow$ "Reliable Software."