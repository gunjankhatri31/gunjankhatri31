<p align="center">
  <a href="https://github.com/gunjankhatri31"><img src="https://capsule-render.vercel.app/api?type=rounded&color=0:0A0A0A,100:A21517&height=220&section=header&text=GUNJAN%20KHATRI&fontSize=80&fontColor=FFFFFF&animation=fadeIn&fontAlignY=42&desc=AI%2FML%20Student%20%C2%B7%20Computer%20Engineering&descSize=24&descAlignY=64" width="100%" alt="Gunjan Khatri, AI/ML Student" /></a>
  <img src="https://readme-typing-svg.demolab.com?font=VT323&size=34&duration=2000&pause=1600&color=E5EE4E&background=0A0A0A&center=true&vCenter=true&width=854&height=64&lines=%3E+training+models%2C+one+epoch+at+a+time.;%3E+turning+raw+data+into+working+apps.;%3E+learning+by+building." width="100%" alt="Typing lines" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gunjan-khatri-29251b372"><img src="https://img.shields.io/badge/LinkedIn-A21517?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:gunjan2020khatri@gmail.com"><img src="https://img.shields.io/badge/Email-A21517?style=for-the-badge" alt="Email" /></a>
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
    "learning": "building a matching engine from scratch",
}
```

<details>
<summary><b>🌱 how I got here. click for the short version</b></summary>

- started learning Python
- built my first ML model
- started BTech in Computer Engineering at RAIT

</details>

## 🎓 education & experience

<table>
  <tr>
    <td width="36%" valign="top"><b>BTech, Computer Engineering</b><br /><sub>Ramrao Adik Institute of Technology, DY Patil University · Navi Mumbai</sub></td>
    <td valign="top">Currently in my 4th semester.</td>
  </tr>
</table>

## ⚡ featured project: matchsim

<p>
  <a href="https://matchsim-zeta.vercel.app"><img src="https://img.shields.io/badge/live_demo-A21517?style=for-the-badge" alt="Live demo" /></a>
  <a href="https://matchsim-api.onrender.com/docs"><img src="https://img.shields.io/badge/API_docs-A21517?style=for-the-badge" alt="API documentation" /></a>
  <a href="https://github.com/gunjankhatri31/matchsim"><img src="https://img.shields.io/badge/source_code-A21517?style=for-the-badge" alt="Source code" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/status-v1_complete-E5EE4E?style=for-the-badge&labelColor=0A0A0A" alt="Status: v1 complete" />
</p>

> matchsim is a stock exchange matching engine simulator. Orders are matched by price and then by arrival time, and every change is pushed to connected browsers in real time.

The engine is written in Python and tested with 20 automated tests, including randomized checks that the order book never crosses and that quantity is conserved. A FastAPI server exposes it over HTTP and WebSockets, and a React and TypeScript interface lets users place orders, cancel them, and watch the book and trade tape update live.

Matching logic runs at 568,746 orders/sec on one core. That figure measures the engine alone, without HTTP or WebSocket overhead.

### 🎯 highlights

- **Price-time priority.** Better prices fill first, and orders at the same price fill in arrival order.
- **Correctness tests.** 15 engine tests and 5 API tests, including a randomized test over 2,000 orders.
- **Real-time updates.** The WebSocket feed sends a full snapshot on connect, then a live update after every order or cancellation.
- **Deployed.** The API runs on Render and the interface runs on Vercel.

### ⚠️ limitations

- Orders are stored in memory, so the book resets when the server restarts or sleeps.
- There is no authentication, so anyone can cancel any order.
- It is a simulator, not a real exchange.

<p>
  <a href="https://github.com/gunjankhatri31/matchsim"><img src="https://img.shields.io/badge/view_the_repo-A21517?style=for-the-badge" alt="View the repo" /></a>
</p>

## 🔬 featured project: SkinScan

<p>
  <a href="https://skinscan-mu.vercel.app"><img src="https://img.shields.io/badge/live_demo-A21517?style=for-the-badge" alt="Live demo" /></a>
  <a href="https://skinscan-wm5g.onrender.com/docs"><img src="https://img.shields.io/badge/API_docs-A21517?style=for-the-badge" alt="API documentation" /></a>
  <a href="https://github.com/gunjankhatri31/skinscan"><img src="https://img.shields.io/badge/source_code-A21517?style=for-the-badge" alt="Source code" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/status-completed-E5EE4E?style=for-the-badge&labelColor=0A0A0A" alt="Status: completed" />
</p>

> SkinScan is a research prototype that estimates the probability that a pigmented skin lesion is melanoma. An EfficientNet-B0 classifier, trained on the HAM10000 dataset, is exported to ONNX and served through a FastAPI API. A React and TypeScript web app lets users upload a dermatoscopic image and see the melanoma probability, a flag at two decision thresholds, and a Grad-CAM heatmap.

The project covers the full machine learning lifecycle: lesion-level data splitting, model training, threshold selection on validation data, evaluation on a held-out test set, API tests, and public deployment. It is a research and educational prototype. It is not a medical device and must not be used for diagnosis or treatment decisions.

```mermaid
flowchart LR
    A[HAM10000<br/>10,015 images] --> B[Lesion-level<br/>train / val / test split]
    B --> C[EfficientNet-B0<br/>PyTorch training]
    C --> D[ONNX export<br/>+ Grad-CAM output]
    D --> E[FastAPI + ONNX Runtime<br/>/predict]
    E --> F[React + TypeScript<br/>web app]
    classDef dark fill:#0A0A0A,stroke:#A21517,color:#FFFFFF
    class A,B,C,D,E,F dark
