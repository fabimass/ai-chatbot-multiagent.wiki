Here I provide a high-level overview of what you can find in the repo (I'm just focusing on the most important parts and leaving all the boilerplate out):

```python
root/
├── .github/
│   ├── scripts/ # scripts to push the files to their corresponding stores
│   └── workflows/ # CI/CD pipelines to deploy the application and to upload the files
├── backend/
│   ├── modules/
│   │   ├── agent_*.py # the code for each of the agents
│   │   ├── supervisor.py # the one who receives the user question and picks which agents to use
│   │   ├── summarizer.py # the one who provides a final answer to the user
│   │   └── graph.py # this is the graph that orchestrates the interaction between all the components
│   ├── tests/ # unit tests for the backend
│   ├── config.py # holds the configuration for each of the agents
│   └── main.py # entry point for the backend, all the endpoints are defined here
├── docs/ # some notebooks that I used for experimentation
├── frontend/
│   └── src/
│       ├── components/ # all the components used in the frontend
│       └── pages/
│           └── index.tsx # this is the main page, the logic to send the messages to the backend is here
└── knowledge_base/
    ├── csv/ # here you would store the csv files that form the knowledge for the csv agent
    └── rag/ # here you would store the pdf and md files that form the knowledge for the rag agent
```

# Backend

The backend is made of a collection of endpoints built using [FastAPI](https://fastapi.tiangolo.com/). As soon as you have it running, you will access the API definition in `<your-backend-url>/docs`.

The most important endpoint is the `api/ask`. This is the one who calls the graph and starts all the magic! (the rest of the endpoints are there to extend the functionalities of the chatbot, allowing it to handle chat history and to receive feedback, but do not play a part in the generative process)

The following chart aims to explain what happens under-the-hood when the chatbot receives a question: 

```mermaid
graph TD;
	__start__([<p>__start__</p>]):::first
	supervisor(supervisor 2️⃣)
	agent_rag(RAG agent)
	agent_sql(SQL agent)
        agent_csv(CSV agent)
	agent_api(API agent)
	summarizer(summarizer)
        __end__([<p>__end__</p>]):::last
	__start__ -- &nbsp;1️⃣&nbsp; --> supervisor;
	agent_rag --> supervisor;
	agent_sql --> supervisor;
	agent_csv --> supervisor;
	agent_api --> supervisor;
	supervisor -. &nbsp;3️⃣&nbsp; .-> agent_rag;
	supervisor -. &nbsp;4️⃣&nbsp; .-> agent_sql;
        supervisor -. &nbsp;5️⃣&nbsp; .-> agent_csv;
        supervisor -. &nbsp;6️⃣&nbsp; .-> agent_api;
	supervisor -- &nbsp;7️⃣&nbsp; --> summarizer;
        summarizer -- &nbsp;8️⃣&nbsp; --> __end__;
	
```

1. The supervisor receives the user question
2. It uses an LLM to infer which agents are the most capable to answer the question, based on their skills.
3. (Conditional) Pass the question to the RAG agent, which provides an answer based on the ingested pdf and md files.
4. (Conditional) Pass the question to the SQL agent, which provides an answer after querying the database.
5. (Conditional) Pass the question to the CSV agent, which provides an answer based on the ingested csv files.
6. (Conditional) Pass the question to the API agent, which provides an answer after querying the API.
7. All the answers collected from the agents are passed to the summarizer.
8. The summarizer uses an LLM to construct a final answer for the user.

# Frontend

The frontend is a React application built leveraging [NextUI](https://nextui.org/) library. It's a pretty simple application that doesn't do much besides sending the user question to the backend.