# AI & Machine Learning Glossary

A dictionary of terms used in the AI, LLM, and Computer Vision guides.

## LLMs & Architecture
*   **Adapter (LoRA)**: Small trainable matrices inserted into a large pre-trained model to fine-tune it for a specific task without retraining the whole model.
*   **Attention Mechanism**: The core mathematical operation in Transformers where each token "attends" (assigns importance) to every other token in the sequence to understand context.
*   **Decoder**: The part of a Transformer that generates new tokens one by one (e.g., GPT).
*   **Encoder**: The part of a Transformer that processes the entire input sequence at once to understand meaning (e.g., BERT).
*   **Context Window**: The maximum number of tokens (input + output) the model can process at once.
*   **Temperature**: A hyperparameter that controls randomness. High temperature = creative/random. Low temperature = deterministic/focused.
*   **Token**: The smallest unit of text processed by an LLM. It can be a word, part of a word, or a character.
*   **Quantization**: The process of reducing the precision of model weights (e.g., from 16-bit Float to 4-bit Integer) to reduce memory usage and increase inference speed.

## RAG & Vector Search
*   **Cosine Similarity**: A metric used to measure how similar two vectors are. Measures the angle between them.
*   **Embedding**: A dense vector representation of text/image where similar concepts are close together in math space.
*   **HyDE (Hypothetical Document Embeddings)**: A technique where an LLM generates a fake "perfect" answer, which is then embedded to search for real documents.
*   **RAG (Retrieval-Augmented Generation)**: A technique where an LLM is given external data (from a database) to answer a question, reducing hallucinations.
*   **Vector Database**: A database optimized for storing and querying high-dimensional vectors (e.g., Pinecone, pgvector).

## Computer Vision
*   **ControlNet**: A neural network structure that allows adding extra conditions (like skeletons, depth maps, edge maps) to Diffusion models to control the image structure.
*   **DensePose**: A technology that maps all human pixels of an 2D RGB image to the 3D surface of the human body.
*   **Diffusion Model**: A generative model that learns to create images by gradually removing noise from a completely random static image.
*   **IP-Adapter (Image Prompt Adapter)**: A technique to use an image as a prompt for a diffusion model, effectively allowing "Copy style/content from this image".
*   **Stable Diffusion**: A state-of-the-art open-source text-to-image diffusion model.

## Agents & Tooling
*   **Agent**: An AI system that uses an LLM as a reasoning engine to decide which actions (Tools) to take to solve a problem.
*   **Chain**: A sequence of calls (LLM, Tool, Parser) linked together.
*   **LangGraph**: A library for building stateful, multi-actor applications with LLMs using graph concepts (nodes/edges).
*   **LCEL**: LangChain Expression Language. A declarative way to compose chains.
*   **Reasoning Engine**: The LLM's role in an agent loop: observing the state and deciding the next step.
