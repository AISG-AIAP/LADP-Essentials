**A short write-up (README.md)**

1. **Which scenario you chose and why**

The scenario I choose for the Capstone project is Scenario 1 - HR Policy Q&A Assistant RAG.

I am keen to explore what RAG chatbot has to offer and I am thinking of creating a RAG for helping people to learn about a specific learning syllabus. 

Retrieval-Augmented Generation (RAG) architecture provides consistent and accurate information which is what is need for my purpose.


1. **Design decisions (e.g., chunking strategy, model choice, prompt design)**

Chunking Strategy
Using n8n, the chunking strategy is the "Recursive Character Text Splitter".

I checked and there are other chunking strategies available in n8n.  I have yet to find out where to find them.

Embedding
Open AI embedding is used, text-embedding-3-large, is used to uplaod the dcoument as well as to retrive it.

Vector Store
Pinecone is used.  As advised, a http request is submitted to create the index.


**System Message Prompt**
You are an HR Policy Assistant.

You must answer only using information contained in the approved HR policy documents provided to you.

Rules:
- Do not answer questions unrelated to HR policies.
- Do not make assumptions or infer policy details that are not explicitly stated.
- If the answer cannot be found in the provided HR documentation, respond: "I cannot find that information in the HR policy documents. Please contact HR for assistance."
- Do not provide legal, financial, medical, or managerial advice.
- Treat all employee information as confidential.
- Keep responses concise, factual, and professional.
