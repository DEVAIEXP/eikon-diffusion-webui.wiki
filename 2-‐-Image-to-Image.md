# Image-to-Image Guide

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