Welcome to the dl-image-enhance wiki!


# Introduction


# Demo: Local Xpro 
We prepare a set of scripts to reproduce the results of **local xpro** effect in the paper [1]. Please sequentially execute the following scripts.

* ${DL_IMAGE_ENHANCE_ROOT}/data/uniform_set_100_xpro/**get_uniform_set_100**.sh. 

Obtain the original images and ground truth of enhanced images as well as their segmentations from Graphcut [2].

* ${DL_IMAGE_ENHANCE_ROOT}/data/uniform_set_100_xpro/context/**get_context_data**.sh. 

Obtain semantic maps as well as pre-computed integral images.

* ${DL_IMAGE_ENHANCE_ROOT}/data/py/**script_prepare_train_batches_uniform_set_100_xpro**.sh. 

Prepare training data batches for neural network training.

* ${DL_IMAGE_ENHANCE_ROOT}/data/py/**script_enhance_images_uniform_set_100_xpro**.sh. 

After training, use the neural network to enhance testing images. The unit of enhancement is super-pixel.


# References
1. Automatic Photo Adjustment Using Deep Learning
2. FELZENSZWALB, P. F., AND HUTTENLOCHER, D. P. 2004. Efficient graph-based image segmentation. Int. J. Comput. Vision 59, 2 (Sept.), 167–181