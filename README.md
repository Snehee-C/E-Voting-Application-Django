# E-Voting Application

A web-based voting system built with Django, HTML and CSS. Voters register, log in and cast a vote. Results are tallied and displayed automatically.

## Features

- Voter sign-up and login
- Polls with multiple choices, stored as `Question` and `Choice` models
- A voting page and a results page
- Notice board for announcements
- Contact form

## Run it

```bash
cd imapproject
pip install django
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000.

## Extras

- `snapshots of website/` has screenshots of every page
- `synopsis.pdf` and `evoting ppt.pptx` are the project report and slides

This was a course project, so it uses SQLite and Django's dev server. It is not hardened for real elections.
