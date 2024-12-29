# RAG agent
An agent that can answer questions about the content of PDF and markdown files.

At a high level, the agent will:

1. Run a similarity search against the vector store to retrieve the more relevant chunks of text for the received question.
2. Formulate a response based on the context.

![rag agent diagram](https://raw.githubusercontent.com/fabimass/ai-chatbot-multiagent/refs/heads/main/docs/images/agent_rag.png)

You will find the configuration for this agent in [backend/config.py](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/backend/config.py)


# SQL agent
An agent that can answer questions about a SQL database.

At a high level, the agent will:

1. Fetch the available schema from the database (tables, columns and data types)
2. Generate a query based on the question and information from the schema
3. Double-check the query for common mistakes and adjust if needed
4. Execute the query
5. Formulate a response based on the results

![sql agent diagram](https://raw.githubusercontent.com/fabimass/ai-chatbot-multiagent/refs/heads/main/docs/images/agent_sql.png)

# CSV

# API