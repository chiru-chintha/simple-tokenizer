# Simple Tokenizer

A basic tokenizer implemented from scratch in Python to understand text tokenization in Large Language Models (LLMs).

## Features

- Text preprocessing using regular expressions.
- Vocabulary creation with unique token IDs.
- Text encoding into token IDs.
- Decoding token IDs back into text.
- Punctuation handling.
- Unknown token (`<|unk|>`) support.

## Usage

```python
text = "Hello, world!"

ids = tokenizer.encode(text)
decoded = tokenizer.decode(ids)

print(ids)
print(decoded)
```

## Tech Stack

- Python
- Regular Expressions