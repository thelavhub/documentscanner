# 📄 AI Document Scanner

## 🚀 Overview

This project implements a **Document Scanner using Computer Vision** techniques. It detects the boundaries of a document from an image, applies perspective transformation, and enhances it to generate a clean, scanned-like output.

---

## ✨ Features

* 📄 Automatic document edge detection
* 🔍 Perspective transformation (top-down view)
* 🎨 Image enhancement (grayscale & thresholding)
* 📸 Works with camera-captured images
* ⚡ Fast processing using OpenCV

---

## 🛠️ Tech Stack

* Python
* OpenCV
* NumPy
* Matplotlib

---

## 📂 Project Structure

```
Document-Scanner/
│── Document_Scanner.ipynb
│── images/
│── output/
│── requirements.txt
│── README.md
```

---

## ⚙️ Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/document-scanner.git
cd document-scanner
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

### Option 1: Jupyter Notebook

```bash
jupyter notebook Document_Scanner.ipynb
```

### Option 2: Google Colab

* Upload the notebook
* Run all cells

---

## 📸 Workflow

1. Load input image
2. Detect edges using Canny Edge Detection
3. Find contours (document boundary)
4. Apply perspective transformation
5. Convert to grayscale and apply threshold
6. Generate scanned output

---

## 📈 Output

* Clean, flattened scanned document
* Improved readability (black & white effect)

---

## 🔮 Future Improvements

* Real-time camera scanning
* Mobile app integration
* PDF export feature
* Multi-page document support

---

## 👨‍💻 Author

**Abhinav Yadav**
