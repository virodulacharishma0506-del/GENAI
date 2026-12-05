
# GenAI Week 5 – Transformer Layer Calculations

## 1. Project Overview

This project demonstrates the mathematical calculations involved in seven important stages of Transformer architecture using Python and NumPy.

The input sentence used in this project is:

**Input: I like AI**

## 2. Aim

To understand and implement the mathematical calculations involved in Transformer layers using Python.

## 3. Objectives

- Perform tokenization of the input sentence.
- Convert tokens into numerical embeddings.
- Apply positional embeddings.
- Calculate self-attention.
- Implement residual connections.
- Apply a Feed-Forward Network (FFN).
- Perform layer normalization.

## 4. Technologies Used

- Python
- NumPy
- Google Colab
- Jupyter Notebook

## 5. Input Sentence

```text
I like AI
```

Tokens:

```text
['I', 'like', 'AI']
```

Token IDs:

| Token | Token ID |
|---|---|
| I | 1 |
| like | 2 |
| AI | 3 |

## 6. Implementation Steps

### Step 1: Tokenization
Converts the input sentence into individual tokens and assigns token IDs.

### Step 2: Embedding
Converts each token into a numerical vector representation.

### Step 3: Positional Embedding
Adds positional information to the token embeddings.

Formula:

`X = E + P`

### Step 4: Self-Attention
Calculates relationships between tokens using scaled dot-product attention.

Formula:

`Attention(Q,K,V) = softmax(QKᵀ / √dₖ)V`

### Step 5: Residual Connection
Adds the original input to the attention output.

Formula:

`Z = X + Attention Output`

### Step 6: Feed-Forward Network (FFN)
Applies a mathematical transformation using ReLU activation.

Formula:

`FFN(x) = ReLU(xW1 + b1)W2 + b2`

### Step 7: Layer Normalization
Normalizes the output values to maintain numerical stability.

Formula:

`LayerNorm(x) = (x - μ) / √(σ² + ε)`

## 7. Expected Output

The notebook generates:

- Input sentence and tokens
- Token IDs
- Embedding matrix
- Positional embedding matrix
- Attention scores and weights
- Attention output
- Residual output
- Feed-forward network output
- Final normalized output

## 8. How to Execute

1. Open Google Colab.
2. Upload the Week 5 Jupyter Notebook.
3. Run the cells one by one or select Runtime → Run all.
4. Observe the outputs for all seven stages.

## 9. Conclusion

This project demonstrates seven important mathematical stages of Transformer architecture using the input sentence "I like AI". It provides a basic understanding of how text is converted into numerical representations and processed through Transformer layers.

## 10. Note

The token IDs, embedding vectors, positional vectors, and weights used in this project are illustrative values for educational purposes. This is a simplified mathematical demonstration, not a complete trained Transformer model.
