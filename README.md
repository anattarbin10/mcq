# MCQ App

A Django web app that generates multiple-choice questions from text or a PDF, lets you take them as a test, and keeps a history of what you generated.

## Features

- Generate MCQs from pasted text or an uploaded PDF
- Take a quiz or timed test and see your results
- Download generated questions as a PDF
- History of past generations (with delete)
- User accounts: register, log in, profile

## Setup

```bash
git clone https://github.com/agnaey/mcq-1.git
cd mcq-1
python -m venv env
env\Scripts\activate        # Windows
# source env/bin/activate   # macOS / Linux
pip install -r requirements.txt

cd mcq_app
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/

## Pages

| URL | Page |
|-----|------|
| `/` | Landing page |
| `/generate/` | Generate MCQs |
| `/history/` | Past generations |
| `/test/` | Take a test |
| `/quiz/` | Quiz mode |
| `/profile/` | Your profile |
| `/about/` | About |

## Authors

- [agnaey](https://github.com/agnaey)
- [anattarbin10](https://github.com/anattarbin10)
