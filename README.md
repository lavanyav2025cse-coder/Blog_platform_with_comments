Blog Platform with Comments
A beginner-friendly full-stack blogging app built with Flask, SQLite, HTML, CSS and SQLAlchemy.

Features
User registration, login and logout
Password hashing
Create, edit and delete your own blog posts
View posts from all users
Add comments while logged in
Delete your own comments (post authors can also moderate comments)
SQLite database created automatically
Run locally
Install Python 3.10 or newer.

Open this folder in VS Code.

Create and activate a virtual environment:

Windows PowerShell

py -m venv venv
.\venv\Scripts\Activate.ps1
Install packages:

pip install -r requirements.txt
Start the app:

python app.py
Open http://127.0.0.1:5000 in your browser.

The blog.db SQLite database is created automatically in the Flask instance folder on first run.

Project structure
blog_platform/
├── app.py
├── requirements.txt
├── README.md
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── auth.html
│   ├── post_form.html
│   └── post.html
└── static/
    └── style.css
Notes
Change SECRET_KEY before deploying publicly.
This starter project uses SQLite for simple local setup. For production, add CSRF protection, stronger validation, rate limiting and a production database.
