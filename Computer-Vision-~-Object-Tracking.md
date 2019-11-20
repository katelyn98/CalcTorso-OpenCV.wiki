# Computer Vision Breakdown
*This portion is dedicated to identifying how to track objects once they are identified through object detection. Refer to the references page for any use of outside sources.*

---

## Calculating Centroid
The centroid of an object will allow us to have access to XY coordinates of the center of our object that is being detected. This can be very useful for applications like live object tracking/locating. To find the centroid of our identified object that we detected through the normalization process, we will use the help of `cv.moments()` in OpenCV. To read more about image moments refer to [REFERNCE LINK NUMBER]. The below inserted code is only calculating the centroid for one tennis ball, but our code is set to identify two centroids of a pink tennis ball and a neon yellow/green tennis ball. 
```
if len(contours) > 0:
    maxcontour = max(contours, key = cv.contourArea)
    M = cv.moments(maxcontour)

    if M['m00'] > 0 and cv.contourArea(maxcontour) > 1000:
        #calculation of centroid
        cx = int(M['m10'] / M['m00'])
        xL = int(M['m10'] / M['m00'])
        cy = int(M['m01'] / M['m00'])
        yL = int(M['m01'] / M['m00'])
    else:
        cx, cy = 0, 0
        xL, yL = 0, 0
else:
   cx, cy = 0, 0
   xL, yL = 0, 0
```
The outputted image as the result of this calculation will look like the following: 



