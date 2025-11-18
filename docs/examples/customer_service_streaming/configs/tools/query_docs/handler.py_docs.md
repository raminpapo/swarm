# handler.py

**Path:** `examples/customer_service_streaming/configs/tools/query_docs/handler.py`
**Type:** PY File
**Size:** 1,646 bytes (1.61 KB)
**Lines:** 57

## Overview

No description available.

## File Metadata

- **Filename:** handler.py
- **Extension:** .py
- **Size:** 1,646 bytes
- **Lines of Code:** 57
- **Path:** `examples/customer_service_streaming/configs/tools/query_docs/handler.py`

## Source Code

```py
from openai import OpenAI
from src.utils import get_completion
import qdrant_client
import re

# # # Initialize connections
client = OpenAI()
qdrant = qdrant_client.QdrantClient(host='localhost')#, prefer_grpc=True)

# # Set embedding model
# # TODO: Add this to global config
EMBEDDING_MODEL = 'text-embedding-3-large'

# # # Set qdrant collection
collection_name = 'help_center'

# # # Query function for qdrant
def query_qdrant(query, collection_name, vector_name='article', top_k=5):
    # Creates embedding vector from user query
    embedded_query = client.embeddings.create(
        input=query,
        model=EMBEDDING_MODEL,
    ).data[0].embedding

    query_results = qdrant.search(
        collection_name=collection_name,
        query_vector=(
            vector_name, embedded_query
        ),
        limit=top_k,
    )

    return query_results


def query_docs(query):
    print(f'Searching knowledge base with query: {query}')
    query_results = query_qdrant(query,collection_name=collection_name)
    output = []

    for i, article in enumerate(query_results):
        title = article.payload["title"]
        text = article.payload["text"]
        url = article.payload["url"]

        output.append((title,text,url))

    if output:
        title, content, _ = output[0]
        response = f"Title: {title}\nContent: {content}"
        truncated_content = re.sub(r'\s+', ' ', content[:50] + '...' if len(content) > 50 else content)
        print('Most relevant article title:', truncated_content)
        return {'response': response}
    else:
        print('no results')
        return {'response': 'No results found.'}

```


## Python Code Analysis

### Imports

- `openai import OpenAI`
- `src.utils import get_completion`
- `qdrant_client`
- `re`

### Functions

- **query_qdrant**(query, collection_name, vector_name='article', top_k=5)
- **query_docs**(query)

### Global Constants

- `EMBEDDING_MODEL`


## Related Files

### Files in Same Directory

- [tool.json](./tool.json_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/configs/tools/query_docs/handler.py`

