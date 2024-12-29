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
    ├── csv/
    └── rag/
```

# Backend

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
	supervisor -. &nbsp;7️⃣&nbsp; .-> summarizer;
    summarizer -- &nbsp;8️⃣&nbsp; --> __end__;
	
```

# Frontend