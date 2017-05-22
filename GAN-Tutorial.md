# GAN Tutorial 读后总结
GAN 生成对抗网络 = Generative Adversarial Networks  
[作者在NIPS上的演讲](https://youtu.be/AJVyzd0rqdc)  

在所有generative models中，GAN经常被认为能够提供更好的成品。它可以用于图片生成，视频合成，三维物体模型等。另外，它的时间复杂度不会因为输入大小的变化而剧烈变化（算法相对稳定），不需要用到马可夫链（运行时间较短），使用效率很高。  

## 玩家1：Generator 生成网络  
我们用一个可微函数G来代表生成网络，通常为DNN  
目的：  根据输入z生成一个样本，使得样本更加接近于数据集中的样本，通俗的来讲就是“以假乱真”。  

## 玩家2：Discriminator 对抗网络  
我们用一个可微函数D来代表对抗网络，通常为DNN
目的：分析玩家1提供的样本并区分样本是真的还是假的 ，最后输出一个代表概率的数字，数字越接近1表示输入越有可能来自原始training set，数字越接近0代表输入越有可能是假的。最开始，D(x) = 1/2
学习：traditional supervised learning techniques
###  第一种学习方式  
* 直接从训练样本中提取x  
* 作为D的输入  
* 目的：使D(x)尽可能接近1  
### 第二种学习方式
* 获取噪声z  
* 作为生成网络G的输入获得G(z)，G(z)是G生成的假信息
* 目的：D想让D(G(z))尽可能接近0，而G想让D(G(z))尽可能接近1  
## 训练过程  
重复：  
* 采取两小撮样本 （two minibatches）（不知道是不是这么翻译的哈哈哈）  
一小撮来源于数据的x样本和一小撮噪声z（来源于model's prior over latent variables我真的不知道是什么）  
* 以下两个步骤同时进行：更新theta^(D)的值来减小J^(D) || 更新theta^(G)的值来减小J^(G)
（经常使用以梯度为基础的最优化算法，例如Adam）  

## GAN就是这两个玩家之间的零和博弈(Zero Sum Game)。  
D想要最小化J^(D)(theta^(D), theta^(G))，但只能通过控制theta^(D)来达到目的；而G想要最小化J^(G)(theta^(D), theta^(G))，但只能通过控制theta^(G)来达到目的

现在很多GAN都是基于DCGAN(deep convolution GAN)的模式开发的。
## DCGAN
*  在大多数生成网络和对抗网络的层中运用batch normalization（使得数值在-1~1之间），但是对抗网络的第一层和生成网络的最后一层不normalize，这样模型才能够学习到正确的中位数以及数据分布的尺度  
* 大体来说，这个网络的结构来源于all-convolutional net
* 运用Adam而不是SGD