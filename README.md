# 🛡️ Policy Conflict & Staleness Detector

## Overview

Policy Conflict & Staleness Detector is a Flask-based web application that analyzes organizational policy documents and detects:

- Conflicting policies
- Redundant policy statements
- Outdated (stale) policies
- Policy relationships

The application provides an interactive dashboard, policy health score, relationship graph, and downloadable PDF report.

---

# Features

- Upload multiple policy files
- Automatic statement extraction
- Conflict detection
- Redundancy detection
- Staleness detection
- Policy relationship graph
- Dashboard with statistics
- PDF report generation

---

# Tech Stack

Backend
- Python
- Flask

Frontend
- HTML
- CSS
- JavaScript
- Bootstrap

Libraries
- spaCy
- NetworkX
- Pandas
- ReportLab
- python-dateutil

---

# Prerequisites

Before running the project, install:

- Python 3.10 or later
- pip

Verify installation:

```bash
python --version
pip --version
```

---

# Clone Repository

```bash
git clone https://github.com/<your-github-username>/policy-conflict-detector.git

cd policy-conflict-detector
```

---

# Create Virtual Environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux/macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Install spaCy Model

```bash
python -m spacy download en_core_web_sm
```

This model is required for policy statement parsing.

---

# Run the Application

```bash
python app.py
```

If successful, Flask will start and display something similar to:

```
Running on http://127.0.0.1:5000
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

# How to Use

1. Open the application in your browser.
2. Upload one or more policy `.txt` files.
3. Click **Analyze Policies**.
4. Wait for the analysis to complete.
5. View:
   - Dashboard
   - Conflict report
   - Redundancy report
   - Staleness report
   - Policy relationship graph
6. Download the generated PDF report.

---

# Sample Policy Files

Sample policy documents are available inside the repository.

Use the files in the sample data folder to test the application immediately after installation.

---

# Project Structure

```
policy-conflict-detector/

│── app.py
│── requirements.txt
│── README.md
│
├── parser/
├── detector/
├── graph/
├── report/
├── static/
├── templates/
└── sample_data/
```

---

# Detection Logic

## Conflict Detection

A conflict exists when:

- Topic is the same
- Action is the same
- Polarity is opposite

Example

```
Passwords must be changed every 90 days.

Passwords must not be changed.
```

---

## Redundancy Detection

A redundancy exists when:

- Topic matches
- Action matches
- Polarity matches

---

## Staleness Detection

A policy is stale if:

- Last review date is older than 18 months
- Review date is missing
- Deprecated technologies are referenced

---

# Output

The application generates:

- Dashboard
- Policy statistics
- Relationship graph
- PDF report

---

# Troubleshooting

## spaCy model not found

Run:

```bash
python -m spacy download en_core_web_sm
```

---

## Missing dependencies

Run:

```bash
pip install -r requirements.txt
```

---

## Flask does not start

Ensure the virtual environment is activated before running:

```bash
python app.py
```

---

# Future Improvements

- PDF and DOCX support
- Semantic conflict detection
- User authentication
- Version comparison
- Cloud deployment

---

# License

Developed for educational and hackathon purposes.
