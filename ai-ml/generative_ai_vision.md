# Transformer Architecture & LLMs (Deep Dive)

How modern AI works.

## 1. The Transformer Layout (Encyclopedia Definition)
*   **Encoder**: Reads input text, understands context. (BERT). Best for Classification, Sentiment.
*   **Decoder**: Generates text based on context. (GPT). Best for Generation.
*   **Encoder-Decoder**: Reads text, generates text. (T5, Bart). Best for Translation, Summarization.

## 2. Attention Mechanism ($Q, K, V$)
The math behind "Context".
*   Input: "The animal didn't cross the street because **it** was too tired."
*   **Self-Attention**: The word "it" looks at all other words. It calculates a score. "it" has high attention to "animal" and "tired".
*   **Concept**:
    *   **Query (Q)**: What am I looking for?
    *   **Key (K)**: What do I have?
    *   **Value (V)**: The actual content.
    *   `Attention(Q, K, V) = Softmax(Q * K^T / sqrt(d)) * V`

## 3. Quantization (Running 70B models on 1 GPU)
Reducing precision to save VRAM.
*   **FP32 (Full)**: 4 bytes per weight.
*   **FP16 (Half)**: 2 bytes. (Standard for Training).
*   **INT8**: 1 byte.
*   **AWQ / GPTQ (4-bit)**: 0.5 bytes.
    *   A Llama-3-70B model requires 140GB VRAM at FP16.
    *   At 4-bit, it fits in ~40GB (Can run on 2x RTX 3090/4090).

## 4. LoRA (Low-Rank Adaptation)
Fine-tuning huge models cheaply.
*   **Problem**: Retraining all 70B weights is impossible for normal people.
*   **Solution**: Freeze the main weights. Add tiny "Adapter" matrices ($A \times B$) into the layers. Train only the adapters.
*   **Result**: Train a 70B model using only 10GB VRAM overhead.
*   **QLoRA**: Quantize base model to 4-bit, then add LoRA.

## 5. Tokenization
*   LLMs don't read words. They read tokens.
*   "Hello World" -> `[15496, 2159]`
*   **Gotcha**: "9.11" vs "9.9". Tokenizer might split `9.9` into `9` and `9`. LLM thinks 9 < 9 is false. This is why LLMs struggle with math sometimes.
