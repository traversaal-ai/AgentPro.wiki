This guide provides step-by-step instructions to install AgentPro, set up your environment, and run your first agent using an OpenAI model and built-in tools.


## Quick Installation

Install AgentPro directly from the GitHub repository using pip:

```bash
pip install git+https://github.com/traversaal-ai/AgentPro.git -q
```

## For Fixed version
To ensure your environment uses a fixed version of this package, either install with commit number or use developer mode method.
```bash
pip install git+https://github.com/traversaal-ai/AgentPro.git@<commit> -q
```

## Developer Mode

If you want to run AgentPro locally in development mode, clone the repository and install dependencies manually:

```bash
git clone https://github.com/traversaal-ai/AgentPro.git
cd AgentPro
pip install -r requirements.txt
```

## Environment Variables

Make sure you set required API Key too if model or tool required. For example for your `OPENAI_API_KEY` is set using one of the following methods:

### .env file
```env
OPENAI_API_KEY=your_openai_api_key
```

### Directly in python script
```python
import os
os.environ["OPENAI_API_KEY"] = "your_openai_api_key"
```

### For Linux/macOS:
```bash
export OPENAI_API_KEY=your_openai_api_key
```

### For Windows:
For Command Prompt
```bash
set OPENAI_API_KEY=your_openai_api_key
```
For PowerShell
```bash
$env:OPENAI_API_KEY="your_openai_api_key"
```