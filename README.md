# DIGITAL_IMAGE_PROCESSING_TECHNIQUES_EX9
# Experiment: Image Morphological Operations Using OpenCV


# DEVELOPED BY:
## Name: Karnam Pareesh Naidu
## REg.No: 212225230129
## Date:04-12-2026
## Aim
To implement and study basic morphological operations, namely **Erosion and Dilation**, on a grayscale image using OpenCV and NumPy.

## Objective
- To create a grayscale image using NumPy.
- To insert text into the image using OpenCV.
- To create a structuring element (kernel).
- To perform image erosion and dilation.
- To compare the original, eroded, and dilated images.

## Requirements

**Software Requirements:**
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## Theory

Morphological image processing is a technique used in digital image processing to analyze and modify the shape and structure of objects in an image.

It uses a small matrix called a **Structuring Element (Kernel)** to perform operations on the pixels of an image.

### 1. Erosion

Erosion is a morphological operation that reduces the boundaries of foreground objects in an image.

- It makes white objects thinner or smaller.
- It removes small noise and unwanted white pixels.
- It can separate objects that are connected by thin regions.

### 2. Dilation

Dilation is a morphological operation that expands the boundaries of foreground objects in an image.

- It makes white objects thicker or larger.
- It fills small gaps between objects.
- It can connect nearby objects.

### 3. Structuring Element (Kernel)

A structuring element is a small matrix used to determine how morphological operations are performed.

In this experiment, a 5 × 5 matrix of ones is used as the structuring element.

## Procedure

1. Import the required libraries: OpenCV, NumPy, and Matplotlib.
2. Create a blank grayscale image using NumPy.
3. Insert the text "MORPHOLOGY" into the image using `cv2.putText()`.
4. Display the original image.
5. Create a 5 × 5 structuring element using `np.ones()`.
6. Apply erosion using `cv2.erode()`.
7. Apply dilation using `cv2.dilate()`.
8. Display the eroded and dilated images.
9. Compare all three images: original, eroded, and dilated.

## Python Implementation
## Code:
~~~
# Step 1: Import required libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

~~~
## Code:
~~~
# Step 2: Create a blank image using NumPy
image = np.zeros((300, 600), dtype=np.uint8)
~~~
## Code:
~~~
# Step 3: Insert text onto the image
cv2.putText(
    image,
    'MORPHOLOGY',
    (50, 170),
    cv2.FONT_HERSHEY_SIMPLEX,
    2,
    255,
    5,
    cv2.LINE_AA
)

~~~
## Output:
![alt text](image.png)
## Code:
~~~
# Step 4: Display the original image
plt.figure(figsize=(10, 4))
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')
plt.show()

~~~
## Output:
![alt text](image-1.png)
## Code:
~~~
# Step 5: Create a structuring element (kernel)
kernel = np.ones((5, 5), np.uint8)
print(kernel)

~~~
## Output:
![alt text](image-2.png)
## Code:
~~~
# Step 6: Image Erosion
eroded_image = cv2.erode(image, kernel, iterations=1)

plt.figure(figsize=(10, 4))
plt.imshow(eroded_image, cmap='gray')
plt.title('Eroded Image')
plt.axis('off')
plt.show()

~~~
## Output:
![alt text](image-3.png)
## Code:
~~~
# Step 7: Image Dilation
dilated_image = cv2.dilate(image, kernel, iterations=1)

plt.figure(figsize=(10, 4))
plt.imshow(dilated_image, cmap='gray')
plt.title('Dilated Image')
plt.axis('off')
plt.show()

~~~
## Output:
![alt text](image-4.png)
## Code:
~~~
# Step 8: Compare Original, Eroded and Dilated images
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(eroded_image, cmap='gray')
plt.title('Eroded Image')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(dilated_image, cmap='gray')
plt.title('Dilated Image')
plt.axis('off')

plt.tight_layout()
plt.show()

~~~
## Output:
![alt text](image-5.png)


## Result

Thus, the morphological operations **Erosion and Dilation** were successfully implemented using OpenCV. The experiment demonstrates how erosion reduces the size of foreground objects, whereas dilation increases their size using a structuring element.# DIGITAL_IMAGE_PROCESSING_TECHNIQUES_EX9
# Experiment: Image Morphological Operations Using OpenCV


