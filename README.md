# Age and Gender Prediction

This project uses OpenCV and pre-trained deep learning models to detect faces in an image and predict the age and gender of the individuals.

## Features

- Face detection using OpenCV's DNN module
- Age prediction with categories: (0-2), (4-6), (8-12), (15-20), (25-32), (38-43), (48-53), (60-100)
- Gender prediction: Male or Female
- Displays the results on the image with bounding boxes and labels

## Requirements

- Python 3.x
- OpenCV
- Matplotlib

## Installation

1. Clone or download this repository.
2. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Place an image file named `1.jpg` in the project directory.
2. Run the prediction script:

   ```bash
   python preditions.py
   ```

3. The script will process the image, detect faces, predict age and gender, and display the result in a window.

## Model Files

The project includes the following pre-trained model files:

- `opencv_face_detector_uint8.pb` and `opencv_face_detector.pbtxt`: For face detection
- `age_net.caffemodel` and `age_deploy.prototxt`: For age prediction
- `gender_net.caffemodel` and `gender_deploy.prototxt`: For gender prediction
- `haarcascade_frontalface_default.xml`: Haar cascade for face detection (alternative)

## How It Works

1. The script loads the image and initializes the DNN models.
2. It detects faces in the image using the face detection model.
3. For each detected face, it extracts the face region and feeds it into the age and gender models.
4. The predictions are overlaid on the image as text labels.
5. The final image is displayed using OpenCV's imshow.

## Notes

- The script is hardcoded to process `1.jpg`. Modify the script to handle different images if needed.
- Ensure the model files are in the same directory as the script.
- The face detection confidence threshold is set to 0.7.

## License

This project is for educational purposes. Please check the licenses of the pre-trained models used.