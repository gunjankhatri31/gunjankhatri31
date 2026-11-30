<p align="center">
  <a href="https://github.com/gunjankhatri31"><img src="https://capsule-render.vercel.app/api?type=rounded&color=0:0A0A0A,100:A21517&height=220&section=header&text=GUNJAN%20KHATRI&fontSize=80&fontColor=FFFFFF&animation=fadeIn&fontAlignY=42&desc=AI%2FML%20Student%20%C2%B7%20Computer%20Engineering&descSize=24&descAlignY=64" width="100%" alt="Gunjan Khatri, AI/ML Student" /></a>
  <img src="https://readme-typing-svg.demolab.com?font=VT323&size=34&duration=2000&pause=1600&color=E5EE4E&background=0A0A0A&center=true&vCenter=true&width=854&height=64&lines=%3E+training+models%2C+one+epoch+at+a+time.;%3E+turning+raw+data+into+working+apps.;%3E+learning+by+building." width="100%" alt="Typing lines" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-A21517?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:YOUR_EMAIL"><img src="https://img.shields.io/badge/Email-A21517?style=for-the-badge" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/semester-4th-ECBDD8?style=for-the-badge&labelColor=0A0A0A" alt="Semester" />
  <img src="https://img.shields.io/badge/based-Navi_Mumbai%2C_India-ECBDD8?style=for-the-badge&labelColor=0A0A0A" alt="Location" />
  <img src="https://img.shields.io/badge/focus-CV_%26_NLP-ECBDD8?style=for-the-badge&labelColor=0A0A0A" alt="Focus" />
</p>

## 🧬 about

```python
me = {
    "does":     "AI/ML student building models and deploying them",
    "based":    "Navi Mumbai, India",
    "studying": "BTech in Computer Engineering, Ramrao Adik Institute of Technology, DY Patil University",
    "focus":    ["computer vision", "NLP"],
    "learning": "WHAT YOU ARE LEARNING NOW",
}
```

<details>
<summary><b>🌱 how I got here. click for the short version</b></summary>
<br />
<table>
  <tr><td><b>YEAR</b></td><td>started learning Python</td></tr>
  <tr><td><b>YEAR</b></td><td>built my first ML model</td></tr>
  <tr><td><b>YEAR</b></td><td>started BTech in Computer Engineering at RAIT</td></tr>
</table>
</details>

## 🎓 education & experience

<table>
  <tr>
    <td width="36%" valign="top"><b>BTech, Computer Engineering</b><br /><sub>Ramrao Adik Institute of Technology, DY Patil University · YEAR to YEAR</sub></td>
    <td valign="top">Currently in my 4th semester. Add relevant coursework or your CGPA if you want.</td>
  </tr>
</table>

## 🔬 featured project: SkinScan

<p>
  <img src="https://img.shields.io/badge/status-in_progress-E5EE4E?style=for-the-badge&labelColor=0A0A0A" alt="Status: in progress" />
</p>

> SkinScan is a deep learning project that classifies dermatoscopic images of pigmented skin lesions. A transfer learning model based on EfficientNet-B0 is trained on the HAM10000 dataset, served through a FastAPI backend, and presented in a React and TypeScript web app. Users upload a lesion image and receive a predicted diagnosis, class confidence scores, and a Grad-CAM heatmap showing which image regions influenced the prediction.

The project covers the full machine learning lifecycle: data preparation, model training, quantitative evaluation on a held-out test set, automated testing, and public deployment. It is an educational and research prototype.

```mermaid
flowchart LR
    A[HAM10000<br/>10,015 images] --> B[Lesion-level<br/>train / val / test split]
    B --> C[EfficientNet-B0<br/>transfer learning]
    C --> D[FastAPI<br/>/predict]
    D --> E[React + TypeScript<br/>web app]
    C --> F[Grad-CAM<br/>heatmap]
    F --> E
    classDef dark fill:#0A0A0A,stroke:#A21517,color:#FFFFFF
    class A,B,C,D,E,F dark
```

### 🎯 main objective

