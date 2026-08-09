# 📋 Task Management System

A full-stack Task Management System built with **Python** and **Django**, allowing users to register, log in, and manage their personal tasks through a clean, modern interface.

## 🚀 Features

- **User Authentication** — Secure registration, login, and logout functionality
- **Task CRUD Operations** — Create, edit, update, and delete tasks
- **Task Status Tracking** — Mark tasks as Pending, In Progress, or Completed
- **User-Specific Data** — Each user can only view and manage their own tasks
- **Django Admin Panel** — Manage users and tasks through Django's built-in admin interface
- **Responsive UI** — Modern, custom-styled interface with smooth animations and status badges

## 🛠️ Tech Stack

- **Backend:** Python, Django (MVT Architecture, Django ORM)
- **Database:** SQLite (development)
- **Frontend:** HTML, CSS, JavaScript
- **Authentication:** Django's built-in authentication system

## 📂 Project Structure

```
task-management-system/
├── taskmanager/        # Project settings and URLs
├── tasks/               # Main app: models, views, urls
├── templates/            # HTML templates
│   ├── registration/     # Login & signup pages
│   └── tasks/             # Task list & form pages
├── manage.py
└── requirements.txt
```

## ⚙️ Setup Instructions

1. Clone the repository
   ```bash
   git clone https://github.com/Vivek-sandilya18/task-management-system.git
   cd task-management-system
   ```

2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate      # Windows
   source venv/bin/activate   # macOS/Linux
   ```

3. Install dependencies
   ```bash
   pip install django
   ```

4. Run migrations
   ```bash
   python manage.py migrate
   ```

5. Create a superuser (for admin access)
   ```bash
   python manage.py createsuperuser
   ```

6. Run the development server
   ```bash
   python manage.py runserver
   ```

7. Visit `http://127.0.0.1:8000/` in your browser

## 🔑 Key Concepts Demonstrated

- Django MVT (Model-View-Template) architecture
- Django ORM for database interaction
- User authentication with `login_required` decorator
- CSRF protection on all forms
- Per-user data isolation using `ForeignKey` relationships
- Django admin customization

## 📌 Future Improvements

- Migrate database to PostgreSQL for production
- Add task due dates and reminders
- Add task categories/tags and filtering
- REST API using Django REST Framework

## 👤 Author

**Vivek Sharma**
- [LinkedIn](https://www.linkedin.com/in/vivek-sharma-a11747356)
- [GitHub](https://github.com/Vivek-sandilya18)
