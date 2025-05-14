# Model Clients

AgentPro supports multiple language model backends through a unified client interface. This module allows seamless interaction with OpenAI and other providers via LiteLLM.


## Supported Providers

- **OpenAI** — via the official `openai` Python SDK  
- **LiteLLM** — supports OpenAI, Anthropic, OpenRouter, and more using a unified API

---

## Base Class: `ModelClient`

All models in AgentPro inherit from the `ModelClient` interface, which defines the standard method used by the agent to generate responses.

```python
class ModelClient:
    def chat_completion(system_prompt: str, user_prompt: str, temperature: float = 0.7) -> str
```
