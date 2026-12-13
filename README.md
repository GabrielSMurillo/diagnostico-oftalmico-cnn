# Automated Ophthalmic Pathology Diagnosis with Deep Learning

[![Made with TensorFlow](https://img.shields.io/badge/Made%20with-TensorFlow-orange?logo=tensorflow)](https://www.tensorflow.org/)
[![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)](https://www.python.org/)
[![Explainable AI](https://img.shields.io/badge/XAI-Saliency%20Maps%20%26%20Grad--CAM-purple)](https://en.wikipedia.org/wiki/Explainable_artificial_intelligence)

An automated computer vision system using Deep Learning to classify ophthalmic pathologies (**Cataract**, **Diabetic Retinopathy**, **Glaucoma**, and **Normal**) from retinal fundus photographs, paired with **Explainable AI (XAI)** visualizations to support clinical interpretability.

---

## Key Features

- **EfficientNetB0 Architecture** with ImageNet transfer learning and two-stage fine-tuning (plus class-weighted loss adjustment) compared against a custom CNN baseline
- **Multi-Class Retinal Screening** across 4 clinical categories (`224x224` fundus inputs with data augmentation)
- **Explainable AI (XAI)** via **Saliency Maps** and **Grad-CAM** heatmaps highlighting clinically relevant retinal structures
- **Comprehensive Evaluation** using Accuracy, Precision, Recall, F1-Score, ROC-AUC, Precision-Recall curves, and t-SNE embeddings

---

## Tech Stack

- `Python 3.9+`
- `TensorFlow / Keras` (`EfficientNetB0`, `ImageDataGenerator`, `Sequential` & `Model` APIs)
- `OpenCV`, `NumPy`, `Pandas`, `scikit-learn`
- `Matplotlib`, `Plotly`, `Seaborn`
- `Jupyter Notebooks` & `kagglehub`

---

## Project Structure

```text
diagnostico-oftalmico-cnn/
├── code/
│   └── retinal_disease_classification_final_estesi.ipynb  # Training, evaluation & XAI notebook
├── presentation/
│   └── diagnostico-oftalmico-cnn.pdf                      # Visual slide deck
├── report/
│   └── IAparaMedicos.pdf                                  # Technical & clinical report
└── README.md
```

---

## Evaluation Results

### Final Classification Report (Test Set, n = 637)

| Class | Precision | Recall | F1-Score | Support |
| --- | --- | --- | --- | --- |
| Cataract | 0.87 | 0.94 | 0.90 | 157 |
| Diabetic Retinopathy | 0.94 | 0.72 | 0.82 | 166 |
| Glaucoma | 0.97 | 0.45 | 0.62 | 152 |
| Normal | 0.56 | 0.94 | 0.70 | 162 |
| **Accuracy** | | | **0.77** | **637** |
| **Macro Avg** | 0.84 | 0.76 | 0.76 | 637 |
| **Weighted Avg** | 0.84 | 0.77 | 0.76 | 637 |

- **Exact Test Accuracy:** `0.7660910518053375` (`76.61%`)

---

## Resumen en Español

Sistema de diagnóstico automatizado basado en Deep Learning (**EfficientNetB0** con *Transfer Learning* y ajuste fino en TensorFlow/Keras) para clasificar imágenes de fondo de ojo en cuatro categorías (**Catarata**, **Retinopatía Diabética**, **Glaucoma** y **Normal**), incorporando técnicas de **IA Explicable (XAI)** mediante **Mapas de Saliencia** y **Grad-CAM** para validar la relevancia clínica de cada predicción (`76.61%` de exactitud y `0.76` F1 ponderado sobre 637 imágenes de prueba).

---

## Contact

**Gabriel Santiago Murillo Barragán** · AI & Data Engineer  
- Portfolio: [portfolio-gabriel-murillo.vercel.app](https://portfolio-gabriel-murillo.vercel.app)
- LinkedIn: [linkedin.com/in/gabriel-santiago-murillo01](https://www.linkedin.com/in/gabriel-santiago-murillo01/)
- GitHub: [github.com/GabrielSMurillo](https://github.com/GabrielSMurillo)
- Email: [santiagomurillob@gmail.com](mailto:santiagomurillob@gmail.com)
