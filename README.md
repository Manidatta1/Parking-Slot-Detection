# 🅿️ Parking Slot Detection System using Computer Vision

This project implements an end-to-end Computer Vision pipeline to detect, classify, and report the occupancy status of parking slots from images. It utilizes **color-based segmentation**, **manual bounding box annotation**, and a **ResNet18 classifier** to determine whether a slot is `Occupied` or `Available`.

<br/>

## 🚀 Features

- 🔶 **Color-Based Segmentation** to pre-crop slots using orange and blue HSV masks  
- 📦 **Bounding Box Annotation Tool** to draw and save slot regions manually  
- 🧠 **CNN-based Classifier** trained using **ResNet18** on slot images  
- 📊 **Real-Time Inference** with bounding box overlays  
- 📈 **Excel Report Generation** with timestamp, slot summary, and occupancy stats  
- 🖼️ **Image Output** with color-coded annotations (Blue = Available, Orange = Occupied)

<br/>

## 🛠️ Tech Stack

- **Languages:** Python  
- **Libraries:** OpenCV, PyTorch, torchvision, NumPy, Pandas  
- **Model:** ResNet18 (modified for binary classification)  
- **Input:** Static images of parking lots  
- **Output:** Annotated images + Excel report  

<br/>

---

## Author

**ManiDatta**  
Data Science @ University of Colorado Boulder  
[GitHub](https://github.com/Manidatta1)