The primary objective is to build and rigorously evaluate a classifier that distinguishes melanoma from other pigmented lesions, with an extension to the full seven-class task if time permits. Because melanoma is the most dangerous of these diagnoses, sensitivity for that class gets particular attention in evaluation.

- **Handle class imbalance.** Train with class-weighted loss and report macro-F1 and per-class recall, not accuracy alone.
- **Prevent data leakage.** Split the dataset by lesion identity rather than by image.
- **Stay interpretable.** Provide Grad-CAM visualizations for each prediction.
- **Ship a complete system.** Deliver a working full-stack app that covers data preparation through deployment.

### 🗂️ dataset

<details>
<summary><b>HAM10000 overview</b></summary>

- **Name:** HAM10000 (Human Against Machine with 10,000 training images)
- **Source:** Medical University of Vienna, Austria, and a private practice in Queensland, Australia
- **Size:** 10,015 dermatoscopic images at 600 × 450 pixels, centered on the lesion
- **Diagnostic confirmation:** histopathology for more than half of the cases; the rest confirmed by follow-up, expert consensus, or in-vivo confocal microscopy
- **Access:** [Kaggle](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000) (`kmader/skin-cancer-mnist-ham10000`), with the original release on [Harvard Dataverse](https://doi.org/10.7910/DVN/DBW86T)
- **License:** CC BY-NC-SA 4.0 (non-commercial, share-alike)

</details>

<details>
<summary><b>class distribution</b></summary>

- **Melanocytic nevi** (`nv`): 6,705 images
- **Melanoma** (`mel`): 1,113
- **Benign keratosis-like lesions** (`bkl`): 1,099
- **Basal cell carcinoma** (`bcc`): 514
- **Actinic keratoses and intraepithelial carcinoma** (`akiec`): 327
- **Vascular lesions** (`vasc`): 142
- **Dermatofibroma** (`df`): 115

Melanocytic nevi make up about two-thirds of all images, so the dataset is strongly imbalanced. Training uses class-weighted loss, and evaluation uses macro-averaged metrics.

</details>

**Data handling:** the dataset contains multiple images of the same lesion, so train, validation, and test splits are made by lesion ID. Demographic and skin-tone diversity is limited, which constrains how far the results can be generalized. An optional extension adds ISIC 2019 images after removing duplicates already in HAM10000.

**Citation:**

> Tschandl, P., Rosendahl, C., & Kittler, H. (2018). The HAM10000 dataset, a large collection of multi-source dermatoscopic images of common pigmented skin lesions. *Scientific Data*, 5, 180161.

### ⚙️ technology stack

<details>
<summary><b>full breakdown</b></summary>

- **Language:** Python
- **Deep learning:** PyTorch and torchvision for EfficientNet-B0 transfer learning
- **Explainability:** pytorch-grad-cam for Grad-CAM heatmaps
- **Data processing:** pandas, NumPy, Pillow
- **Evaluation:** scikit-learn for macro-F1, ROC-AUC, and confusion matrices
- **Backend:** FastAPI and Uvicorn, serving the `/predict` endpoint
- **Frontend:** React, TypeScript, Vite, and Tailwind CSS
- **Testing:** pytest for model and API; Vitest with React Testing Library for components
- **Deployment:** Docker; Render or Hugging Face Spaces for the API; Vercel or Netlify for the frontend
- **Development:** Windows, PowerShell, VS Code, Kaggle CLI, Git, and GitHub

</details>

### 📍 current status

The dataset archive (about 5.2 GB) is downloading through the Kaggle CLI. Next steps: extract the archive, verify that the metadata contains 10,015 records, build the lesion-level train, validation, and test split, and train a baseline model on HAM10000 alone.

### 📊 results

Results will be posted here after evaluation on the held-out test set, including melanoma recall, macro-F1, and the confusion matrix.

<p><sub>Educational and research prototype. Not intended for clinical use. HAM10000 is licensed under CC BY-NC-SA 4.0.</sub></p>

<p>
  <a href="https://github.com/gunjankhatri31/SKINSCAN_REPO"><img src="https://img.shields.io/badge/view_the_repo-A21517?style=for-the-badge" alt="View the repo" /></a>
</p>
