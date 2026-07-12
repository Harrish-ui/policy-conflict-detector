# 🛡️ Policy Conflict & Staleness Detector

A Flask-based web application that analyzes organizational policy documents to automatically detect **policy conflicts**, **redundant policy statements**, and **stale (outdated) policies**. The application provides an interactive dashboard, relationship graph, policy health score, and downloadable PDF report to simplify policy governance.

---

## ✨ Features

- Upload multiple policy text files
- Automatic policy statement extraction
- Conflict detection
- Redundancy detection
- Staleness detection
- Interactive dashboard
- Policy relationship graph
- Policy Health Score
- Downloadable PDF report

---

## 🛠️ Technology Stack

### Backend
- Python
- Flask

### Frontend
- HTML
- CSS
- JavaScript

### Libraries
- spaCy
- NetworkX
- ReportLab
- python-dateutil

---

## 📁 Project Structure

```
policy-conflict-detector/
│
├── app.py
├── analysis.py
├── requirements.txt
│
├── parser/
├── detector/
├── graph/
├── report/
├── static/
├── templates/
│
└── sample_data/
```

---

# Installation

## 1. Clone the repository

```bash
git clone https://github.com/<your-github-username>/policy-conflict-detector.git

cd policy-conflict-detector
```

Replace `<your-github-username>` with your GitHub username.

---

## 2. Create a virtual environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

---

## 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Install the spaCy language model

```bash
python -m spacy download en_core_web_sm
```

---

## 5. Run the application

```bash
python app.py
```

---

## 6. Open the application

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

# How to Use

1. Launch the application.
2. Upload one or more policy `.txt` files.
3. Click **Analyze Policies**.
4. Wait for the analysis to complete.
5. View:
   - Dashboard
   - Conflict Analysis
   - Redundancy Analysis
   - Staleness Analysis
   - Policy Relationship Graph
6. Download the generated PDF report.

---

# Detection Logic

## Conflict Detection

A conflict is detected when two policy statements have:

- Same Topic
- Same Action
- Opposite Polarity

Example:

```
Passwords must be changed every 90 days.

Passwords must not be changed every 90 days.
```

---

## Redundancy Detection

A redundancy is detected when two policy statements have:

- Same Topic
- Same Action
- Same Polarity

---

## Staleness Detection

A policy is marked as stale when:

- It has not been reviewed for more than **18 months**
- The review date is missing
- It references deprecated technologies

---

# Application Output

The application generates:

- Dashboard
- Policy Statistics
- Policy Health Score
- Conflict Report
- Redundancy Report
- Staleness Report
- Policy Relationship Graph
- PDF Report

---

# Example Workflow

```
Upload Policy Files
          │
          ▼
Statement Extraction
          │
          ▼
Conflict Detection
          │
          ▼
Redundancy Detection
          │
          ▼
Staleness Detection
          │
          ▼
Relationship Graph
          │
          ▼
Dashboard & PDF Report
```

---

# Troubleshooting

### ModuleNotFoundError

Install the project dependencies again:

```bash
pip install -r requirements.txt
```

---

### spaCy Model Missing

Run:

```bash
python -m spacy download en_core_web_sm
```

---

### Flask Application Does Not Start

Ensure the virtual environment is activated before running:

```bash
python app.py
```

---

# Future Enhancements

- Support PDF and DOCX policy documents
- Semantic policy conflict detection
- Version comparison
- User authentication
- Enterprise document management integration

---

# License

This project was developed for educational and hackathon purposes.
