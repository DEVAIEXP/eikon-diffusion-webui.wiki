# Introduction

You've learned how to create images from text prompts. But what if you want to create a new image inspired by an existing one? Eikon Diffusion's Image-to-Image feature lets you do just that!

**How it Works**

Image-to-Image is like text-to-image, but with an extra ingredient: **your starting image**.

* **Encoding:** Your image is converted into a special code called "_latent space_".
* **Adding Noise:** Random noise is added to the latent code.
* **Diffusion Magic:** The model uses your text prompt and the noisy code to predict and remove the noise.
* **Decoding:** The cleaned-up latent code is transformed back into a brand new image!

**Key Parameters**

Just like with text-to-image, you can fine-tune the Image-to-Image process with these parameters:

* **Strength:** This controls how much the generated image resembles your starting image.
* **High Strength (closer to 1.0):** The model gets more creative, producing an image that's quite different from the original.
* **Low Strength (closer to 0.0):** The generated image stays closer to the original.
* **Guidance Scale:** This determines how closely the generated image follows your text prompt.
* **High Guidance Scale:** The image adheres strictly to the prompt.
* **Low Guidance Scale:** The image has more freedom to deviate from the prompt.
* **Negative Prompt:** This tells the model what not to include in the image. Use it to improve quality (e.g., "blurry," "poor details") or modify the image by excluding specific elements.

**Combining Parameters**

Experiment with different combinations of strength, orientation scale, and negative prompts to achieve your desired results. For example:

* **High Strength + High Guidance Scale:** Unleash maximum creativity!
* **Low Strength + Low Guidance Scale:** Create subtle variations of your starting image.

# Image-to-Image generation

Let's take a closer look at how this works:

**1 - An astronaut**

Let's start with a cool sample image. You'll find it in the _assets_ folder.

* **Find the "Use image as input" option:** Head over to the **Process** tab and look for this checkbox. Make sure it's selected.

![image](https://github.com/user-attachments/assets/98bd64f9-3dc3-4dc7-be1e-d5d20d6b2b9f)

* On the left click on the **Drop File Here** option and select the image in the folder: _assets/astronaut.png_

![image](https://github.com/user-attachments/assets/69a8eb3b-5bf1-41b5-88d5-1716d06da69a)

* **Denoising strength ratio:** Keep default value _0.7_
* **Prompt:** In the "Prompt" field, type the following: "_Astronaut in a jungle, cold color palette, muted colors, detailed, 8k_"
* **Prompt Method:** For now, leave it set to "_Normal_".

![image](https://github.com/user-attachments/assets/8087eeea-bad5-4526-b761-442f401958db)

You can put the value "_1077105641_" in the Seed field and uncheck the "Random seed" option to get the same result or leave it checked for random seed.

![image](https://github.com/user-attachments/assets/858409c9-defb-4287-815e-bdd2335164dc)

Click in "**Generate**" button to generate the image!

![image](https://github.com/user-attachments/assets/c51501a0-7575-4ae0-8656-a25151101e43)

The "**Denoising Strength Ratio**" slider lets you fine-tune the balance between your starting image and the AI's creativity.

* **Lower the value (decrease by 0.05):** Your generated image will stay closer to the original astronaut photo.
* **Raise the value (increase by 0.05):** Unleash the AI's imagination! The image will become more unique and diverge further from the original.

|**Original**|**Strength ratio=0.65**|**Strength ratio=0.7**|**Strength ratio=0.75**|**Strength ratio=0.8**|
| :-----------: | :-----------: | :-----------: |:-----------: | :-----------: |
|<img src="https://github.com/user-attachments/assets/f663cc6b-a983-4100-a56d-5d393a8f6c2d" width=512/>|<img src="https://github.com/user-attachments/assets/4d8472db-5156-42fa-b40a-33abae8bc0c1" width=512/>|<img src="https://github.com/user-attachments/assets/a36bd3a3-1bc2-4d46-934a-d13e28a2e8d8" width=512/>|<img src="https://github.com/user-attachments/assets/7bf6e921-f38d-4f8f-aa76-a6acb66d8d37" width=512/>|<img src="https://github.com/user-attachments/assets/46d3478d-1b53-4c03-abaa-1e0ae2f859f5" width=512/>|

# Batch Generation

You can also generate images in batches, just select the number of images you want as input. You must type a prompt for each image in the same order they are displayed in the interface, from left to right and always starting at the next row in the grid.

Let's see an example:

Do the same steps as you did previously, however, just select one more image from the same directory.

* Select "_assets/astronaut.png_" and "_assets/astronaut horse.png_" image.
* **Denoising strength ratio:** Keep default value _0.7_
* Provide **Prompts**, type one prompt per line: 
>   <p><i>an astronaut riding a horse in mars, detailed, 8k</i></p>
>   <p><i>Astronaut in a jungle, cold color palette, muted colors, detailed, 8k</i></p>
* **Prompt Method:** For now, leave it set to "_Normal_".

![image](https://github.com/user-attachments/assets/4a143ade-a10f-4ce8-a528-27f60cb8067b)

Generate: Click "**Generate**" and Eikon Diffusion will create all images based on your prompts!

|**Original**|**Original**|**Astronaut on Mars**|**Astronaut in the Jungle**|
| :-----------: | :-----------: | :-----------: | :-----------: |
|<img src="https://github.com/user-attachments/assets/9f20ee59-1ef6-4971-aac4-89cd6282eb78" width=512/>|<img src="https://github.com/user-attachments/assets/f663cc6b-a983-4100-a56d-5d393a8f6c2d" width=512/>|<img src="https://github.com/user-attachments/assets/e75daa10-4114-44a9-bb70-1e4cc153700b" width=512/>|<img src="https://github.com/user-attachments/assets/0bf3f5e7-8d51-47cf-9788-252469beca03" width=512/>|