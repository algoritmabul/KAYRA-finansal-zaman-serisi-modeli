# KAYRA-borsa-model-neural-atlas-lab

<p align="center">
  <strong>A Transformer-Based Neural Network for Financial Time Series</strong>
  <br>
  An interactive visual exploration of how a neural network learns, attends, and predicts market movements.
</p>

<p align="center">
  <a href="README.tr.md">🇹🇷 Türkçe</a> · English
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Architecture-Transformer-8A2BE2" />
  <img src="https://img.shields.io/badge/Domain-Financial%20Time%20Series-0D9488" />
  <img src="https://img.shields.io/badge/Visualization-Interactive-amber" />
  <img src="https://img.shields.io/badge/Status-Experimental-orange" />
</p>

---

## Overview

**Bar Model Neural Atlas** is an experimental deep learning project focused on financial time-series modeling and probabilistic price movement prediction.

The project uses a Transformer-based architecture to learn temporal patterns from financial market data. Instead of treating price prediction as a simple regression problem, it transforms market movements into discrete representations and predicts probability distributions over future price movement categories.

The project also includes an interactive neural network atlas that exposes the internal behavior of the trained model.

Its purpose is not only to generate predictions, but also to investigate **what the model learns, where it looks, and how its internal representations contribute to its decisions.**

## Core Architecture

```text
Financial OHLCV Data
        |
        v
Market Feature Quantization
        |
        v
Discrete Token Representation
        |
        v
Token Embeddings
        |
        v
Temporal Position Embeddings
        |
        v
Transformer Blocks
  |             |
  | Multi-Head  |
  | Attention   |
  |             |
  |     MLP     |
  |             |
  +-------------+
        |
        v
Final Layer Normalization
        |
        v
Multi-Horizon Prediction Heads
        |
        v
24-Class Probability Distributions
        |
        v
Directional Prediction
```

### Model Configuration

The included atlas represents the following experimental model configuration:

| Parameter | Value |
|---|---:|
| Architecture | Transformer |
| Transformer layers | 6 |
| Attention heads | 8 |
| Embedding dimension | 256 |
| Context window | 256 bars |
| Vocabulary size | 198 |
| Input features | 20 |
| Output classes | 24 |
| Prediction horizons | 1, 2, 3, 5 bars |
| Parameters | 4,866,656 |
| Training steps | 3,000 |

These values describe the model snapshot represented by the supplied atlas, not necessarily every future experiment.

## Key Features

### 1. Discrete Market Representation

Market data is transformed into discrete tokens rather than being passed directly as unrestricted numerical values.

The model uses 20 feature families:

`R B G O P V W M T Y A X K F Z U D Q S I`

Each feature is represented through quantized categories and learned embeddings.

This creates a structured representation of market behavior that the Transformer can process.

### 2. Multi-Horizon Prediction

The architecture contains prediction heads for multiple future horizons:

- 1 bar ahead
- 2 bars ahead
- 3 bars ahead
- 5 bars ahead

Each prediction head produces a probability distribution across 24 discrete return categories.

### 3. Probabilistic Price Movement Prediction

Instead of predicting a single price value, the model estimates the probability of different future return ranges.

This enables analysis of:

- Probability of upward movement.
- Probability of downward movement.
- Probability of neutral movement.
- Expected directional tendency.
- Prediction uncertainty.

Directional scoring is derived from the predicted probability distribution:

`Score = P(Up) - P(Down)`

A configurable neutral region can prevent weak directional signals from being interpreted as actionable predictions.

---

## Neural Network Atlas

One of the main components of this project is its interactive HTML visualization.

The atlas provides access to internal model states and diagnostics rather than presenting the neural network as a black box.

### Atlas Modules

| Module | Description |
|---|---|
| Health Checks | Numerical and architectural validation |
| Information Flow | Complete input-to-output pipeline |
| Input Representation | Token and feature visualization |
| Embeddings | Feature contribution analysis |
| Transformer Blocks | Layer-by-layer diagnostics |
| Attention | Attention matrices and head statistics |
| Prediction Heads | Multi-horizon probability distributions |
| Feature Ablation | Individual feature importance experiments |
| Weight Analysis | Embedding geometry and parameter inspection |
| Animated Execution | Step-by-step model execution |

