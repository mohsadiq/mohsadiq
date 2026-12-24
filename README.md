## Hi, I'm Sadiq 👋
 
AI engineer in the London area, building agents that are safe to put near real systems: scoped tool access, guardrails, human approval and evals.
 
My background is 13+ years in platform engineering and production support, including regulated banking.
 
### Projects
 
**[AWC LangGraph Agent](https://github.com/mohsadiq/awc-langgraph-agent)**
A customer-service agent for a fictional bike company. It answers from SQL Server and hybrid RAG, cites documents, understands follow-up questions and asks for human approval before acting. It passes 116 of its 129 eval questions (90%); the first time it saw new questions, it scored 77%. [Case study: the confident wrong answer that passed its own safety check](https://github.com/mohsadiq/awc-langgraph-agent/blob/main/docs/case-study.md).
 
**[SQLGuard MCP](https://github.com/mohsadiq/sqlguard-mcp)**
An MCP server that gives agents read-only access to SQL Server, with AST-based query validation, a least-privilege login and audit logging.

**[AWC Docs Pipeline](https://github.com/mohsadiq/awc-docs-pipeline)**
Keeps the agent's document index up to date. It embeds only changed files, sets bad ones aside, and publishes a new index only if search still finds the right documents.

**[AWC Router Fine-tune](https://github.com/mohsadiq/awc-router-finetune)**
Can a small fine-tuned model route questions as well as a 14B prompt? Nearly: 84 against 88 out of 100, and over 100 times faster. One extra rule in code took the prompt to 91.
 
### Tools I work with
 
- **Agents:** MCP, LangGraph, LangChain, Microsoft Agent Framework, Microsoft Foundry, Copilot Studio
- **Code:** Python, SQL, FastAPI, C#/.NET, TypeScript, Node.js, PowerShell
- **Cloud and operations:** Azure, AKS, Docker, Azure DevOps, Dynatrace
 
### Currently
 
Building a large language model from scratch to understand what is under the hood.
 
