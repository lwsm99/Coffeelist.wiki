# Dataset

## Process
We took multiple sheets of paper and put single strokes or blocks of 5 onto it. Tried using different styles, paper types, pens and when taking a photo used distinct backgrounds, angles and shadow over them on purpose.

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
As per recommendation we decided to use Tesseract for the Name Detection. We tried to test it on our current data and noticed, that the detection rate for handwriting is dissatisfactory. So we researched a little and found out that you can train Tesseract to recognize Handwriting but even after intensive training the [accuracy won't be higher than 90%](https://arxiv.org/ftp/arxiv/papers/1003/1003.5893.pdf) which means that about every 10th Letter will be wrong, this doesn't seem to be worth the time and ressources in our use-case, so we just expect the user to print out a digital list with names or add the names later on after the data has been exported.

So we adjusted the Dataset a little by adding tables with printed names instead of handwritten names. Afterwards we implemented the name recognition but there were a lot of false positives and random inputs from Tesseract. To get around this we first limited the input to the Alphabet and space. Afterwards we got the average x position of all the Inputs with a confidence rate of > 66% to ensure most of them are actual names. Afterwards we tested if the inputs were in the range of the average x (+-250). This worked rather well but can still be improved. Then we appended the Names with a smiliar y to combine first, second and last names and saved the coordinates to later compare them with the coffee strokes.



### Research Sources
* https://www.youtube.com/watch?v=6DjFscX4I_c
* https://tesseract-ocr.github.io/tessdoc/
* https://arxiv.org/ftp/arxiv/papers/1003/1003.5893.pdf


## Stroke Detection

### Research
First we tried to research more about object detection and the best models to use. Looked up what models there are and their strengths & weaknesses. Afterwards we took a closer look at the Tensorflow 2 Detection Model Zoo and YOLOv5.
Two-stage detectors (e.g. R-CNN Networks) vs One-stage detectors (e.g. YOLO, SSD, RetinaNet). One-stage Detectors predict bounding boxes immediately and skip object region proposal. Which therefore makes them faster on average and also simpler to train. 

Our project is rather simple, since we're only using single images for object detection instead of videos, we want to settle for an Algorithm using one-stage object detection. The choice is now between YOLO, SSD and RetinaNet. We have to find out if we want to sacrifice speed or accuracy and which of those will produce the best user experience. SSD & RetinaNet seem to be more accurate while YOLO seems to be faster than these two. But since we only use single images instead of videos, the speed shouldn't matter too much as long as it's rather balanced. We decided to settle with SSD for now since it's easy to use with Tensorflow and has multiple choices in the TensorFlow 2 Detection Model Zoo, with some faster and others more accurate while also being a good choice because of their mobile support.

[SSD MobileNet V2 FPNLite 640x640](http://download.tensorflow.org/models/object_detection/tf2/20200711/ssd_mobilenet_v2_fpnlite_640x640_coco17_tpu-8.tar.gz)

### Process
After deciding on a model, the setup has started. We first setup the virtual environment and installed Tensorflow Object Detection, Tensorflow Model Zoo models and CUDA + cuDNN from NVIDIA to train on the GPU. Installing all this was a lot of work because we met a lot of errors and dead ends. We did get it running after a long time, but Iwe still had problems with training on the GPU so the first training was run on a CPU. That was because we wanted to have a model for now so we can keep working on other stuff and wanted to improve the model later on.

After the first training which had 2000 iterations, the loss rate did drop down to about 30%, but there's still a lot of improvement to be done. The model did detect Blocks pretty consistently, but for single strokes it had a low confidence rate and many false positives. So that's the weakness at the moment, but before improving that we focused on assigning the strokes to the names and output it into Excel.

After finishing the other stuff, we were able to do a training on the GPU with and expanded dataset which did help a little. Since the single strokes were by far the biggest problem, we added another image with almost 800 Single Strokes and labeled all of them carefully by hand. After training with the new data using 10000 training steps instead of 2000 the results weren't much better. So we took a look at the data, there were some incorrect and inaccurate labels which we had to remove. We trained 2 more models with each being better than the last even with only 3000 and 2000 steps, but it's still not good enough. Some single strokes are now being detected with a decent accuracy, after improving the dataset just a little and doing a high-step training the accuracy is much better, but there's a lot of improvement possible for single stroke detection. But we decided to work with that result, since we didn't know what else to improve for the dataset.

### Research Sources
* https://github.com/tensorflow/models/tree/master/research/object_detection
* https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md
* https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/
* https://docs.ultralytics.com/
* https://viso.ai/deep-learning/object-detection/
* https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01691-8#Sec12
* https://technostacks.com/blog/yolo-vs-ssd/#:~:text=YOLO%20vs%20SSD%20%E2%80%93%20Which%20Are,and%20computes%20a%20feature%20map.
* https://www.youtube.com/watch?v=yqkISICHH-U
* https://github.com/nicknochnack/TFODCourse
* https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html

## Assigning Strokes to Names

### Process
With the TensorFlow Library we were able to get an array full of bounding boxes of all the detections that had been made. Using that we built an array with the same structure as the names array (label, x-coordinate, y-coordinate, width, height) with x and y being the bottom left corner of the box. 

Using this we could easily detect if the bounding boxes were in the range of the name. Using the bottom and top y-coordinates of the name plus a little buffer of 75, we were able to check that. This worked really well for multiple test images. 

# Exporting the Data

## Process
Exporting the data was fairly simple using the pandas library, we used the names array and cut the x, y, width & height out and exported that into an Excel sheet.

## Research Sources
* https://pandas.pydata.org/docs/
* https://www.delftstack.com/de/howto/python-pandas/export-pandas-dataframe-to-excel-file/

# Developing the App

## Process
Since we have already written the code in python, we didn't want to use another language + TFLite for the Mobile App and hosting a Server for the Python Backend would be too time-consuming. So after some research we found Kivy which is a GUI framework for python that can be exported as a mobile app. It's not the best looking solution, but that's not the focus for the project so we decided to go for it. It took some time to get into it, but then it wasn't too hard to build a camerastream and use the image taken for object detection.

Exporting to Mobile is another story, since we were working on Windows we had to setup WSL to use Buildozer which doesn't work on Windows. Buildozer needs the app requirements (libraries), which wasn't too easy to define since there were a lot used and the TF Object Detection is not installed like a regular library, so we found a workaround by including the library in the project and after trying around we managed to built the apk.

## Research Sources
* https://realpython.com/mobile-app-kivy-python/
* https://kivy.org/doc/stable/api-kivy.html
* https://www.youtube.com/watch?v=LKispFFQ5GU
* https://www.youtube.com/watch?v=pzsvN3fuBA0