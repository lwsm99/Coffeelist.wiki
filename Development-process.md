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

## Process

## Research
At first we tried to research more about object detection and the best models to use. Looked up bit about what models there are and their strengths & weaknesses. Afterwards took a closer look at the Tensorflow 2 Detection Model Zoo and also at YOLOv5.
Two-stage detectors (e.g. R-CNN Networks) vs One-stage detectors (e.g. YOLO, SSD, RetinaNet). One-stage Detectors predict bounding boxes immediately and skip object region proposal. Which therefore makes them faster on average and also simpler to train. 

Our project is rather simple, since we're only using single images for object detection instead of video, we want to settle for an Algorithm using one-stage object detection. The choice is now between YOLO, SSD and RetinaNet. We have to find out if we want to sacrifice speed or accuracy and which of those will produce the best user experience. SSD & RetinaNet seem to be more accurate while YOLO seems to be faster than these two. But since we only use single images instead of videos, the speed shouldn't matter too much as long as it's rather balanced. We decided to settle with SSD for now since it's easy to use with Tensorflow and has multiple choices in the TensorFlow 2 Detection Model Zoo, with some faster and others more accurate while also being a good choice because of their mobile support.

[SSD MobileNet V2 FPNLite 640x640](http://download.tensorflow.org/models/object_detection/tf2/20200711/ssd_mobilenet_v2_fpnlite_640x640_coco17_tpu-8.tar.gz)

## Research Sources
* https://github.com/tensorflow/models/tree/master/research/object_detection
* https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md
* https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/
* https://docs.ultralytics.com/
* https://viso.ai/deep-learning/object-detection/
* https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01691-8#Sec12
* https://technostacks.com/blog/yolo-vs-ssd/#:~:text=YOLO%20vs%20SSD%20%E2%80%93%20Which%20Are,and%20computes%20a%20feature%20map.
* https://www.youtube.com/watch?v=yqkISICHH-U