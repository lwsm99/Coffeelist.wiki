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

### Research
At first we tried to research more about object detection and the best models to use. Looked up bit about what models there are and their strengths & weaknesses. Afterwards took a closer look at the Tensorflow 2 Detection Model Zoo and also at YOLOv5.

## Research Sources
* https://github.com/tensorflow/models/tree/master/research/object_detection
* https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md
* https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/
* https://docs.ultralytics.com/
* https://viso.ai/deep-learning/object-detection/
* https://www.youtube.com/watch?v=yqkISICHH-U