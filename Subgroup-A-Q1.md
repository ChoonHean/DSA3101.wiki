# How can we develop an AI model to generate realistic product images based on user customization choices? 

**Data and Analysis:**
VAEs generate diverse image outputs but lack the ability to make precise modifications, while GANs produce realistic and detailed images yet risk altering essential features and structure of the product image. Stable diffusion is effective at precise, prompt-driven modifications maintaining original product structure and details, Thus, stable diffusion is ideal for AI-driven, real-time product customization on e-commerce platforms. (58 words) 

**Key insight:** 
ControlNet offers precise control over customization, allows product editing through text prompting and logo incorporation. Moreover, the diffusion model doesn't fully regenerate images as it utilizes the feature map of the original product, resulting in high rendering speed.

On average, the model generates an image in 7-9 seconds. CLIP evaluation scores logo/design customisations at 32.4 versus 27.5 for colour, size, material and text. The model also scores an average LPIPS distance of 0.238 indicating minimal modification of the original product image. In summary, the model is fast, performs best at logo customisations and maintains the original product structure. (64 words) 


**Business Impact:**
Low rendering time ensures a smoother user experience and allows business to scale. Reaching out to the general public instead of just high-value individuals.