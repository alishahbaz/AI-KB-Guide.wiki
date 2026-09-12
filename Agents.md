# ⚙️ Tools & Agents

An LLM is a brain. An **Agent** is a brain with **Hands**.

## 1. Tool Use (Function Calling)
The model is given a list of tool descriptions. When it realizes it cannot solve a problem with text alone, it outputs a structured request (usually JSON).

**Example:**
`User: "What is the price of NVDA stock?"`
`LLM: { "tool": "get_stock_price", "arguments": { "symbol": "NVDA" } }`

## 2. The Agentic Loop (ReAct)
Agents don't just answer; they **loop**.
1. **Thought**: "I need to find the user's account ID first."
2. **Action**: `call_api("get_user_id", "username")`
3. **Observation**: "User ID is 12345."
4. **Thought**: "Now I can check the balance for 12345."
5. **Action**: `call_api("get_balance", "12345")`

## 3. Planning & Memory
- **Planning**: The ability to break a complex goal ("Plan a trip to Japan") into 10 sub-tasks.
- **Memory**: Using a database to remember user preferences across different sessions.

---
[Next: The MCP Protocol](MCP)
