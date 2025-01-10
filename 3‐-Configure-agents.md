# RAG agent
An agent that can answer questions about the content of PDF and markdown files.

At a high level, the agent will:

1. Run a similarity search against the vector store to retrieve the more relevant chunks of text for the received question.
2. Formulate a response based on the context.

![rag agent diagram](https://raw.githubusercontent.com/fabimass/ai-chatbot-multiagent/refs/heads/main/docs/images/agent_rag.png)

You will find the configuration for this agent in [backend/config.py](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/backend/config.py)

```python
rag_config = {
    "agent_id": "rag",
    "agent_directive": "You are able to answer questions related to Fabian's final project for his master degree in AI.",
    "azure_search_endpoint": os.getenv("AZURE_SEARCH_URI"),
    "azure_search_key": os.getenv("AZURE_SEARCH_KEY"),
    "index_name": os.getenv("RAG_INDEX"),
    "embeddings": "openai"
}
```
- `agent_id`: this is a unique identifier for the agent, could it be anything you want, just make sure that you don't have other agent with the same value.
- `agent_directive`: this tells the agent what it can do, adapt it to your needs.
- `azure_search_endpoint`, `azure_search_key`: these are needed to connect to the vector store.
- `index_name`: the index inside the vector store where the documents where stored.
- `embeddings`: these are the embeddings used to run the similarity search, it should be the same one used when uploading the documents.

> [!NOTE]  
> For this to work you will need to set the following environment variables in the App Service: `AZURE_SEARCH_URI`, `AZURE_SEARCH_KEY`, `RAG_INDEX` 

> [!TIP]  
> My RAG agent was designed to use Azure AI Search as vector store and OpenAI embeddings, but you could easily adapt it to work with other options by tweaking the `connect` method in [backend/modules/agent_rag.py](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/backend/modules/agent_rag.py)

# SQL agent
An agent that can answer questions about a SQL database.

At a high level, the agent will:

1. Fetch the available schema from the database (tables, columns and data types).
2. Generate a query based on the question and information from the schema.
3. Double-check the query for common mistakes and adjust if needed.
4. Execute the query.
5. Formulate a response based on the results.

![sql agent diagram](https://raw.githubusercontent.com/fabimass/ai-chatbot-multiagent/refs/heads/main/docs/images/agent_sql.png)

You will find the configuration for this agent in [backend/config.py](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/backend/config.py)

```python
sql_config = {
    "agent_id": "sql",
    "agent_directive": "You are able to answer questions related to AdventureWorks database, which contains sample data for e-commerce scenarios, showcasing sales and product management.",
    "connection_string": f"mssql+pyodbc://{os.getenv('SQL_USERNAME')}:{os.getenv('SQL_PASSWORD')}@{os.getenv('SQL_SERVER')}:1433/{os.getenv('SQL_DATABASE')}?driver=ODBC+Driver+18+for+SQL+Server"
}
```
- `agent_id`: this is a unique identifier for the agent, could it be anything you want, just make sure that you don't have other agent with the same value.
- `agent_directive`: this tells the agent what it can do, adapt it to your needs.
- `connection_string`: this is needed to connect to the database.

> [!NOTE]  
> For this to work you will need to set the following environment variables in the App Service: `SQL_USERNAME`, `SQL_PASSWORD`, `SQL_SERVER`, `SQL_DATABASE` 

# CSV agent
An agent that can answer questions about CSV files.

At a high level, the agent will:

1. Fetch an index file that contains a short summary of each csv file available (this file should be constructed manually and is mandatory for the agent to work).
2. Select which files are relevant for the user question.
3. Get a small sample of each of the files.
4. Generate Python code to interact with the data, based on the user question and the extract from the files.
5. Double-check the code for common mistakes and adjust if needed.
6. Execute the code.
7. Formulate a response based on the results.

![csv agent diagram](https://raw.githubusercontent.com/fabimass/ai-chatbot-multiagent/refs/heads/main/docs/images/agent_csv.png)

You will find the configuration for this agent in [backend/config.py](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/backend/config.py)

```python
csv_config = {
    "agent_id": "csv",
    "agent_directive": "You are able to answer questions related to a collection of CSV files, which contains data from DC and Marvel characters.",
    "connection_string": os.getenv("AZURE_STORAGE_CONNECTION_STRING"),
    "container_name": os.getenv("CSV_CONTAINER"),
    "index_file_name": "index.csv"
}
```
- `agent_id`: this is a unique identifier for the agent, could it be anything you want, just make sure that you don't have other agent with the same value.
- `agent_directive`: this tells the agent what it can do, adapt it to your needs.
- `connection_string`: needed to connect to the storage account.
- `container_name`: the blob container inside the storage account where the documents where stored.
- `index_file_name`: the name of the index file that contains information about the uploaded files.

> [!NOTE]  
> For this to work you will need to set the following environment variables in the App Service: `AZURE_STORAGE_CONNECTION_STRING`, `CSV_CONTAINER`

# API agent
An agent that can answer questions about a given API.

At a high level, the agent will:

1. Fetch the API specification file (this file should be available via URL, in either JSON or YAML format).
2. Select which endpoints are relevant for the user question.
3. Generate Python code to interact with the data, based on the user question and the extract from the files.
4. Execute the code.
5. Formulate a response based on the results.

![api agent diagram](https://raw.githubusercontent.com/fabimass/ai-chatbot-multiagent/refs/heads/main/docs/images/agent_api.png)

You will find the configuration for this agent in [backend/config.py](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/backend/config.py)

```python
api_config = {
    "agent_id": "api",
    "agent_directive": "You are able to answer questions related to GitHub repositories and users.",
    "spec_url": os.getenv("API_SPEC_URL"),
    "spec_format": os.getenv("API_SPEC_FORMAT"),
    "endpoint_filter": ["/users/{username}"]
}
```
- `agent_id`: this is a unique identifier for the agent, could it be anything you want, just make sure that you don't have other agent with the same value.
- `agent_directive`: this tells the agent what it can do, adapt it to your needs.
- `spec_url`: needed to fetch the API specification.
- `spec_format`: either yaml or json.
- `endpoint_filter`: a list that you can use to restrict the agent to only focus in some endpoints, provide an empty list if you want to use all the endpoints.

> [!NOTE]  
> For this to work you will need to set the following environment variables in the App Service: `API_SPEC_URL`, `API_SPEC_FORMAT`

> [!TIP]  
> If you need to authenticate your agent against the API, implement the code to get a token in the `get_token` method in [backend/modules/agent_api.py](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/backend/modules/agent_api.py). The returned value should be the obtained token for the chain to work.