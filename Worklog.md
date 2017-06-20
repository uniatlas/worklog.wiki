# 工作总结+每日心得  
## 2017/5/22  
* 见uniatlas/worklog下Wiki/GAN Tutorial  
心得：其实没看明白，蒙圈儿了
## 2017/5/23
* 学习pytorch
* 阅读《神经网络与深度学习讲义》  
心得：更加不明白，更加蒙圈儿了
## 2017/5/24
* 学习[Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/chap1.html)-Chapter 1  
心得：学得特懂！一学就会！特明白！强烈推荐这个网站上的内容！
* 尝试跑了pytorch/examples目录下的regression  
## 2017/5/25
* 学习[Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/chap1.html)-Chapter 2,3  
心得：基本掌握了neural networks的运作原理
* 跑了mnist 感觉非常神奇
## 2017/5/26
* 学习[Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/chap1.html)-Chapter 4,5,6  
心得：实践shallow neural networks，熟悉了代码，了解了deep neural networks的运作原理  
Michael A. Nielsen, "Neural Networks and Deep Learning", Deternimation Press, 2015
## 2017/6/5  
## 2017/6/6  
## 2017/6/7  
## 2017/6/8  
* 学习[Artistic Style Transfer](https://github.com/abhiskk/fast-neural-style)  
摘录：研究发现通过学习，可以将图片的内容(content feature)和样式(style feature)分开（有点像html和css各司其职）  
>Content Reconstruction: We can visualize the information at different processing stages in the CNN by reconstructing the input image from only knowing the network’s responses in a particular layer.
Reconstructions from lower layers in almost perfect. In higher layers of the network, detailed pixel information is lost while the high-level content of the image is preserved.  
  
>Style Reconstruction: The style representation computes correlations between the different features in different layers of the CNN. This creates images that match the style of a given image on an increasing scale while discarding information of the global arrangement of the scene. Reconstructions from the style features produce texturized versions of the input image that capture its general appearance in terms of color and localized structures.   
  

>Style and Content can be separated!  
  

       network中每一层都可以对应出一张样式图片，越高层的样式越复杂越接近原图。文章中的解释是越高层对应越大的感受域从而能够理解更复杂的东西。  
>The local image structures captured by the style representation increase in size and complexity when including style features from higher layers of the network. This can be explained by the increasing receptive field sizes and feature complexity along the network’s processing hierarchy.  
  
>Previous works: a branch of computer vision-non-photorealistic rendering / Conceptually most related are methods using texture transfer to achieve artistic style transfer
However, these previous approaches mainly rely on non-parametric techniques to directly manipulate the pixel representation of an image. In contrast, by using Deep Neural Networks trained on object recognition, we carry out manipulations in feature spaces that explicitly represent the high level content of an image  
  
在训练network的时候，loss function中内容和样式(feature and content)是两个分开的项，各自有一个系数，虽然同时到达最小值的概率非常小但是不影响取到整个loss function的最小值。
* 理解了源代码，其中用到了VGG-16这种network，见代码批注  
## 2017/6/8    
* 见 worklog/wiki/DCGAN idea and code review  
## 2017/6/20  
* SampleRNN实验