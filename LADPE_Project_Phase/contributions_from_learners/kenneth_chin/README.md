# Scenario Reason

I picked scenario 3 because I did a similar project in the past to create a chatbot. At that time, there was nothing about RAG.

# Framework

I chose the n8n framework.

# Design Decisions

I used Pinecone for the vector store and OpenAI GPT-6-luna for the LLM. The embedding model is OpenAI text-embedding-3-large.

# Challenges

Challenge 1:
Agent gave the message "Error in sub-node ‘Embeddings Contoso OpenAI’".

Solution:
I switched to use gateway credits.

Challenge 2:
Agent gave an answer to an irrelevant question.

Solution:
I adjusted the system message to give an appropriate response.

# Sample Conversations

Question 1:
What industry does Contoso Electronics operate in, and what are all eight of Contoso's company values?

Response:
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

The question is to check if the answer is grounded in the handbook. The response is accurate.

Question 2:
What does Contoso's Workplace Safety Program include, and who should I notify immediately if I witness workplace harassment, bullying, or a threat of violence?

Response:
Contoso’s Workplace Safety Program includes:
• Identifying and assessing hazards, then reducing or eliminating them
• Safety training and necessary personal protective equipment (PPE)
• Emergency preparedness procedures
• Reporting safety concerns or incidents to the Safety Department
• Regular safety inspections
• Keeping records of incidents, inspections, and training
The handbook treats harassment, bullying, and threats of violence as workplace violence. If you believe you’re in danger or witness workplace violence, notify your supervisor or Human Resources Representative immediately.

The response showed correct handling of safety, privacy, and whistleblower policies as there is mention of the safety program and the people to contact.