# Infrastructure diagram

This project was designed to be deployed in Azure, following this architecture:

![architecture diagram](https://raw.githubusercontent.com/fabimass/ai-chatbot-multiagent/refs/heads/main/docs/images/architecture.png)

# Resource configuration

### Azure OpenAI
- Deploy the following models: 
  - `gpt-4o`
  - `text-embeddings-ada-002`
- Obtain endpoint and key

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
