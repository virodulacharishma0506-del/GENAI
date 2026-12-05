
GenAI Week 5 – Transformer Layer Calculations
Project Overview
This project demonstrates a simplified mathematical walkthrough of key stages used in a Transformer model. The input sentence used in this assignment is:

I like AI

The notebook uses Python and NumPy to represent the tokens as vectors and perform calculations for embeddings, positional embeddings, self-attention, residual connections, a feed-forward network, and layer normalization.
Aim
To understand and implement the mathematical calculations involved in seven basic Transformer processing stages using Python.
Objectives
- Split an input sentence into individual tokens.
- Assign illustrative token IDs.
- Represent tokens using numerical embedding vectors.
- Add positional information to the embeddings.
- Calculate scaled dot-product self-attention.
- Apply a residual connection to the attention output.
- Apply a feed-forward network (FFN) and another residual connection.
- Perform layer normalization on the final token representations.
Technologies Used
- Python 3
- NumPy
- Google Colab
- Jupyter Notebook (.ipynb)
Input
I like AI
The sentence is split into three tokens:
['I', 'like', 'AI']
The notebook assigns simple illustrative token IDs:
Token	Token ID
I	1
like	2
AI	3


Transformer Calculation Stages
1. Tokenization
The input sentence is split into individual tokens using Python's split() method. A simple token-to-ID dictionary is created for demonstration.
2. Embedding
Each token is assigned a two-dimensional numerical vector. The notebook combines these vectors into an embedding matrix, E.
3. Positional Embedding
A positional matrix, P, is added to the embedding matrix:
X = E + P
This adds position information to each token representation.
4. Self-Attention
For this simplified example, the notebook assumes:
Q = K = V = X
Scaled dot-product attention is calculated using:
Attention(Q, K, V) = softmax(QKᵀ / √dₖ) V
The softmax function is implemented using NumPy.
5. Residual Connection
The original input matrix is added to the attention output:
Z = X + Attention output
6. Feed-Forward Network (FFN)
A small feed-forward transformation is applied independently to each token representation. ReLU is used as the activation function.
FFN(Z) = ReLU(ZW₁ + b₁)W₂ + b₂
H = Z + FFN(Z)
The second equation adds the FFN output to its input through a residual connection.
7. Layer Normalization
Each token row is normalized across its two features:
LayerNorm(x) = (x - μ) / √(σ² + ε)
Here, μ is the row mean, σ² is the population variance, and ε is a small constant for numerical stability.
How to Run in Google Colab
1. Download or clone this repository.
2. Open Google Colab.
3. Select File → Upload notebook.
4. Upload Week5.ipynb (or the notebook filename included in this repository).
5. Run the notebook cells from top to bottom using the play buttons, or select Runtime → Run all.
6. Review the printed matrices and final layer-normalized output.
NumPy is commonly available in Google Colab. If it is not available in another Python environment, install it with:
pip install numpy
Expected Output
When the notebook runs successfully, it prints:
- Input sentence, tokens, token IDs, and token count
- Embedding matrix
- Positional embedding matrix and combined input matrix
- Attention scores and attention weights
- Attention output and residual output
- FFN output and FFN residual output
- Row means, row variances, and final normalized output
Repository Structure
GenAI-Week-5/
│
├── README.md
└── Week5.ipynb
Use the actual notebook filename in the repository if it is different from Week5.ipynb.
Important Note
This is an educational, simplified mathematical example. The token IDs, embedding vectors, positional vectors, and FFN weight matrices are manually selected illustrative values. The notebook assumes Q = K = V = X to keep the attention calculation easy to follow. These values are not learned parameters from a pretrained Transformer model, and this notebook is not a complete Transformer implementation.
Conclusion
The notebook demonstrates how a short sentence, “I like AI,” can be represented as numerical vectors and processed through seven simplified Transformer stages. It provides a practical introduction to the mathematical operations behind Transformer-based language models.
