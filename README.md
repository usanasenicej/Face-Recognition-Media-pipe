# Face Recognition System

A real-time face recognition system built with OpenCV and MediaPipe that detects and recognizes faces using LBPH (Local Binary Patterns Histograms) face recognition algorithm.

## Project Overview

This project consists of two main components:

1. **Face Collection** (`collectface.py`) - Captures and stores training data for recognized individuals
2. **Face Recognition** (`face.py`) - Performs real-time face detection and recognition via webcam

## Features

- **Real-time Face Detection** - Uses MediaPipe for fast and accurate face detection
- **Face Recognition** - Implements LBPH algorithm for identifying known faces
- **Confidence Scoring** - Displays confidence level for each recognition
- **Dataset Management** - Organized face dataset by person
- **Easy to Extend** - Simple structure to add new people to the system

## Requirements

- Python 3.10+
- OpenCV (cv2)
- MediaPipe
- NumPy

## Installation

### 1. Set up the environment

```bash
# Create virtual environment
python3 -m venv mp_env

# Activate virtual environment
source mp_env/bin/activate  # On Linux/macOS
# or
mp_env\Scripts\activate  # On Windows
```

### 2. Install dependencies

```bash
pip install opencv-python mediapipe numpy
```

## Usage

### Step 1: Collect Face Data

Run the face collection script to gather training images for a new person:

```bash
python collectface.py
```

When prompted, enter the person's name. The script will:
- Open your webcam
- Detect faces in real-time
- Capture and save 100 grayscale face images to `dataset_faces/{name}/`
- Press `q` to exit early

**Example:**
```
Enter person name: John
```

This creates a folder `dataset_faces/John/` with 100 face images (0.jpg to 99.jpg).

### Step 2: Train and Recognize Faces

Run the recognition script to start real-time face recognition:

```bash
python face.py
```

The script will:
- Load all training data from the `dataset_faces/` directory
- Train the LBPH recognizer
- Open your webcam and display live recognition results
- Draw bounding boxes around detected faces
- Display recognized names with confidence scores
- Press `q` to exit

## Project Structure

```
face/
├── collectface.py          # Script to collect training data
├── face.py                 # Real-time face recognition script
├── dataset_faces/          # Training dataset directory
│   ├── Keren/             # Face images for person "Keren" (100 images)
│   ├── pascaline/         # Face images for person "pascaline" (100 images)
│   └── {person_name}/     # Add new persons here
├── models/                 # Directory for trained models (optional)
├── README.md              # This file
└── mp_env/                # Virtual environment directory
```

## Dataset Format

The `dataset_faces/` directory should have the following structure:

```
dataset_faces/
├── person1/
│   ├── 0.jpg
│   ├── 1.jpg
│   └── ...
│   └── 99.jpg
├── person2/
│   ├── 0.jpg
│   ├── 1.jpg
│   └── ...
│   └── 99.jpg
└── ...
```

Each person should have a dedicated subdirectory containing their face images.

## How It Works

### Collection Phase (`collectface.py`)

1. Initializes MediaPipe face detection
2. Captures video from webcam
3. Detects faces in each frame
4. Crops and saves face regions as grayscale images
5. Stores images in `dataset_faces/{person_name}/`

### Recognition Phase (`face.py`)

1. **Data Loading** - Reads all images from `dataset_faces/` directory
2. **Training** - Trains LBPH recognizer on the collected face data
3. **Detection** - Uses MediaPipe to detect faces in live video
4. **Recognition** - Uses trained LBPH model to identify faces
5. **Visualization** - Draws bounding boxes and labels with confidence scores

## Parameters

### MediaPipe Configuration
- `model_selection=1` - Uses larger, more accurate model
- `min_detection_confidence=0.5` - Minimum confidence threshold for detection (0.0-1.0)

### LBPH Algorithm
The LBPH face recognizer creates histograms of local binary patterns to match faces. Confidence scores are provided for each prediction.

## Tips for Best Results

- **Lighting** - Ensure good, consistent lighting when collecting and recognizing faces
- **Angles** - Capture faces at various angles (frontal, profile, slight tilt) for better recognition
- **Distance** - Keep faces approximately 1-3 feet from the camera
- **Quality** - Use a good quality webcam for better accuracy
- **Multiple People** - Train on multiple people for more robust multi-person recognition

## Troubleshooting

### No faces detected
- Check lighting conditions
- Ensure faces are clearly visible to the camera
- Verify webcam is working correctly

### Poor recognition accuracy
- Collect more training images with varied angles and lighting
- Ensure training images are clear and properly cropped
- Check that the LBPH model is being trained on sufficient data

### ImportError
- Verify all dependencies are installed: `pip install opencv-python mediapipe numpy`

## Keyboard Controls

- **q** - Quit the application (works in both scripts)

## Future Enhancements

- Model persistence (save/load trained models)
- Face embedding features for better accuracy
- Multi-threaded processing for performance
- Web interface for easier interaction
- Support for different face recognition algorithms (Dlib, VGGFace2, etc.)

## References

- [MediaPipe Face Detection](https://google.github.io/mediapipe/solutions/face_detection)
- [OpenCV LBPH Face Recognizer](https://docs.opencv.org/master/da/d60/namespacecv_1_1face.html)
- [Local Binary Patterns](https://en.wikipedia.org/wiki/Local_binary_patterns)

## License

This project is provided as-is for educational purposes.

## Author

Created as an embedded systems face recognition project.
