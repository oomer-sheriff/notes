# Stable Diffusion Guide

Stable Diffusion is a Latent Diffusion Model (LDM) developed by Stability AI. It generates images from text strings.

## Core Concepts

### 1. Latent Space (The Compression)
Working with pixels ($512 \times 512 \times 3$ colors) is huge. Stable Diffusion uses a **VAE (Variational Autoencoder)** to compress the image into a tiny "Latent Space" ($64 \times 64 \times 4$). The diffusion process happens here, making it fast enough to run on consumer GPUs.

### 2. The Forward Process (Noise)
Imagine taking a clear photo and slowly adding static (noise) until it is pure grey static. Stable Diffusion learns this process.

### 3. The Reverse Process (Denoising)
The core magic is the **U-Net**. It looks at pure static + your text prompt ("A cat") and predicts *what noise to subtract* to uncover the cat. It does this over 20-50 steps (Scheduler).

### 4. Text Encoder (CLIP)
It uses OpenAI's CLIP model to convert your text prompt into vectors that guide the U-Net.

## How to use it (Python)

Library: `diffusers` (Hugging Face)

```python
import torch
from diffusers import StableDiffusionPipeline

# 1. Load Model (fp16 for VRAM efficiency)
pipe = StableDiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    torch_dtype=torch.float16
)
# Move to GPU
pipe = pipe.to("cuda")

# 2. Generate
prompt = "A futuristic city in cyberpunk style, high quality"
image = pipe(prompt).images[0]

# 3. Save
image.save("cyberpunk_city.png")
```

### Inpainting (Virtual Try-On)
Inpainting is a variant where you provide:
1.  **Original Image**: The photo of the person.
2.  **Mask**: A Black/White image where White = "Regenerate this area" (The shirt).
3.  **Prompt**: "A red floral shirt".

The model only denoises the pixels inside the mask area, blending them perfectly with the unmasked pixels.
