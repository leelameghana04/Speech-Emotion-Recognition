#  Speech Emotion Recognition using Deep Learning & Multimodal Fusion

##  Overview

This project implements a **Speech Emotion Recognition (SER)** system that identifies human emotions from speech signals using deep learning. The project combines audio-based emotion recognition with text-based semantic understanding to improve prediction accuracy through multimodal fusion.

The system processes raw speech recordings, extracts acoustic features, trains a CNN-BiLSTM network for audio classification, transcribes speech for textual analysis, and finally fuses both modalities using neural networks.

---

##  Features

* Speech emotion classification from audio
* Audio preprocessing and feature extraction
* Audio data augmentation
* CNN-BiLSTM based emotion classifier
* Whisper-based speech transcription
* BERT-based text feature extraction
* Multimodal Audio + Text Fusion
* Model evaluation with confusion matrix and classification report
* Google Colab compatible implementation

---

##  Model Architecture

### Audio Branch

* Audio preprocessing using Librosa
* Feature normalization
* CNN layers for local feature extraction
* Bidirectional LSTM for temporal learning
* Softmax classifier for emotion prediction

### Text Branch

* Speech transcription
* BERT embeddings for contextual text representation

### Fusion Model

* Audio embedding extraction
* Text embedding extraction
* Feature concatenation
* Fully connected neural network for final emotion classification

---

##  Datasets Used

The model is trained using multiple benchmark emotional speech datasets:

* RAVDESS
* CREMA-D
* TESS
* EMO-DB
* IEMOCAP

Combining multiple datasets improves model generalization across different speakers and recording conditions.

---

##  Technologies Used

### Programming Language

* Python

### Libraries

* TensorFlow / Keras
* PyTorch
* Transformers (BERT)
* Faster Whisper
* Librosa
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Seaborn

### Development Environment

* Google Colab

---

##  Project Structure

```
Speech-Emotion-Recognition/
│
├── ChatSER.ipynb
├── datasets/
├── features/
├── metadata/
├── model_checkpoints/
├── README.md
└── requirements.txt
```

---

##  Workflow

1. Download and organize datasets.
2. Preprocess speech audio.
3. Perform feature extraction.
4. Apply audio augmentation.
5. Train CNN-BiLSTM audio model.
6. Evaluate audio model performance.
7. Transcribe speech using Whisper.
8. Generate text embeddings using BERT.
9. Fuse audio and text embeddings.
10. Train multimodal classifier.
11. Predict emotion classes.

---

##  Emotion Classes

* Neutral
* Happy
* Sad
* Angry
* Fear
* Disgust
* Surprise

---

##  Evaluation Metrics

The project evaluates performance using:

* Accuracy
* Loss Curves
* Classification Report
* Confusion Matrix
* Class-wise Accuracy

---

##  Future Improvements

* Attention-based multimodal fusion
* Transformer-based audio encoders (HuBERT/Wav2Vec2)
* Real-time microphone inference
* Deployment using Flask or FastAPI
* Web interface using Streamlit
* ONNX/TensorRT optimization for faster inference

---

##  Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Speech-Emotion-Recognition.git
cd Speech-Emotion-Recognition
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
ChatSER.ipynb
```

---

##  Applications

* Mental health monitoring
* Virtual assistants
* Customer service analytics
* Human-computer interaction
* Call center sentiment analysis
* E-learning systems
* Healthcare monitoring

---

##  Author

**Leela Meghana**

B.Tech – Artificial Intelligence & Machine Learning

---

##  License

This project is intended for educational and research purposes.
