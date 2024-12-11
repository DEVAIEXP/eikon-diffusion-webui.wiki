# Introduction

Here we come to the most exciting part of Eikon Diffusion: Transformation Workflows. This is where you take the reins and have complete control over what's being generated.

Eikon Diffusion comes equipped with pre-built workflows designed to achieve specific results. These workflows leverage powerful image generation techniques using IP-Adapter and ControlNet models to deliver stunning outcomes.

But first, let's shed some light on what IP-Adapter and ControlNet are and how they work their magic.

## IP-Adapter: Guiding Your Image Generation with Images

IP-Adapter (Image Prompt Adapter) is like a special tool that lets you use images to guide the image generation process in Eikon Diffusion. Imagine it as a bridge between your visual ideas and the AI's creative power.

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