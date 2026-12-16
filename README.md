# School Management System

A web app to register, view and search student, teacher and worker records, built with Flask, MySQL, HTML and CSS.

## Features

- Admin login with session-based access control
- Register students, teachers and workers
- View all records in a table
- Search records by name
- Parameterised SQL queries to prevent SQL injection
- Database and tables are created automatically on first run

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Jinja2 templates |
| Backend | Python, Flask |
| Database | MySQL (MySQL Connector/Python) |

## Project Structure

```
school_app/
├── app.py               # Flask routes and database logic
├── requirements.txt     # Python dependencies
├── static/
│   └── style.css        # Styling
└── templates/
    ├── base.html        # Shared header, navigation and footer
    ├── login.html       # Admin login page
    ├── dashboard.html   # Main menu
    └── records.html     # Register, search and view page (students, teachers, workers)
```

## Getting Started

### Prerequisites

- Python 3.10 or newer
- MySQL Server, running on `localhost`

### Installation

1. Clone the repository:
   ```
   git clone https://github.com/your-username/school-management-system.git
   cd school-management-system
   ```

2. Install the dependencies:
   ```
   python -m pip install -r requirements.txt
   ```

3. Open `app.py` and set your MySQL root password:
   ```python
   MYSQL_PASSWORD = "your_mysql_password"
   ```

4. Run the app:
   ```
   python app.py
   ```

5. Open http://127.0.0.1:5000 in your browser.

### Demo Login

| Username | Password |
|---|---|
| `spmcs` | `123` |

Change these in `app.py` before using the app anywhere other than your own computer.

## Database

The `School` database is created on first run, with three tables:

| Table | Columns |
|---|---|
| `student_details` | `s_name`, `s_section`, `s_class`, `s_admno` |
| `teacher_details` | `t_name`, `staffid`, `t_subject`, `dateofjoining` |
| `worker_details` | `w_name`, `workerid`, `post`, `dateofjoining` |

## How It Works

1. The browser sends a request to a Flask route in `app.py`.
2. Flask checks that the admin is logged in.
3. Python reads or writes the data in MySQL.
4. A Jinja2 template turns the result into an HTML page.

## Future Improvements

- Edit and delete records
- Prevent duplicate admission, staff and worker IDs
- Partial-name search
- Hashed passwords and multiple admin accounts
