# Phase 03: How LLMs Work

Understand the inner workings of Large Language Models and prompting techniques.

## What You'll Learn

- [ ] LLM Architecture Basics
- [ ] ReAct (Reasoning + Acting)
- [ ] Chain of Thought (CoT)
- [ ] Zero-Shot Learning
- [ ] Few-Shot Learning
- [ ] Top-K and Top-P Sampling
- [ ] Advanced Prompt Engineering

## Topics

### LLM Architecture Basics

LLMs are based on the Transformer architecture:
- **Attention Mechanism**: Allows models to focus on relevant parts of input
- **Self-Attention**: Understands relationships between words
- **Feedforward Networks**: Process the attention outputs

### Prompting Techniques

#### Zero-Shot Prompting
Asking the model to perform a task without examples.

```
Classify the sentiment of this review as positive or negative:
"This product exceeded my expectations!"
```

#### Few-Shot Prompting
Providing examples before the actual task.

```
Classify the sentiment:
"Great product!" -> Positive
"Terrible experience" -> Negative
"This product exceeded my expectations!" ->
```

#### Chain of Thought (CoT)
Encouraging step-by-step reasoning.

```
Q: If John has 5 apples and gives 2 to Mary, then buys 3 more,
   how many does he have?

A: Let me think step by step:
   1. John starts with 5 apples
   2. He gives 2 to Mary: 5 - 2 = 3 apples
   3. He buys 3 more: 3 + 3 = 6 apples
   John has 6 apples.
```

#### ReAct (Reasoning + Acting)
Combining reasoning with actions for agents.

```
Question: What is the population of France's capital?

Thought: I need to find the capital of France, then its population.
Action: Search for "capital of France"
Observation: Paris is the capital of France.
Thought: Now I need to find Paris's population.
Action: Search for "Paris population"
Observation: Paris has a population of about 2.1 million.
Answer: The population of France's capital (Paris) is about 2.1 million.
```

### Sampling Parameters

#### Temperature
Controls randomness (0 = deterministic, 1+ = more random).

#### Top-K
Limits selection to the K most likely tokens.

#### Top-P (Nucleus Sampling)
Limits selection to tokens comprising the top P probability mass.

```python
# Example API call with parameters
response = client.chat.completions.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "Write a poem"}],
    temperature=0.7,
    top_p=0.9,
    max_tokens=100
)
```

## Exercises

1. **Zero vs Few-Shot**: Compare results for a classification task
2. **CoT Practice**: Solve 5 math problems using Chain of Thought
3. **Temperature Experiments**: Generate text at different temperatures

## Code Examples

### Chain of Thought Implementation

```python
from openai import OpenAI

client = OpenAI()

def solve_with_cot(problem):
    response = client.chat.completions.create(
        model="gpt-4",
        messages=[
            {"role": "system", "content": "Solve problems step by step."},
            {"role": "user", "content": f"Think through this step by step:\n{problem}"}
        ],
        temperature=0.2
    )
    return response.choices[0].message.content

# Usage
problem = "A train travels 120 km in 2 hours. How fast is it going in m/s?"
print(solve_with_cot(problem))
```

## Resources

- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Chain of Thought Paper](https://arxiv.org/abs/2201.11903)
- [ReAct Paper](https://arxiv.org/abs/2210.03629)

## Next Phase

Continue to [Phase 04: AI Safety and Ethics](../04-ai-safety-and-ethics/).
