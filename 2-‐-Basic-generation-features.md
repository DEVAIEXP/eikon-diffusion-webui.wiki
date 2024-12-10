This section dives deeper into some of Eikon Diffusion's core features that empower you to fine-tune your image generation process.

# Refiner

Eikon Diffusion harnesses the power of SDXL's specialized **Refiner** model to significantly enhance the quality of generated images. This model excels at adding fine details and sharpness to images during the final stages of the generation process.

**How it Works**

The Refiner works seamlessly with the base model, automatically applying its magic during the image generation process.

**Using the Refiner**

In the Eikon Diffusion interface, simply select your desired model and adjust the **Refiner denoising steps start** parameter. This value determines when the Refiner kicks in during the image generation process. A higher value means the Refiner starts working later, focusing on the finer details. Experiment with different values to find the sweet spot for your desired level of detail and sharpness.

**A Pratical Example**

Adjust the following values in the Eikon Diffusion interface:

* **Prompt**: "_3/4 shot, candid photograph of a beautiful 30 year old redhead woman with messy dark hair, peacefully sleeping in her bed, night, dark, light from window, dark shadows, masterpiece, uhd, moody_"
* **Negative prompt**: "_lowres, low quality, worst quality, text, watermark, anime, photorealistic, 35mm film, deformed, glitch, low contrast, noisy_"
* **Prompt method**: "_Normal_"
* **Select refiner**: "_(No refiner)_"
* **Sampler**: "_DPM++ 2M SDE Karras_"
* **Seed**: _877866769_
* **Randomize seed**: Keep it unchecked

Click the **Generate** button.

