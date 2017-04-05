GAN： Generative Adversarial Nets 生成式对抗网络
***

主要目的由判断器D辅助生成器G产生出与真实分布数据分布一致的伪数据。
***

GAN与VAE对比:VAE模型好坏主要依赖于其假设的分布q的好坏。GAN不存在这个问题，其可以看做非参数的产生式建模方法。
GAN与pixel RNN/CNN:pixel RNN中是将图像生成问题转化为像素序列的预测和生成问题，逐个像素点进行操作。GAN是对整个图像进行操作。
GAN缺点：训练过程中稳定性和收敛性。
***

f-GAN（Sebastian Nowozin, Botond Cseke, Ryota Tomioka. f-GAN: Training Generative Neural Samplers using Variational Divergence Minimization. NIPS (2016)）与EBGAN（Junbo Zhao, Michael Mathieu, Yann LeCun，Energy-based Generative Adversarial Network，ICLR-2017，open review.），一个从距离度量的角度出发，一个从能量模型的角度出发，分别对GAN进行阐释和改进。