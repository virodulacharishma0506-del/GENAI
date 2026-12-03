
# Week 4 – Basic Attention Mechanism

## Aim

To demonstrate a basic attention calculation using a query vector, key vectors, dot-product similarity scores, and the softmax function.

## Description

The notebook uses the query vector for the word `Love`:

```python
Q = [1, 1]
```

It defines key vectors for three words:

| Word | Key vector |
|---|---|
| I | `[1, 0]` |
| Love | `[1, 1]` |
| AI | `[0, 1]` |

The program performs these steps:

1. Defines the query vector.
2. Defines the key vectors.
3. Calculates similarity scores using the dot product between the query and each key.
4. Applies softmax to convert the scores into normalized weights.
5. Prints each word's attention weight and the total attention weight.

## Formula

Dot-product similarity:

```text
Score = Query · Key
```

Softmax:

```text
Softmax(score_i) = exp(score_i) / sum(exp(all scores))
```

## Requirements

- Python 3
- NumPy
- Jupyter Notebook or Google Colab

Install NumPy:

```bash
pip install numpy
```

## How to Run

1. Open the Week 4 notebook.
2. Make sure NumPy is installed.
3. Run the code cell.
4. Observe the similarity scores, softmax values, and attention weights.

## Expected Output

The notebook prints the query and key vectors, similarity scores, exponentials, softmax values, individual attention weights, and the sum of the attention weights.

## Learning Outcome

Understand how dot-product scores and softmax can be used to calculate normalized attention weights. This notebook demonstrates a simplified attention calculation; it does not implement the complete Transformer attention layer.
