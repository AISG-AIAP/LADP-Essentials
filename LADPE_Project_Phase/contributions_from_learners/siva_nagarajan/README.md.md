Which scenario you chose and why

I chose Scenario 2, "Singapore Investment Climate Statement (2025)". This was a familiar subject for me and reading through the details I found it interesting and the document was also dense containing more than 60 pages which I thought will form a balanced document for the project.


Which framework you used (n8n, Flowise, etc.)

Used n8n as I went through the videos the second time to understand n8n since Flowise was sunset by the time I started on the project. 

The agentic flow starts with a Chat Input node that waits for the prompt and connects to a Retriever Agent, that retrieves relevant sections from the document vector database, provides a structure output to an Analysis Agent that analysis the data and provides a key insights and recommendations, that gets passed on to a Reporting agent that produces a well documented report to address the user query. The flow uses a "human in the loop" chat to get a confirmation from the user before the report is stored to Google Docs. 


Your design decisions (e.g., chunking strategy, model choice, prompt design)

I used a Qdrant vector database to store the embeddings. Used OpenAI as the embedding model. Embedding batch size I used was 200. Used OpenAI's large embedding model with dimension of 3072 and Cosine similarity. 

For the systems prompts I tried to be as detailed as possible, 

1. The Retriever agent prompt encourages the agent to use a retrieve, review and retrieve again loop until all relevant sections of the document are retrieved to answer the query. 
2. The Analysis agent prompt instructs the agent to identify the key aspects, regulatory requirements, and other important considerations from the output of the Retriever agent. 
3. The Reporting agent prompt instructs it to use the context provided by the Retriever Agent and using the details from the Analysis agent to provide a comprehensive report of 500-700 words.   


Any challenges faced and how you resolved them

The biggest challenge I faced was writing the prompts and getting them to work and designing the structured output formats for each agent. I tried different combinations and wordings tested the output from each to finalize the prompts and structured output formats. 

Screenshots of your workflow canvas and at least 3 sample conversations


![alt text](image-2.png)

1. "What are the key regulatory requirements for a U.S. fintech company wanting to set up operations in Singapore?"
2. "What is the role of unions in Singapore workforce developments"
3. "Compare the Employment Pass and S Pass requirements, including minimum salaries". 
4. "What protections exist for foreign investors regarding intellectual property and dispute resolution?"