# Experiment 10: Implementation of Opening and Closing

### Name: Parani Bala M
### Reg.no: 212224230192
## Aim
To implement opening and closing operations using OpenCV.

## Objectives
- To create an input image with text.
- To perform morphological opening and closing operations.
- To display the input, opened, and closed images.

## Algorithm
1. Import the required libraries.
2. Create a black image and add text to it.
3. Create a 3×3 kernel.
4. Display the input image.
5. Apply the opening operation using `cv2.MORPH_OPEN`.
6. Apply the closing operation using `cv2.MORPH_CLOSE`.
7. Display the opened and closed images.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = np.zeros((500, 500, 3), dtype=np.uint8)
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Open and Close', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

kernel = np.ones((3, 3), np.uint8)

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')

closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("closing Operation")
plt.axis('off')
```
## Output:
<img width="1363" height="896" alt="image" src="https://github.com/user-attachments/assets/b4fc1d00-555e-47a3-8342-45c95665f232" />
<img width="1367" height="167" alt="image" src="https://github.com/user-attachments/assets/f62b4078-002b-40db-9fee-33f371235137" />
<img width="1370" height="555" alt="image" src="https://github.com/user-attachments/assets/533490e0-29ff-4d98-85ed-3e0247ac7dc3" />
<img width="1368" height="552" alt="image" src="https://github.com/user-attachments/assets/7f98df63-ec9e-4285-9a00-997fd8ebeb1f" />
<img width="1365" height="545" alt="image" src="https://github.com/user-attachments/assets/4bcb95ee-018a-4406-b554-7e2e981feb37" />

## Result
The opening and closing operations were implemented using OpenCV, and the input, opened, and closed images were displayed.
