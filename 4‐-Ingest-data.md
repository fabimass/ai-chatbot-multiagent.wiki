# RAG
The document ingestion process is automatically triggered whenever an update occurs in the `knowledge-base/rag` folder. This process is handled by the [Update Database (RAG)](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/.github/workflows/update-db-rag.yaml) pipeline, which performs the following steps:

1. **Files discovery**: The pipeline processes only files in PDF or Markdown format. Ensure that all documents in the `knowledge-base/rag` folder meet this requirement.
2. **Document splitting**: Upon triggering, the pipeline splits the documents into smaller chunks for efficient embedding generation and retrieval.
3. **Embedding generation**: Each document chunk is transformed into embeddings, which are vector representations that capture the semantic meaning of the text. These embeddings are later used for similarity search and response generation.
4. **Database purge**: Before the ingestion process begins, the existing data in the database is completely purged. This means that all previous entries are deleted, ensuring that the only documents available in the database are the ones currently present in the `knowledge-base/rag` folder.
5. **Database update**: Once the database is cleared, the newly generated embeddings from the documents in the `knowledge-base/rag` folder are uploaded to the database.

### Required Secrets and Variables
For the pipeline to work correctly, you must create the following **secrets** in the repository:

- `AZURE_CLIENT_ID`
- `AZURE_CLIENT_SECRET`
- `AZURE_OPENAI_API_KEY`
- `AZURE_OPENAI_ENDPOINT`
- `AZURE_OPENAI_SERVICE_NAME`
- `AZURE_RESOURCE_GROUP`
- `AZURE_SEARCH_KEY`
- `AZURE_SEARCH_SERVICE_NAME`
- `AZURE_SEARCH_URI`
- `AZURE_SUBSCRIPTION_ID`
- `AZURE_TENANT_ID`

Additionally, the following **variables** need to be set:

- `RAG_INDEX`
- `EMBEDDINGS_MODEL`

> [!IMPORTANT]  
> - **Trigger**: The ingestion process is triggered automatically whenever a change is detected in the `knowledge-base/rag` folder.
> - **Index existance**: There is no need to manually create the index, as it's gonna be automatically created by the pipeline if it doesn't exist.
> - **Persistence**: Any document not currently in the `knowledge-base/rag` folder will be removed from the database during the purge step.
> - **Supported formats**: Ensure that only PDF and Markdown files are added to the folder, as other formats are not supported by the pipeline.

# CSV
The document ingestion process is automatically triggered whenever an update occurs in the `knowledge-base/csv` folder. This process is handled by the [Update Database (CSV)](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/.github/workflows/update-db-csv.yaml) pipeline, which performs the following steps:

1. **Files discovery**: The pipeline processes only files in CSV format. Ensure that all documents in the `knowledge-base/csv` folder meet this requirement.
2. **Container purge**: Before the ingestion process begins, the existing data in the container is completely purged. This means that all previous files are deleted, ensuring that the only documents available in the container are the ones currently present in the `knowledge-base/csv` folder.
3. **Container update**: Once the container is cleared, the documents in the `knowledge-base/csv` folder are uploaded.

### Required Secrets and Variables
For the pipeline to work correctly, you must create the following **secrets** in the repository:

- `AZURE_STORAGE_CONNECTION_STRING`

Additionally, the following **variables** need to be set:

- `CSV_CONTAINER`

### Required index file
The CSV agent relies on an index file to work properly. Make sure to create this file where you list all the files that you are uploading and a summary of their content. You can use [this index](https://github.com/fabimass/ai-chatbot-multiagent/blob/main/knowledge-base/csv/index.csv) as example.

> [!IMPORTANT]  
> - **Trigger**: The ingestion process is triggered automatically whenever a change is detected in the `knowledge-base/csv` folder.
> - **Container existance**: There is no need to manually create the blob container, as it's gonna be automatically created by the pipeline if it doesn't exist.
> - **Persistence**: Any document not currently in the `knowledge-base/csv` folder will be removed from the container during the purge step.
> - **Supported formats**: Ensure that only CSV files are added to the folder, as other formats are not supported by the pipeline.
> - **Index file**: Ensure that you add an index file, as the agent won't work without it.