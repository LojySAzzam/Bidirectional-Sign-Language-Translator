# Bidirectional-Sign-Language-Translator

A graduation project developed at Arab Open University (AOU), focused on bridging communication between sign language users and non-signers through computer vision, deep learning, and natural language processing.

## Project Overview

The system explores two-way translation between American Sign Language (ASL) and English:

- **Sign-to-Text:** Recognizes signs from video input and predicts the corresponding English gloss using a deep learning model.
- **Text-to-Sign:** Converts English text into a sequence of ASL video clips using vocabulary matching, synonym mapping, and fuzzy matching.

The project integrates both directions into a unified interface built with Gradio.

## System Architecture

### 1. Sign-to-Text (Recognition)

The recognition pipeline includes:

- Video processing and frame extraction using OpenCV.
- Body, hand, and facial landmark extraction using MediaPipe.
- Landmark preprocessing and data augmentation.
- A Transformer-based model for sign recognition.
- Prediction output with confidence scores.

### 2. Text-to-Sign (Video Generation)

The text translation pipeline includes:

- English text preprocessing and tokenization.
- Vocabulary matching against available ASL video samples.
- Synonym mapping and fuzzy matching for unsupported or similar words.
- Video retrieval and concatenation to generate the translated output.

### 3. Unified User Interface

A Gradio interface brings both translation directions together, allowing users to interact with the system through a single application.

## Technologies Used

- Python
- TensorFlow / Keras
- MediaPipe
- OpenCV
- NumPy
- Pandas
- Scikit-learn
- Natural Language Processing
- Transformer Architecture
- Gradio

## Datasets

The project uses publicly available sign-language datasets, including:

- ASL Citizen — for sign recognition.
- WLASL — for ASL vocabulary and video retrieval.

Please refer to the original dataset sources and their respective licenses before redistribution.

## Project Resources

- **Kaggle Notebook:** [Bidirectional Sign Language Translator](https://www.kaggle.com/code/lojynazzam/bidirectional-sign-language-translator)
- **GitHub Repository:** [Bidirectional Sign Language Translator](https://github.com/LojySAzzam/Bidirectional-Sign-Language-Translator)

## Notes and Limitations

- The recognition component is designed around the dataset vocabulary and trained classes.
- The text-to-sign component relies on available vocabulary videos and matching techniques; it does not generate new sign-language movements.
- Performance depends on input video quality, landmark detection, dataset coverage, and model generalization.
- This is an academic prototype and should not be treated as a production-ready sign-language interpretation system.

## Academic Project

**Arab Open University (AOU)**  
TM471 – Graduation Project  
May 2025
