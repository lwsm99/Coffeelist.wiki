# Scripts

## main.py
The `main.py` python file initiates the app and contains all the code for the GUI using Kivy. 
* The `MainApp` class builds the app using a ScreenManager to swap between the 2 Screens. 
* The `CameraScreen` class is the screen you see when you open the app, containing a camerastream and a button to take a photo.
* The `ConfirmScreen` class is the screen you get after taking a photo, it shows the photo you took, which you can confirm or cancel to get back to the camera.
* `export_to_table` executes the logic and detects the names + strokes, then exports it to an Excel Table.

## detect_objects.py

## export_data.py