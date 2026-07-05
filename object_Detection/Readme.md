Project Overview:

This project focuses on detecting grey-colored particles inside transparent water bottles using image processing techniques in OpenCV. The aim is to identify possible particle contamination by analyzing the bottle image and highlighting the detected particles with bounding boxes. The solution uses classical computer vision methods and does not rely on deep learning models.

Objective:

The objective of this project is to develop an image processing pipeline capable of detecting grey-colored particles inside transparent water bottles. Since a dedicated dataset containing grey particles in transparent water bottles was not publicly available, a suitable glass bottle inspection dataset from Kaggle was used for experimentation. The proposed approach focuses on accurately identifying grey particle-like contaminants while minimizing false detections caused by the bottle surface, reflections, and the background.

Dataset Link:

https://www.kaggle.com/datasets/siddharthmagesh/glass-cleandirty-object-detection-dataset

Technologies Used
Python
OpenCV
NumPy
Matplotlib


Methodology:

I first read the input image of the transparent water bottle.
Then, I identify the bottle region so that the processing is focused only on the area containing the liquid, which helps reduce interference from the background.
After that, I convert the image from RGB to the HSV color space because it makes grey-colored regions easier to identify.
I create a grey color mask by selecting pixels with low saturation and an appropriate brightness range.
To make small particles more visible, I enhance the image using CLAHE, which improves the local contrast without affecting the overall image quality.
Next, I apply a morphological gradient to highlight the edges of potential particles.
The gradient image is then thresholded to separate possible particle regions from the background.
I combine the thresholded gradient image with both the grey color mask and the bottle ROI so that only grey particle candidates inside the bottle are considered.
To remove small noise and reconnect fragmented particle regions, I apply morphological operations such as opening and dilation.
Once the image is cleaned, I detect contours that represent potential particle candidates.
These contours are filtered based on their area, aspect ratio, and circularity to eliminate false detections.
Finally, I draw red bounding boxes around the detected particles, assign a number to each one, and display the total number of grey particles detected in the image.


Image preprocessing techniques used:
Gaussian Blur
Otsu Thresholding
HSV Color Segmentation
CLAHE (Contrast Limited Adaptive Histogram Equalization)
Morphological Gradient
Morphological Opening
Dilation
Contour Detection
Shape-based Contour Filtering



PipeLine:
Input Image
      │
      ▼
Image Preprocessing
(Gaussian Blur)
      │
      ▼
Bottle/Liquid ROI Extraction
      │
      ▼
HSV Color Space Conversion
      │
      ▼
Grey Color Mask Generation
      │
      ▼
CLAHE Contrast Enhancement
      │
      ▼
Morphological Gradient Computation
      │
      ▼
Gradient Thresholding
      │
      ▼
Combine ROI Mask + Grey Mask
      │
      ▼
Morphological Noise Removal
(Open + Dilation)
      │
      ▼
Contour Detection
      │
      ▼
Shape Filtering
(Area, Aspect Ratio, Circularity)
      │
      ▼
Particle Detection
      │
      ▼
Bounding Box & Particle Count
      │
      ▼
Final Output Image



Result:
tested the proposed image processing pipeline using images from the selected Kaggle glass bottle dataset. During testing, the algorithm was able to detect grey-colored particles inside the bottle and highlight them with red bounding boxes. It also displayed the total number of detected particles on the output image.

Extracting the bottle ROI helped focus the detection only on the bottle region, which reduced unwanted detections from the background. Combining the grey color mask with the morphological gradient improved the identification of grey particles while reducing false detections caused by labels, reflections, or other colored regions. In addition, filtering the detected contours based on area, aspect ratio, and circularity helped eliminate detections from bottle edges and other non-particle objects, resulting in more accurate particle detection.



Future improvements:
Using adaptive thresholding for better performance under varying lighting conditions.
Reducing the effect of reflections before particle detection.
Automatically tuning detection parameters.
Extending the solution to process real-time video streams.
Exploring machine learning or deep learning approaches for improved accuracy.

Sample Output:
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)