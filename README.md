# 🎨 Air Canvas using OpenCV

Air Canvas is a computer vision–based drawing application that allows users to draw in the air using simple hand movements. By tracking a colored marker placed on the fingertip through a webcam, the system translates real-time motion into on-screen drawings.

This project is built using OpenCV, leveraging fundamental computer vision techniques. While the concept can be implemented in any OpenCV-supported language, Python is used due to its simplicity and extensive library support.

🧠 How It Works

The webcam captures live video frames.

A specific colored marker is detected using color detection techniques.

A mask is generated for the detected color.

Morphological operations such as erosion and dilation are applied:

Erosion removes noise and small impurities from the mask.

Dilation restores the main shape of the marker after erosion.

The tracked movement of the marker is mapped to draw on a virtual canvas.

🚀 Features

Real-time air drawing

Simple and intuitive interaction

Uses basic OpenCV image processing techniques

Lightweight and easy to extend

This project demonstrates the practical use of computer vision for gesture-based interaction and serves as a great introduction to OpenCV-based tracking systems.
# Algorithm

1. Start reading the frames and convert the captured frames to HSV colour space.(Easy for colour detection)
2. Prepare the canvas frame and put the respective ink buttons on it.
3.. Adjust the trackbar values for finding the mask of coloured marker.
4. Preprocess the mask with morphological operations.(Erotion and dilation)
5. Detect the contours, find the center coordinates of largest contour and keep storing them in the array for successive frames .(Arrays for drawing points on canvas)
6. Finally draw the points stored in array on the frames and canvas .

Requirements: python3 , numpy , opencv installed on your system.


