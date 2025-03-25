# AI Image Synthesis Techniques

## 1. GANs (Generative Adversarial Networks)
<u>Architecture of GANs</u>
* Inspired by the two-person zero-sum game in game theory.
* Consists of two different neural networks: a Generator and a Discriminator. 

![Image](https://github.com/user-attachments/assets/cda3fb26-2251-4cf5-b9f7-caf2de20dfc1)

Image Source: https://ieeexplore-ieee-org.libproxy1.nus.edu.sg/document/9514052

Generator, G
* Goal: Captures the potential distribution of real data samples and generate new data samples (fake data).
* Input: Random noise.
* Output: Fake data.

Discriminator, D
* Goal: To distinguish whether the input data is real or fake (is a classifier).
* Input: From generator and real data.
* Output: Probability that the input is real data.

Training Process (Adversarial Learning) 
* The Generator and Discriminator are trained simultaneously but in competition.
* The Discriminator is trained on real images from a dataset and fake images from the Generator.
* The Generator is trained to improve at fooling the Discriminator.
* Over time, the Generator learns to produce highly realistic images.

Optimization
* Min-max loss function 
<img width="294" alt="image" src="https://github.com/user-attachments/assets/2dc0ed84-afbe-438f-a3f4-fb018513e4c9" />

* A discriminator D: wants to maximize the classification between the distribution from real data and the one from fake data.
  * Hope D(x) increases = discriminator can identify real data more accurately.
  * At the same time, hope D(G(z)) decreases = identify the fake data more accurately.
  * Therefore, we minimize G.
* A generator G: To maximize the loss function for generator.
  * hope D(G(z)) increases = fake data looks like real data afther the optimizations.
  <img width="163" alt="image" src="https://github.com/user-attachments/assets/3f08ad12-cb20-4246-9c10-ae2830220578" />


| Advantages       |Disadvantages       | 
| ------------- |:-------------:| 
| Synthesize realistic images      | Difficulty in evaluation performance| 
| Can be trained on a variety of data types      | Training instability     |  
| Unsupervised learning | Limited control over the features      |   

References:

http://ieeexplore-ieee-org.libproxy1.nus.edu.sg/document/9514052 

https://www.researchgate.net/publication/381416905_Image_Processing_and_Optimization_Using_Deep_Learning-Based_Generative_Adversarial_Networks_GANs 


