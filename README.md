# Mini-Projects

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Transformers-yellow)
![Kaggle](https://img.shields.io/badge/Kaggle-Notebook%20Ready-20BEFF)

This repository contains a collection of **mini-projects completed during my Master’s program**, focused on **speech processing and audio understanding**.  
The projects span **Automatic Speech Recognition (ASR)**, **Speech Emotion Recognition (SER)**, and **Environmental Sound Classification**, with applications in **medical** and **conversational** domains.

Each project is organized into a **separate folder** and includes:

- **Jupyter Notebook (`.ipynb`)**  
  Contains the complete implementation: data preprocessing, model training, evaluation, and experiments.
- **Project Report (`.pdf`)**  
  Documents the problem formulation, dataset details, model architecture, experimental setup, results, analysis, and key takeaways.

---

## Projects Overview

The repository includes the following projects:

- Medical Automatic Speech Recognition (Medical ASR)
- Conversational Automatic Speech Recognition (Conversational ASR)
- Speech Emotion Recognition (SER)
- Environmental Sound Classification

---

## Datasets Used

### 1. Conversational ASR
**Dataset:** Primock57  
https://github.com/babylonhealth/primock57  

- 57 mock medical primary-care consultations
- Conducted over 5 days by:
  - 7 Babylon clinicians
  - 57 Babylon employees acting as patients
- Conversations are based on structured case cards including presenting complaints, symptoms, medical history, and general history
- **Train / Development / Test split** was created manually within the Jupyter notebook

---

### 2. Medical ASR
**Dataset:** Medical Speech Transcription and Intent  
https://www.kaggle.com/datasets/paultimothymooney/medical-speech-transcription-and-intent  

- ~8.5 hours of audio utterances paired with text transcriptions
- Focused on common medical symptoms
- Official **Train / Dev / Test split** is provided and used as-is

---

### 3. Speech Emotion Recognition (SER)
**Dataset:** Audio Emotions Dataset  
https://www.kaggle.com/datasets/uldisvalainis/audio-emotions/data  

- Aggregated dataset containing samples from:
  - RAVDESS
  - CREMA-D
  - SAVEE
  - TESS
- Audio format: `.wav`
- **7 emotion classes**:
  - Angry
  - Happy
  - Sad
  - Neutral
  - Fearful
  - Disgusted
  - Surprised
- **Train / Development / Test split** was created manually in the notebook

---

### 4. Environmental Sound Classification
**Dataset:** UrbanSound8K  
https://www.kaggle.com/datasets/chrisfilo/urbansound8k  

- 8,732 labeled audio clips (≤ 4 seconds)
- **10 urban sound classes**:
  - air_conditioner
  - car_horn
  - children_playing
  - dog_bark
  - drilling
  - engine_idling
  - gun_shot
  - jackhammer
  - siren
  - street_music
- **Train / Development / Test split** created manually in the notebook

---

## Models & Pretrained Checkpoints

The following pretrained models and language models were used across the projects:

1. **Wav2Vec2-Base (ASR)**  
   https://huggingface.co/facebook/wav2vec2-base-960h  

2. **Whisper-Small (ASR)**  
   https://huggingface.co/openai/whisper-small  

3. **LibriSpeech 4-gram Language Model**  
   https://www.kaggle.com/datasets/tuannguyenvananh/librispeech-4gram-language-mode  

4. **Wav2Vec2-Large (Speech Emotion Recognition)**  
   https://huggingface.co/superb/wav2vec2-large-superb-er  

5. **HuBERT-Base (Sound Classification)**  
   https://huggingface.co/superb/hubert-base-superb-ks  

---

## Evaluation & Analysis

Depending on the task, the notebooks include:

- Word Error Rate (WER) for ASR tasks
- Accuracy, Precision, Recall, and F1-score for classification tasks
- Confusion matrices and qualitative error analysis
- Discussion on domain mismatch, dataset size limitations, and model generalization

All experimental results and insights are discussed in the corresponding project reports.

---

## Contact

For questions, feedback, or collaboration:

- 📧 Email: 202411001@dau.ac.in  
- 📧 Email: aniket25403@gmail.com  
- 💼 LinkedIn: [LinkedIn](https://www.linkedin.com/in/aniket-pandey-494470216/)