```

### 🎯 main objective

The goal was to build and rigorously evaluate a classifier that distinguishes melanoma from all other lesion types in HAM10000. Melanoma is the most dangerous of these diagnoses, so sensitivity for that class gets particular attention in evaluation.

- **Handle class imbalance.** Train with class-weighted loss and report macro-F1 and melanoma sensitivity, not accuracy alone. On the test set, labelling every image benign would score 88.6% accuracy.
- **Prevent data leakage.** Split by lesion rather than by image, so all images of a lesion fall in the same split.
- **Stay interpretable.** Provide a Grad-CAM overlay for each prediction, and check where those overlays actually fall on melanomas.
- **Ship a complete system.** Deliver a working full-stack app, from data preparation through public deployment.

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

Melanocytic nevi make up about two-thirds of all images, so the dataset is strongly imbalanced. The project uses a binary task: melanoma versus all other categories.

</details>

**Data handling:** the dataset contains multiple images of the same lesion, so splits are assigned by lesion and stratified by diagnosis (seed 42). Train, validation, and test sets contain 5,230, 1,120, and 1,120 lesions respectively. Demographic and skin-tone diversity is limited, which constrains how far the results can be generalized.

**Citation:**

> Tschandl, P., Rosendahl, C., & Kittler, H. (2018). The HAM10000 dataset, a large collection of multi-source dermatoscopic images of common pigmented skin lesions. *Scientific Data*, 5, 180161.

### ⚙️ technology stack

<details>
<summary><b>full breakdown</b></summary>

- **Language:** Python
- **Deep learning:** PyTorch and torchvision for EfficientNet-B0 transfer learning, trained on a Kaggle T4 GPU
- **Model serving:** ONNX export with a parity check against the PyTorch model; ONNX Runtime for inference, so the API does not need PyTorch
- **Explainability:** Grad-CAM heatmaps from the final convolutional block
- **Data processing:** pandas, NumPy, Pillow
- **Evaluation:** scikit-learn for macro-F1, ROC-AUC, and confusion matrices
- **Backend:** FastAPI and Uvicorn, serving the `/predict` endpoint
- **Frontend:** React, TypeScript, Vite, and Tailwind CSS
- **Testing:** pytest for model and API; Vitest with React Testing Library for components
- **Deployment:** Render (API, free tier) and Vercel (web interface)
- **Development:** Windows, PowerShell, VS Code, Kaggle CLI, Git, and GitHub

</details>

### 📍 current status

Completed. Model training, threshold analysis, the FastAPI service, the web interface, and public deployment are all done. Open items are a review of Grad-CAM localization across a random sample of melanomas, and evaluation on an independent dataset.

### 📊 results

Evaluated on the held-out test set: 1,503 images from 1,120 lesions, including 172 melanomas.

| Threshold | Melanoma sensitivity | Melanoma precision | Benign lesions flagged | Macro-F1 |
|---|---|---|---|---|
| 0.50 (default) | 65.7% (113 of 172) | 47.5% (113 of 238) | 9.4% (125 of 1,331) | 0.740 |
| 0.23 (screening) | 87.2% (150 of 172) | 33.6% (150 of 447) | 22.3% (297 of 1,331) | 0.676 |

The screening threshold was chosen on the validation set before the test set was scored. The rule was the highest threshold whose validation melanoma sensitivity is at least 0.85. That target is a project choice, not a clinical standard. The 95% confidence interval for sensitivity at 0.23 is roughly 81% to 91%.

<details>
<summary><b>limitations</b></summary>

- At 0.23, about one in eight melanomas is missed, and about two in three melanoma flags are false alarms. Any screening use would need clinician review of every flag.
- The test set has only 172 melanomas, and results come from one data split and one training run. Variation across seeds has not been measured.
- Grad-CAM at 7 × 7 gives coarse localization. In three of five melanoma examples checked, the strongest response lay off the main lesion.
- HAM10000 has limited skin-tone and demographic diversity. The model has not been tested on other populations, imaging devices, or clinical settings, and it has not been evaluated on an independent dataset.

</details>

Full training history, metrics, and the threshold sweep are in the repo under `results/`.

<p><sub>Educational and research prototype. Not a medical device and not intended for clinical use. HAM10000 is licensed under CC BY-NC-SA 4.0.</sub></p>

<p>
  <a href="https://github.com/gunjankhatri31/skinscan"><img src="https://img.shields.io/badge/view_the_repo-A21517?style=for-the-badge" alt="View the repo" /></a>
</p>
