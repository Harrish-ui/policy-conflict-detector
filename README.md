# Installation

## 1. Clone the repository

```bash
git clone https://github.com/<your-github-username>/policy-conflict-detector.git

cd policy-conflict-detector
```

Replace `<your-github-username>` with your GitHub username.

---

## 2. Install Python

This project is tested with **Python 3.11**.

Download Python 3.11 from:
https://www.python.org/downloads/

---

## 3. Create a virtual environment

### Windows

```bash
py -3.11 -m venv venv

venv\Scripts\activate
```

### Linux / macOS

```bash
python3.11 -m venv venv

source venv/bin/activate
```

---

## 4. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 5. Install the spaCy language model

```bash
python -m spacy download en_core_web_sm
```

---

## 6. Run the application

```bash
python app.py
```

---

## 7. Open the application

Open your browser and visit:

```
http://127.0.0.1:5000
```
