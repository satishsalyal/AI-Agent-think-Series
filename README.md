# 🤖 Anatomy of an AI Agent

<p align="center"><img src="slideshow.gif" alt="Animated slideshow of the Anatomy of an AI Agent slides" width="900"></p>

**[▶️ Read slide by slide](slides/00-overview.md)**

## 📑 Notes

### [Anatomy of an AI Agent](slides/00-overview.md)

Five core building blocks: LLM, RAG, MCP, Skills and AI Agent.

### [1. LLM — The Brain](slides/01-llm.md)

- **What it is:** A Large Language Model (such as Gemini, GPT, or Claude) is the core reasoning engine that reads, writes, summarizes, and analyzes information.
- **Limitation:** Out of the box, it only knows what it was trained on—it has no built-in knowledge of your private business data, files, or live systems.
- **Role in an Agent:** Provides the intelligence and decision-making capability.

### [2. RAG — Brain + Library](slides/02-rag.md)

- **What it is:** Retrieval-Augmented Generation connects the LLM to an external knowledge base (your documents, PDFs, wikis, or databases).
- **How it helps:** Before answering, the system searches and retrieves relevant facts from your data rather than relying purely on memory or guessing.
- **Role in an Agent:** Grounds responses in accurate, up-to-date, domain-specific knowledge.

### [3. MCP — The Nervous System](slides/03-mcp.md)

- **What it is:** Model Context Protocol is an open standard that acts like a universal plug (similar to USB-C for AI) connecting models to external tools and data sources.
- **How it helps:** Instead of building custom one-off integrations for every app, MCP carries structured signals back and forth between the AI brain and your databases, cloud services, APIs, and codebases.
- **Role in an Agent:** Enables seamless, standardized connectivity across all your apps.

### [4. Skills — Muscle Memory](slides/04-skills.md)

- **What it is:** Packaged, reusable instructions, workflows, scripts, and best practices saved once and invoked whenever needed.
- **How it helps:** You do not have to re-explain formatting rules, coding standards, or multi-step procedures in every prompt.
- **Role in an Agent:** Ensures consistent, repeatable execution of specialized tasks.

### [5. AI Agent — Brain + Hands](slides/05-ai-agent.md)

- **What it is:** An autonomous system that brings all four layers together—using an LLM to reason, RAG for knowledge, MCP to connect to tools, and Skills for repeatable procedures.
- **How it helps:** Given a high-level goal, it breaks the work into steps, calls the right tools, checks its results, and completes the task end-to-end.
- **Core Formula:** `LLM (Brain) + RAG (Library) + MCP (Nervous System) + Skills (Muscle Memory) = AI Agent (Brain + Hands)`

### [Bonus: LLMs vs. AI Agents](slides/06-llm-vs-agent.md)

Use an LLM for direct, immediate tasks. Use an AI Agent for multi-step, tool-enabled workflows.

## 🖼️ Gallery

<table>
<tr>
<td align="center" valign="top" width="33%"><a href="slides/00-overview.md"><img src="images/00-overview.jpg" alt="Anatomy of an AI Agent" width="260"></a><br><sub>Anatomy of an AI Agent</sub></td>
<td align="center" valign="top" width="33%"><a href="slides/01-llm.md"><img src="images/01-llm.jpg" alt="1. LLM — The Brain" width="260"></a><br><sub>1. LLM — The Brain</sub></td>
<td align="center" valign="top" width="33%"><a href="slides/02-rag.md"><img src="images/02-rag.jpg" alt="2. RAG — Brain + Library" width="260"></a><br><sub>2. RAG — Brain + Library</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="slides/03-mcp.md"><img src="images/03-mcp.jpg" alt="3. MCP — The Nervous System" width="260"></a><br><sub>3. MCP — The Nervous System</sub></td>
<td align="center" valign="top" width="33%"><a href="slides/04-skills.md"><img src="images/04-skills.jpg" alt="4. Skills — Muscle Memory" width="260"></a><br><sub>4. Skills — Muscle Memory</sub></td>
<td align="center" valign="top" width="33%"><a href="slides/05-ai-agent.md"><img src="images/05-ai-agent.jpg" alt="5. AI Agent — Brain + Hands" width="260"></a><br><sub>5. AI Agent — Brain + Hands</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="slides/06-llm-vs-agent.md"><img src="images/06-llm-vs-agent.jpg" alt="Bonus: LLMs vs. AI Agents" width="260"></a><br><sub>Bonus: LLMs vs. AI Agents</sub></td>
</tr>
</table>
