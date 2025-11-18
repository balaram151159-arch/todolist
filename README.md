Simple Flask To-Do List Application
This project is a straightforward, full-stack web application built using the Flask micro-framework in Python. 
It demonstrates foundational web development concepts, including routing, template rendering, and database management using SQLAlchemy.

✨ Features
Create: Add new tasks to the list.

Read: View all tasks, ordered by creation date.

Update: Mark tasks as completed or incomplete with a simple toggle button.

Delete: Remove tasks permanently from the list.

Database: Uses SQLite via Flask-SQLAlchemy for persistence.

🚀 Installation and Setup
Follow these steps to get a local copy of the project running on your machine.

Prerequisites
Python 3.x

pip (Python package installer)

Steps
Clone the Repository

Bash

git clone https://github.com/YOUR_USERNAME/flask-todo-app.git
cd flask-todo-app
Create and Activate a Virtual Environment It's best practice to isolate your project dependencies.

macOS/Linux:

Bash

python3 -m venv venv
source venv/bin/activate
Windows (Command Prompt/PowerShell):

Bash

python -m venv venv
.\venv\Scripts\activate
Install Dependencies Install the required Python libraries listed in requirements.txt.

Bash

pip install -r requirements.txt
# or: pip install Flask Flask-SQLAlchemy
Run the Application The database file (todo.db) will be automatically created when the application starts for the first time, based on the model defined in app.py.

Bash

python app.py
Access the App Open your web browser and navigate to:

http://127.0.0.1:5000/
📚 Technologies Used
Python

Flask (Web Framework)

Flask-SQLAlchemy (ORM for database interactions)

SQLite (Lightweight database)

HTML/Jinja2 (Templating)

🧑‍💻 Project Structure
flask-todo-app/
├── venv/                   # Virtual Environment
├── app.py                  # Main Flask application, routes, and database model
├── requirements.txt        # Project dependencies
├── todo.db                 # SQLite database file (ignored by Git)
└── templates/
    └── index.html          # HTML template for the To-Do list UI
📝 Next Steps (Potential Improvements)
For advanced development or self-study, consider adding these features:

Authentication: Implement user login/logout so each user has their own list.

Styling: Integrate a CSS framework like Bootstrap or Tailwind CSS for a better UI.

Editing: Add an "Edit" feature to modify the content of existing tasks.

Deployment: Deploy the application to a cloud platform (e.g., Heroku, Render, or AWS).

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
