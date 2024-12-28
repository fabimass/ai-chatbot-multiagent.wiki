# Infrastructure diagram

This project was designed to be deployed in Azure, following this architecture:

![architecture diagram](https://raw.githubusercontent.com/fabimass/ai-chatbot-multiagent/refs/heads/main/docs/images/architecture.png)

- Azure OpenAI: used to deploy the LLM model and also the embeddings model used by the RAG agent.
- Azure AI Search: used as a vector database for the RAG agent, this service allows storing and retrieving embeddings through similarity searches.
- Azure App Service: used to host the backend.
- Azure Static Web App: used to host the frontend.
- Azure Table Storage: used to store the chat history and the feedback provided by users.
- Azure Blob Storage: used to store the csv files used by the CSV agent.

# Resource configuration

### Azure OpenAI
- Deploy the following models: 
  - `gpt-4o`
  - `text-embeddings-ada-002`
- Obtain endpoint and key

### Azure AI Search (only for RAG agent)
- Create new index to store your documents
- Obtain endpoint and key

### Azure Storage Account
- Obtain connection string
- Create 2 new tables:
  - `Feedback`
  - `ChatHistory`
- Create a new blob container to store the csv files (only for CSV agent)

### Azure App Service
- Create the following environment variables:
  - `AZURE_OPENAI_ENDPOINT`
  - `AZURE_OPENAI_API_KEY`
  - `AZURE_STORAGE_CONNECTION_STRING`
  - (only for RAG agent)
    - `AZURE_SEARCH_URI`
    - `AZURE_SEARCH_KEY`
    - `RAG_INDEX`
  - (only for SQL agent)
    - `SQL_SERVER`
    - `SQL_DATABASE`
    - `SQL_USERNAME` 
    - `SQL_PASSWORD`
  - (only for CSV agent)
    - `CSV_CONTAINER`
  - (only for API agent)
    - `API_SPEC_URL`
    - `API_SPEC_FORMAT`

# CI/CD pipelines

The project comes with 2 pipelines for deploying the code to the cloud using GitHub Actions:

- [Deploy Frontend](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/.github/workflows/deploy-frontend.yaml)
- [Deploy Backend](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/.github/workflows/deploy-backend.yaml)

For these to work correctly, you must create the following **secrets** in the repository:

- `AZURE_CLIENT_ID`: This is the ID of the App Registration that you will use to authenticate to Azure
- `AZURE_CLIENT_SECRET`: App Registration secret
- `AZURE_SUBSCRIPTION_ID`: The ID of your Azure subscription
- `AZURE_TENANT_ID`: The ID of your Azure tenant
- `AZURE_STATIC_WEB_APPS_API_TOKEN`: This is the deployment token that you obtain from the Azure Static Web App

Additionally, the following repo **variables** need to be set:

- `AZURE_BACKEND_NAME`: The name of the App Service resource
- `AZURE_BACKEND_URL`: The url of the App Service resource
