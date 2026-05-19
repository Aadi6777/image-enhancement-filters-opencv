# Image Smoothing and Sharpening Using OpenCV

## Aim

To write a Python program using OpenCV to apply different smoothing filters (Averaging, Weighted Averaging, Gaussian, Median) and sharpening filters (Laplacian Kernel and Laplacian Operator) for image enhancement, and display each result separately along with the original image for comparison.

---

## The program performs the following operations:

- Read and display an input image  
- Apply Averaging filter  
- Apply Weighted Averaging filter  
- Apply Gaussian filter  
- Apply Median filter  
- Apply Laplacian sharpening using kernel  
- Apply Laplacian operator  
- Display all outputs for comparison  

---

##  Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

##  Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image (e.g., `image.jpg`).

### Step 3:
Convert the image from BGR to RGB format for display.

### Step 4:
Apply Averaging Filter using `cv2.blur()`.

### Step 5:
Apply Weighted Averaging Filter using a custom kernel with `cv2.filter2D()`.

### Step 6:
Apply Gaussian Filter using `cv2.GaussianBlur()`.

### Step 7:
Apply Median Filter using `cv2.medianBlur()`.

### Step 8:
Apply Laplacian Sharpening using Kernel with `cv2.filter2D()`.

### Step 9:
Convert image to grayscale and apply Laplacian Operator using `cv2.Laplacian()`.

### Step 10:
Display all filtered images using a grid layout for comparison.

---

##  Developed By

- **Name:** AADIPRANAV S
- **Register No:** 212224230001 

---

##  Output

### Smoothing Filters

- Averaging filter produces blurred image

- 
-<img width="883" height="646" alt="image" src="https://github.com/user-attachments/assets/b7cc1dd7-dd17-4e2a-9ec5-e27708ae1b14" />

- Weighted averaging provides smoother result with less distortion

- <img width="659" height="476" alt="image" src="https://github.com/user-attachments/assets/13e94921-46b8-4ccd-b1c7-537636f43771" />

- Gaussian filter preserves edges better while reducing noise

- <img width="637" height="467" alt="image" src="https://github.com/user-attachments/assets/a6ea8b78-c2e8-4320-bd2b-4e797a348f5f" />
 
- Median filter removes salt-and-pepper noise effectively

- <img width="887" height="637" alt="image" src="https://github.com/user-attachments/assets/0d1bbadf-765e-4e0b-8a53-7e67cb721030" />


###  Sharpening Filters

- Laplacian kernel enhances edges and fine details

- <img width="659" height="494" alt="image" src="https://github.com/user-attachments/assets/575d3c69-5788-467f-acf0-6bf85e2838db" />

- Laplacian operator detects edges clearly in grayscale

- <img width="685" height="475" alt="image" src="https://github.com/user-attachments/assets/55182786-2fab-4a92-9cb4-15275f3e7163" />


---

##  Result

Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV.

The smoothing filters reduce noise and improve image quality, while sharpening filters enhance edges and details for better feature extraction.
