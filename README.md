# Learning and Development (LGD) Management Application

A web-based Learning and Development Management Application designed to simplify employee training, course management, learning progress tracking, and feedback within an organization.

The application provides separate dashboards for Admins, Managers, and Employees, making it easier to manage training activities and monitor employee learning progress in one place.

## Key Features

### 1. Role-Based User Management
- User registration and login.
- Separate roles for Admin, Manager, and Employee.
- Role-based dashboard navigation.

### 2. Training Request Management
- Managers can submit training requests with descriptions, course duration, and employee count.
- Admins can review submitted requests.
- Requests can be approved or rejected.
- Managers can track their request statuses.

### 3. Course and Module Management
- Admins can create and manage courses.
- Add multiple learning modules to each course.
- Include module descriptions and learning resources.
- Add YouTube video links and upload learning materials.
- Assign courses to employees.

### 4. Employee Learning Progress
- Employees can access course modules.
- Mark individual modules as completed.
- Automatically calculate course completion percentage.
- Track employee progress across courses.

### 5. Feedback Management
- Employees can submit course ratings from 1 to 5.
- Add comments and course feedback.
- Submit general feedback.
- Admins can review feedback and rating distributions.

### 6. Notifications
- Notify employees when new courses are created.
- Display unread notifications.
- Mark notifications as read.

### 7. Dashboards and Reports
- Admin dashboard for course, employee, and training request summaries.
- Manager dashboard for training request tracking.
- Employee dashboard for courses, notifications, and learning progress.
- Progress tracking and feedback reports with charts.

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, Django 5.1.4 |
| Frontend | HTML5, CSS3, JavaScript |
| Database | SQLite3 |
| UI Templates | Django Template Language |
| Charts | Chart.js |
| File Handling | Django File Uploads |
| Version Control | Git, GitHub |

## Application Workflow

1. Users register and log in with their assigned roles.
2. Managers submit training requests.
3. Admins review and approve or reject requests.
4. Admins create courses, add modules, and assign employees.
5. Employees access learning materials and complete modules.
6. The application updates learning progress based on completed modules.
7. Employees submit course ratings and feedback.
8. Admins monitor employee progress and feedback through reports.

## Project Structure

```text
learning-and-development-management-application/
│
├── authentication/
│   ├── models.py
│   ├── forms.py
│   ├── views.py
│   ├── urls.py
│   └── templates/
│
├── dashboards/
│   ├── models.py
│   ├── forms.py
│   ├── views.py
│   ├── urls.py
│   ├── templates/
│   └── static/
│
├── homepage/
│   ├── views.py
│   ├── urls.py
│   ├── templates/
│   └── static/
│
├── management_project/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── media/
│   └── module_resources/
│
├── module_resources/
│
├── manage.py
└── .gitignore
```

## Getting Started

### Prerequisites
- Python 3.10 or later
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/pragna7/learning-and-development-management-application.git
```

### 2. Navigate to the Project Directory

```bash
cd learning-and-development-management-application
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Django

```bash
pip install Django==5.1.4
```

### 5. Apply Database Migrations

```bash
python manage.py migrate
```

### 6. Create an Admin Account

```bash
python manage.py createsuperuser
```

### 7. Start the Development Server

```bash
python manage.py runserver
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

Django Admin:

```text
http://127.0.0.1:8000/admin/
```

**Initial setup:** Create the `Admin`, `Manager`, and `Employee` role records through Django Admin before registering application users.

## Learning Outcomes

Through this project, I worked with:

- Developing web applications using Django and Python.
- Designing database models and relationships using Django ORM.
- Implementing role-based application workflows.
- Handling form submissions and file uploads.
- Building dynamic dashboards using Django templates.
- Tracking employee learning progress.
- Displaying feedback and progress analytics using charts.
- Managing source code using Git and GitHub.

## Future Enhancements

- Improve authentication and authorization using Django's built-in authentication framework.
- Add automated email notifications.
- Introduce advanced course recommendations.
- Add more detailed learning analytics and reporting.
- Deploy the application to a cloud platform.

---

**Developed by Pragna Seetha**

[GitHub Repository](https://github.com/pragna7/learning-and-development-management-application)
