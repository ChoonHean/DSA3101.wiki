# VAEs Architecture

![image](https://github.com/user-attachments/assets/fb0779c9-d89d-4d2c-b26b-f91c785c8663)

Image Source: https://miro.medium.com/v2/resize:fit:828/format:webp/0*g9DdElJzN1iCwUOt

As an extension of the autoencoders, VAEs are capable of generating **variants of the original images** instead of just reconstructing the images. 

* It does so through mapping the distribution of the input instead of representing it using a single fixed latent vector
* Latent vector which are feed to the decoder are sampled from the distribution, indicating the source of variation (In autoencoder, the same data will generated the same latent vector using the same model)
* Usage of distribution allows the features of the data to be learnt while allowing variations
