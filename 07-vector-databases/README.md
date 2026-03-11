# Phase 07: Vector Databases

Learn to store and search embeddings at scale.

## What You'll Learn

- [ ] Purpose and Functionality of Vector DBs
- [ ] Popular Vector Databases
- [ ] Indexing Embeddings
- [ ] Similarity Search
- [ ] Implementing Vector Search

## Topics

### What are Vector Databases?

Specialized databases optimized for:
- Storing high-dimensional vectors
- Fast similarity search
- Scaling to millions/billions of vectors
- Filtering with metadata

### Popular Vector Databases

| Database | Type | Best For |
|----------|------|----------|
| Pinecone | Managed | Production, scale |
| Chroma | Local/Embedded | Development, prototypes |
| Weaviate | Self-hosted/Managed | Hybrid search |
| FAISS | Library | High performance |
| Qdrant | Self-hosted/Managed | Full-featured |
| LanceDB | Embedded | Serverless |
| Supabase | Managed | PostgreSQL users |
| MongoDB Atlas | Managed | MongoDB users |

### Chroma (Local Development)

```python
import chromadb
from chromadb.utils import embedding_functions

# Create client
client = chromadb.Client()

# Create collection with embedding function
openai_ef = embedding_functions.OpenAIEmbeddingFunction(
    api_key="YOUR_KEY",
    model_name="text-embedding-3-small"
)

collection = client.create_collection(
    name="documents",
    embedding_function=openai_ef
)

# Add documents
collection.add(
    documents=["AI is the future", "Python is great", "I love coffee"],
    ids=["doc1", "doc2", "doc3"],
    metadatas=[{"source": "blog"}, {"source": "docs"}, {"source": "chat"}]
)

# Query
results = collection.query(
    query_texts=["machine learning"],
    n_results=2
)
print(results)
```

### Pinecone (Production)

```python
from pinecone import Pinecone, ServerlessSpec

# Initialize
pc = Pinecone(api_key="YOUR_KEY")

# Create index
pc.create_index(
    name="my-index",
    dimension=1536,
    metric="cosine",
    spec=ServerlessSpec(cloud="aws", region="us-east-1")
)

# Connect to index
index = pc.Index("my-index")

# Upsert vectors
index.upsert(vectors=[
    {"id": "vec1", "values": [0.1, 0.2, ...], "metadata": {"genre": "sci-fi"}},
    {"id": "vec2", "values": [0.3, 0.4, ...], "metadata": {"genre": "drama"}}
])

# Query
results = index.query(
    vector=[0.1, 0.2, ...],
    top_k=5,
    include_metadata=True,
    filter={"genre": "sci-fi"}
)
```

### FAISS (High Performance)

```python
import faiss
import numpy as np

# Create index
dimension = 1536
index = faiss.IndexFlatL2(dimension)

# Add vectors
vectors = np.random.random((1000, dimension)).astype('float32')
index.add(vectors)

# Search
query = np.random.random((1, dimension)).astype('float32')
distances, indices = index.search(query, k=5)
print(f"Nearest neighbors: {indices}")
```

### Qdrant

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct

# Connect
client = QdrantClient(host="localhost", port=6333)

# Create collection
client.create_collection(
    collection_name="my_collection",
    vectors_config=VectorParams(size=1536, distance=Distance.COSINE)
)

# Insert points
client.upsert(
    collection_name="my_collection",
    points=[
        PointStruct(id=1, vector=[0.1, 0.2, ...], payload={"text": "hello"}),
        PointStruct(id=2, vector=[0.3, 0.4, ...], payload={"text": "world"})
    ]
)

# Search
results = client.search(
    collection_name="my_collection",
    query_vector=[0.1, 0.2, ...],
    limit=5
)
```

### Indexing Strategies

| Index Type | Speed | Accuracy | Memory |
|------------|-------|----------|--------|
| Flat | Slow | 100% | High |
| IVF | Fast | ~95% | Medium |
| HNSW | Very Fast | ~95% | High |
| PQ | Very Fast | ~90% | Low |

## Exercises

1. **Chroma Quickstart**: Build a document search with Chroma
2. **Compare Databases**: Test the same data on 2 different vector DBs
3. **Metadata Filtering**: Implement filtered search

## Code Example: Complete RAG Storage

```python
import chromadb
from openai import OpenAI

client = OpenAI()
chroma = chromadb.PersistentClient(path="./chroma_db")

class KnowledgeBase:
    def __init__(self, collection_name: str):
        self.collection = chroma.get_or_create_collection(
            name=collection_name,
            metadata={"hnsw:space": "cosine"}
        )

    def _get_embedding(self, text: str) -> list[float]:
        response = client.embeddings.create(
            model="text-embedding-3-small",
            input=text
        )
        return response.data[0].embedding

    def add(self, documents: list[str], ids: list[str], metadata: list[dict] = None):
        embeddings = [self._get_embedding(doc) for doc in documents]
        self.collection.add(
            embeddings=embeddings,
            documents=documents,
            ids=ids,
            metadatas=metadata
        )

    def search(self, query: str, n_results: int = 5) -> list[dict]:
        query_embedding = self._get_embedding(query)
        results = self.collection.query(
            query_embeddings=[query_embedding],
            n_results=n_results
        )
        return results

# Usage
kb = KnowledgeBase("my_docs")
kb.add(
    documents=["AI is transforming industries", "Vector DBs enable search"],
    ids=["1", "2"]
)
results = kb.search("machine learning applications")
```

## Resources

- [Pinecone Docs](https://docs.pinecone.io/)
- [Chroma Docs](https://docs.trychroma.com/)
- [FAISS Wiki](https://github.com/facebookresearch/faiss/wiki)
- [Qdrant Docs](https://qdrant.tech/documentation/)

## Next Phase

Continue to [Phase 08: RAG](../08-rag/).
