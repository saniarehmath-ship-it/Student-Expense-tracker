# Student Expense Tracker

A beginner-friendly Python Flask minor project that helps students record daily expenses and understand their spending.

## Features
- Add an expense with title, amount, category and date.
- View all saved expenses.
- See total spending.
- View spending grouped by category.
- Delete an expense.
- Store data locally using SQLite.

## Requirements
- Python 3.10 or newer
- Internet connection for installing Flask (not needed to run after installation)

## Run on Windows (PowerShell)

1. Extract the ZIP file.
2. Open the extracted `student_expense_tracker` folder.
3. Click the folder address bar, type `powershell`, and press Enter.
4. Create a virtual environment:

   ```powershell
   python -m venv venv
   ```

5. Activate it:

   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

   If PowerShell blocks activation, use Command Prompt instead and run:

   ```cmd
   venv\Scripts\activate.bat
   ```

6. Install Flask:

   ```powershell
   python -m pip install -r requirements.txt
   ```

7. Start the application:

   ```powershell
   python app.py
   ```

8. Open this address in your browser:

   `http://127.0.0.1:5000`

The SQLite database file `expenses.db` is created automatically the first time the app runs.

## Upload to GitHub

1. Create a new repository on GitHub.
2. Extract this ZIP file.
3. Open PowerShell inside the extracted project folder.
4. Run these commands one at a time:

   ```powershell
   git init
   git add .
   git commit -m "Initial Student Expense Tracker project"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```

Replace the remote URL with your own GitHub repository URL.

## Project structure

```text
student_expense_tracker/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── templates/
│   └── index.html
└── static/
    └── style.css
```

## Note
This is a local academic demo, not a production finance application. The database is stored on the computer where the app runs. Do not enter sensitive financial or personal information.
