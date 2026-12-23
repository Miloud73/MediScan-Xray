# MediScan AI 🩻

**AI-assisted pneumonia detection from chest X-ray images**

MediScan AI is an academic web application developed to explore the use of deep learning for pneumonia detection from chest radiographs. It combines a ResNet18-based binary image-classification model with a web interface for submitting X-ray images, viewing analysis results, and managing patient analysis records.

> **Important:** MediScan AI is a research and educational prototype. It is not a medical device and does not provide a confirmed diagnosis. Its outputs must not replace the assessment of a qualified healthcare professional.

---

## Table of contents

- [Overview](#overview)
- [Website pages](#website-pages)
- [Screenshots](#screenshots)
- [Main features](#main-features)
- [AI models](#ai-models)
- [Technology stack](#technology-stack)
- [Application workflow](#application-workflow)
- [Project structure](#project-structure)
- [Installation and setup](#installation-and-setup)
- [Research context and limitations](#research-context-and-limitations)
- [Future work](#future-work)
- [Authors](#authors)

## Overview

The main classification task predicts one of two classes:

- **Normal**
- **Pneumonia**

The application also includes an auxiliary multi-label alert module inspired by the CheXpert project. It can flag possible additional abnormalities. These alerts are indicative only and have not been clinically validated.

## Website pages

MediScan AI is organised into several pages to support the user journey, from discovering the project to submitting an X-ray and reviewing the result.

### 1. Home page

The home page is the main entry point to MediScan AI. It introduces the application and its purpose: exploring AI-assisted analysis of chest X-ray images. It provides navigation to the analysis and information pages.

### 2. Analyze page

The Analyze page is the main workspace for submitting a chest X-ray image. The user can provide the required patient information and upload an image for processing. The backend then performs the configured preprocessing and model inference.

### 3. Analysis result page

After processing, the result page presents the chest X-ray and the output returned by the AI system. Depending on the result, the interface displays the Normal/Pneumonia classification or an indicative alert about a possible additional pulmonary abnormality. Patient information and recommendations are also displayed. A report-download option is available where configured.

### 4. About page

The About page provides information about MediScan AI, its academic purpose, and its use of artificial intelligence for chest-radiograph analysis.

### 5. Contact page

The Contact page provides the website's contact information or contact interface, allowing visitors to get in touch with the project team.

### 6. Authentication pages

The application includes user registration and login. Authenticated access is used to protect analysis features and account-specific functionality. Authentication uses JSON Web Tokens (JWT).

### 7. Admin dashboard

The administrator dashboard provides an overview of application activity. It includes:

- Total number of analyses.
- Diagnostic counts for pneumonia, other abnormalities, and normal results.
- User statistics, including gender distribution and average age, where those data are available.
- Charts summarising diagnostic and demographic information.
- A table of analysed patients and their results.
- A table of registered users.

## Screenshots

### Analysis result — possible pulmonary abnormality alert

The result interface displays the X-ray image, patient information, the alert returned by the auxiliary module, and recommendations. The alert is indicative and is not a confirmed diagnosis.

![MediScan AI analysis result](docs/screenshots/analysis-result.png)

### Administrator dashboard

The dashboard presents diagnostic statistics, charts, patient analysis records, and registered user information.

![MediScan AI administrator dashboard](docs/screenshots/admin-dashboard.webp)

> Before making the repository public, use screenshots with test or anonymised data. Do not publish real patient information, private account details, or personal email addresses without permission.

## Main features

- Chest X-ray image upload and analysis.
- ResNet18-based binary classification: Normal or Pneumonia.
- Indicative auxiliary alerts for possible additional abnormalities.
- Display of patient information and analysis results.
- User registration, login, and protected access.
- Administrator dashboard with statistics, charts, patient records, and user information.
- Analysis report download, where configured in the application.

## AI models

### Main classifier: ResNet18

The primary model is based on **ResNet18** and is used for binary classification of chest X-ray images into Normal and Pneumonia categories. The model is implemented with PyTorch and its trained weights are loaded by the backend for inference.

### Auxiliary multi-label alert module

An additional multi-label module, inspired by the CheXpert project, can signal the possible presence of other abnormalities. Its output is intended as an alert for further professional review. It is not a definitive diagnosis and is not presented as a clinically validated model.

## Technology stack

| Component | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Python, Django, Django REST Framework |
| Deep learning | PyTorch, ResNet18 |
| Database | SQLite |
| Authentication | JSON Web Tokens (JWT) |

## Application workflow

1. The user signs in to the application.
2. The user opens the Analyze page and submits a chest X-ray with the required patient information.
3. The backend receives the image and applies the configured preprocessing.
4. The auxiliary module may return an indicative alert about a possible additional abnormality.
5. The ResNet18 classifier performs the Normal/Pneumonia classification.
6. The frontend displays the analysis result and relevant recommendations.
7. Analysis records can be viewed through the administrator dashboard.

## Project structure

The following is an example structure. Update the folder names to match the actual repository before publishing:

```text
MediScan-AI/
├── frontend/                 # Next.js application
├── backend/                  # Django REST API
├── models/                   # Model checkpoints, if permitted to distribute
├── docs/
│   └── screenshots/
│       ├── analysis-result.png
│       └── admin-dashboard.webp
├── README.md
└── .gitignore
```

## Installation and setup

The exact commands and environment variables depend on the repository configuration. Check the `requirements.txt`, `package.json`, and backend settings for the precise dependencies and configuration.

### Prerequisites

- Python (version supported by the backend dependencies)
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

Activate the environment:

**Windows**

```bash
venv\\Scripts\\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

Install dependencies, apply migrations, and start the development server:

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### 3. Set up the frontend

Open a separate terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open the local frontend URL displayed by the development server (commonly `http://localhost:3000`). Configure the frontend API URL and backend settings for your environment.

### 4. Configure the model

Place the trained ResNet18 checkpoint in the location expected by the backend configuration. The exact path depends on the implementation. Large model files may be kept outside GitHub and downloaded separately when permitted by the relevant dataset and model terms.

### Security notes

- Do not commit `.env` files, passwords, secret keys, access tokens, or private credentials.
- Do not commit real patient images or identifiable patient information.
- Review the model and dataset terms before redistributing weights or data.
- Use anonymised demonstration accounts and records in public screenshots.

## Research context and limitations

MediScan AI was developed as part of an academic project on deep learning for pneumonia detection from chest radiographs. The work explores convolutional neural networks, transfer learning, image preprocessing, model inference, and integration of an AI model into a web-based application.

The application is a software demonstration and research prototype. Performance on public datasets does not establish clinical safety, generalisability, or suitability for real-world diagnosis. Further reproducibility studies, independent external validation, and clinical evaluation are required.

## Future work

- Improve experimental reproducibility and evaluate model robustness.
- Audit potential overlap and duplicate images across datasets.
- Evaluate generalisation on independent external datasets.
- Study calibration and reduction of false-negative predictions.
- Explore explainability methods such as Grad-CAM.
- Improve documentation and release research code and evaluation splits where licensing permits.

## Authors

- **Miloud Bendjedda**
- **Mustapha Benhafsa**

Djilali Liabes University, Sidi Bel Abbes, Algeria.

## License and data

No license is specified in this repository yet. Unless a license is added, reuse and redistribution are not automatically granted. The datasets used for research are subject to their respective terms and licenses; this repository does not claim ownership of those datasets.

---

**MediScan AI — Exploring AI-assisted analysis of chest radiographs.**
