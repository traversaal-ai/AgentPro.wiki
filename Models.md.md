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
    api_key=os.getenv("OPENAI_API_KEY", None),
    temperature=0.7,
    max_tokens=2048
)

# Optional: Test it
response = model.chat_completion(
    system_prompt="You are a helpful assistant.",
    user_prompt="Tell me a joke."
)

print(response)
```

## LiteLLM Integration
The `litellm` enables flexible routing across LLM providers using the [litellm](https://github.com/BerriAI/litellm) interface.

```python
import os
from agentpro import create_model

# Set your Anthropic API key (optional if already in environment)
os.environ["ANTHROPIC_API_KEY"] = "your_anthropic_api_key"

# Create a model client using LiteLLM for Claude 3.5 Sonnet
model = create_model(
    provider="litellm",
    model_name="claude-3-5-sonnet-latest",
    api_key=os.getenv("ANTHROPIC_API_KEY"),
    litellm_provider="anthropic",
    temperature=0.7,
    max_tokens=2048
)

# Use the model to generate a response
response = model.chat_completion(
    system_prompt="You are a helpful assistant.",
    user_prompt="Explain the difference between supervised and unsupervised learning."
)

print(response)
```

## Temperature and Max Token
There are various ways to define temperature and max tokens
```python
# Using defaults (temperature=0.7, max_tokens=2048)
model = create_model(provider="openai")

# Custom temperature and max_tokens at creation
model = create_model(
    provider="openai", 
    temperature=0.3, 
    max_tokens=1000
)

# Use instance defaults
response = model.chat_completion(
    system_prompt="You are a helpful assistant",
    user_prompt="Hello"
)
```
