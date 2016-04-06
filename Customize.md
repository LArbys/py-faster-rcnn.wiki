First step to interfacing FRCNN with a custom set (in the current framework) is to first create a "development kit".

* Under the `data/` directory create a folder for example `data/FooDevKit` and fill it with 3 directories
  * `Annotations/` -- annotation files, one for each image containing the label, ground truth bounding box, various other information you want to have passed to your class. Your class will decide how to interpret this file. 
  * `ImageSets/Main/` -- will hold your `train.txt`, `trainval.txt` and `valid.txt` which are ascii lists of images in the `JPEGImages/` directory 
  * `JPEGImages/` -- set of lossy compressed images, _not_ in lmdb format
  * `results/` -- leave empty, will be filled by your evaluation script

You should copy your training data over, and create your annotations file. VOC and ILSVRC use xml based annotation files and traditionally have the same file name as your images with different suffix. Inside the annotation file you should fill the ground truth label, and bounding box but it can be extended with more information such as a "difficulty" rating which would help route partially obstructed ground truths to different training. For the bounding box you should specify the pixel `xmin`, `xmax`, `ymin`, and `ymax` of the location of the class inside the image. Make sure the bounding box does not bleed over to the image as is the case with many ILSVRC 2012 annotations (frustratingly...).

Next, under the `models/` directory create a folder `foo` which will hold your prototxt. Inside this folder lets create another folder called `foomodel` with the following structure
* `foo/foomodel/faster_rcnn_end2end/`
  * will hold `solver.prototxt`, `test.prototxt`, and `train.prototxt` models. This step is pretty easy, go into netscope and insert the combined RPN+fast_rcnn layers and go!
* `foo/foomodel/faster_rcnn_alt_opt/`
  * will hold stage1, and stage2 RPN and fast_rcnn models. You must tailor your original classification models to house both RPN and fast_rcnn separately. More on this in another section.

Now we have to create a data-specific class by inheriting from `imdb` and filling out the functions which interface with the framework. A great example of this can be found in `lib/datasets/pascal_voc.py`. You must declare the following inherited functions from the abstract base class in the following way, lets call this file `rpn_foo`
* `def __init__(...):`
   * specify as input the location of your development kit `self._devkit_path`
   * specify `self._classes` set with the first entry being `__background__` and the labels which **must** match the label in the annotation files
   * `self._image_ext` holds the image extension
   * there are a few more class variables which you should set similar to `pascal_voc` but I don't remember what they are for
* `def image_path_at(...):`
   * return the absolute path to image i in the image sequence.
* `def image_path_from_index(...):`
   * construct an image path from the image's "index" identifier.                                                                 
* `def _load_image_set_index(...):`
   * load the indexes listed in this dataset's image set file.  
* `def _get_default_path(...):`
   * return the default path where `Foodevki`t is expected to be installed.
* `def gt_roidb(...)`
   * standard function you should just copy. This function stores your annotation information into a cPickle file. You could, for example, modify this function to stores the data in any format, HDF5, ROOT, whatever you want
* `def selective_search_roidb(...):`
   * I'm not sure if this function is used in the python implementation of py-faster-rcnn
* `def rpn_roidb(...):`
   * returns your RPN cPickle file
* `def _load_rpn_roidb(...):`
   * create your ROI database from a list of boxes (xmin,ymin,xmax,ymax)
* `def _load_selective_search_roidb(...):`
   * only used in MATLAB implementation
* `def _load_rpn_foo_annotation(...):`
   * parse your annotation file here. Read your ground truth ROI and class, then set the "overlap" equal to 1. Return your ground truth information as a dictionary for which the `gt_roidb(...)` function will load
* `def _get_comp_id(...):`
   * useless unless you plan to submit results to the ILSRVC challenge
* `def _get_voc_results_file_template(...):`
   * return the location of your results file after evaluation or `test_net.py`
* `def _write_foo_results_file(...):`
   * running `test_net.py` will produce a results file in the way you specify here. You can print to a file, the ground truth class, ROI, detection ROI, and whatever else you want.
* `def _do_python_eval(...):`
   * run your evaluation, here is where I learned how mAP is computed a standard metric for evaluating detections results
* `if __name__ == '__main__'`
   * should never execute as factory is calling construction of this class

OK, now lets tell the factory how to make your class. Go into `lib/datasets/factory.py` and add a few lines which fills the `__sets` dictionary with a new instantiation of your class. If you scan the first few lines you should see `for split in ['train','val','trainval']`. These names need to match the `ImageSets/Main/...` files which contain your sample of images.

Next, go to the...