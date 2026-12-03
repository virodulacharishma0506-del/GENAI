
# Week 2 – Token Counting and Prompt Optimization

## Aim

To compare the token usage of an original prompt and an optimized prompt using the `tiktoken` tokenizer.

## Description

The notebook uses the `cl100k_base` encoding provided by the `tiktoken` library.

It compares two prompts that ask for a beginner-friendly explanation of machine learning:

- **Original prompt:** A longer request with additional wording.
- **Optimized prompt:** A shorter request that keeps the main instruction and asks for one real-world example.

The program encodes both prompts and calculates:

- Original token count
- Optimized token count
- Tokens saved
- Percentage reduction in tokens

## Formula

```text
Tokens Saved = Original Tokens - Optimized Tokens

Token Reduction (%) =
    (Tokens Saved / Original Tokens) * 100
```

## Requirements

- Python 3
- `tiktoken`
- Jupyter Notebook or Google Colab

Install the package:

```bash
pip install tiktoken
```

## How to Run

1. Open the Week 2 notebook.
2. Run the installation cell if `tiktoken` is not already installed.
3. Run the remaining code.
4. Compare the token counts and token reduction displayed in the output.

## Expected Output

The notebook prints both prompts, their token counts, the number of tokens saved, and the percentage reduction.

## Learning Outcome

Understand that prompt wording affects token usage and that concise prompts can reduce token consumption while retaining the main request.
