# CV Generator (Django Project)

A Django web application that allows users to create, store, and download professional resumes as PDF files.

---

## 🚀 Features

- Create CV profile using a web form
- Store multiple profiles
- View saved profiles
- Generate downloadable PDF resume
- PDF generation using `pdfkit` and `wkhtmltopdf`

---

## 🛠 Tech Stack

- Python
- Django 5.x
- SQLite3
- pdfkit
- wkhtmltopdf

---

## 📂 Project Structure

```
mysite/
│
├── mysite/                # Django project settings
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── pdf/                   # Django app
│   ├── migrations/
│   ├── templates/
│   │   └── pdf/
│   │       ├── accept.html
│   │       ├── list.html
│   │       └── resume.html
│   ├── models.py
│   ├── views.py
│   ├── admin.py
│   └── apps.py
│
├── db.sqlite3
├── manage.py
└── requirements.txt
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/django-cv-generator.git
cd django-cv-generator
```

---

### 2️⃣ Complete Setup (Copy & Paste Below)

#### 🔹 Windows

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

#### 🔹 Mac / Linux

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

---

## 📌 wkhtmltopdf Requirement

Download and install:

https://wkhtmltopdf.org/downloads.html

Make sure it is added to your system PATH.

---

## 🌐 Access the App

After running the server, open:

```
http://127.0.0.1:8000/
```

---

## 📄 How It Works

1. User fills in CV details.
2. Data is saved in SQLite database.
3. User can view saved profiles.
4. Resume is converted into PDF using `pdfkit`.
5. PDF is generated and returned as downloadable file.

---

