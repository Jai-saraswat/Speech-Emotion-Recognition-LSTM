# 🎙️ Speech Emotion Recognition using LSTM

This project implements a **Speech Emotion Recognition (SER)** model using **LSTM (Long Short-Term Memory)** networks to classify human emotions from voice recordings. It uses the **Toronto Emotional Speech Set (TESS)** dataset and leverages **MFCC** features for robust feature extraction.

---

## 📊 Dataset

* **Dataset:** [Toronto Emotional Speech Set (TESS)](https://www.kaggle.com/datasets/ejlok1/toronto-emotional-speech-set-tess)
* **Emotions Covered:**

  * Angry
  * Disgust
  * Fear
  * Happy
  * Neutral
  * Sad
  * Pleasant Surprise (ps)
* **Dataset Size:** 5600 audio files

---

## ⚙️ Project Workflow

1. **Dataset Loading:** Downloaded automatically using `kagglehub` and organized into directories.
2. **Exploratory Data Analysis:** Visualized emotion distribution and audio waveforms/spectrograms.
3. **Feature Extraction:** Extracted 40-dimensional **MFCC features** using `librosa`.
4. **Model Architecture:**

   * LSTM layer (123 units)
   * Dense (64 → 32 → 7 neurons)
   * Dropout layers (0.2 rate)
   * Output layer with Softmax activation
5. **Training:**

   * Optimizer: Adam
   * Loss: Categorical Crossentropy
   * Epochs: 100
   * Batch Size: 512
   * Validation Split: 20%
6. **Performance:**

   * Validation Accuracy: **≈99–100%**
   * Validation Loss: **≈0.0005**
7. **Model Export:** Saved as `emotion_recognition_model.keras`

---

## 🧩 Tech Stack

* Python
* TensorFlow / Keras
* Librosa
* NumPy / Pandas / Matplotlib / Seaborn
* Scikit-learn

---

## 📈 Results

* Achieved near-perfect classification accuracy.
* Stable convergence across 100 epochs.
* Well-balanced dataset across all emotions.

---

## 🧠 Future Improvements

* Add real-time emotion prediction using microphone input.
* Deploy as a web app using Streamlit or Flask.
* Experiment with CNN-LSTM hybrid models.
* Integrate multimodal inputs (text + audio).

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/yourusername/Speech-Emotion-Recognition-LSTM.git
cd Speech-Emotion-Recognition-LSTM

# Install dependencies
pip install -r requirements.txt

# Run the notebook or script
python train_model.py
```

---

## 🗂️ Project Structure

```
Speech-Emotion-Recognition-LSTM/
│
├── dataset/                  # (optional local copy)
├── notebooks/
│   └── SpeechEmotionRecognitionLSTM.ipynb
├── models/
│   └── emotion_recognition_model.keras
├── utils/
│   └── feature_extraction.py
├── README.md
├── requirements.txt
└── LICENSE
```

---

## 🧾 License

This project is open-source under the **MIT License**.

---

## 👨‍💻 Author

**Jai Saraswat**
B.Tech CSE (Data Science) | Galgotias College of Engineering & Technology
🔗 [LinkedIn](https://www.linkedin.com/in/jai-saraswat-877809284/)
💻 [GitHub](https://github.com/Jai-saraswat)
