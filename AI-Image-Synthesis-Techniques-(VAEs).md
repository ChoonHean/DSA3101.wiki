# VAEs Architecture

![image](https://github.com/user-attachments/assets/fb0779c9-d89d-4d2c-b26b-f91c785c8663)
*<p style="text-align:centre;">Figure 1 Model Architecture of VAEs</p>*

Image Source: https://miro.medium.com/v2/resize:fit:828/format:webp/0*g9DdElJzN1iCwUOt

As an extension of the autoencoders, VAEs are capable of generating **variants of the original images** instead of just reconstructing the images. 

**Model Architecture**
* It does so through mapping the distribution of the input (x) instead of representing it using a single fixed latent vector
* Latent vectors (z) which are fed to the decoder are sampled from the distribution, indicating the source of variation (In autoencoder, the same data will generate the same latent vector using the same model)
* Usage of distribution allows the features of the data to be learnt while allowing variations. The learning of distribution is manifested in the parameters φ
* In the decoder stage, it tries to reconstruct the encoder distribution (of parameters φ) in the decoder distribution (of parameters θ) using the latent vector z. 
* The output x' is sampled from the decoder distribution 

**Model Loss Function** 

![image](https://github.com/user-attachments/assets/4e29823b-ae9a-4704-8c23-85692b2839d3)
*<p style="text-align:centre;">Figure 2 VAE Loss function</p>*

* The first term (_Reconstruction Loss_) is the negative log-likelihood for the decoder. It sums up the expected probabilities of obtaining the input vector given the latent vector z
* The second terms (_Regularization Term_) is Kullback-Leibler (KL) Divergence. This term would encourage the model to generate the latent vector z that follows the prior distribution p(z). In this case p(z) ~ N(0,1). The regularization term helps to ensure the model do not simply replicate the original picture while ensuring the model correctly classifies the data according to its label in the latent space(Original picture).  

References:
1. https://medium.com/@judyyes10/generate-images-using-variational-autoencoder-vae-4d429d9bdb5
2. https://mbernste.github.io/posts/vae/

# Stable Diffusion Model 