# DEVELOPED BY:
## Name: Karnam Pareesh Naidu
## REg.No: 212225230129
## Date:04-12-2026
## Aim
To implement and study basic morphological operations, namely **Erosion and Dilation**, on a grayscale image using OpenCV and NumPy.

## Objective
- To create a grayscale image using NumPy.
- To insert text into the image using OpenCV.
- To create a structuring element (kernel).
- To perform image erosion and dilation.
- To compare the original, eroded, and dilated images.

## Requirements

**Software Requirements:**
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## Theory

Morphological image processing is a technique used in digital image processing to analyze and modify the shape and structure of objects in an image.

It uses a small matrix called a **Structuring Element (Kernel)** to perform operations on the pixels of an image.

### 1. Erosion

Erosion is a morphological operation that reduces the boundaries of foreground objects in an image.

- It makes white objects thinner or smaller.
- It removes small noise and unwanted white pixels.
- It can separate objects that are connected by thin regions.

### 2. Dilation

Dilation is a morphological operation that expands the boundaries of foreground objects in an image.

- It makes white objects thicker or larger.
- It fills small gaps between objects.
- It can connect nearby objects.

### 3. Structuring Element (Kernel)

A structuring element is a small matrix used to determine how morphological operations are performed.

In this experiment, a 5 × 5 matrix of ones is used as the structuring element.

## Procedure

1. Import the required libraries: OpenCV, NumPy, and Matplotlib.
2. Create a blank grayscale image using NumPy.
3. Insert the text "MORPHOLOGY" into the image using `cv2.putText()`.
4. Display the original image.
5. Create a 5 × 5 structuring element using `np.ones()`.
6. Apply erosion using `cv2.erode()`.
7. Apply dilation using `cv2.dilate()`.
8. Display the eroded and dilated images.
9. Compare all three images: original, eroded, and dilated.

## Python Implementation
## Code:
~~~
# Step 1: Import required libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

~~~
## Code:
~~~
# Step 2: Create a blank image using NumPy
image = np.zeros((300, 600), dtype=np.uint8)
~~~
## Code:
~~~
# Step 3: Insert text onto the image
cv2.putText(
    image,
    'MORPHOLOGY',
    (50, 170),
    cv2.FONT_HERSHEY_SIMPLEX,
    2,
    255,
    5,
    cv2.LINE_AA
)

~~~
## Output:
![alt text](image.png)
## Code:
~~~
# Step 4: Display the original image
plt.figure(figsize=(10, 4))
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')
plt.show()

~~~
## Output:
![alt text](image-1.png)
## Code:
~~~
# Step 5: Create a structuring element (kernel)
kernel = np.ones((5, 5), np.uint8)
print(kernel)

~~~
## Output:
![alt text](image-2.png)
## Code:
~~~
# Step 6: Image Erosion
eroded_image = cv2.erode(image, kernel, iterations=1)

plt.figure(figsize=(10, 4))
plt.imshow(eroded_image, cmap='gray')
plt.title('Eroded Image')
plt.axis('off')
plt.show()

~~~
## Output:
![alt text](image-3.png)
## Code:
~~~
# Step 7: Image Dilation
dilated_image = cv2.dilate(image, kernel, iterations=1)

plt.figure(figsize=(10, 4))
plt.imshow(dilated_image, cmap='gray')
plt.title('Dilated Image')
plt.axis('off')
plt.show()

~~~
## Output:
![alt text](image-4.png)
## Code:
~~~
# Step 8: Compare Original, Eroded and Dilated images
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(eroded_image, cmap='gray')
plt.title('Eroded Image')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(dilated_image, cmap='gray')
plt.title('Dilated Image')
plt.axis('off')

plt.tight_layout()
plt.show()

~~~
## Output:
![alt text](image-5.png)


## Result

Thus, the morphological operations **Erosion and Dilation** were successfully implemented using OpenCV. The experiment demonstrates how erosion reduces the size of foreground objects, whereas dilation increases their size using a structuring element.
