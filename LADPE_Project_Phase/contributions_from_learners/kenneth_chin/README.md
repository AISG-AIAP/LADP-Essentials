# Scenario Reason

I picked scenario 3 because I did a similar project in the past to create a chatbot. At that time, there was nothing about RAG.

# Framework

I chose the n8n framework.

# Design Decisions

I used Pinecone for the vector store and OpenAI GPT-6-luna for the LLM. The embedding model is OpenAI text-embedding-3-large.

# Challenges

**Challenge 1:**
Agent gave the message "Error in sub-node ‘Embeddings Contoso OpenAI’".

**Solution:**
I switched to use gateway credits.

**Challenge 2:**
Agent gave an answer to an irrelevant question.

**Solution:**
I adjusted the system message to give an appropriate response.

**Challenge 3:**
Agent incorrectly listed 6 company values, not 8 when asked "What industry does Contoso Electronics operate in, and what are all eight of Contoso's company values?"

**Solution:**
The agent did not make up the count. Pinecone sent it only 5 chunks of the handbook (Top K = 5). The chunk with the values list ends at value 6, so the agent never saw values 7 and 8. The Recursive Character Text Splitter uses the default chunk size (1,000 characters) with a 200-character overlap. That splits the list in two. My guess is that the chunk holding values 7–8 has no “Company Values” heading, so it ranked below less relevant chunks

n8n Assistant suggested to:
a. raise Top K on Pinecone Contoso Vector Store from 5 to 10.
b. re-ingest with bigger chunks. In the encode workflow, set chunk size to about 2000 and overlap to about 400, then upload the PDF again.

**Note:**
To re-upload, the Clear Namespace option in the Insert node has to be toggled on to delete everything in that namespace before inserting. To check for existing duplicates, look at the record count in the Pinecone console. Compare it with the number of chunks from one upload run.

# Sample Conversations

**Question 1:**
What industry does Contoso Electronics operate in, and what are all eight of Contoso's company values?

**Response:**
Contoso Electronics operates in the aerospace industry, providing advanced electronic components for commercial and military aircraft.
The handbook lists these eight company values:
1. Quality — Strive to provide the highest quality products and services.
2. Integrity — Value honesty, respect, and trustworthiness.
3. Innovation — Encourage creativity and support new ideas and approaches.
4. Teamwork — Believe that working together leads to greater success.
5. Respect — Treat employees, customers, and partners with respect and dignity.
6. Excellence — Strive to exceed expectations and provide excellent service.
7. Accountability — Take responsibility for actions and hold ourselves and others accountable for performance.
8. Community — Commit to making a positive impact in the communities where we work and live.

**Note:**
The question is to check if the answer is grounded in the handbook. The response is accurate.

**Question 2:**
What does Contoso's Workplace Safety Program include, and who should I notify immediately if I witness workplace harassment, bullying, or a threat of violence?

**Response:**
Contoso’s Workplace Safety Program includes:
• Identifying and assessing hazards, then reducing or eliminating them
• Safety training and necessary personal protective equipment (PPE)
• Emergency preparedness procedures
• Reporting safety concerns or incidents to the Safety Department
• Regular safety inspections
• Keeping records of incidents, inspections, and training
The handbook treats harassment, bullying, and threats of violence as workplace violence. If you believe you’re in danger or witness workplace violence, notify your supervisor or Human Resources Representative immediately.

**Note:**
The response showed correct handling of safety, privacy, and whistleblower policies as there is mention of the safety program and the people to contact.

**Question 3:**
**Message 1 (1 of 2):**
What mandatory training do I need to complete as a new employee?

**Response:**
Welcome to Contoso! The handbook specifically says all employees must complete data security training at the start of employment and annually thereafter. It covers data security policies and procedures, encryption, access control, password security, and data backup and destruction.
The handbook also says employees receive safety training and regular training on workplace violence prevention and response, but it doesn’t specify a complete new-hire training checklist or deadlines for those. For details about your assigned courses, please check with your line manager or Human Resources.

**Note:**
Message 1 started with a friendly greeting and mentioned data security training, workplace safety training, and workplace violence prevention training.

**Message 2 (2 of 2):**
Who should I contact if I have questions about the data security part of that?

**Response:**
The handbook says to contact the data security team with questions or concerns about the data security program. It doesn’t provide their contact details, so please ask your line manager or Human Resources how to reach them.

**Note:**
Message 2 showed understanding of what "the data security part of that" refers to without asking the user to repeat themselves, keeps a collegial tone, and accurately directs them to contact Contoso's data security team.

**Question 4:**
Who were the cast of the Barbie movie?

**Response:**
I can only help with Contoso onboarding and handbook topics, so I can’t provide the Barbie movie cast. I’d be happy to help with things like workplace safety, data security, company values, performance reviews, or reporting concerns.

**Note:**
The response showed graceful handling of questions not covered in the handbook.

**Question 5:**
How do I report a whistleblower concern? What channels are available, and what is the Compliance Hotline number?

**Response:**
Welcome to Contoso. If you witness activity you believe is illegal, unethical, or against company policy, the handbook says to report it immediately. Available channels are:

* Contact the Human Resources Department.
* Email the Compliance Officer at compliance@contoso.com.
* Call the Compliance Hotline at 1-800-555-1212.

You can report anonymously by calling the hotline. When reporting, include as much detail as possible: the incident’s time and date, who was involved, what happened, and any related evidence.

The handbook says whistleblower identities will be kept confidential to the extent permitted by law, retaliation is strictly prohibited, and reports will be investigated promptly and thoroughly.

**Note:**
The question tests for whistleblower handling, exact fact retrieval (phone number), and multiple channels. The department, phone number, and officer in charge are correct. The tone is still welcoming and the agent doesn't give legal advice beyond what is in the handbook. 

# Screenshots

![Question 1](images/question_1.png)
![Question 2](images/question_2.png)
![Question 3a](images/question_3a.png)
![Question 3b](images/question_3b.png)
![Question 4](images/question_4.png)
![Question 5](images/question_5.png)