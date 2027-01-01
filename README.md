# Flask_intro


# Flask Task Master

A lightweight task management web application built with Python, Flask, SQLAlchemy, SQLite and Jinja2.

## Overview

Flask Task Master is a full-stack CRUD application designed to demonstrate Python backend development, database integration, server-side rendering and task management.

## Features

- Create new tasks
- View existing tasks
- Update task content
- Delete tasks
- Display task creation dates
- Persistent SQLite database storage
- Dynamic HTML rendering using Jinja2
- Simple CSS-based user interface

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| SQLAlchemy | Object-relational mapping |
| SQLite | Database |
| Jinja2 | HTML template engine |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| Git and GitHub | Version control |

## Project Structure

```text
Flask_intro/
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
├── LICENSE
├── instance/
│   └── test.db
├── static/
│   └── css/
│       └── main.css
└── templates/
    ├── base.html
    ├── index.html
    └── update.html
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Avishgit700/Flask_intro.git
cd Flask_intro
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Linux and macOS:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Initialise the database

```bash
python -m flask --app app shell
```

Inside the Flask shell:

```python
from app import db
db.create_all()
exit()
```

### 6. Run the application

```bash
python app.py
```

Open the application in your browser:

http://127.0.0.1:5000/

## Application Routes

| Method | Route | Description |
|---|---|---|
| GET | / | Display all tasks |
| POST | / | Create a new task |
| POST | /delete/&lt;id&gt; | Delete a task |
| GET | /update/&lt;id&gt; | Display the update form |
| POST | /update/&lt;id&gt; | Update an existing task |

## Database Model

| Field | Type | Description |
|---|---|---|
| id | Integer | Primary key |
| content | String | Task description |
| date_created | DateTime | Task creation timestamp |

## Development Roadmap

- [x] Flask application setup
- [x] SQLite database integration
- [x] SQLAlchemy models
- [x] Jinja2 templates
- [x] Create and read tasks
- [x] Delete tasks
- [x] Implement update route and template
- [x] GitHub integration
- [ ] Verify update functionality
- [ ] Flask-Migrate and Alembic
- [ ] Task completion status
- [ ] Task priority and due dates
- [ ] Search and filtering
- [ ] REST API development
- [ ] Flask Blueprints
- [ ] User authentication
- [ ] PostgreSQL integration
- [ ] Automated testing with Pytest
- [ ] Docker containerisation
- [ ] Cloud deployment

## Security and Configuration

The local database, virtual environment, environment variables and Python cache files are excluded from version control.

The Flask development server is intended for local development only.

## Author

**Avish Kunwar**

Software Developer | Full-Stack Development | Python | AI & Machine Learning

GitHub: https://github.com/Avishgit700

## License

This project is licensed under the MIT License.
See the LICENSE file for details.
