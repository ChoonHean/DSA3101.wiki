# How can we develop an AI model to generate realistic product images based on user customization choices? 

**Data and Analysis:**
We use quantitative evaluation methods like CLIP, LPIPS and rendering speed for model selection. Most importantly, the model must have conditional generation feature that allows an instructed variants of an image to be generated (Precise customization). 

**Key insight:** 
ControlNet, which is an extension of diffusion model offers precise control over customization, allows product editing through text prompting and logo incorporation. Moreover, the diffusion model doesn't fully regenerate images as it utilizes the feature map of the original product, resulting in high rendering speed.

On average, the model generates an image in 7-9 seconds. CLIP evaluation scores logo/design customisations at 32.4 versus 27.5 for colour, size, material and text. The model also scores an average LPIPS distance of 0.238 indicating minimal modification of the original product image. In summary, the model is fast, performs best at logo customisations and maintains the original product structure. 


**Business Impact:**
Low rendering time ensures a smoother user experience and allows business to scale. Reaching out to the general public instead of just high-value individuals.