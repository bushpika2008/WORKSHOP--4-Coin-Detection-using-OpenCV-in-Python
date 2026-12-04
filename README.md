# Coin Detection Using OpenCV and Python
### Name : BUSHPIKA C
### Reg No : 212225230038

## 1. Aim
To detect and count coins in an image using Python and OpenCV image processing techniques.

## 2. Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib

## 3. Algorithm / Procedure
1. Import the required libraries.
2. Read the input image.
3. Convert the image into grayscale.
4. Apply Gaussian Blur to remove noise.
5. Detect circular objects using the Hough Circle Transform.
6. Draw circles around the detected coins.
7. Count and display the total number of coins.

## 4. Python Code
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os
```
```
image_path = "coin.jpg" 
# Load image
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")
```
```
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)
contours, _ = cv2.findContours(edges.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
```
```
output = image.copy()

coin_count = 0
for contour in contours:
    # Filter out small contours (noise)
    area = cv2.contourArea(contour)
    if area < 300:
        continue

    # Draw contour
    ((x, y), radius) = cv2.minEnclosingCircle(contour)
    if radius > 15:
        coin_count += 1
        cv2.circle(output, (int(x), int(y)), int(radius), (0, 255, 0), 2)
        cv2.putText(output, f"{coin_count}", (int(x - 10), int(y + 10)),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

print(f"Total coins detected: {coin_count}")
```
```

# Detect coin
circles = cv2.HoughCircles(
    blur, cv2.HOUGH_GRADIENT,
    dp=1.2, minDist=200,
    param1=100, param2=40,
    minRadius=150, maxRadius=250
)

output = image.copy()
coin_count = 0

if circles is not None:
    circles = np.uint16(np.around(circles))
    coin_count = len(circles[0])

    for i, (x, y, r) in enumerate(circles[0]):
        # Green circle
        cv2.circle(output, (x, y), r, (0, 255, 0), 5)

        # Coin number
        cv2.putText(output, str(i+1), (x-5, y+5),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    2, (0, 0, 255), 5)

# Display output
plt.figure(figsize=(12, 6))

plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.show()

print("Total Coins Detected:", coin_count)
```
```
fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```

## 5. Expected Output


<img width="843" height="452" alt="image" src="https://github.com/user-attachments/assets/eec3a619-5731-41c6-b3eb-526e40aef524" />


<img width="851" height="210" alt="image" src="https://github.com/user-attachments/assets/1797053c-b6a6-4c83-8aa3-112c66158f85" />

## 6. Discussion
The Hough Circle Transform is used to identify circular objects in an image. OpenCV detects the circular boundaries of coins and marks them using green circles.

The total number of detected circles represents the number of coins identified in the image.


## 7. Advantages
- Automatically detects coins.
- Counts multiple coins.
- Reduces manual counting.
- Easy to implement using OpenCV.

## 8. Applications
- Automatic coin counting machines.
- Currency recognition systems.
- Banking applications.
- Image processing.
- Automated sorting systems.

## 9. Conclusion
Coin Detection was implemented successfully using Python and OpenCV. The Hough Circle Transform identifies circular objects, marks the detected coins and calculates the total number of coins in the image.
