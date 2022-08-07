# Dataset

## Process
Took multiple sheets of paper and put single strokes or blocks of 5 onto it. Tried using different styles, paper types, pens and when taking a photo used distinct backgrounds, angles and shadow over them on purpose.

Afterwards we uploaded the images and used [Label Studio](https://labelstud.io/) to label the strokes. With that being done, the data has been exported as Pascal VOC XML which is a popular format used for object detection and image segmentation. 

## Labels
* Single (Single Strokes)
* Block (Blocks of 5 Strokes)

## Research Sources
* https://albumentations.ai/docs/getting_started/bounding_boxes_augmentation/
* https://keymakr.com/blog/what-are-bounding-boxes/
* https://keymakr.com/image-annotation-overview.php
* https://www.v7labs.com/blog/bounding-box-annotation
* https://labelstud.io/guide/
* https://www.youtube.com/watch?v=yqkISICHH-U


# Object Detection

## Name Detection

### Process
As per recommendation we decided to use Tesseract for the Name Detection. We tried to use test it on our current data and noticed, that the detection rate for handwriting is awful. So we researched a little and found out that you can train Tesseract to recognize Handwriting but even after intensive training the Accuracy won't be higher than 90% which means that every 10th Letter will probably be wrong, this doesn't seem to be worth the time and ressources in our use-case, so we would just expect the user to print out a digital list with names or add the names later on after the data has been exported.

So we adjusted the Dataset a little by adding tables with printed names instead of handwritten names. Afterwards we implemented the name recognition but there were a lot of false positives and random inputs from Tesseract. To get around this we got the average x position of all the Inputs with a confidence rate of > 66% to ensure most of them are actual names. Afterwards we tested if the inputs were in the range (+-250) of the average x. This worked rather well but still needs some optimization. Then we appended the Names with a smiliar y to combine first, second and last names and saved the coordinates to later compare them with the coffee strokes.

### Research Sources
* https://www.youtube.com/watch?v=6DjFscX4I_c
* https://tesseract-ocr.github.io/tessdoc/
* https://arxiv.org/ftp/arxiv/papers/1003/1003.5893.pdf


## Stroke Detection

### Process

### Research
At first we tried to research more about object detection and the best models to use. Looked up bit about what models there are and their strengths & weaknesses. Afterwards took a closer look at the Tensorflow 2 Detection Model Zoo and also at YOLOv5.
Two-stage detectors (e.g. R-CNN Networks) vs One-stage detectors (e.g. YOLO, SSD, RetinaNet). One-stage Detectors predict bounding boxes immediately and skip object region proposal. Which therefore makes them faster on average and also simpler to train. 

Our project is rather simple, since we're only using single images for object detection instead of video, we want to settle for an Algorithm using one-stage object detection. The choice is now between YOLO, SSD and RetinaNet. We have to find out if we want to sacrifice speed or accuracy and which of those will produce the best user experience. SSD & RetinaNet seem to be more accurate while YOLO seems to be faster than these two. But since we only use single images instead of videos, the speed shouldn't matter too much as long as it's rather balanced. We decided to settle with SSD for now since it's easy to use with Tensorflow and has multiple choices in the TensorFlow 2 Detection Model Zoo, with some faster and others more accurate while also being a good choice because of their mobile support.

[SSD MobileNet V2 FPNLite 640x640](http://download.tensorflow.org/models/object_detection/tf2/20200711/ssd_mobilenet_v2_fpnlite_640x640_coco17_tpu-8.tar.gz)

### Research Sources
* https://github.com/tensorflow/models/tree/master/research/object_detection
* https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md
* https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/
* https://docs.ultralytics.com/
* https://viso.ai/deep-learning/object-detection/
* https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01691-8#Sec12
* https://technostacks.com/blog/yolo-vs-ssd/#:~:text=YOLO%20vs%20SSD%20%E2%80%93%20Which%20Are,and%20computes%20a%20feature%20map.
* https://www.youtube.com/watch?v=yqkISICHH-U