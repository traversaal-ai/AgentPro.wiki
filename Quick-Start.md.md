This example demonstrates how to:

- Load an OpenAI model using your API key
- Register a tool (`QuickInternetTool`) for internet-based queries
- Use `ReactAgent` to process the query using a structured reasoning loop

```python
import os
from agentpro import ReactAgent
from agentpro.tools import QuickInternetTool
from agentpro import create_model

os.environ["OPENAI_API_KEY"] = "<openai_api_key>"

# Create a model with OpenAI
model = create_model(
    provider="openai",
    model_name="gpt-4o",
    api_key=os.getenv("OPENAI_API_KEY", None)
)

# Initialize tools
tools = [QuickInternetTool()]

# Initialize agent
agent = ReactAgent(model=model, tools=tools)

# Run a query
query = "What is the height of the Eiffel Tower?"
response = agent.run(query)

print(response.final_answer)
```
You can also use this [Quick Start](https://github.com/traversaal-ai/AgentPro/blob/main/cookbook/quick_start.ipynb) jupyter notebook to run AgentPro quickly in Colab.
