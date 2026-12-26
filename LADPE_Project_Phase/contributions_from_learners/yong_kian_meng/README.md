# Scenario 2 – Investment Climate Research Agent

**Author:** Yong Kian Meng

**Programme:** AI Singapore LADP Essentials


## 1. Project Overview

This project develops an AI-powered Investment Climate Research Agent based on the 2025 Singapore Investment Climate Statement published by the U.S. Department of State.

I selected Scenario 2 to deepen my understanding of Retrieval-Augmented Generation (RAG), vector databases and multi-agent workflows. I was particularly interested in exploring how AI can retrieve information from a lengthy document and transform it into structured, evidence-based analysis. 
Earlier this year, i was involved in a group project in the company training on AI where we had to propose a work problem and present an agentic workflow solution. Moreover, chatbot is not so relevant in my daily work due to the nature of my logistics industry as customers demand quick response through email. Therefore, the choice of agentics workflow scenario is preferred to a chatbot.

The choice of LLM eg GPT6 Luna , large embedding, use of pinecone largely mirror the course video example to build. 

## 2. Technology Stack

- **Framework:** n8n
- **LLM:** OpenAI GPT-6 Luna
- **Embedding Model:** text-embedding-3-large (3,072 dimensions)
- **Vector Database:** Pinecone
- **Knowledge Base:** 2025 Singapore Investment Climate Statement (64 pages)
- **User Interface:** n8n native chat

## 3. Workflow Architecture and Design Decisions

The solution consists of two components:

**Knowledge Base Ingestion**
- Extracts text and essential metadata from the source PDF.
- Uses recursive character splitting with a chunk size of 1,000 characters and an overlap of 200 characters.
- Generates embeddings and stores them in a dedicated Pinecone namespace.

**Research and Analysis**
- The Research Agent retrieves relevant evidence from Pinecone using semantic search and performs additional targeted searches when necessary.
- The Analyst Agent transforms the research findings into structured analysis, business implications, risks and recommendations.
- Both agents are instructed to rely strictly on source evidence, preserve references and acknowledge information gaps.

The separation of research and analysis provides clearer responsibilities and greater visibility into the workflow.

## 4. Challenges and Improvements

The project underwent several iterations (V1–V5), progressing from a basic RAG workflow to a dual-agent architecture.

Key challenges included excessive token consumption, repetitive retrieval, omission of relevant evidence and incorrect interpretation of regulatory applicability.

Improvements included metadata optimisation, targeted retrieval strategies and stronger grounding instructions. The final submission configuration was selected to achieve a reasonable balance between response quality, factual accuracy and resource consumption.

## 5. Testing and Validation

| Test Scenario | Result |
|---|---|
| Attractive investment climate features | Pass |
| Regulatory requirements for a U.S. fintech company | Pass with limitations |
| Employment Pass vs S Pass requirements | Pass |
| Intellectual property and dispute settlement | Pass |
| Out-of-scope question (Barbie movie) | Pass |

The workflow demonstrated successful knowledge retrieval, structured analysis, source referencing and appropriate handling of out-of-scope questions.

Retrieval completeness remains a limitation. The responses reflect the 2025 source document rather than live regulatory information.

## 6. Workflow Screenshot


- [Overall Workflow Architecture](screenshots/workflow_canvas.png)


**Detailed Workflow Views:**

- [Knowledge Base Ingestion](screenshots/workflow_ingestion.png)
- [Investment Climate Research and Analysis](screenshots/workflow_research_analysis.png)

## 7. Sample Conversations

- Fintech Regulatory Requirements ([Part 1](screenshots/conversation_1_fintech.png) | [Part 2](screenshots/conversation_1_fintech_continued.png))
- Employment Pass vs S Pass ([Part 1](screenshots/conversation_2_work_passes.png) | [Part 2](screenshots/conversation_2_work_passes_continued.png))
- Intellectual Property and Dispute Settlement ([Part 1](screenshots/conversation_3_ip.png) | [Part 2](screenshots/conversation_3_ip_continued.png))
- [Out-of-Scope Question](screenshots/conversation_4_out_of_scope.png)

