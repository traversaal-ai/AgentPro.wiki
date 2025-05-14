AgentPro supports a modular tool system that allows agents to perform real-world tasks such as searching the internet, generating slides, analyzing data, and more.


## What is a Tool?

A **tool** in AgentPro is a callable component that the agent can use to complete an action. Tools follow a standard interface and are invoked when the agent determines that external help is needed (e.g., to search, calculate, or summarize).

Each tool includes:

- A **name** (for display/debugging)
- A **description** (for the agent to understand its purpose)
- An **action_type** (used internally in action plans)
- An **input_format** (to define what input the tool expects)

## Tool Example
```python
import os
from agentpro import ReactAgent
from agentpro.tools import QuickInternetTool, CalculateTool
from agentpro import create_model

os.environ["OPENAI_API_KEY"] = "<openai_api_key>"

# Create a model with OpenAI
model = create_model(
    provider="openai",
    model_name="gpt-4o",
    api_key=os.getenv("OPENAI_API_KEY", None)
)

# Initialize tools HERE ...
quick_internet_tool = QuickInternetTool()
calculator_tool = CalculateTool()
tools = [quick_internet_tool, calculator_tool]

# Initialize agent
agent = ReactAgent(model=model, tools=tools)

# Run a query
query = "What is the height of the Eiffel Tower in inches?"
response = agent.run(query)

print(response.final_answer)
```

## QuickInternetTool

This tool allows the agent to search the web using [DuckDuckGo](https://duckduckgo.com) and return top results.

```python
from agentpro.tools import QuickInternetTool

quick_internet_tool = QuickInternetTool()

# Optional: View metadata
print(quick_internet_tool.get_tool_description())

# Optional: Test it
output = quick_internet_tool.run("Height of Eiffel Tower")
print(output)
```

## CalculateTool

This tool allows the agent to perform basic arithmetic calculations using Python’s `eval` (safely filtered).

```python
from agentpro.tools import CalculateTool

calculator_tool = CalculateTool()

# Optional: View metadata
print(calculator_tool.get_tool_description())

# Optional: Test it
result = calculator_tool.run("2 + 3 * (5 - 1)")
print(result)  # Output: "14"
```

## AresInternetTool

This tool uses the [Ares API by Traversaal](https://api.traversaal.ai/) to fetch **live and detailed** information from the internet, including clean summaries and related links.

```python
from agentpro.tools import AresInternetTool
import os

# Set your API key
os.environ["ARES_API_KEY"] = "your_ares_api_key"

ares_tool = AresInternetTool(os.getenv("ARES_API_KEY", None))

# Optional: View metadata
print(ares_tool.get_tool_description())

# Optional: Test it
output = ares_tool.run("Latest trends in AI safety")
print(output)
```


## SlideGenerationTool

This tool generates a simple PowerPoint presentation (`.pptx`) from structured input including a title and slide content. It uses the `python-pptx` library under the hood.

```python
from agentpro.tools import SlideGenerationTool

slide_generation_tool = SlideGenerationTool()

# Optional: View metadata
print(slide_generation_tool.get_tool_description())

# Optional: Test it
input_data = {
    "title": "AI for Everyone",
    "filename": "ai_presentation",
    "slides": [
        {
            "title": "What is AI?",
            "points": [
                "AI stands for Artificial Intelligence",
                "Mimics human cognitive functions"
            ]
        },
        {
            "title": "Applications",
            "points": [
                "Healthcare",
                "Finance",
                "Education"
            ]
        }
    ]
}

result = slide_generation_tool.run(input_data)
print(result)
```

## UserInputTool

This tool allows the agent to **pause and ask the user for more information** before proceeding. It's useful when the agent needs clarification or additional context to complete a task.

```python
from agentpro.tools import UserInputTool

user_input_tool = UserInputTool()

# Optional: View metadata
print(user_input_tool.get_tool_description())

# Optional: Test it
response = user_input_tool.run("Please describe your project goals:")
print("User responded with:", response)
```

## YFinanceTool

This tool fetches stock and company information from **Yahoo Finance** using the `yfinance` library. It supports basic or extended detail levels, including recent stock history.

```python
from agentpro.tools import YFinanceTool

finance_tool = YFinanceTool()

# Optional: View metadata
print(finance_tool.get_tool_description())

# Optional: Test it
output = finance_tool.run({"ticker": "AAPL", "detail_level": "extended"})
print(output)
```

## TraversaalProRAGTool

This tool connects to the **Traversaal Pro RAG API** to perform intelligent document retrieval. It returns context-aware answers and relevant excerpts from internal or uploaded documents. You can setup RAG for this tool at [Traversaal Pro RAG](https://pro.traversaal.ai/).

```python
from agentpro.tools import TraversaalProRAGTool
import os

# Set your API key
os.environ["TRAVERSAAL_PRO_API_KEY"] = "your_traversaal_api_key"

traversaal_rag_tool = TraversaalProRAGTool(api_key=os.getenv("TRAVERSAAL_PRO_API_KEY", None), document_names="<document_name_1, document_name_2>")

# Optional: View metadata
print(traversaal_rag_tool.get_tool_description())

# Optional: Test it
output = traversaal_rag_tool.run("What is the policy for remote work in <document name>")
print(output)
```