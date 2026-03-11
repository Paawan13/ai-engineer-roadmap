# Phase 12: Development Tools & Resources

Essential tools and resources for AI Engineers.

## What You'll Learn

- [ ] Development Environments
- [ ] Essential Libraries
- [ ] Testing & Debugging
- [ ] Deployment Options
- [ ] Learning Resources
- [ ] Community & Networking

## Development Environments

### IDEs & Editors

| Tool | Best For |
|------|----------|
| VS Code + Copilot | General development |
| Cursor | AI-first coding |
| JupyterLab | Data exploration |
| Google Colab | Free GPU access |

### Environment Management

```bash
# Python virtual environments
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Conda
conda create -n ai-env python=3.11
conda activate ai-env

# Poetry
poetry init
poetry install
```

## Essential Libraries

### Core AI/ML

```bash
pip install openai          # OpenAI API
pip install anthropic       # Claude API
pip install google-generativeai  # Gemini API
pip install transformers    # Hugging Face
pip install torch           # PyTorch
pip install langchain       # LangChain
pip install llama-index     # LlamaIndex
```

### Vector & Embeddings

```bash
pip install chromadb        # Vector database
pip install pinecone-client # Pinecone
pip install sentence-transformers  # Embeddings
pip install faiss-cpu       # Facebook AI Similarity Search
```

### Web & API

```bash
pip install fastapi         # API framework
pip install uvicorn         # ASGI server
pip install streamlit       # Quick UIs
pip install gradio          # ML demos
```

### Utilities

```bash
pip install python-dotenv   # Environment variables
pip install pydantic        # Data validation
pip install httpx           # HTTP client
pip install tenacity        # Retry logic
```

## Project Structure

```
my-ai-project/
├── src/
│   ├── __init__.py
│   ├── agents/
│   │   ├── __init__.py
│   │   └── research_agent.py
│   ├── chains/
│   │   ├── __init__.py
│   │   └── rag_chain.py
│   ├── tools/
│   │   ├── __init__.py
│   │   └── search_tool.py
│   └── utils/
│       ├── __init__.py
│       └── embeddings.py
├── tests/
│   ├── test_agents.py
│   └── test_chains.py
├── data/
│   └── knowledge_base/
├── notebooks/
│   └── exploration.ipynb
├── .env
├── .gitignore
├── pyproject.toml
├── README.md
└── requirements.txt
```

## Testing & Debugging

### Unit Testing

```python
import pytest
from unittest.mock import patch, MagicMock

def test_rag_chain():
    # Mock the LLM response
    with patch('openai.OpenAI') as mock_client:
        mock_response = MagicMock()
        mock_response.choices[0].message.content = "Test response"
        mock_client.return_value.chat.completions.create.return_value = mock_response

        result = my_rag_function("test query")
        assert "response" in result
```

### LLM Testing with LangSmith

```python
from langsmith import Client

client = Client()

# Log traces
with client.trace("my-chain"):
    result = chain.invoke({"query": "test"})

# Evaluate
from langsmith.evaluation import evaluate

results = evaluate(
    my_chain,
    data="my-dataset",
    evaluators=["qa"]
)
```

### Debugging Tips

1. **Log everything**: Use structured logging
2. **Trace LLM calls**: Use LangSmith or similar
3. **Test prompts**: Iterate in playground first
4. **Check tokens**: Monitor token usage
5. **Validate outputs**: Use Pydantic for structure

## Deployment Options

### Quick Demos

| Platform | Best For |
|----------|----------|
| Streamlit Cloud | Simple UIs |
| Hugging Face Spaces | ML demos |
| Gradio | Interactive demos |

### Production

| Platform | Best For |
|----------|----------|
| Vercel | Edge functions |
| Railway | Full-stack apps |
| Modal | Serverless GPU |
| Replicate | Model hosting |
| AWS/GCP/Azure | Enterprise |

### Containerization

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Learning Resources

### Courses

- [DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/)
- [Scrimba AI Engineer Path](https://scrimba.com/learn/aiengineer)
- [Hugging Face Course](https://huggingface.co/learn)
- [LangChain Academy](https://academy.langchain.com/)

### Documentation

- [OpenAI Docs](https://platform.openai.com/docs)
- [Anthropic Docs](https://docs.anthropic.com/)
- [LangChain Docs](https://python.langchain.com/)
- [LlamaIndex Docs](https://docs.llamaindex.ai/)

### Communities

- [Hugging Face Discord](https://huggingface.co/join/discord)
- [LangChain Discord](https://discord.gg/langchain)
- [AI Engineer Substack](https://aiengineering.substack.com/)
- [r/MachineLearning](https://reddit.com/r/MachineLearning)

### Newsletters

- The Batch (DeepLearning.AI)
- AI Weekly
- Ahead of AI (Sebastian Raschka)
- The Neuron

### Podcasts

- Latent Space
- Practical AI
- The AI Podcast (NVIDIA)
- Gradient Dissent (Weights & Biases)

## Certifications (Optional)

- AWS Machine Learning Specialty
- Google Cloud Professional ML Engineer
- Azure AI Engineer Associate

## Building Your Portfolio

### Project Ideas

1. **RAG Chatbot**: Customer support bot with company docs
2. **Code Assistant**: AI pair programmer
3. **Research Agent**: Multi-source research tool
4. **Voice App**: Speech-to-speech assistant
5. **Image Analyzer**: Visual Q&A application

### Portfolio Tips

- Open source your projects
- Write blog posts about what you build
- Share on LinkedIn/Twitter
- Contribute to AI libraries
- Build in public

## What's Next?

Congratulations on completing the AI Engineer Roadmap! Here's what to do next:

1. **Build Projects**: Apply what you've learned
2. **Stay Updated**: Follow AI news and research
3. **Specialize**: Deep dive into agents, RAG, or multimodal
4. **Contribute**: Give back to the community
5. **Network**: Connect with other AI Engineers

---

## Quick Reference Card

```
┌────────────────────────────────────────────────────────┐
│              AI ENGINEER CHEAT SHEET                   │
├────────────────────────────────────────────────────────┤
│ LLM APIs                                               │
│   OpenAI: openai.chat.completions.create()            │
│   Claude: anthropic.messages.create()                  │
│   Gemini: genai.GenerativeModel().generate_content()  │
├────────────────────────────────────────────────────────┤
│ Embeddings                                             │
│   openai.embeddings.create(model="text-embedding-3")  │
│   SentenceTransformer('all-MiniLM-L6-v2').encode()   │
├────────────────────────────────────────────────────────┤
│ Vector DB                                              │
│   Chroma: collection.add() / collection.query()       │
│   Pinecone: index.upsert() / index.query()           │
├────────────────────────────────────────────────────────┤
│ RAG Pattern                                            │
│   1. Chunk docs  2. Embed  3. Store                   │
│   4. Query embed  5. Retrieve  6. Generate            │
├────────────────────────────────────────────────────────┤
│ Agent Loop                                             │
│   while not done:                                      │
│     response = llm(messages, tools)                   │
│     if tool_call: execute & add result                │
│     else: return response                             │
└────────────────────────────────────────────────────────┘
```

---

*You've completed the AI Engineer Roadmap! Now go build amazing things.*
