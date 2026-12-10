# Project Management Dashboard

A beginner-friendly full-stack project using HTML, CSS, JavaScript, Python Flask and MySQL.

## Requirements
- Python 3.10+
- MySQL Server
- VS Code (recommended)

## Setup

1. Extract this ZIP file.
2. Open the extracted `project_management_dashboard` folder in VS Code.
3. In MySQL Workbench, open and execute `database.sql`.
4. Open `database.py` and replace `YOUR_MYSQL_PASSWORD` with your MySQL root password.
   You can alternatively set DB_HOST, DB_USER, DB_PASSWORD and DB_NAME environment variables.
5. Open a terminal in the project folder and run:

   ```bash
   python -m venv venv
   ```

6. Activate the environment:

   Windows PowerShell:
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

   Windows Command Prompt:
   ```cmd
   venv\Scripts\activate
   ```

7. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

8. Start the app:

   ```bash
   python app.py
   ```

9. Open http://127.0.0.1:5000 in your browser.

## Features
- Dashboard statistics
- Create, edit and delete projects
- Create and delete tasks
- Update task status
- Project completion progress
- MySQL persistence
- Responsive layout

## Notes
- Start MySQL Server before starting Flask.
- Keep `app.py`, `database.py`, `templates/` and `static/` in the same project folder.
- This is a learning/demo application. Add authentication, authorization, CSRF protection and production configuration before public deployment.
- Flask debug mode is for local development only.
