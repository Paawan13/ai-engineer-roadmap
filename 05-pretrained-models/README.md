# Phase 05: Pre-trained Models

Learn to work with pre-trained models - both closed and open source.

## What You'll Learn

- [ ] Closed vs Open Source Models
- [ ] OpenAI API
- [ ] Google Gemini API
- [ ] Hugging Face Hub
- [ ] Ollama (Local Models)
- [ ] LM Studio
- [ ] Transformers.js

## Topics

### Closed vs Open Source

| Closed Source | Open Source |
|---------------|-------------|
| OpenAI GPT-4 | Llama 3 |
| Claude | Mistral |
| Gemini | Falcon |
| API access only | Full model weights |
| No customization | Fine-tuning possible |
| Cloud-only | Run locally |

### OpenAI API

```python
from openai import OpenAI

client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Hello!"}
    ]
)

print(response.choices[0].message.content)
```

### Google Gemini API

```python
import google.generativeai as genai

genai.configure(api_key="YOUR_API_KEY")
model = genai.GenerativeModel('gemini-pro')

response = model.generate_content("Explain AI in simple terms")
print(response.text)
```

### Hugging Face Hub

The largest repository of ML models.

```python
from transformers import pipeline

# Load a pre-trained model
classifier = pipeline("sentiment-analysis")
result = classifier("I love this product!")
print(result)  # [{'label': 'POSITIVE', 'score': 0.999}]
```

### Hugging Face Inference API

```python
import requests

API_URL = "https://api-inference.huggingface.co/models/gpt2"
headers = {"Authorization": "Bearer YOUR_TOKEN"}

response = requests.post(
    API_URL,
    headers=headers,
    json={"inputs": "The future of AI is"}
)
print(response.json())
```

### Ollama (Local Models)

Run LLMs locally on your machine.

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model
ollama pull llama3

# Run the model
ollama run llama3
```

```python
# Using Ollama with Python
import ollama

response = ollama.chat(
    model='llama3',
    messages=[{'role': 'user', 'content': 'Why is the sky blue?'}]
)
print(response['message']['content'])
```

### LM Studio

Desktop app for running local models:
- GUI interface
- Model browser
- OpenAI-compatible server
- No coding required

### Transformers.js

Run models in the browser!

```javascript
import { pipeline } from '@xenova/transformers';

// Create a sentiment analysis pipeline
const classifier = await pipeline('sentiment-analysis');

// Analyze text
const result = await classifier('I love AI engineering!');
console.log(result);
// [{ label: 'POSITIVE', score: 0.9998 }]
```

## Exercises

1. **API Comparison**: Build the same chatbot using OpenAI, Gemini, and Ollama
2. **Local Setup**: Set up Ollama and run 3 different models
3. **Hugging Face Explore**: Find and test 5 different models on Hugging Face

## Code Example: Universal LLM Client

```python
from abc import ABC, abstractmethod
from openai import OpenAI
import google.generativeai as genai
import ollama

class LLMClient(ABC):
    @abstractmethod
    def generate(self, prompt: str) -> str:
        pass

class OpenAIClient(LLMClient):
    def __init__(self):
        self.client = OpenAI()

    def generate(self, prompt: str) -> str:
        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}]
        )
        return response.choices[0].message.content

class GeminiClient(LLMClient):
    def __init__(self, api_key: str):
        genai.configure(api_key=api_key)
        self.model = genai.GenerativeModel('gemini-pro')

    def generate(self, prompt: str) -> str:
        response = self.model.generate_content(prompt)
        return response.text

class OllamaClient(LLMClient):
    def __init__(self, model: str = "llama3"):
        self.model = model

    def generate(self, prompt: str) -> str:
        response = ollama.chat(
            model=self.model,
            messages=[{'role': 'user', 'content': prompt}]
        )
        return response['message']['content']
```

## Resources

- [OpenAI Documentation](https://platform.openai.com/docs)
- [Hugging Face](https://huggingface.co)
- [Ollama](https://ollama.com)
- [LM Studio](https://lmstudio.ai)

## Next Phase

Continue to [Phase 06: Embeddings](../06-embeddings/).
