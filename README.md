This project is a simple implementation of **road lane detection** using OpenCV in Python. It processes a video file and detects lane lines on the road using computer vision techniques.
Features:

- Grayscale conversion
- Gaussian blur for noise reduction
- Canny edge detection
- Region of Interest (ROI) masking
- Hough Line Transform for line detection
- Averaging detected lines for smooth lane representation

How it Works?

1. Read video frames using OpenCV
2. Convert frame to grayscale
3. Apply Gaussian blur
4. Detect edges using Canny
5. Apply region of interest mask
6. Detect lines using Hough Transform
7. Separate left and right lanes
8. Draw averaged lane lines on the frame

Place your video file in the project directory and update this line:

capture = cv2.VideoCapture('test_video.mp4')

Then run:

python main.py

Controls
Press d to exit the program
Output

The program shows:

Original frame with detected lanes
Edge detection view
ROI masked view

Technologies Used
Python
OpenCV
NumPy 

License

This project is open-source and free to use.
