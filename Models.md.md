- **OpenAI** — via the official `openai` Python SDK  
- **LiteLLM** — supports OpenAI, Anthropic, OpenRouter, and more using a unified API


## OpenAI Integration
The `create_model` uses OpenAI’s SDK to make chat completions with GPT models such as `gpt-4o`.

```python
import os
from agentpro import create_model

os.environ["OPENAI_API_KEY"] = "<openai_api_key>"

# Create a model with OpenAI
model = create_model(
    provider="openai",
    model_name="gpt-4o",
    api_key=os.getenv("OPENAI_API_KEY", None)
)

# Optional: Test it
response = model.chat_completion(
    system_prompt="You are a helpful assistant.",
    user_prompt="Tell me a joke."
)

print(response)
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
