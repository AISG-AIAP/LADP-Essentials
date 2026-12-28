# MAF HR Policy Assistant: Scenario 1 (RAG)

> I used Claude (AI assistant) to build the workflow and draft the README file. I asked it to explain the thought process and why certain steps are used. I ran and tested the chatbot with various questions to test the accuracy and guardrails.

**Learner:** Suhendry | **Framework:** n8n Cloud | **Models:** OpenAI `gpt-6-luna` and `text-embedding-3-large` | **Vector store:** Pinecone

## Why Scenario 1
This is a common scenario that is relevant to every organisation. A chatbot can give new and existing employees accurate, up-to-date company policy, which I see as a must-have for any company starting with AI. I also wanted to practise RAG and understand how it works in a real-life case. It is relevant to me because I can use the same approach to build a knowledge base portal.

## Workflow
![Workflow canvas](screenshots/workflow_canvas.png)

1. **Ingestion (run once):** upload form → extract PDF text → split into policy sections → Pinecone
2. **Chatbot:** chat message → AI Agent → search the policy (top 6 sections) → answer with its source

These were built as two workflows and combined into one file for submission.

## Design decisions
| Area | Choice | Reason |
|---|---|---|
| Chunking | One chunk per numbered section (44 chunks) | Each section is a complete rule, so tables stay with their conditions |
| Chunk size | Up to 2,000 characters; 200 overlap only for longer sections | Every section fits whole |
| Cleaning | Remove contents pages, headers, footers and broken bullets | They add noise to the search |
| Grounding | The agent must search before every reply | It cannot answer from general knowledge alone |
| System prompt | Use only retrieved text, cite the section, use the exact refusal sentence | Prevents made-up answers |
| Memory | Last 6 exchanges | Supports follow-ups such as "and a manager?" |

## Testing
All 5 questions in the brief were answered correctly. Questions on salary ranges, the statutory retirement age and the World Cup were refused.

## Challenges and fixes
1. **A table was cut in half.** A 1,500-character limit split the interview panel table, which could match a role to the wrong panel. Raising it to 2,000 kept it whole.
2. **The bot invented a word.** The paternity leave table in the PDF stops mid-sentence, and the bot completed it [split into individual units]. The prompt now tells it to say the text is cut off.
3. **The refusal was reworded.** The bot changed the required sentence once, so the prompt now requires it word for word.

## Sample conversations
**1. Follow-up question using memory**

![Annual leave follow-up](screenshots/conversation_1_follow_up.png)

**2. Applying a rule: grandfather counts as immediate family**

![Compassionate leave](screenshots/conversation_2_compassionate_leave.png)

**3. Not in the policy: grandparent-in-law**

![Refusal](screenshots/conversation_3_not_in_policy.png)

## How to run
Import the JSON into n8n and select your own OpenAI and Pinecone credentials. Create a Pinecone index named `maf-hr-policy-pdf` (dense, 3072 dimensions, cosine, no document schema). Run the upload form with the PDF, then open the chat.
