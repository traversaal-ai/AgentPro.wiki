# Model Clients

AgentPro supports multiple language model backends through a unified client interface. This module allows seamless interaction with OpenAI and other providers via LiteLLM.


## Supported Providers

- **OpenAI** — via the official `openai` Python SDK  
- **LiteLLM** — supports OpenAI, Anthropic, OpenRouter, and more using a unified API


## OpenAI Integration
The `OpenAIClient` uses OpenAI’s SDK to make chat completions with GPT models such as `gpt-4o`.

```python
from agentpro.model import OpenAIClient

client = OpenAIClient(api_key="your-key", model_name="gpt-4o")
response = client.chat_completion("You are an assistant.", "Tell me a joke.")
```

## LiteLLM Integration
The `LiteLLMClient` enables flexible routing across LLM providers using the [litellm](https://github.com/BerriAI/litellm) interface.

```python
from agentpro.model import LiteLLMClient

client = LiteLLMClient(
    api_key="your-key",
    model_name="claude-3-haiku",
    litellm_provider="anthropic"
)
response = client.chat_completion("You are helpful.", "Summarize this article.")
```
