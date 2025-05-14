AgentPro supports a modular tool system that allows agents to perform real-world tasks such as searching the internet, generating slides, analyzing data, and more.


## What is a Tool?

A **tool** in AgentPro is a callable component that the agent can use to complete an action. Tools follow a standard interface and are invoked when the agent determines that external help is needed (e.g., to search, calculate, or summarize).

Each tool includes:

- A **name** (for display/debugging)
- A **description** (for the agent to understand its purpose)
- An **action_type** (used internally in action plans)
- An **input_format** (to define what input the tool expects)


## QuickInternetTool

This tool allows the agent to search the web using [DuckDuckGo](https://duckduckgo.com) and return top results.

```python
from agentpro.tools import QuickInternetTool

quick_tool = QuickInternetTool()

print(quick_tool.get_tool_description())  # Optional

# Perform search
output = quick_tool.run("Height of Eiffel Tower")
```

## CalculateTool

This tool allows the agent to perform basic arithmetic calculations using Python’s `eval` (safely filtered).

```python
from agentpro.tools import CalculateTool

calc = CalculateTool()
print(calc.get_tool_description())  # Optional

# Run a sample calculation
print(calc.run("2 + 3 * (5 - 1)"))  # Should return "14"
```

## AresInternetTool

This tool uses the [Ares API by Traversaal](https://api.traversaal.ai/) to fetch **live and detailed** information from the internet, including clean summaries and related links.

```python
from agentpro.tools import AresInternetTool

tool = AresInternetTool()
result = tool.run("Best restaurants in San Francisco")
print(result)
```
Make sure, you set your `Ares API` key via .env file:
```
Ares API=Ares API
```


## SlideGenerationTool

This tool generates a simple PowerPoint presentation (`.pptx`) from structured input including a title and slide content. It uses the `python-pptx` library under the hood.

```python
from agentpro.tools import SlideGenerationTool

tool = SlideGenerationTool()
input_data = {
    "title": "AI for Everyone",
    "filename": "ai_presentation",
    "slides": [
        {
            "title": "What is AI?",
            "points": ["AI stands for Artificial Intelligence", "Mimics human cognitive functions"]
        },
        {
            "title": "Applications",
            "points": ["Healthcare", "Finance", "Education"]
        }
    ]
}
result = tool.run(input_data)
print(result)
```

## UserInputTool

This tool allows the agent to **pause and ask the user for more information** before proceeding. It's useful when the agent needs clarification or additional context to complete a task.

```python
from agentpro.tools import UserInputTool

tool = UserInputTool()
result = tool.run("Please provide more details about your project goals.")
print("Agent received:", result)
```

## YFinanceTool

This tool fetches stock and company information from **Yahoo Finance** using the `yfinance` library. It supports basic or extended detail levels, including recent stock history.

```python
from agentpro.tools import YFinanceTool

tool = YFinanceTool()
result = tool.run({"ticker": "AAPL", "detail_level": "extended"})
print(result)
```

## TraversaalProRAGTool

This tool connects to the **Traversaal Pro RAG API** to perform intelligent document retrieval. It returns context-aware answers and relevant excerpts from internal or uploaded documents.

```python
from agentpro.tools import TraversaalProRAGTool

tool = TraversaalProRAGTool()
response = tool.run("chemical safety protocol")
print(response)
```