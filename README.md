# Ex-12-PROJECT-Face-Detection-with-Haar-Cascades
Face Detection with Haar Cascades
Aim
To write a Python program using OpenCV to perform the following image manipulations: i) Extract ROI from an image. ii) Perform face detection using Haar Cascades in static images. iii) Perform eye detection in images. iv) Perform face detection with label in real-time video from webcam.

Software Required
Anaconda - Python 3.7 or above

OpenCV library (opencv-python)

Matplotlib library (matplotlib)

Jupyter Notebook or any Python IDE (e.g., VS Code, PyCharm)

Algorithm
I) Load and Display Images
Step 1: Import necessary packages: numpy, cv2, matplotlib.pyplot

Step 2: Load grayscale images using cv2.imread() with flag 0

Step 3: Display images using plt.imshow() with cmap='gray'

II) Load Haar Cascade Classifiers
Step 1: Load face and eye cascade XML files

III) Perform Face Detection in Images
Step 1: Define a function detect_face() that copies the input image

Step 2: Use face_cascade.detectMultiScale() to detect faces

Step 3: Draw white rectangles around detected faces with thickness 10

Step 4: Return the processed image with rectangles

IV) Perform Eye Detection in Images
Step 1: Define a function detect_eyes() that copies the input image

Step 2: Use eye_cascade.detectMultiScale() to detect eyes

Step 3: Draw white rectangles around detected eyes with thickness 10

Step 4: Return the processed image with rectangles

V) Display Detection Results on Images
Step 1: Call detect_face() or detect_eyes() on loaded images

Step 2: Use plt.imshow() with cmap='gray' to display images with detected regions highlighted

VI) Perform Face Detection on Real-Time Webcam Video
Step 1: Capture video from webcam using cv2.VideoCapture(0)

Step 2: Loop to continuously read frames from webcam

Step 3: Apply detect_face() function on each frame

Step 4: Display the video frame with rectangles around detected faces

Step 5: Exit loop and close windows when ESC key (key code 27) is pressed

Step 6: Release video capture and destroy all OpenCV windows

PROGRAM:
NAME: DEEPIKA V

REG NO: 212224240030
```
import cv2
import matplotlib.pyplot as plt
%matplotlib inline

withglass = cv2.imread(r"C:\Users\admin\OneDrive\Desktop\ai assistant\WhatsApp Image 2026-10-30 at 8.45.52 AM.jpeg", 0)
group = cv2.imread('img_3.jpg', 0)

plt.imshow(withglass, cmap='gray')
plt.title("With Glasses")
plt.show()

plt.imshow(group, cmap='gray')
plt.title("Group Image")
plt.show()

face_cascade = cv2.CascadeClassifier(cv2.data.haarcascades + 'haarcascade_frontalface_default.xml')
eye_cascade = cv2.CascadeClassifier(cv2.data.haarcascades + 'haarcascade_eye.xml')

if face_cascade.empty():
    raise IOError("Error loading face cascade XML file")
if eye_cascade.empty():
    raise IOError("Error loading eye cascade XML file")

def detect_face(img, scaleFactor=1.1, minNeighbors=5):
    face_img = img.copy()
    face_rects = face_cascade.detectMultiScale(face_img, scaleFactor=scaleFactor, minNeighbors=minNeighbors)
    for (x, y, w, h) in face_rects:
        cv2.rectangle(face_img, (x, y), (x + w, y + h), (255, 255, 255), 2)
    return face_img

def detect_eyes(img):
    face_img = img.copy()
    eyes = eye_cascade.detectMultiScale(face_img)
    for (x, y, w, h) in eyes:
        cv2.rectangle(face_img, (x, y), (x + w, y + h), (255, 255, 255), 2)
    return face_img

plt.imshow(image_rgb)
plt.title("Original Image")
plt.axis('off')

# Canny Edge Detection
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detection")
plt.axis('off')

rplt.imshow(cv2.cvtColor(result_image, cv2.COLOR_BGR2RGB))
plt.title("Handwriting Detection")
plt.axis('off')

plt.imshow(image_rgb)
plt.title("Object Detection with MobileNet-SSD")
plt.axis("off")
plt.show()
```
OUTPUT:
INPUT IMAGE :
<img width="332" height="423" alt="image" src="https://github.com/user-attachments/assets/346bf847-c235-4060-b1f2-bc1051c7ed88" />

Segmented ROI :


<img width="283" height="401" alt="image" src="https://github.com/user-attachments/assets/0612ef4d-2184-4838-9398-96b1cdca98c2" />

Canny Edge Detection :

<img width="289" height="401" alt="image" src="https://github.com/user-attachments/assets/5b723a0c-849a-45fd-aa56-24e623499527" />


Handwriting Detection :

<img width="283" height="403" alt="image" src="https://github.com/user-attachments/assets/92decbc5-95d3-4502-a45c-10be0c80fc7e" />


Object Detection with MobileNet-SSD:

<img width="318" height="399" alt="image" src="https://github.com/user-attachments/assets/8cabab8a-22ea-4f69-9602-8db579e6ae87" />


RESULT:
Thus face detection using haar cascades executed sucessfully.
