# Real-time Facial Emotion Detection

This project uses a deep convolutional neural network to classify facial emotions in real-time. The model is trained on the FER-2013 dataset and can recognize seven different emotions: angry, disgusted, fearful, happy, neutral, sad, and surprised.

## Dependencies

* Python 3
* OpenCV
* TensorFlow

To install the required packages, run the following command:

```bash
pip install -r requirements.txt
```

## Usage

To run the application, navigate to the `src` directory and run the `emotions.py` script with the `--mode` argument set to `display`:

```bash
cd src
python emotions.py --mode display
```

This will open a window with the webcam feed, and the application will start detecting and displaying emotions in real-time.
