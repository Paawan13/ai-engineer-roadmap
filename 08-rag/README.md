# Phase 08: RAG (Retrieval-Augmented Generation)

Build knowledge-enhanced AI applications.

## What You'll Learn

- [ ] What is RAG?
- [ ] RAG Use Cases
- [ ] RAG vs Fine-tuning
- [ ] Chunking Strategies
- [ ] RAG Pipeline Components
- [ ] LangChain & LlamaIndex
- [ ] Tools & Function Calling

## Topics

### What is RAG?

Retrieval-Augmented Generation combines:
1. **Retrieval**: Find relevant information from a knowledge base
2. **Generation**: Use LLM to generate answers using retrieved context

```
User Question → Retrieve Relevant Docs → Augment Prompt → Generate Answer
```

### RAG Use Cases

- **Chatbots** with company knowledge
- **Document Q&A** systems
- **Customer support** automation
- **Research assistants**
- **Code documentation** search

### RAG vs Fine-tuning

| RAG | Fine-tuning |
|-----|-------------|
| No training required | Requires training |
| Easy to update data | Hard to update |
| Uses external knowledge | Bakes knowledge in model |
| Higher latency | Lower latency |
| Better for facts | Better for style/behavior |

### RAG Pipeline Components

#### 1. Chunking
Split documents into manageable pieces.

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=["\n\n", "\n", " ", ""]
)

chunks = splitter.split_text(long_document)
```

**Chunking Strategies:**
- Fixed size chunks
- Semantic chunking
- Sentence-based
- Paragraph-based

#### 2. Embedding
Convert chunks to vectors (covered in Phase 06).

#### 3. Storage
Store in vector database (covered in Phase 07).

#### 4. Retrieval
Find relevant chunks for a query.

#### 5. Generation
Generate answer using retrieved context.

### Basic RAG Implementation

```python
from openai import OpenAI
import chromadb

client = OpenAI()
chroma = chromadb.Client()

def build_rag(documents: list[str]):
    collection = chroma.create_collection("docs")

    # Chunk and store
    for i, doc in enumerate(documents):
        response = client.embeddings.create(
            model="text-embedding-3-small",
            input=doc
        )
        collection.add(
            embeddings=[response.data[0].embedding],
            documents=[doc],
            ids=[str(i)]
        )
    return collection

def rag_query(collection, question: str) -> str:
    # Retrieve
    query_embedding = client.embeddings.create(
        model="text-embedding-3-small",
        input=question
    ).data[0].embedding

    results = collection.query(
        query_embeddings=[query_embedding],
        n_results=3
    )

    context = "\n".join(results['documents'][0])

    # Generate
    response = client.chat.completions.create(
        model="gpt-4",
        messages=[
            {"role": "system", "content": f"Answer based on this context:\n{context}"},
            {"role": "user", "content": question}
        ]
    )
    return response.choices[0].message.content
```

### LangChain RAG

```python
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_community.vectorstores import Chroma
from langchain.chains import RetrievalQA
from langchain_community.document_loaders import TextLoader
from langchain.text_splitter import CharacterTextSplitter

# Load and split documents
loader = TextLoader("knowledge.txt")
documents = loader.load()
splitter = CharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
texts = splitter.split_documents(documents)

# Create vector store
embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_documents(texts, embeddings)

# Create QA chain
llm = ChatOpenAI(model="gpt-4")
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever()
)

# Query
answer = qa_chain.invoke("What is the main topic?")
print(answer)
```

### LlamaIndex RAG

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

# Load documents
documents = SimpleDirectoryReader("./data").load_data()

# Create index
index = VectorStoreIndex.from_documents(documents)

# Query
query_engine = index.as_query_engine()
response = query_engine.query("What is this document about?")
print(response)
```

### Tools & Function Calling

Enable LLMs to use external tools.

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "search_documents",
            "description": "Search the knowledge base",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string", "description": "Search query"}
                },
                "required": ["query"]
            }
        }
    }
]

response = client.chat.completions.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "Find info about AI"}],
    tools=tools
)

# Handle tool calls
if response.choices[0].message.tool_calls:
    tool_call = response.choices[0].message.tool_calls[0]
    # Execute the function and return results
```

## Exercises

1. **Basic RAG**: Build a QA system over PDF documents
2. **Chunking Comparison**: Test different chunking strategies
3. **LangChain Project**: Create a customer support chatbot

## Resources

- [LangChain Docs](https://python.langchain.com/)
- [LlamaIndex Docs](https://docs.llamaindex.ai/)
- [RAG Paper](https://arxiv.org/abs/2005.11401)

## Next Phase

Continue to [Phase 09: AI Agents](../09-ai-agents/).
