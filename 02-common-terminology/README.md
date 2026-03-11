# Phase 02: Common Terminology

Master the essential vocabulary of AI Engineering.

## What You'll Learn

- [ ] Pre-trained Models
- [ ] Tokens and Tokenization
- [ ] Context and Context Windows
- [ ] Leading LLM Providers

## Topics

### Pre-trained Models

Models that have already been trained on large datasets and can be used directly or fine-tuned for specific tasks.

**Benefits:**
- No need for expensive training
- State-of-the-art performance
- Quick deployment

### Tokens

Tokens are the basic units that LLMs process. They can be:
- Words
- Parts of words (subwords)
- Characters
- Special symbols

```python
# Example: "Hello, world!" might tokenize to:
# ["Hello", ",", " world", "!"]
# That's 4 tokens
```

**Why tokens matter:**
- Pricing is often per token
- Context limits are in tokens
- Performance depends on tokenization

### Context Window

The maximum number of tokens an LLM can process at once.

| Model | Context Window |
|-------|----------------|
| GPT-4 Turbo | 128K tokens |
| Claude 3 | 200K tokens |
| Gemini 1.5 Pro | 1M tokens |
| Llama 3 | 8K-128K tokens |

### Leading LLM Providers

#### OpenAI (GPT)
- GPT-4, GPT-4 Turbo, GPT-4o
- Strong general reasoning
- Large ecosystem

#### Anthropic (Claude)
- Claude 3 (Haiku, Sonnet, Opus)
- Long context windows
- Strong safety features

#### Google (Gemini)
- Gemini Pro, Gemini Ultra
- Multimodal capabilities
- Google integration

#### Meta (Llama)
- Open source models
- Llama 2, Llama 3
- Can run locally

#### Mistral
- Open source focus
- Efficient models
- European company

#### Cohere
- Enterprise focus
- RAG specialization
- Embedding models

## Exercises

1. **Token Counting**: Use the tiktoken library to count tokens in various texts
2. **Provider Comparison**: Create a comparison table of 3 providers
3. **Context Limits**: Experiment with hitting context limits

## Code Example

```python
import tiktoken

# Count tokens using OpenAI's tokenizer
encoder = tiktoken.encoding_for_model("gpt-4")
text = "AI Engineering is the future of software development."
tokens = encoder.encode(text)
print(f"Token count: {len(tokens)}")  # Output: Token count: 9
```

## Resources

- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [Anthropic Claude](https://www.anthropic.com)
- [Hugging Face Tokenizers](https://huggingface.co/docs/tokenizers)

## Next Phase

Continue to [Phase 03: How LLMs Work](../03-how-llms-work/).
