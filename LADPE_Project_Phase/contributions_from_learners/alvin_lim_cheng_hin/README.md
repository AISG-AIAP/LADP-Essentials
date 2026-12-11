# MAF HR Policy RAG Chatbot

## 1. System Overview & Dual-Pipeline Architecture

The **MAF HR Policy RAG Chatbot** is built on **n8n Cloud** to provide Meridian Athletic Foundation (MAF) employees with factual, policy-grounded answers from the *MAF Human Resource Policy (Version 2.0)* handbook.

To balance zero infrastructure cost with reliable persistence for a proof-of-concept (PoC), the workflow is decoupled into two independent pipelines on a single canvas:

1. **Document Ingestion Pipeline (Write Path):** Triggered via an n8n Form (`On form submission`) accepting a binary PDF upload (`policy_pdf`), splitting the text, generating vector embeddings, and inserting them into Qdrant Cloud.

![Document Ingestion Pipeline](document_ingestion_pipeline.png?raw=true "Ingestion Pipeline")

2. **Employee Q&A Chat Pipeline (Read Path):** Triggered via n8n's hosted chat interface (`When chat message received`), routing queries through a LangChain Tools Agent (`AI Agent`) equipped with conversational buffer memory and a semantic retrieval tool (`maf_hr_policy_search`).

![Employee Q&A Chat Pipeline](employee_chat_pipeline.png?raw=true "Chat Pipeline")

---

## 2. Chunking Strategy & Vector Configuration

### Chunking Parameters
* **Splitter Node:** `Recursive Character Text Splitter` (`textSplittingMode: custom` inside `Default Data Loader`)
* **Chunk Size:** `800` characters
* **Chunk Overlap:** `150` characters

### Rationale for a Numbered Policy Document
* **Preserving Structural Boundaries:** Unlike fixed-character splitting—which cuts arbitrarily mid-sentence or mid-table—recursive splitting prioritizes paragraph breaks (`\n\n`), line breaks (`\n`), and sentence boundaries. This keeps numbered clauses (such as *2.7 Marriage Leave* or *3.1 Medical & Dental Benefits*) and compact tables (such as *2.6 Annual Leave* and *9.1 Resignation & Notice Periods*) intact.
* **Subsection-Aligned Window (`800` characters):** Most standalone subsections in the 14-page handbook span roughly 450 to 900 characters. An 800-character budget typically encapsulates a complete policy rule alongside its section number and title in a single chunk.
* **Continuity Across Multi-Part Rules (`150` characters overlap):** A ~19% overlap ensures that multi-part policies spanning two chunks (such as *2.8 Maternity Leave* or *9.3 Termination by the Foundation*) retain their qualifying conditions and section headers across adjacent vectors.

### Vector Space Alignment
* **Dimensions & Metric:** The Qdrant collection is configured with **3,072 dimensions** and **Cosine** similarity to match the default output dimensionality of `models/gemini-embedding-001`.
* **Symmetric Retrieval:** Both the ingestion node (`Embeddings Google Gemini`) and the query tool (`Embeddings Google Gemini1`) use the exact same embedding model so user questions and policy chunks map into the same semantic vector space.

---

## 3. Model Selection & Inference Parameters

### Chat Model (`models/gemini-3.5-flash-lite`)
* **Cost & Latency:** Selected for free-tier availability via Google AI Studio and fast response generation in interactive chat sessions.
* **Low Temperature (`0.1`):** Configured at `temperature: 0.1` to suppress creative sampling and ensure deterministic, verbatim adherence to policy figures (e.g., `S$500` medical subsidy, `S$250` dental subsidy, `14 days` outpatient sick leave).

### Agentic Retrieval (`retrieve-as-tool`)
* Rather than forcing a static vector lookup on every message, the Qdrant node is exposed to the `AI Agent` as a callable tool (`maf_hr_policy_search`) with a targeted description covering HR domains (*recruitment, probation, working hours, leave entitlements, medical/dental benefits, appraisals, grievances, and resignation/termination*).
* This allows the agent to invoke targeted semantic searches for policy questions while efficiently handling conversational greetings or out-of-scope prompts.

---

## 4. Prompt Engineering & Guardrails

The `AI Agent` system prompt enforces four behavioral constraints to prevent hallucination and ensure compliance with MAF's governance rules:

1. **Strict Context Grounding:** Instructs the LLM to rely *exclusively* on retrieved excerpts from *MAF Human Resource Policy (Version 2.0)* and explicitly prohibits extrapolating from general HR practices or external Singapore employment legislation.
2. **Deterministic Out-of-Scope Fallback:** Forces an exact, unembellished refusal string (`"I don't have this information in the HR policy."`) whenever a query falls outside the handbook (e.g., IT password resets) or lacks supporting evidence in the retrieved chunks.
3. **Numerical Precision & Source Attribution:** Requires quoting exact dollar caps, notice periods, and conditions alongside the exact Section number and title (e.g., *Section 2.6 Annual Leave*) so employees can verify answers directly in the handbook.
4. **Contractual Precedence Handling:** Incorporates the handbook's *Important Notice* rule, reminding employees that where any handbook provision conflicts with an individual's *Letter of Appointment*, the *Letter of Appointment* prevails.

---

## 5. Sample Conversations

### Conversation 1

![Carry Forward Annual Leave](annual_leave.png?raw=true "Annual Leave")

### Conversation 2

![Carry Forward Medical Subsidy or OIL](carry_forward.png?raw=true "Medical Subsidy or OIL")

### Conversation 3

![Coach Annual Leave or Resignation Period](coach_annual_leave.png?raw=true "Coach AR or Resignation")

### Conversation 4

![Interview panel for Manager](manager_interview_panel.png?raw=true "Manager interview panel")

### Conversation 5

![Medical Subsidy Cap](medical_subsidy.png?raw=true "Medical Subsidy")

### Conversation 6

![Reset Laptop Password](reset_password.png?raw=true "Reset Password")
