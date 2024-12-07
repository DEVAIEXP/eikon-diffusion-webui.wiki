This section dives deeper into some of Eikon Diffusion's core features that empower you to fine-tune your image generation process.

# Refiner

Eikon Diffusion harnesses the power of SDXL's specialized **Refiner** model to significantly enhance the quality of generated images. This model excels at adding fine details and sharpness to images during the final stages of the generation process.

**How it Works:**

The Refiner works seamlessly with the base model, automatically applying its magic during the image generation process.

**Using the Refiner:**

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

**Important Note:**

The Refiner works great on the base SDXL model, but on very fine-tuned models, it can sometimes have the opposite effect. For example, if you use a model that has incredibly realistic skin, applying the Refiner might smooth out the skin texture, making it look less natural.

**Benefits of Refinement:**

* **Enhanced Detail:** The Refiner adds a level of detail and sharpness that elevates the overall quality of your generated images.

* **Smoother Results:** Refinement helps to smooth out any remaining noise or artifacts, resulting in more polished and visually appealing images.

By leveraging the power of the Refiner, Eikon Diffusion empowers you to create stunningly realistic and high-quality images with ease.
