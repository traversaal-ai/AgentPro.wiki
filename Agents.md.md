AgentPro includes support for building modular, reasoning-based AI agents using a structured ReAct loop. Each agent follows a step-by-step process that includes:

- **Thought** — the model reasons about the next step
- **Action** — the model selects a tool to call
- **Observation** — the tool returns results to inform next reasoning
- **Final Answer** — the complete response to the original user query

## ReactAgent

The `ReactAgent` class implements a lightweight **ReAct-style agent** that interacts with tools, tracks reasoning steps, and uses an LLM backend to plan its next move.

It is designed for dynamic task execution with support for:

- Tool registry and dynamic tool selection
- Structured prompting and history tracking
- Configurable model backend (OpenAI or LiteLLM)
- Flexible reasoning with retry/reflection loops

### Example Usage

```python
import os
from agentpro import ReactAgent, create_model
from agentpro.tools import QuickInternetTool, CalculateTool

os.environ["OPENAI_API_KEY"] = "<openai_api_key>"

# Load a model (can also use LiteLLM or Claude)
model = create_model(
    provider="openai",
    model_name="gpt-4o",
    api_key=os.getenv("OPENAI_API_KEY")
)

# Register tools
tools = [QuickInternetTool(), CalculateTool()]

# Create the agent
agent = ReactAgent(model=model, tools=tools)

# Run a query
response = agent.run("What is 15% of the height of the Eiffel Tower?")
print(response.final_answer)
```

### Parameters

| Parameter           | Type               | Description                                                                 |
|---------------------|--------------------|-----------------------------------------------------------------------------|
| `model`             | `ModelClient`      | Optional. An LLM client created via `create_model()`. Defaults to OpenAI.  |
| `tools`             | `List[Tool]`       | List of registered tools the agent can use.                                |
| `custom_system_prompt` | `str`           | Optional. Override the default system prompt.                              |
| `max_iterations`    | `int`              | Max number of reasoning steps per query. Default is 20.                    |
