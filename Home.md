Welcome to the dl-image-enhance wiki!


# Introduction
_dl-image-enhance_project implements algorithms described in [1]. It should be used along with another project _cuda_convnet_plus_ to reproduce the experimental results reported in [1].

# Setup
* Adapt **${DL_IMAGE_ENHANCE_ROOT/setup.sh.example** and rename it to **setup.sh**. Run the script **". setup.sh"** to set up the environment.

# Demo: Local Xpro 
We prepare a set of scripts to reproduce the results of **local xpro** effect in the paper [1]. Please sequentially execute the following scripts.

* ${DL_IMAGE_ENHANCE_ROOT}/data/uniform_set_100_xpro/**get_uniform_set_100**.sh. 

Obtain the original images and ground truth of enhanced images as well as their segmentations from Graphcut [2].

* ${DL_IMAGE_ENHANCE_ROOT}/data/uniform_set_100_xpro/context/**get_context_data**.sh. 

Obtain semantic maps as well as pre-computed integral images.

* ${DL_IMAGE_ENHANCE_ROOT}/data/py/**script_prepare_train_batches_uniform_set_100_xpro**.sh. 

Prepare training data batches for neural network training.

* ${CUDA_CONVNET_PLUS_ROOT}/py/**script_train_uniform_set_100_xpro**.sh.

Train a neural network for regressing the color transform. The checkpoint files will be saved at **${DL_IMAGE_ENHANCE_ROOT}/data/uniform_set_100_xpro/convnet_checkpoints**.

* ${CUDA_CONVNET_PLUS_ROOT}/py/**script_summarize_uniform_set_100_xpro**.sh.

Summarize the training iterations. This step creates a summary folder in the same directory as the checkpoint folder.

* ${DL_IMAGE_ENHANCE_ROOT}/data/py/**script_enhance_images_uniform_set_100_xpro**.sh. 

Adapt the script to specify the right training checkpoint to use. 
After training, use the neural network to enhance testing images. The unit of enhancement is super-pixel.
The enhanced testing images will be saved in the sub-folder **superpixel** of training checkpoint folder.

# References
1. Automatic Photo Adjustment Using Deep Learning
2. FELZENSZWALB, P. F., AND HUTTENLOCHER, D. P. 2004. Efficient graph-based image segmentation. Int. J. Comput. Vision 59, 2 (Sept.), 167–181