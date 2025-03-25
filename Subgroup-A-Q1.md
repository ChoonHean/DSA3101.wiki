# How can we develop an AI model to generate realistic product images based on user customization choices? 

**Data and Analysis:**
VAEs generate diverse image outputs but lack the ability to make precise modifications, while GANs produce realistic and detailed images yet risk altering essential features and structure of the product image. Stable diffusion is effective at precise, prompt-driven modifications maintaining original product structure and details, Thus, stable diffusion is ideal for AI-driven, real-time product customization on e-commerce platforms. (58 words) 

**Key insight:**
(outline the prototype model and evaluate the quality) 

outline of prototype mode - 
ControlNet offers precise control over customization. Provide features like editing the product through text prompting and logo incorporation.


to text-to-image and image-to-image inpainting ability
On average, the model generates an image in 7-9 seconds. CLIP evaluation scores logo/design customisations at 32.4 versus 27.5 for colour, size, material and text. The model also scores an average LPIPS distance of 0.238 indicating minimal modification of the original product image. In summary, the model is fast, performs best at logo customisations and maintains the original product structure. (64 words) 


**Business Impact:**
It offer flexible customization option, granting customization options while 

**Business Impact:**
(a one liner of how its relevant to the e-commerce business) 


# Model Choice
""" Talk about why we choose the diffusion model as the targeted base model for produce customization for the product"""

Mainly revolves around the following point:
1. Diffusion model are capable of taking in input and the condition to which we could imposed on the original product, making customization feasible
2. GANs and VAEs are good at generating variants of the picture but not necessarily 
3. Diffusion model don't fully regenerate the product (by using depth map, line-art, canny image etc) allowing for efficient generation of the model.

# Prototype Model
Two prototype model has been implemented:
1. ControlNet
2. Diffusion Model 

## ControlNet
![image](https://github.com/user-attachments/assets/e946dedc-ff56-436b-96d0-4a8fbc8edd80)
*<p style="text-align:centre;">Figure 4 Basic ControlNet Unit</p>*
ControlNet is a derivative of the diffusion model. It enhances the diffusion model feature by allowing extra conditions to be imposed while generating images. Figure 4 shows the additional architecture ControlNet added on to the original diffusion model. It has the following features:
* The neural network block is referred to as the full diffusion model. The model weights will remain constant (locked) to preserve the original model function throughout the inference process.
* The neural network block is then replicated and added to the base model as a trainable copy. It's the change of weights in this block that allows the ControlNet to shape the diffusion model.
* Zero Convolution here refers to the 1*1 convolution with both weight and bias initialized as 0, which is an element-wise transformation to the matrix.
* The zero convolution will be tuned as the model denoising process progress to adjust the effect of trainable weights

![image](https://github.com/user-attachments/assets/f9a487d1-9316-4509-8e21-871d887d15f1)
*<p style="text-align:centre;">Figure 5 Full ControlNet Architecture</p>*



References: 
1. https://huggingface.co/docs/diffusers/en/using-diffusers/controlnet
2. https://github.com/lllyasviel/ControlNet
3. 

# Evaluation Metrics for the quality and realism of the generated image
Perceptual Quality Metrics (e.g., LPIPS, FID, SSIM) to compare generated images with real ones.
Human Evaluation: User feedback on realism and appeal.
Rendering Speed: Measure inference time (important for UX).


