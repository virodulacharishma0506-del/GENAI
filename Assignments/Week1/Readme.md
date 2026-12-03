
# Week 1 – Byte Pair Encoding (BPE)

## Aim

To implement a basic Byte Pair Encoding (BPE) algorithm in Python and understand how frequent adjacent character pairs can be merged to form subword tokens.

## Description

The notebook starts with four words and their frequencies:

- `Low`: 5
- `Lower`: 2
- `Newest`: 3
- `Wildest`: 4

Each word is converted into lowercase character tokens. The program then:

1. Counts the frequencies of adjacent token pairs, taking each word's frequency into account.
2. Selects the pair with the highest frequency.
3. Merges occurrences of that pair in the token lists.
4. Repeats the process for up to 10 iterations, stopping if no pairs remain.
5. Prints the final tokenization.

## Concepts Covered

- Character-level tokenization
- Adjacent pair frequency counting
- Greedy pair merging
- Subword tokenization

## Requirements

- Python 3
- Jupyter Notebook or Google Colab

No external Python package is required.

## How to Run

1. Open the Week 1 notebook.
2. Run the code cell.
3. Observe the pair frequencies, selected pair, updated tokens, and final tokenization printed in the output.

## Expected Output

The notebook displays the selected pair and its frequency during each iteration, the updated token list for every word, and the final tokenization.

## Learning Outcome

Understand the basic idea of BPE: frequently occurring adjacent character sequences can be merged into larger subword units.
