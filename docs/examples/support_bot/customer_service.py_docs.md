# customer_service.py

**Path:** `examples/support_bot/customer_service.py`
**Type:** PY File
**Size:** 2,714 bytes (2.65 KB)
**Lines:** 99

## Overview

Transfer the user to the help center agent.

## File Metadata

- **Filename:** customer_service.py
- **Extension:** .py
- **Size:** 2,714 bytes
- **Lines of Code:** 99
- **Path:** `examples/support_bot/customer_service.py`

## Source Code

```py
import re

import qdrant_client
from openai import OpenAI

from swarm import Agent
from swarm.repl import run_demo_loop

# Initialize connections
client = OpenAI()
qdrant = qdrant_client.QdrantClient(host="localhost")

# Set embedding model
EMBEDDING_MODEL = "text-embedding-3-large"

# Set qdrant collection
collection_name = "help_center"


# TODO: Make this work


def query_qdrant(query, collection_name, vector_name="article", top_k=5):
    # Creates embedding vector from user query
    embedded_query = (
        client.embeddings.create(
            input=query,
            model=EMBEDDING_MODEL,
        )
        .data[0]
        .embedding
    )

    query_results = qdrant.search(
        collection_name=collection_name,
        query_vector=(vector_name, embedded_query),
        limit=top_k,
    )

    return query_results


def query_docs(query):
    print(f"Searching knowledge base with query: {query}")
    query_results = query_qdrant(query, collection_name=collection_name)
    output = []

    for i, article in enumerate(query_results):
        title = article.payload["title"]
        text = article.payload["text"]
        url = article.payload["url"]

        output.append((title, text, url))

    if output:
        title, content, _ = output[0]
        response = f"Title: {title}\nContent: {content}"
        truncated_content = re.sub(
            r"\s+", " ", content[:50] + "..." if len(content) > 50 else content
        )
        print("Most relevant article title:", truncated_content)
        return {"response": response}
    else:
        print("No results")
        return {"response": "No results found."}


def send_email(email_address, message):
    response = f"Email sent to: {email_address} with message: {message}"
    return {"response": response}


def submit_ticket(description):
    return {"response": f"Ticket created for {description}"}


user_interface_agent = Agent(
    name="User Interface Agent",
    instructions="You are a user interface agent that handles all interactions with the user. Call this agent for general questions and when no other agent is correct for the user query.",
    functions=[query_docs, submit_ticket, send_email],
)

help_center_agent = Agent(
    name="Help Center Agent",
    instructions="You are an OpenAI help center agent who deals with questions about OpenAI products, such as GPT models, DALL-E, Whisper, etc.",
    functions=[query_docs, submit_ticket, send_email],
)


def transfer_to_help_center():
    """Transfer the user to the help center agent."""
    return help_center_agent


user_interface_agent.functions.append(transfer_to_help_center)

if __name__ == "__main__":
    run_demo_loop(user_interface_agent)

```


## Python Code Analysis

### Imports

- `re`
- `qdrant_client`
- `openai import OpenAI`
- `swarm import Agent`
- `swarm.repl import run_demo_loop`

### Functions

- **query_qdrant**(query, collection_name, vector_name="article", top_k=5)
- **query_docs**(query)
- **send_email**(email_address, message)
- **submit_ticket**(description)
- **transfer_to_help_center**()

### Global Constants

- `EMBEDDING_MODEL`


## Related Files

### Files in Same Directory

- [prep_data.py](./prep_data.py_docs.md)
- [docker-compose.yaml](./docker-compose.yaml_docs.md)
- [requirements.txt](./requirements.txt_docs.md)
- [README.md](./README.md_docs.md)
- [main.py](./main.py_docs.md)
- [__init__.py](./__init__.py_docs.md)
- [Makefile](./Makefile_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/support_bot/customer_service.py`

