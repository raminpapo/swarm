# utils.py

**Path:** `examples/customer_service_streaming/src/utils.py`
**Type:** PY File
**Size:** 1,484 bytes (1.45 KB)
**Lines:** 41

## Overview

No description available.

## File Metadata

- **Filename:** utils.py
- **Extension:** .py
- **Size:** 1,484 bytes
- **Lines of Code:** 41
- **Path:** `examples/customer_service_streaming/src/utils.py`

## Source Code

```py
def get_completion(client,
    messages: list[dict[str, str]],
    model: str = "gpt-4-0125-preview",
    max_tokens=2000,
    temperature=0.7,
    tools=None, 
    stream=False,):

    # Prepare the request parameters
    request_params = {
        "model": model,
        "messages": messages,
        "max_tokens": max_tokens,
        "temperature": temperature,
        "stream": stream,
    }

    if tools and isinstance(tools, list):
        request_params["tools"] = tools  # Tools are already in dictionary format

    # Make the API call with the possibility of streaming
    if stream:
        completion = client.chat.completions.create(**request_params)
        # create variables to collect the stream of chunks
        collected_chunks = []
        collected_messages = []
        for chunk in completion:
            collected_chunks.append(chunk)  # save the event response
            chunk_message = chunk.choices[0].delta.content  # extract the message
            collected_messages.append(chunk_message)  # save the message
            print(chunk_message, end="")  # print the message
            # yield chunk_message  # Yield each part of the completion as it arrives
        return collected_messages  # Returns the whole completion 
    else:
        completion = client.chat.completions.create(**request_params)
        return completion.choices[0].message  # Returns the whole completion 


def is_dict_empty(d):
    return all(not v for v in d.values())

```


## Python Code Analysis

### Functions

- **is_dict_empty**(d)


## Related Files

### Files in Same Directory

- [validator.py](./validator.py_docs.md)
- [__init__.py](./__init__.py_docs.md)
- [arg_parser.py](./arg_parser.py_docs.md)


## Usage

This file is part of the swarm repository.

**Location in Repository:** `examples/customer_service_streaming/src/utils.py`

