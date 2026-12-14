# Flask Sports Register (`v1.0`)

A lightweight web application built with **Python**, **Flask**, and **Jinja2** templates for handling student sports registration.

## Features
- **Sports Selection Form:** Clean registration interface allowing users to enter their name and choose a sport.
- **Server-Side Validation:** Validates submitted inputs and renders dedicated `success` or `failure` feedback views.
- **Modular Templates:** Uses Jinja2 template inheritance (`layout.html`) for consistent page structure.

## Project Structure
```text
froshims/
├── app.py
├── .gitignore
└── templates/
    ├── layout.html
    ├── index.html
    ├── Sucsess.html
    └── failure.html
