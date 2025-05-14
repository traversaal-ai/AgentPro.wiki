```python
import os
from agentpro import ReactAgent
from agentpro.tools import QuickInternetTool
from agentpro import create_model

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