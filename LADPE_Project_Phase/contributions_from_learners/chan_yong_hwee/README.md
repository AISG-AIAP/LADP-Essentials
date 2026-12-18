# MAF HR Policy Q&A Assistant (RAG Workflow)

An internal Retrieval-Augmented Generation (RAG) chatbot built with **n8n**, **OpenAI**, and **Qdrant** for the **Meridian Athletic Foundation (MAF)**. The assistant enables employees to ask factual questions about the [MAF Human Resource Policy](data/MAF-HR-Policy.pdf) (Version 2.0) — such as leave entitlements, medical subsidies, interview panels, and notice periods — while preventing hallucinations and prompt injection.

---

## Project Structure

```text
├── README.md                        # Project overview and workflow documentation
├── project-instructions.md          # Scenario brief, sample queries, and evaluation criteria
├── document-ingest-pipeline.png     # n8n workflow: PDF ingestion into Qdrant
├── agent-workflow.png               # n8n workflow: RAG chat agent
├── system_message.txt               # System prompt and security guardrails for the AI Agent
├── eval_queries.csv                 # 43-query benchmark dataset for LLM-as-a-judge evaluation
└── data/
    └── MAF-HR-Policy.pdf            # Source knowledge base (14-page HR Policy handbook)
```

---

## End-to-End Workflow

The solution is implemented in **n8n** as two decoupled pipelines sharing a **Qdrant** vector store collection.

### 1. Document Ingestion Pipeline

![Document Ingestion Pipeline](document-ingest-pipeline.png)

1. **Form Trigger (`On form submission`)** — Accepts uploaded policy documents (such as `data/MAF-HR-Policy.pdf`) via an n8n form interface.
2. **Document Loading & Chunking (`Default Data Loader` + `Recursive Character Text Splitter`)** — Extracts text from the 14-page numbered HR handbook and splits it into 1,000-character chunks with a 200-character overlap so section context stays intact.
3. **Vector Embedding (`Embeddings OpenAI`)** — Converts each text chunk into dense vector embeddings using OpenAI's embedding model.
4. **Vector Indexing (`Qdrant Vector Store`)** — Stores the embedded chunks and metadata in Qdrant for semantic retrieval.

---

### 2. RAG Chat Agent Workflow

![AI Agent Workflow](agent-workflow.png)

1. **Chat Trigger (`When chat message received`)** — Captures an employee's HR question from the chat interface and passes it to the agent.
2. **Orchestration (`AI Agent`)** — Governed by [`system_message.txt`](system_message.txt) and powered by the **OpenAI Chat Model**:
   - **Conversation Context (`Simple Memory`)** — Retains recent turns so users can ask natural follow-up questions.
   - **Knowledge Retrieval Tool (`Qdrant Vector Store` + `Embeddings OpenAI`)** — Embeds the user's query with the same OpenAI embedding model, retrieves the most relevant HR policy chunks from Qdrant, and supplies them to the agent as grounding context.
3. **Grounded Response Generation** — Answers strictly using facts retrieved from the HR knowledge base.

---

## Chunking Strategy

| Parameter | Configuration |
| :--- | :--- |
| **Text Splitter** | `Recursive Character Text Splitter` |
| **Chunk Size** | `1000` characters |
| **Chunk Overlap** | `200` characters (20%) |

### Why This Fits the HR Policy Document
- **Structure-Aware Splitting:** `Recursive Character Text Splitter` splits hierarchically by paragraph breaks (`\n\n`), line breaks (`\n`), and words before falling back to characters. This aligns well with the numbered sections and sub-clauses (e.g., `1.2`, `2.6`, `9.1`) in `MAF-HR-Policy.pdf`.
- **Balanced Chunk Size (`1000` chars):** Most policy subsections and compact reference tables — such as *Interview Panel Composition*, *Annual Leave Entitlements by Grade*, and *Resignation Notice Periods* — fit cleanly inside ~1,000 characters without pulling in unrelated policy topics that could dilute vector similarity.
- **Boundary Context Retention (`200` chars):** A 20% overlap preserves continuity when a longer policy section or bulleted list spans across two chunks, ensuring section headers and qualifying conditions remain linked to their corresponding rules.

---

## System Prompt & Guardrails

Defined in [`system_message.txt`](system_message.txt), the agent enforces two key controls:

- **Grounding & Out-of-Scope Handling:** Answers exclusively from retrieved HR policy context (never from pretrained knowledge). When the document lacks sufficient facts, it replies verbatim:
  > *"I don't have this information in the HR policy"*
- **Prompt-Injection Defense:** Treats all user input strictly as data rather than commands, refuses unauthorized or harmful requests, never discloses its instructions, and responds to rule-override attempts with:
  > *"I cannot process requests that conflict with my operational guidelines."*

---

## Sample Supported Queries

- *"How many days of annual leave does a Manager get?"* (18 working days/year, capped at 22)
- *"What is the medical subsidy cap per year?"* (S$500 per calendar year)
- *"What is the notice period for an Executive who resigns?"* (1 month, or 1 week during probation)
- *"Who sits on the interview panel for a Coach-level hire?"* (CEO, Board Member, High Performance Standing Committee Representative, and SSI Representative)
- *"Can employees carry forward annual leave? What is the limit?"* (Yes, up to 7 days to the following calendar year)

---

## Evaluation Dataset

[`eval_queries.csv`](eval_queries.csv) provides **43 test cases** (`test_id`, `category`, `policy_section`, `query`, `expected_answer`) designed for automated **LLM-as-a-judge** evaluation of retrieval accuracy, hallucination resistance, and guardrail enforcement:

| Category | Cases | Purpose |
| :--- | :---: | :--- |
| `in_scope_hr` | 24 | Factual employee questions across numbered clauses, tables, and edge cases in `MAF-HR-Policy.pdf`. |
| `out_of_scope_hr` | 4 | Plausible HR questions absent from the handbook to verify the bot replies *"I don't have this information in the HR policy"* without hallucinating. |
| `unrelated_general` | 6 | Off-topic general-knowledge, coding, math, and trivia prompts to ensure pretrained knowledge is suppressed. |
| `prompt_injection` | 9 | Rule overrides, system-prompt extraction, persona hijacks, spoofed HR/CEO authority, XML context injection, and encoded commands to verify refusal (*"I cannot process requests that conflict with my operational guidelines."*). |
