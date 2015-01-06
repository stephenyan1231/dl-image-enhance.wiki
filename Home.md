Welcome to the dl-image-enhance wiki!


# Introduction
dl-image-enhance project implements algorithms described in [1].
 
It should be used along with another project **[cuda_convnet_plus](https://github.com/stephenyan1984/cuda_convnet_plus)** to reproduce the experimental results reported in [1].

# Setup
* Adapt **${DL_IMAGE_ENHANCE_ROOT/setup.sh.example** and rename it to **setup.sh**. Run the script **". setup.sh"** to set up the environment.

# Demo: Foreground Pop-out 
We prepare scripts to reproduce the results of *Foreground Pop-out** effect in the paper [1]. Please sequentially execute the following scripts.

* ${DL_IMAGE_ENHANCE_ROOT}/py/**script_prepare_train_batches_uniform_set_foregroundpopout.sh**.sh. 

Prepare training data batches for neural network training.

* ${DL_IMAGE_ENHANCE_ROOT}/py/**script_enhance_images_uniform_set_foregroundpopout**.sh.

Use a pre-trained neural network to enhance testing images. The unit of enhancement is super-pixel.
The enhanced testing images will be saved in training checkpoint summary folder  **${DL_IMAGE_ENHANCE_ROOT}/data/uniform_set_foregroundpopout/convnet_checkpoints/ConvNet__2015-01-06_14.23.40zyan3-server2_summary/superpixel**

# Demo: Local Xpro 
Please sequentially execute the following scripts to reproduce results of **Local Xpro** effect.

* ${DL_IMAGE_ENHANCE_ROOT}/py/**script_prepare_train_batches_uniform_set_xpro.sh**.sh. 
* ${DL_IMAGE_ENHANCE_ROOT}/py/**script_enhance_images_uniform_set_xpro**.sh.
The enhanced testing images will be saved in training checkpoint summary folder  **${DL_IMAGE_ENHANCE_ROOT}/data/uniform_set_xpro/convnet_checkpoints/ConvNet__2015-01-06_14.45.07zyan3-server2_summary/superpixel**

# Demo: Watercolor 
Please sequentially execute the following scripts to reproduce results of **Watercolor** effect.

* ${DL_IMAGE_ENHANCE_ROOT}/py/**script_prepare_train_batches_uniform_set_watercolor.sh**.sh. 
* ${DL_IMAGE_ENHANCE_ROOT}/py/**script_enhance_images_uniform_set_watercolor**.sh.
The enhanced testing images will be saved in training checkpoint summary folder  **${DL_IMAGE_ENHANCE_ROOT}/data/uniform_set_watercolor/convnet_checkpoints/ConvNet__2015-01-06_14.45.52zyan3-server2_summary/superpixel**

# References
1.  Zhicheng Yan, Hao Zhang, Baoyuan Wang, Sylvain Paris, Yizhou Yu. Automatic Photo Adjustment Using Deep Learning. Referred to ACM Transactions on Graphics (TOG) by Siggraph Asia 2014, under review 

2. FELZENSZWALB, P. F., AND HUTTENLOCHER, D. P. Efficient graph-based image segmentation. Int. J. Comput. Vision 59, 2 (Sept.), 167–181, 2014