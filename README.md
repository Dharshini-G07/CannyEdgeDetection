# WORKSHOP 3-Canny Edge Detection
<H3>NAME : Priyadharshini G</H3>
<H3>REGISTER NO : 212224230209</H3>
<H3>DATE: 31.08.2026</H3>
<H1 ALIGN =CENTER>Canny Edge Detection</H1>
<H3>Aim:  </H3>  
To implement the Canny Edge Detection algorithm on a sample image using Python and OpenCV to detect the edges and boundaries of objects.

<h3>Algorithm:</h3>
1.Import the required libraries such as OpenCV and Matplotlib.

2.Read the input image using cv2.imread().

3.Convert the original image into a grayscale image using cv2.cvtColor().

4.Apply Gaussian Blur to remove noise from the image.

5.Apply the Canny Edge Detection algorithm using cv2.Canny() with suitable threshold values.

6.Display the original image and the detected edge image using Matplotlib.

7.Change the threshold values and observe the differences in edge detection results.


<H3>Program:</H3>

```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread('priya.jpg',cv2.IMREAD_GRAYSCALE)
blurred =cv2.GaussianBlur(img, (5,5),0)
edges = cv2.Canny(blurred, 50, 150)
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```

<H3>Output</H3>
<img width="761" height="440" alt="image" src="https://github.com/user-attachments/assets/bb9ca22b-3c2c-4d3c-a96c-defc1ba19fb6" />



<H3>Result:</H3>
Thus, the Canny Edge Detection algorithm was successfully implemented using Python and OpenCV. The edges and boundaries of objects were detected clearly. Different threshold values produced different edge detection results. Lower thresholds detected more edges, while higher thresholds detected only strong edges.
