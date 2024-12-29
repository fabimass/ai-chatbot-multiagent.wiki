```
root/
├── __mocks__/fileMock.js
├── src/
│   ├── assets/
│   │   └── logo-fiuba.png
│   ├── components/
│   │   └── icons.tsx
├── jest.config.js
```

# Backend

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
graph TD;
	__start__([<p>__start__</p>]):::first
	detector_node(detector_node)
	orchestrator_node(orchestrator_node)
	agent_1(agent_1)
	agent_2(agent_2)
	llm_node([llm_node]):::last
	__start__ --> detector_node;
	agent_1 --> orchestrator_node;
	agent_2 --> orchestrator_node;
	detector_node --> orchestrator_node;
	orchestrator_node -. &nbsp;fabian&nbsp; .-> agent_1;
	orchestrator_node -. &nbsp;mock&nbsp; .-> agent_2;
	orchestrator_node -. &nbsp;llm&nbsp; .-> llm_node;
	classDef default fill:#f2f0ff,line-height:1.2
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
```