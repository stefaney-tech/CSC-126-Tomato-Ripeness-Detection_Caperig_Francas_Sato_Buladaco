# Tomato Ripeness Detection Using YOLOv8s

CSC 126 — Graphics and Visual Computing Final Project  
Caraga State University

## Project Overview

This project uses YOLOv8s to locate tomatoes in photos and predict one of three ripeness stages: half-ripe, not_ripe, or ripe. The model draws a bounding box around each detection and displays its predicted class and confidence score.

The Colab notebook includes dataset preparation, model training, evaluation on the labeled test split, and inference on unseen photos.

## Dataset

We used tomato-final-v1, a custom YOLOv8 export of the Tomato Ripeness dataset prepared in Roboflow and licensed under CC BY 4.0.

| Split      | Images |
| ---------- | -----: |
| Training   |    705 |
| Validation |    201 |
| Test       |    106 |
| Total      |  1,012 |

Roboflow auto-oriented the images and resized them to 640 × 640 pixels. Training augmentations included horizontal and vertical flips, rotations from −15° to +15°, brightness changes from −20% to +20%, and Gaussian blur up to 1.5 pixels.

[Original Tomato Ripeness dataset](https://universe.roboflow.com/dataset-w8sqm/tomato-ripeness-jionb)
![Custom Roboflow Dataset Version](docu/dataset_version.png)
[Download the dataset ZIP](https://drive.google.com/file/d/1BNq_7Fd7ODWK73YSnXdpCN9xI3_UkzM3/view)

## Model Training

We fine-tuned pretrained yolov8s.pt weights in Google Colab on a Tesla T4 GPU for 35 epochs. The run used a 640-pixel input size, batch size of 8, and random seed of 126. We used the saved best.pt checkpoint for test evaluation and photo inference.

## Test Results

| Metric               |         Result |
| -------------------- | -------------: |
| Precision            |         72.29% |
| Recall               |         63.43% |
| mAP50                |         69.95% |
| Model inference time | 10.62 ms/image |
| GPU                  |       Tesla T4 |
| Labeled test images  |            106 |

The half-ripe class had the lowest mAP50 at approximately 58.0%, compared with 75.1% for not_ripe and 76.8% for ripe. The confusion matrix showed that the model sometimes mixed up half-ripe and ripe tomatoes.

## Inference on Unseen Photos

We ran inference on 11 photos outside the dataset using a confidence threshold of 0.25. In 8.jpg, the model labeled two tomatoes on the vine as half-ripe with 75.9% and 75.1% confidence. It also detected the green tomato as not_ripe with 52.1% confidence. In 11.jpg, it returned 51 detections across all three classes in a crowded pile.

The photo demo showed that the model can detect tomatoes at different ripeness stages in the same image. The test results show room to improve recall and distinguish half-ripe tomatoes from ripe ones.

## How to Run the Notebook

Download the .ipynb file from this repository and open it in [Google Colab](https://colab.research.google.com/).
Select a GPU runtime, run the installation cell, and mount Google Drive.
Place the dataset ZIP in your Drive project folder. Set PROJECT in the notebook to that folder and run the dataset preparation cells.
Run the Model Training cell. On a fresh setup, it trains the model and saves the checkpoint. To reuse an existing run, place its best.pt file in runs/yolov8s_35ep_final_v1/weights/ inside the project folder.
Run the labeled test evaluation cell. To try your own photos, place them in the project folder’s unseen/ subfolder and run the inference cell.

## Group Members

Florie Mae B. Caperig
Princess Stefaney S. Buladaco
Cindy Francas
Mirai Sato
