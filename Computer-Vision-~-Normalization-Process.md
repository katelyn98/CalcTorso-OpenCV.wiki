# Computer Vision Breakdown
_This page describes in depth how the normalization portion of this project works. There is a reference page to refer to any extra outside sources_

***

## **Getting Input Stream**
This is the first step in the process of getting access to the live video stream. 
```
import numpy as np
import cv2 as cv
import math

cap = cv.VideoCapture(0)

while(1):
    _, frame = cap.read()

    cv.imshow("Frame", frame)
    k = cv.waitKey(5) & 0xff
    if k == 27:
        break
cv.destroyAllWindows()
```
`VideoCapture()` takes in a parameter. When the parameter is 0, it forces the camera to be the connected webcam (or in our case, the PiCamera).

The reason that we are calling `cap.read()` in a while loop is to allow for live video stream. It constantly is reading our input stream. 

The resulting output mayu look like the following:

![regular img](https://github.com/katelyn98/MachineLearning-ComputerVision/blob/master/PythonML/regular.PNG)

***

## **Normalization Process**
The normalization process in the code is used specifically to manipulate the input video stream for object detection by color. This code is appended to the above code inside the while loop. Refer to the driver.py source code file to see the complete code. The process is identified below:

```
hsv = cv.cvtColor(frame, cv.COLOR_BGR2HSV)

lowerYellow = np.array([20, 100, 100])
upperYellow = np.array([35, 255, 255])

lowerGreen = np.array([35, 75, 75])
upperGreen = np.array([55, 255, 255])

maskYellow = cv.inRange(hsv, lowerYellow, upperYellow)
maskGreen = cv.inRange(hsv, lowerGreen, upperGreen)
   
__, thresh = cv.threshold(maskYellow, 140, 255, cv.THRESH_BINARY)
__, thresh2 = cv.threshold(maskGreen, 140, 255, cv.THRESH_BINARY)
```

### The code behind object detection
Using `cvtColor()` will modify the video stream inputted to change the color space from RGB to HSV. Refer to [Reference link] for more about HSV and how to determine the parameters. 

If you were to do `cv.imshow("HSV", hsv)` then your outputted frame should look like this: 
![HSV img](https://github.com/katelyn98/MachineLearning-ComputerVision/blob/master/PythonML/hsv.PNG)

After switching the color space to HSV, a defined range of values need to be identified for the color of the object that you will be searching for in the image. To do this, you create a lower and upper HSV value for the color of the object you are detecting. 
```
lowerYellow = np.array([20, 100, 100])
upperYellow = np.array([35, 255, 255])
        
lowerGreen = np.array([35, 75, 75])
upperGreen = np.array([55, 255, 255])
```
*There is a file in this repository called `calculateHSV.py`. Follow the comments in this script to find your HSV values or do trial and error.* 

After you have the appropriate bounds for the HSV values of your object, you will create a mask of the original inputted video stream. 
```
maskYellow = cv.inRange(hsv, lowerYellow, upperYellow)
maskGreen = cv.inRange(hsv, lowerGreen, upperGreen)
```
This results in a black and white binary image identifying your object as white and everything not the color of your object as black. The below image only represents one object being detected. 
![masked img](https://github.com/katelyn98/MachineLearning-ComputerVision/blob/master/PythonML/img%203.PNG)
