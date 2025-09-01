# 📝 Flask-Todo App

A simple **To-Do List web application** built with **Flask** and **SQLite**.  
Add, update, delete, and view tasks dynamically using **Jinja2 templates** and **Bootstrap 5**.

---

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Flask](https://img.shields.io/badge/Flask-2.3-green)
![SQLite](https://img.shields.io/badge/Database-SQLite-lightgrey)

---

## 🎮 Features

- Add tasks with **title** and **description**  
- Update existing tasks  
- Delete tasks  
- View all tasks in a table  
- Prevent blank task submissions  

---

## ▶️ Running the App

1. **Clone the repository:**
```bash
git clone https://github.com/soumyacodes13/flask-todo.git
cd flask-todo
```
## Running the App:
1. Clone the repository:
   ```
   git clone https://github.com/soumyacodes13/flask-todo.git
   cd flask-todo
   ```
2. Create a virtual environment (optional but recommended):
   ```
   python -m venv env
   env\Scripts\activate      # Windows
   source env/bin/activate   # Linux/Mac
   ```
3. Install dependencies:
   ```
   pip install Flask Flask-SQLAlchemy
   ```
4. Run the application:
   ```
   python app.py
   ```
5. Open in your browser:
   ```
   http://localhost:8000
   ```

## Usage:
• Enter Title and Description and click Submit to add a task.
• Click Update to edit a task.
• Click Delete to remove a task.

Project Structure:
```
flask-todo/
├── app.py            # Main Flask application
├── somo.db           # SQLite database
├── templates/        # HTML templates
│   ├── base.htm
│   ├── index.htm
│   └── update.htm
└── static/           # Optional CSS/JS files
```

## Requirements:
- Python 3.x
- Flask
- Flask-SQLAlchemy
- No additional libraries needed

## Future Improvements:
- Add search functionality backend.
- Implement user authentication for multiple users.
- Track task completion status.

## Author:
Developed by [Soumyajit](https://github.com/soumyacodes13)

## Source Code Example:

```python
@app.route("/", methods=["GET", "POST"])
def add():
    if request.method == 'POST':
        title = request.form['title']
        desc = request.form['desc']
        if title:
            todo = Todo(title=title, desc=desc)
            db.session.add(todo)
            db.session.commit()
    allTodo = Todo.query.all()
    return render_template('index.htm', allTodo=allTodo)
```
