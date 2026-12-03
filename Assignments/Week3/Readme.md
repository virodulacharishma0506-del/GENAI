
# Week 3 – Word Embeddings and Positional Encoding

## Aim

To demonstrate how positional encoding is calculated and added to word embeddings to represent token position in a sequence.

## Description

The notebook uses the sentence:

```text
The dog chases the cat
```

It defines sample word embeddings with a model dimension (`d_model`) of 5. It then creates a positional encoding matrix using sine and cosine functions.

The final encoding is calculated by adding the positional encoding to the word embeddings:

```text
Final Encoding = Word Embeddings + Positional Encoding
```

The notebook prints:

1. The tokens in the sentence
2. The sample word embeddings
3. The positional encoding matrix
4. The final encoding matrix

## Concepts Covered

- Word embeddings
- Model dimension
- Token positions
- Sine and cosine positional encoding
- Combining embeddings with positional information

## Requirements

- Python 3
- NumPy
- Jupyter Notebook or Google Colab

Install NumPy:

```bash
pip install numpy
```

## How to Run

1. Open the Week 3 notebook.
2. Make sure NumPy is installed.
3. Run the code cell.
4. Review the printed embedding, positional encoding, and final encoding matrices.

## Expected Output

The notebook displays the original embeddings, the calculated positional encoding values, and their element-wise sum.

## Learning Outcome

Understand how positional information can be added to embeddings so that a model can represent the order of tokens in a sequence.