### Attention Analysis

The atlas allows inspection of:

- Individual attention heads.
- Attention matrices.
- Historical attention patterns.
- Average attention distance.
- Attention entropy.
- Self-attention concentration.
- Long-range attention behavior.

### Layer Diagnostics

Intermediate Transformer representations are examined to understand how information evolves through the network.

The atlas includes:

- Residual stream norms.
- Attention output contributions.
- MLP output contributions.
- Layer-by-layer prediction loss.
- Intermediate prediction distributions.

### Feature Ablation

Individual input features can be removed from the embedding contribution to measure how the model's prediction loss changes.

This helps identify which feature representations the trained model relies on most.

**Important:** Feature ablation measures model dependence, not causal influence.

---

## Model Validation

The atlas includes structural and numerical health checks designed to identify implementation problems that can otherwise remain hidden behind apparently successful training.

| Validation | Purpose |
|---|---|
| Forward Pass Verification | Compare atlas calculations with the actual model |
| Causality | Verify that predictions do not depend on future bars |
| Segment Isolation | Prevent attention across different stock sequences |
| Target Alignment | Validate next-bar target alignment |
| Padding Validation | Check that padding does not alter predictions |
| Numerical Stability | Detect NaN and infinite values |
| Attention Diagnostics | Identify collapsed or uniform attention heads |
| Embedding Diagnostics | Inspect learned token representations |
| Markov Baseline | Compare against a simpler temporal baseline |

The included experimental snapshot reports successful checks for forward-pass consistency, causality, segment isolation, target alignment and numerical stability.

These tests validate implementation properties; they do not establish profitable trading performance.

---

## Interactive Execution

The atlas includes an animated execution view showing the model's information flow:

```text
OHLCV
  |
  v
Feature Tokens
  |
  v
Token Embeddings
  |
  v
Temporal Embeddings
  |
  v
Transformer Layer 1
  |
  v
Transformer Layer 2
  |
  v
      ...
  |
  v
Transformer Layer 6
  |
  v
Prediction Heads
  |
  v
Probability Distribution
  |
  v
Directional Score
```

The animation exposes intermediate processing stages and attention behavior, allowing the model to be examined layer by layer.

---

## Getting Started

### Requirements

The project is developed around Python and a PyTorch-based Transformer architecture.

The exact dependency versions should be taken from the project's dependency files.

### Generate the Neural Atlas

After training a model and preparing the corresponding analysis artifacts, generate the atlas using:

```bash
python bar_atlas.py --periyot gunluk
```

Open the generated HTML file in a modern web browser.

The atlas displays the model configuration, internal representations, diagnostics and prediction outputs associated with the selected experiment.

**Note:** The command above is the documented generation command. Training and data preparation must be performed separately using the project's corresponding scripts.

---

## Design Philosophy

This project explores three important questions:

1. Can a Transformer learn meaningful temporal representations from financial market data?
2. Can discrete probability distributions provide a useful alternative to direct price regression?
3. Can the internal behavior of a trained neural network be inspected and validated rather than treated as a black box?

The objective is to combine predictive modeling with architectural transparency.

A prediction alone is not enough. Understanding how that prediction was produced is equally important.

---

## Experimental Status

This is an ongoing research and development project.

Model configurations, tokenization methods, training procedures and validation experiments may evolve over time.

The included atlas represents a specific trained model snapshot. Its metrics should not be interpreted as universal performance guarantees.

No claim of investment profitability is made.

---

## Disclaimer

This project is intended for research, experimentation and educational purposes.

It is not financial advice and should not be considered an automated investment recommendation system.

Financial markets involve substantial risk. Historical model performance does not guarantee future results.

---

## License

Add your preferred open-source license here.

If you intend to distribute the project publicly, consider including a `LICENSE` file in the repository.

---

<p align="center">
  <strong>Explore the Model. Understand the Attention. Inspect the Prediction.</strong>
  <br>
  <sub>Built for experimentation in Transformer-based financial time-series modeling.</sub>
</p>
