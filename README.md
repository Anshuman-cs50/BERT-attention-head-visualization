# BERT Attention Head Visualization

This project analyzes and interprets the behavior of attention heads in a BERT transformer model. The assignment was completed as part of **Harvard CS50's Introduction to Artificial Intelligence with Python**.

## Overview

The goal of this project is to investigate what different attention heads focus on inside input sentences — such as relationships between words, positional structure, pronoun resolution, and syntactic or semantic dependencies. By visualizing attention patterns across all layers and heads of a BERT model, we can gain insights into how the transformer processes and understands language.

## Features

- **Masked Language Modeling**: Uses BERT to predict masked tokens in sentences
- **Attention Visualization**: Generates visual diagrams showing attention patterns for each layer-head combination
- **Multi-Head Analysis**: Examines all 12 layers and 12 attention heads in BERT-base (144 total visualizations per sentence)
- **Interactive Input**: Accepts user-provided sentences with `[MASK]` tokens

## Installation

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Setup

1. Clone or download this repository
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

The project requires:
- `tensorflow` - For running the BERT model
- `transformers` - Hugging Face library for BERT model and tokenizer
- `pillow` - For generating attention visualization images

## Usage

1. Run the script:

```bash
python mask.py
```

2. When prompted, enter a sentence containing the `[MASK]` token:

```
Text: The cat sat on the [MASK].
```

3. The program will:
   - Display the top 3 predictions for the masked token
   - Generate attention visualization diagrams for all layer-head combinations
   - Save PNG images named `Attention_Layer{layer}_Head{head}.png` in the current directory

### Example

```bash
$ python mask.py
Text: We turned down a narrow lane and passed through a small [MASK].

We turned down a narrow lane and passed through a small street.
We turned down a narrow lane and passed through a small alley.
We turned down a narrow lane and passed through a small door.
```

This will generate 144 PNG files (12 layers × 12 heads) showing attention patterns.

## How It Works

1. **Tokenization**: The input text is tokenized using BERT's tokenizer, which splits the sentence into subword tokens (including special tokens like `[CLS]` and `[SEP]`).

2. **Model Inference**: The tokenized input is passed through the pre-trained BERT-base-uncased model with attention outputs enabled.

3. **Prediction**: The model generates logits for the masked token position, and the top K (default: 3) most likely tokens are displayed.

4. **Visualization**: For each attention layer and head:
   - A grid diagram is created where each cell represents the attention score between two tokens
   - Lighter shades indicate higher attention scores
   - Tokens are labeled along both axes of the grid
   - The diagram is saved as a PNG image

## Project Structure

```
attention/
├── mask.py              # Main script for attention visualization
├── requirements.txt     # Python dependencies
├── analysis.md          # Analysis of specific attention patterns
├── assets/
│   └── fonts/
│       └── OpenSans-Regular.ttf  # Font for visualization labels
└── README.md           # This file
```

## Understanding Attention Visualizations

Each generated image shows:
- **Rows**: The "query" tokens (what the model is looking from)
- **Columns**: The "key" tokens (what the model is attending to)
- **Cell Brightness**: Higher attention scores appear as lighter shades of gray

### Example Insights

Based on analysis of the generated visualizations, different attention heads specialize in different linguistic patterns:

- **Layer 1, Head 3**: Focuses on relationships between the start and end of sentences, as well as conjunctions that connect clauses.

- **Layer 13, Head 3**: Attends to punctuation marks (commas, periods) and their relationships with other tokens.

Different layers and heads capture various aspects of language understanding, from low-level positional patterns to high-level semantic relationships.

## Model Information

- **Model**: `bert-base-uncased`
- **Layers**: 12
- **Attention Heads**: 12 per layer
- **Total Parameters**: ~110M

## Output Files

The script generates PNG images with the naming convention:
```
Attention_Layer{layer_number}_Head{head_number}.png
```

For example:
- `Attention_Layer1_Head1.png`
- `Attention_Layer1_Head2.png`
- ...
- `Attention_Layer12_Head12.png`

## Notes

- The first time you run the script, the BERT model will be downloaded from Hugging Face (approximately 440MB).
- Generated attention diagrams are saved in the current working directory.
- The visualization uses grayscale shading, with white representing maximum attention and black representing no attention.

## Course Information

This project was completed as part of **Harvard CS50's Introduction to Artificial Intelligence with Python**, which explores fundamental concepts in AI including search algorithms, knowledge representation, machine learning, and neural networks.

## License

This project is for educational purposes as part of the CS50 course.

