# Phase 09: AI Agents

Build autonomous AI systems that can reason, plan, and act.

## What You'll Learn

- [ ] What are AI Agents?
- [ ] Agent Use Cases
- [ ] ReAct Prompting
- [ ] Manual Agent Implementation
- [ ] OpenAI Agents SDK
- [ ] Claude Agent SDK
- [ ] Building Production Agents

## Topics

### What are AI Agents?

AI Agents are autonomous systems that can:
- **Observe**: Perceive their environment
- **Reason**: Think about what to do
- **Plan**: Create action sequences
- **Act**: Execute actions using tools
- **Learn**: Improve from feedback

### Agent Use Cases

- **Code Assistants**: Write, debug, test code
- **Research Agents**: Gather and synthesize information
- **Data Analysts**: Query databases, create visualizations
- **Customer Support**: Handle complex multi-step issues
- **Task Automation**: Execute workflows autonomously

### ReAct Pattern

Reasoning + Acting in an interleaved loop.

```
Question: What is the weather in Paris and should I bring an umbrella?

Thought: I need to find the current weather in Paris.
Action: get_weather(location="Paris")
Observation: Paris is currently 18°C with a 80% chance of rain.

Thought: There's a high chance of rain, so an umbrella would be useful.
Action: respond("It's 18°C in Paris with 80% chance of rain. Yes, bring an umbrella!")
```

### Manual Agent Implementation

```python
from openai import OpenAI
import json

client = OpenAI()

# Define tools
tools = [
    {
        "type": "function",
        "function": {
            "name": "search_web",
            "description": "Search the web for information",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string"}
                },
                "required": ["query"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "calculate",
            "description": "Perform mathematical calculations",
            "parameters": {
                "type": "object",
                "properties": {
                    "expression": {"type": "string"}
                },
                "required": ["expression"]
            }
        }
    }
]

# Tool implementations
def search_web(query: str) -> str:
    return f"Search results for: {query}"

def calculate(expression: str) -> str:
    return str(eval(expression))

tool_functions = {
    "search_web": search_web,
    "calculate": calculate
}

def run_agent(user_input: str, max_iterations: int = 10):
    messages = [{"role": "user", "content": user_input}]

    for _ in range(max_iterations):
        response = client.chat.completions.create(
            model="gpt-4",
            messages=messages,
            tools=tools
        )

        message = response.choices[0].message
        messages.append(message)

        # If no tool calls, we're done
        if not message.tool_calls:
            return message.content

        # Execute tool calls
        for tool_call in message.tool_calls:
            func_name = tool_call.function.name
            args = json.loads(tool_call.function.arguments)

            result = tool_functions[func_name](**args)

            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": result
            })

    return "Max iterations reached"

# Usage
result = run_agent("What is 25 * 4 and search for AI news")
print(result)
```

### OpenAI Agents SDK

```python
from openai import OpenAI

client = OpenAI()

# Create an assistant
assistant = client.beta.assistants.create(
    name="Research Assistant",
    instructions="You are a helpful research assistant.",
    model="gpt-4-turbo",
    tools=[
        {"type": "code_interpreter"},
        {"type": "file_search"}
    ]
)

# Create a thread
thread = client.beta.threads.create()

# Add a message
client.beta.threads.messages.create(
    thread_id=thread.id,
    role="user",
    content="Analyze the trends in AI adoption"
)

# Run the assistant
run = client.beta.threads.runs.create(
    thread_id=thread.id,
    assistant_id=assistant.id
)

# Wait for completion and get response
# (Polling or streaming logic here)
```

### Claude Agent SDK

```python
import anthropic

client = anthropic.Anthropic()

# Define tools
tools = [
    {
        "name": "get_weather",
        "description": "Get weather for a location",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {"type": "string"}
            },
            "required": ["location"]
        }
    }
]

def run_claude_agent(user_input: str):
    messages = [{"role": "user", "content": user_input}]

    while True:
        response = client.messages.create(
            model="claude-3-opus-20240229",
            max_tokens=4096,
            tools=tools,
            messages=messages
        )

        # Check if done
        if response.stop_reason == "end_turn":
            return response.content[0].text

        # Handle tool use
        if response.stop_reason == "tool_use":
            tool_use = next(
                block for block in response.content
                if block.type == "tool_use"
            )

            # Execute tool
            result = execute_tool(tool_use.name, tool_use.input)

            # Add to messages
            messages.append({"role": "assistant", "content": response.content})
            messages.append({
                "role": "user",
                "content": [{
                    "type": "tool_result",
                    "tool_use_id": tool_use.id,
                    "content": result
                }]
            })
```

### Agent Architecture Patterns

#### Single Agent
One agent with multiple tools.

#### Multi-Agent Systems
Multiple specialized agents collaborating.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Planner    │────▶│  Researcher │────▶│   Writer    │
│   Agent     │     │   Agent     │     │   Agent     │
└─────────────┘     └─────────────┘     └─────────────┘
```

#### Hierarchical Agents
Manager agent delegates to worker agents.

## Exercises

1. **Simple Agent**: Build a calculator + web search agent
2. **Code Agent**: Create an agent that can write and run Python
3. **Multi-Agent**: Build a research team with planner + researcher + writer

## Resources

- [OpenAI Assistants](https://platform.openai.com/docs/assistants)
- [Anthropic Claude Tools](https://docs.anthropic.com/claude/docs/tool-use)
- [LangChain Agents](https://python.langchain.com/docs/modules/agents/)
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)

## Next Phase

Continue to [Phase 10: Multimodal AI](../10-multimodal-ai/).
