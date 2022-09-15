# Scripts

## main.py
The `main.py` python file initiates the app and contains all the code for the GUI using Kivy. 
* The `MainApp` class builds the app using a ScreenManager to swap between the 2 Screens. 
* The `CameraScreen` class is the screen you see when you open the app, containing a camerastream and a button to take a photo.
* The `ConfirmScreen` class is the screen you get after taking a photo, it shows the photo you took, which you can confirm or cancel to get back to the camera.
* `export_to_table` executes the logic and detects the names + strokes, then exports it to an Excel Table.

## detect_objects.py
The `detect_objects.py` python file takes care of the object detection including names and strokes.
* The `detect_names` function detects names using Tesseract, the data is then being cleaned up by ignoring low confidence rates and random detections that aren't names. After that a `names` list is built using the text, position and measurements.
* The `detect_strokes` function is using our trained model and TensorFlow Object Detection to detect the strokes. Afterwards a `objects` list built with the same structure as the names list to easily assign each stroke to a name.
* The `get_count_for_name` function takes both lists and compares the coordinates to assign each stroke to a name. Afterwards counting for each Block & Single stroke.
* The `detect_fn` function is a helping function from TensorFlow to detect objects.

## export_data.py
The `export_data.py` python file exports the detected names and strokecounts into an Excel table using the pandas library.

