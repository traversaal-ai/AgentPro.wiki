# Tools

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

tool = QuickInternetTool()
result = tool.run("Latest advancements in AI")
print(result)
```


## CalculateTool

This tool allows the agent to perform basic arithmetic calculations using Python’s `eval` (safely filtered).

```python
from agentpro.tools import CalculateTool

tool = CalculateTool()
result = tool.run("2 + 3 * (5 - 1)")
print(result)
```