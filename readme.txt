LipNet: Visual Speech Recognition (Google Colab Version)
========================================================

This project implements LipNet, a deep learning model that reads lips from silent video. 
It uses 3D convolutional layers and Bi-directional LSTMs trained with CTC loss, making 
it capable of recognizing sequences of characters from video frames.

This version is designed to run entirely in Google Colab, with GPU acceleration.

------------------------------------------------------------
Features
------------------------------------------------------------
- 3D CNN + BiLSTM + CTC Loss model architecture
- Video preprocessing (mouth region extraction, grayscale conversion, normalization)
- Alignment text parsing and character tokenization
- TensorFlow data pipeline for training
- Efficient training visualization (loss and accuracy)
- Real-time inference and prediction decoding

------------------------------------------------------------
Dataset
------------------------------------------------------------
The dataset used is a subset of LRS2 and is downloaded automatically via Google Drive.

File size: ~423MB  
Format: .mpg video + .align text file  
Location after unzip: ./data/s1/*.mpg and ./data/alignments/s1/*.align

------------------------------------------------------------
How to Run
------------------------------------------------------------
1. Open the script or notebook in Google Colab.
2. Run all cells in order.
3. Training will begin automatically (takes 1–2 hours unless you enable quick mode).
4. Visualizations and predictions will be shown after training completes.

To run a fast test:
- Modify the `train.take(450)` line to `train.take(10)`
- Reduce `epochs=50` to `epochs=3`

------------------------------------------------------------
Model Saving
------------------------------------------------------------
By default:
- Weights are saved as: lipnet_model.weights.h5
- Full model is saved as: lipnet_complete_model.keras

------------------------------------------------------------
Credits
------------------------------------------------------------
Based on the LipNet architecture proposed by Assael et al. (2016)

Colab implementation by [Your Name or GitHub Username]