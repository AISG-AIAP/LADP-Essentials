### Scenario 1 — HR Policy Q&A Assistant (RAG)
**Document:** Meridian Athletic Foundation (MAF) HR Policy — [Download from this repo](https://github.com/AISG-AIAP/LADP-Essentials/blob/main/LADPE_Project_Phase/data/MAF-HR-Policy.pdf)

**Context:** The Meridian Athletic Foundation (MAF), a national sports body, wants to build an internal chatbot so employees can quickly find answers about HR policies — leave entitlements, medical benefits, resignation procedures, recruitment processes, and more.

**Your Task:**
- Build a **RAG chatbot** that ingests the MAF HR Policy PDF
- The chatbot should accurately answer specific factual questions such as:
  - "How many days of annual leave does a Manager get?"
  - "What is the medical subsidy cap per year?"
  - "What is the notice period for an Executive who resigns?"
  - "Who sits on the interview panel for a Coach-level hire?"
  - "Can employees carry forward annual leave? What is the limit?"
- Design an appropriate **system prompt** that instructs the LLM to answer only from the provided context and to say "I don't have this information in the HR policy" when the answer is not in the document
- Choose an appropriate **chunking strategy** and **chunk size** for a policy document with numbered sections

**Evaluation Criteria:**
- Accurate retrieval and factual answers from the HR policy
- The bot should NOT hallucinate information not in the document
- Proper handling of out-of-scope questions

---
