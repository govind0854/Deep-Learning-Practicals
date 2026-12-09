\# CNN Facial Emotion Recognition



\## Project Overview

This project uses a Convolutional Neural Network (CNN) to recognize human facial expressions through a webcam.



The model is developed using TensorFlow and Keras.



\## Emotions Detected

\- Angry

\- Happy

\- Neutral

\- Sad

\- Surprise



\## Technologies Used

\- Python

\- TensorFlow

\- Keras

\- OpenCV

\- NumPy



\## Project Structure



```text

CNN-Facial-Emotion-Recognition/

├── face\_train.py

├── cam.py

├── modelGG.json

├── model1GG.weights.h5

├── requirements.txt

└── README.md

```



\## How It Works

1\. Facial expression images are loaded from the dataset.

2\. Images are resized to 48x48 pixels and converted to grayscale.

3\. A CNN model is trained to classify five facial expressions.

4\. The model architecture and trained weights are saved.

5\. The webcam application loads the trained model and predicts facial expressions in real time.



\## How to Run



Install the required dependencies:



```bash

pip install -r requirements.txt

```



Run the webcam application:



```bash

python cam.py

```



Press `q` to close the webcam window.



\## Dataset

The dataset contains five folders representing the five facial expressions. The dataset is not included in this repository.



\## Author

Govind Baratam



GitHub: https://github.com/govind0854

