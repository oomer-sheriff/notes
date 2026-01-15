# IP-Adapter Guide (Image Prompt Adapter)

IP-Adapter is a powerful technique that allows you to use **images as prompts** for Stable Diffusion, alongside text.

## Core Concepts

### 1. The Problem
Standard Stable Diffusion uses CLIP (Text Encoder) to understand "A dog". But if you want "Exactly this specific dog in my photo", CLIP text isn't detailed enough.

### 2. The Solution
IP-Adapter extracts feature vectors from a reference **image** (using an Image Encoder like CLIP-ViT) and injects them into the U-Net's cross-attention layers.
*   **Decoupled**: It works alongside the text prompt.
*   **Result**: You can copy the style, face, or composition of a reference image perfectly.

## How to use it (Python)

Library: `diffusers`

```python
import torch
from diffusers import StableDiffusionPipeline, IPAdapterMixin
from diffusers.utils import load_image

# 1. Load Pipe
pipe = StableDiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5", torch_dtype=torch.float16
).to("cuda")

# 2. Load IP-Adapter
pipe.load_ip_adapter("h94/IP-Adapter", subfolder="models", weight_name="ip-adapter_sd15.bin")

# 3. Load Reference Image
ref_image = load_image("style_reference.jpg")

# 4. Generate
# The 'ip_adapter_image' argument injects the style
image = pipe(
    prompt="A futuristic warrior",
    ip_adapter_image=ref_image,
    negative_prompt="low quality"
).images[0]
```

## Why use it?
*   **Style Transfer**: "Make this image look like this painting."
*   **Consistent Characters**: Keep the same face across different generations.
*   **Garment Transfer**: Essential for VTON (Virtual Try-On) to transfer the texture of the cloth to the model.
