You can create your own tools by extending the `Tool` base class provided in `agentpro`.

Here’s a basic example:

```python
from agentpro.tools import Tool
from typing import Any

class MyCustomTool(Tool):
    name: str = "My Custom Tool"  # Human-readable name for the tool (used in documentation and debugging)
    description: str = "Description"  # Brief summary explaining the tool's functionality for agent
    action_type: str = "my_custom_action"  # Unique identifier for the tool; lowercase with underscores for agent; avoid spaces, digits, special characters
    input_format: str = "Description of expected input format, e.g., a string query."  # Instruction on what kind of input the tool expects with example

    def run(self, input_text: Any) -> str:
        # your tool logic
        return "Result of your custom tool."

```

After creating your custom tool, you can initialize it and pass it to AgentPro like this:

```python
import os
from agentpro import ReactAgent
from agentpro import create_model

# Create a model with OpenAI
model = create_model(provider="openai", model_name="gpt-4o", api_key=os.getenv("OPENAI_API_KEY", None))

# Instantiate your custom tools
tools = [MyCustomTool()]

# Create AgentPro React agent
myagent = ReactAgent(model=model,tools=tools)

# Run a query
query = "Use the custom tool to perform a task."
response = myagent.run(query)

print(response.final_answer)
```
You can also use this [Custom Tool](https://github.com/traversaal-ai/AgentPro/blob/main/cookbook/custool_tool.ipynb) jupyter notebook to make and run custom tool quickly in Colab.
