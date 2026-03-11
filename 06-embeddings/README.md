# Phase 06: Embeddings

Master vector embeddings for semantic understanding.

## What You'll Learn

- [ ] What are Embeddings?
- [ ] Semantic Search
- [ ] Recommendation Systems
- [ ] Anomaly Detection
- [ ] Data Classification
- [ ] Embedding APIs and Models

## Topics

### What are Embeddings?

Embeddings are dense vector representations of data (text, images, etc.) that capture semantic meaning.

```
"king" → [0.2, 0.5, 0.1, 0.8, ...]
"queen" → [0.21, 0.48, 0.09, 0.82, ...]  # Similar!
"car" → [0.9, 0.1, 0.7, 0.3, ...]  # Different!
```

**Key Properties:**
- Similar items have similar vectors
- Capture semantic relationships
- Enable similarity search
- Fixed-dimensional representation

### Use Cases

#### Semantic Search
Find documents by meaning, not just keywords.

```python
# Instead of keyword matching:
# Query: "how to fix code bugs"
# Finds: "debugging techniques in programming"
```

#### Recommendation Systems
Recommend similar items based on embedding similarity.

#### Anomaly Detection
Identify outliers by measuring distance from normal embeddings.

#### Data Classification
Use embeddings as features for classifiers.

### Embedding Models & APIs

#### OpenAI Embeddings

```python
from openai import OpenAI

client = OpenAI()

response = client.embeddings.create(
    model="text-embedding-3-small",
    input="AI engineering is exciting"
)

embedding = response.data[0].embedding
print(f"Dimensions: {len(embedding)}")  # 1536
```

#### Sentence Transformers

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer('all-MiniLM-L6-v2')

sentences = [
    "AI engineering is exciting",
    "Machine learning is fascinating",
    "I love pizza"
]

embeddings = model.encode(sentences)
print(f"Shape: {embeddings.shape}")  # (3, 384)
```

#### Jina Embeddings

```python
from jina import Embedder

embedder = Embedder('jina-embeddings-v2-base-en')
embeddings = embedder.encode(['Hello world', 'How are you?'])
```

### Similarity Calculations

#### Cosine Similarity

```python
import numpy as np

def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

# Example
sim = cosine_similarity(embedding1, embedding2)
print(f"Similarity: {sim}")  # 0.0 to 1.0
```

#### Euclidean Distance

```python
def euclidean_distance(a, b):
    return np.linalg.norm(a - b)
```

## Exercises

1. **Semantic Search Engine**: Build a simple search over a document collection
2. **Similarity Finder**: Find the most similar sentences in a dataset
3. **Clustering**: Cluster documents using embeddings + K-means

## Code Example: Document Search

```python
from openai import OpenAI
import numpy as np

client = OpenAI()

class SemanticSearch:
    def __init__(self):
        self.documents = []
        self.embeddings = []

    def add_documents(self, docs: list[str]):
        self.documents.extend(docs)

        response = client.embeddings.create(
            model="text-embedding-3-small",
            input=docs
        )

        for item in response.data:
            self.embeddings.append(item.embedding)

    def search(self, query: str, top_k: int = 3) -> list[str]:
        # Get query embedding
        response = client.embeddings.create(
            model="text-embedding-3-small",
            input=query
        )
        query_embedding = response.data[0].embedding

        # Calculate similarities
        similarities = []
        for i, doc_embedding in enumerate(self.embeddings):
            sim = np.dot(query_embedding, doc_embedding)
            similarities.append((sim, i))

        # Sort by similarity
        similarities.sort(reverse=True)

        # Return top_k documents
        results = []
        for sim, idx in similarities[:top_k]:
            results.append({
                'document': self.documents[idx],
                'score': sim
            })
        return results

# Usage
search = SemanticSearch()
search.add_documents([
    "Python is a programming language",
    "Machine learning uses algorithms",
    "Cats are popular pets",
    "Deep learning is a subset of ML"
])

results = search.search("What is AI?")
for r in results:
    print(f"{r['score']:.3f}: {r['document']}")
```

## Resources

- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [Sentence Transformers](https://www.sbert.net/)
- [Embedding Projector](https://projector.tensorflow.org/)

## Next Phase

Continue to [Phase 07: Vector Databases](../07-vector-databases/).
