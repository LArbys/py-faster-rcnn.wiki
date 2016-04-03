### What is the directory hierarchy ?

* `caffe-faster-rcnn/` possibly tagged release with some custom modifications for py-faster-rcnn layer implementation

* `data/` directory where you store your "development kit", the folder holding annotations (class+bounding box annotations), training+validation images, and results of evaluation.  
  * `demo/` if you want to run the demo script (or write you own...) this is a convenient space to hold set of few images to verify that you network can detect
  * `cache/` is where framework like to store pickle (cPickel rather) file of RPN proposals and the like
  * `faster_rcnn_models/` is a convenient spot to symlink completed models to for evaluation
  * `scripts/` probably will never get touched by you. Few scripts to pull pre-trained VGG/ZF models from god knows where

* `experiments/` is one of the most important directories which holds YAML configs, logger output (very important), and scripts
  * `cfgs/` houses YAML configuration files. You will need these to modify the big python dictionary config that is passed around to the various methods. Don't forget that YAML ain't markup. Typically I will create a new YAML file for each train that I do thats why you will probably find many duplicates of the same config with different names.
  * `logs/` how is training going? Sort the `ls` by date and match to the job that is running. This framework writes its own custom log file (which can be altered) and is stored here. The logs are unique to the model being trained and has a time stamp for easy database interfacing.
   * `scripts/` contains traditional "run scripts" for calling `train_net.py` in the appropriate way. Not necessary but provides an easy way to interface with the logger (which is just `tee`)

* `lib/` is the core framework python libraries to call and manage `pycaffe`.
   * `build/` nothing
   * `datasets/` classes for interfacing between your development kit and and network training
   * `fast_rcnn/` default configuration script, `train.py` and `test.py` train and test your network. These two classes are called from `train_net.py` and `test_net.py`. There is a non-maximal-suppression module which helps remove overlapping bounding boxes of the same class. You can put custom test scripts here as i've done with `ub_test.py`
   * `nms` is non maximal suppression on the GPU or CPU implementation
   * `roi_data_layer/` functions used for training bounding box regression.
   * `rpn/` functions for training region proposal network
   * `transform/` transform images for compatibility with models trained with
   * `utils/` cython related utilities
* `output/` solver state and caffe model are stored here as training progresses
* `tools/` contains demo scripts for viewing results one image at a time, `train_net.py` and `test_net.py` are located here