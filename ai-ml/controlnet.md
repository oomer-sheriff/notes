# ControlNet Guide

ControlNet is a neural network structure to add extra conditions to diffusion models. It solves the problem: "I like the prompt, but I want the image to look *exactly* like this shape."

## Core Concepts

### 1. The Problem with Prompts
If you prompt "A man standing," Stable Diffusion creates a random man in a random pose.

### 2. The Solution
ControlNet makes a copy of the Stable Diffusion weights.
*   **Locked Copy**: Keeps the original ability to generate high-quality images.
*   **Trainable Copy**: Learns the specific condition (edges, depth, pose).
*   **Zero Convolution**: Connects the two copies so the new condition seamlessly guides the generation.

## Common Preprocessors

| Type | What it detects | Use Case |
| :--- | :--- | :--- |
| **Canny** | Hard Edges (Lines). | Keeping the exact outline of a logo or product. |
| **Depth** | Distance from camera. | keeping the 3D composition of a room. |
| **OpenPose** | Skeleton (Head, Shoulders, Knees). | Controlling human poses perfectly. |
| **DensePose** | 3D Mesh of body surface. | Virtual Try-On (Mapping texture to curves). |

## How to use it (Python)

Library: `diffusers`

```python
import torch
from diffusers import StableDiffusionControlNetPipeline, ControlNetModel
from diffusers.utils import load_image

# 1. Load ControlNet (e.g., Canny)
controlnet = ControlNetModel.from_pretrained(
    "lllyasviel/sd-controlnet-canny", torch_dtype=torch.float16
)

# 2. Load Main Pipeline with ControlNet attached
pipe = StableDiffusionControlNetPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5", controlnet=controlnet, torch_dtype=torch.float16
).to("cuda")

# 3. Input Image (Condition)
canny_image = load_image("outline_drawing.png")

# 4. Generate
image = pipe(
    "A realistic photo of a apple",
    image=canny_image,
    controlnet_conditioning_scale=1.0
).images[0]
```
