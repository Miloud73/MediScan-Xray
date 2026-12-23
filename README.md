# MediScan AI 🩻

**AI-assisted pneumonia detection from chest X-ray images**

MediScan AI is an academic web application developed to explore the use of deep learning for pneumonia detection from chest radiographs. It combines a ResNet18-based binary image-classification model with a web interface for submitting X-ray images, viewing model outputs, and managing patient analysis records.

> **Research prototype — not for clinical use.** MediScan AI does not provide a medical diagnosis. Its outputs may be incorrect and must not replace assessment by a qualified healthcare professional.

## Overview

The main classification task predicts one of two classes:

- **Normal**
- **Pneumonia**

The application also includes an auxiliary multi-label alert module, inspired by the CheXpert project, which can flag possible additional abnormalities. These alerts are indicative only; this auxiliary module has not been clinically validated and should not be interpreted as a confirmed diagnosis.

## Features

- Upload and analyse chest X-ray images through a web interface.
- Run local PyTorch inference with a ResNet18 model.
- Display the predicted class and associated confidence score.
- Show an auxiliary alert when another possible pulmonary abnormality is flagged.
- Record patient information associated with an analysis.
- Provide authenticated user access using JWT.
- Provide an administrator dashboard with application statistics, diagnostic summaries, patient analysis records, and user information.
- Download an analysis report, where configured in the application.

## Screenshots

### Chest X-ray analysis result

The result page displays the chest X-ray, patient information, the analysis outcome, and an indicative recommendation when a possible additional abnormality is flagged.

![MediScan AI analysis result](docs/screenshots/analysis-result.png)

### Administrator dashboard

The dashboard provides diagnostic statistics and visual summaries, together with patient analysis records and user information.

![MediScan AI administrator dashboard](docs/screenshots/admin-dashboard.webp)

## Technology stack

| Part | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Python, Django, Django REST Framework |
| Deep learning | PyTorch, ResNet18 |
| Database | SQLite |
| Authentication | JSON Web Tokens (JWT) |

## High-level workflow

1. An authenticated user opens the analysis page and submits a chest X-ray image.
2. The backend receives the image and applies the required preprocessing.
3. The auxiliary module may generate an indicative alert about possible additional abnormalities.
4. The ResNet18 classifier predicts **Normal** or **Pneumonia**.
5. The application returns the result to the frontend for display.
6. The analysis information can be made available in the administrator dashboard.

## Repository structure

The following is an example structure. Adjust the directory names to match the actual repository:

```text
MediScan-AI/
├── frontend/                 # Next.js application
├── backend/                  # Django REST API
├── models/                   # Model checkpoints (if permitted to distribute)
├── docs/
│   └── screenshots/
│       ├── analysis-result.png
│       └── admin-dashboard.webp
├── README.md
└── .gitignore
```

## Setup

The exact commands and environment variables depend on the current repository configuration. The following is a general setup outline; check the `requirements.txt`, `package.json`, and backend settings in your repository for the precise dependencies and configuration.

### Prerequisites

- Python (use the version supported by the backend dependencies)
- Node.js and npm
- Git

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

### 2. Set up the backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

Install the backend dependencies and apply database migrations:

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### 3. Set up the frontend

In a separate terminal, from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open the local frontend URL shown by the development server (commonly `http://localhost:3000`). Configure the frontend API URL and backend settings according to your environment.

### 4. Model checkpoint and configuration

Place the trained ResNet18 checkpoint in the location expected by the backend configuration. Model weights may be excluded from GitHub if they are large or subject to dataset or licensing restrictions. Do not commit credentials, secret keys, private patient information, or production database files.

## Research context

MediScan AI was developed as part of an academic project on deep learning for pneumonia detection from chest radiographs. The work explores convolutional neural networks, transfer learning, image preprocessing, model inference, and integration of an AI model into a web-based application.

The application is a software demonstration and research prototype. Performance on public datasets does not establish clinical safety, generalisability, or suitability for real-world diagnosis. Further reproducibility studies, external validation, and clinical evaluation are required.

## Future work

- Improve experimental reproducibility and evaluate model robustness.
- Audit potential overlap and duplicate images across datasets.
- Evaluate generalisation on independent external datasets.
- Study calibration and false-negative reduction.
- Explore explainability methods such as Grad-CAM.
- Improve documentation and make the research code and evaluation splits available where licensing permits.

## Authors

- **Miloud Bendjedda**
- **Mustapha Benhafsa**

Djilali Liabes University, Sidi Bel Abbes, Algeria.

## Acknowledgements

The authors acknowledge the academic guidance and support received during the development of this project.

## License and data

No license is specified in this repository yet. Unless a license is added, reuse and redistribution are not automatically granted. The datasets used for research are subject to their respective terms and licenses; this repository does not claim ownership of those datasets.

---

**MediScan AI — Exploring AI-assisted analysis of chest radiographs.**