![image](https://github.com/user-attachments/assets/d39ac77a-931c-480b-a288-749e1979a72a)

Now, repeat the process, but changing these parameters:
* **Select refiner**: Select the "stable-diffusion-xl-refiner-1.0" model.
* **Refiner denoising steps start**: You can start with 0.9, then 0.8 and so on until you reach the desired result. 

Click in **Generate** Button.

![image](https://github.com/user-attachments/assets/e73f79c5-c65b-4e04-8ef9-8faebb7e77cc)

Notice the differences in detail and sharpness between the two generated images.

|**(No refiner)**|**Denoising steps start = 0.9**|**Denoising steps start = 0.8**|
| :-----------: | :-----------: | :-----------: |
|<img src="https://github.com/user-attachments/assets/a04a3d6c-eb32-4344-88b7-95977cf76a88" width=512/>|<img src="https://github.com/user-attachments/assets/d662b5dc-42c7-48ce-99d1-60d50c469113" width=512/>|<img src="https://github.com/user-attachments/assets/831ba863-485a-49f9-92f9-fb248b5bb3ac" width=512/>|

**Important Note**

The Refiner works great on the base SDXL model, but on very fine-tuned models, it can sometimes have the opposite effect. For example, if you use a model that has incredibly realistic skin, applying the Refiner might smooth out the skin texture, making it look less natural.

**Benefits of Refinement**

* **Enhanced Detail:** The Refiner adds a level of detail and sharpness that elevates the overall quality of your generated images.

* **Smoother Results:** Refinement helps to smooth out any remaining noise or artifacts, resulting in more polished and visually appealing images.

By leveraging the power of the Refiner, Eikon Diffusion empowers you to create stunningly realistic and high-quality images with ease.

# VAE

The VAE (Variational Autoencoder) plays a vital role in Stable Diffusion's image generation process.

Think of the VAE as a translator between the world of images and a latent space, which is a compressed mathematical representation of images.

**Here's how it works**

* **Encoding**: The VAE analyzes an image and converts it into a vector of numbers in the latent space. This vector acts like a "signature" of the image, capturing its essential characteristics.
* **Generation**: During image generation, the diffusion model (like SDXL) starts with a random vector in the latent space and iteratively refines it until it resembles the "signature" of a real image.
* **Decoding**: Finally, the VAE decodes the vector in the latent space, transforming it back into a visible image.

**Impact of the VAE on Image Quality**

* **Realism**: A well-trained VAE helps generate more realistic and coherent images by efficiently learning to represent the essential features of images.
* **Variety**: The VAE influences the variety of images that can be generated. A well-trained VAE allows for exploring a wider range of possibilities.
* **Control**: The VAE can be used to control specific aspects of image generation, such as style, pose, or composition.

In _Eikon Diffusion_, you have the flexibility to change the **VAE** model used for image generation:

In **Select VAE** field: Use this field to choose your preferred VAE:
* **(Default)**: The default VAE model is loaded with the base model.
* **sdxl-vae-fp16-fix**: This model is a correction of the default version for imaging models loaded with Float16 precision. It avoids precision issues that can result in black images.
* **taesdxl**: This is a tiny distilled version of Stable Diffusion's VAE that can decode latents incredibly quickly, almost instantaneously.

**Comparing VAEs**

Let's see how different VAEs can influence the final image.

* **Recall:** Remember the image you generated previously using the Refiner.
* **Switch VAEs:** Keep the Refiner settings the same, but now select the "_taesdxl_" model in the **Select VAE** field.
* **Generate**: Click in Generate button to generate a new image using the **taesdxl** VAE.

![image](https://github.com/user-attachments/assets/66b7bd7a-8d1f-41ae-99eb-12d5d17c5474)

Compare: Observe the differences between the image generated with "sdxl-vae-fp16-fix" and the one generated with "taesdxl". How does the style and quality differ?
|**sdxl-vae-fp16-fix**|**taesdxl**|
| :-----------: | :-----------: |
|<img src="https://github.com/user-attachments/assets/831ba863-485a-49f9-92f9-fb248b5bb3ac" width=512/>|<img src="https://github.com/user-attachments/assets/3540e85a-799b-474b-94d4-f9a337abfb05" width=512/>|

You can expand Eikon Diffusion's capabilities by adding your own trained VAE models. Place your custom VAE models in the designated directory. By default, this is the "models/VAE" folder, but you can change this location in the "Settings" tab.

# LoRA

## Unleash the Power of Customization with LoRA (Low-Rank Adaptation) in Eikon Diffusion!

Imagine being able to specialize your AI, making it excel at generating specific types of images, like stunning landscapes, intricate portraits, or even unique art styles. That's the magic of LoRA!

**Understanding LoRA: A Simplified Explanation**

Think of a large language model like a vast library filled with knowledge. While it's incredibly powerful, it might not be specialized in a particular area. LoRA is like adding a dedicated wing to this library, focusing on a specific topic. Instead of retraining the entire library (which would be incredibly time-consuming and resource-intensive), LoRA adds a smaller, focused collection of books (new weights) that enhance the library's expertise in that specific area.

**Benefits of LoRA**

* **Efficiency:** LoRA significantly reduces training time and computational resources compared to full model fine-tuning.
* **Accessibility:** Smaller file sizes make LoRA models easier to store, share, and use, even on consumer-grade GPUs.
* **Customization:** Tailor Eikon Diffusion to your specific needs and creative vision.

**How LoRA Works in Eikon Diffusion**

_Eikon Diffusion_ leverages pre-trained LoRA models to allow you to specialize the model for specific tasks or aesthetics. This means you can:

* **Use specialized image generators:** Load a LoRA model trained to excel at generating a particular type of image, like anime characters, photorealistic landscapes, or abstract art.
* **Enhance existing styles:** Load a LoRA model that fine-tunes a pre-trained model to better match your artistic preferences.
* **Explore unique aesthetics:** Load LoRA models trained on custom datasets to discover new creative possibilities.

**Getting Started with LoRA in Eikon Diffusion**

In the upcoming sections, we'll delve into the practical aspects of using LoRA in Eikon Diffusion. 