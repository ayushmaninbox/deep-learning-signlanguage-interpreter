# Sign Language Interpreter using Deep Learning

A real-time sign language interpreter that uses Convolutional Neural Networks (CNN) and OpenCV to recognize hand gestures and convert them into text or mathematical operations.

## 🌟 Features

- **Real-time Recognition**: Instant gesture detection and interpretation.
- **Dual Modes**:
  - **Text Mode**: Translate gestures into letters and words.
  - **Calculator Mode**: Perform arithmetic operations using hand signs.
    - **Mapped Operators**: 1: `+`, 2: `-`, 3: `*`, 4: `/`, 5: `%`, 6: `**`, 7: `>>`, 8: `<<`, 9: `&`, 0: `|`.
    - **Control Commands**: `C` to clear, `Best of Luck` sign to confirm/equals.
- **Voice Support**: Integrated Text-to-Speech (TTS) using `pyttsx3` to announce recognized gestures.
- **Custom Dataset Creation**: Tools to record and train on your own specific gestures.
- **Hand Calibration**: Histogram-based background subtraction to handle different lighting and skin tones.

---

## 🛠️ Tech Stack

- **Python 3.x**
- **TensorFlow / Keras**: For the CNN model.
- **OpenCV**: For image processing and real-time video capture.
- **SQLite3**: For management of gesture labels.
- **Pyttsx3**: For voice output.
- **NumPy & Pickle**: For data manipulation and storage.

---

## 🚀 Getting Started

### 1. Prerequisites

First, ensure you have a Python environment set up (Python 3.8+ recommended).

### 2. Installation

Clone the repository and install the required packages:

```bash
pip install -r Code/Install_Packages.txt
```

*Note: If you have a GPU, you might want to use `Install_Packages_gpu.txt`.*

### 3. Workflow

To get the system running from scratch, follow these steps in order:

#### Step 1: Calibrate Hand Histogram
Run this to capture your hand's skin tone. This helps the system distinguish your hand from the background.
```bash
python Code/set_hand_histogram.py
```
*Press 'c' when your hand covers all the small green squares.*

#### Step 2: Create Gestures (Dataset)
Record the gestures you want to train the model on.
```bash
python Code/create_gestures.py
```
*You will be prompted to enter a gesture ID and name. Hold the gesture in the green box.*

#### Step 3: Load and Preprocess Images
Convert the recorded images into a format suitable for training (pickle files).
```bash
python Code/load_images.py
```

#### Step 4: Train the CNN Model
Train the neural network on your custom dataset.
```bash
python Code/cnn_model_train.py
```
*This will generate `cnn_model_keras2.h5`.*

#### Step 5: Run the Interpreter
Launch the final application for real-time translation.
```bash
python Code/final.py
```

---

## 🎮 How to Use

- **Toggle Voice**: Press `v` to enable/disable voice output.
- **Switch Modes**: 
  - The app usually starts in **Text Mode**.
  - In Calculator Mode, follow the on-screen prompts (Enter first number -> Enter operator -> Enter second number).
- **Quit**: Press `q` to exit the application.

---

## 📂 Project Structure

- `Code/`: Contains all Python scripts.
  - `set_hand_histogram.py`: Calibration tool.
  - `create_gestures.py`: Dataset recorder.
  - `Rotate_images.py`: Data augmentation (rotating images).
  - `display_gestures.py`: View gestures stored in the database.
  - `cnn_model_train.py`: Model architecture and training script.
  - `final.py`: The core application.
- `gestures/`: (Folder created after running `create_gestures.py`) Stores raw gesture images.
- `cnn_model_keras2.h5`: The trained model weights.
- `gesture_db.db`: SQLite database mapping IDs to gesture names.
- `hist`: Saved hand histogram data.

---

## 🧠 Model Architecture

The project uses a Sequential CNN model:
1. **Conv2D**: 16 filters, (2,2) kernel, ReLU activation.
2. **MaxPooling2D**: (2,2) pool size.
3. **Conv2D**: 32 filters, (3,3) kernel, ReLU activation.
4. **MaxPooling2D**: (3,3) pool size.
5. **Conv2D**: 64 filters, (5,5) kernel, ReLU activation.
6. **MaxPooling2D**: (5,5) pool size.
7. **Flatten** & **Dense** (128 units, ReLU).
8. **Dropout** (0.2).
9. **Softmax Output Layer** (mapped to number of classes).

---

## ⚠️ Troubleshooting

- **Camera Not Opening**: If you are on a Mac or have multiple cameras, check `cv2.VideoCapture(ID)`. Try changing the ID from `0` to `1`.
- **Low Accuracy**: Ensure your hand histogram is well-calibrated and you have a neutral background during training.
- **Keras/TensorFlow Versions**: This project is optimized for modern Keras. If using older versions, you might need to adjust some imports.

---

## 📝 License

This project is open-source. Feel free to use and modify it!
