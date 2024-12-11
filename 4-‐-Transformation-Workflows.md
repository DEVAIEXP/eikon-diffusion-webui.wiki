# Introduction

Here we come to the most exciting part of Eikon Diffusion: Transformation Workflows. This is where you take the reins and have complete control over what's being generated.

Eikon Diffusion comes equipped with pre-built workflows designed to achieve specific results. These workflows leverage powerful image generation techniques using IP-Adapter and ControlNet models to deliver stunning outcomes.

But first, let's shed some light on what IP-Adapter and ControlNet are and how they work their magic.

## IP-Adapter: Guiding Your Image Generation with Images

**IP-Adapter** (Image Prompt Adapter) is like a special tool that lets you use images to guide the image generation process in Eikon Diffusion. Imagine it as a bridge between your visual ideas and the AI's creative power.

**Here's how it works**

* **Image Prompts:** Instead of relying solely on text descriptions, you can now provide an image alongside your text prompt. This helps the AI understand your vision more accurately, leading to more precise and impressive results.
* **Decoupled Attention:** IP-Adapter uses a clever technique called "_decoupled cross-attention_". This means it has a dedicated pathway for processing image information, allowing the AI to focus on the visual details of your image prompt.
* **Versatility:** IP-Adapter can be used in various image generation tasks, including:
  * **Text-to-Image:** Creating images from text descriptions enhanced by image prompts.
  * **Image-to-Image:** Transforming one image into another based on your image prompt.
  * **Inpainting:** Filling in missing parts of an image guided by your image prompt.

**Fine-Tuning Your Results with IP-Adapter Parameters**

IP-Adapter offers some handy parameters to give you more control:

* **Scale:** This controls the balance between text and image influence. A value of 1.0 means the AI focuses solely on the image prompt. Lower values (like 0.5) encourage more creative variations while still considering the image prompt.
* **Image Embeddings:** For efficiency, we can pre-compute image embeddings and feed them directly to IP-Adapter,  especially useful when working with multiple images. Eikon Diffusion do it automaticaly for you.
* **IP-Adapter Masking:** This lets you specify which parts of the output image should be influenced by a particular IP-Adapter. Great for combining multiple image prompts!

**Unlocking Creative Possibilities**

IP-Adapter opens up exciting possibilities:
* **Face Modeling:** Create realistic and stylized faces with precise control.
* **Multi IP-Adapter:** Combine multiple image prompts for complex compositions.
* **Structural Control:** Pair IP-Adapter with ControlNet (explained next!) for even finer control over shapes, poses, and other image elements.
* **Style & Layout Control:** Imagine extracting the artistic style of a painting or the layout of a photograph and applying it to a completely different subject. This is possible and will be further detailed in the following topics.

## ControlNet: Taking the Reins with Image Guidance

**ControlNet** is a feature that gives you even more precise control over your image generation in Eikon Diffusion. Think of it as adding an extra layer of instructions to guide the AI.

**How It Works**

ControlNet works by using an additional input image to influence the generation process. This "_control image_" can be various things:

* **Edges:** A simple outline of shapes.
* **Sketches:** Your own rough drawings.
* **Poses:** Information about the position of people or objects.
* **Depth Maps:** Data showing how far away objects are from the viewer.

And many more!

**Fine-Tuning Made Easy**

ControlNet is designed to be efficient. It leverages the knowledge of a pre-trained diffusion model (the core AI) while adding a specialized component trained on your control image. This means you don't have to train the entire model from scratch, saving time and resources.

**Unlocking Creative Potential**

ControlNet opens up a world of possibilities:

* **Text-to-Image:** Generate images from text descriptions with even more accuracy and control.
* **Image-to-Image:** Transform one image into another while preserving specific features.
* **Inpainting:** Fill in missing parts of an image while adhering to the surrounding context.

This guide will walk you through using ControlNet for these tasks and more! When we are applying the workflows in Eikon diffusion you will see how the main types of "_control image_" most used work.