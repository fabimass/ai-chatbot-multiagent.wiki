Here I provide a high-level overview of what you can find in the repo (I'm just focusing on the most important parts and leaving all the boilerplate out):

```python
root/
├── .github/
│   ├── scripts/ # scripts to push the files to their corresponding stores
│   └── workflows/ # CI/CD pipelines to deploy the application and to upload the files
├── backend/
│   ├── modules/ # here you will find the code for each of the agents and the graph that orchestrates the whole logic
│   ├── tests/
│   ├── config.py
│   └── main.py
├── jest.config.js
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