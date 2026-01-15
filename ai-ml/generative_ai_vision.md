# Generative AI & Computer Vision

Notes on the vision technologies mentioned in your VTON (Virtual Try-On) project.

## 1. Stable Diffusion (Latent Diffusion Models)
*   **What**: A text-to-image model that generates images from noise.
*   **How**:
    1.  **VAE (Variational Autoencoder)**: Compresses an image into a smaller "Latent Space". (Pixel space is too big to calculate).
    2.  **U-Net (The Denoiser)**: Predicts "noise" in the latent image and subtracts it step-by-step.
    3.  **Text Encoder (CLIP)**: Converts your prompt ("A red shirt") into vectors to guide the U-Net.

## 2. Inpainting (Virtual Try-On Core)
*   **What**: Replacing a specific part of an image while keeping the rest unchanged.
*   **How**: You provide a **Mask** (black & white image). White area = Keep, Black area = Regenerate.
*   **Why**: To keep the user's face and background, but change the shirt.

## 3. ControlNet
*   **Problem**: Text prompts are vague. "Man standing" could be any pose.
*   **Solution**: ControlNet adds an extra layer to Stable Diffusion to strictly follow a structure.
*   **Types**:
    *   **OpenPose**: Follows the skeleton/stick-figure of a human.
    *   **Canny/Depth**: Follows the edges or depth map.
    *   **DensePose**: (Used in your resume). Maps pixels to a 3D surface of the human body. Crucial for wrapping clothes correctly around curves.

## 4. IP-Adapter (Image Prompt Adapter)
*   **Problem**: Text prompts ("A blue floral shirt") miss the fine details of a specific garment image.
*   **Solution**: IP-Adapter lets you use an **Image as a Prompt**.
*   **Why**: You pass the photo of the shirt -> IP-Adapter extracts style/texture -> Stable Diffusion paints it.

## 5. Vision Utilities
*   **U2Net**: A Salient Object Detection model. Used for background removal or generating clothing masks automatically.
*   **Detectron2 (DensePose)**: Facebook's library for object detection. Used to extract the body mesh coordinates.
