# Django : A Python Web Framework

**Django is a high-level, open-source web framework written in Python. It helps developers build secure, scalable, and maintainable web applications quickly by providing built-in components for common web development tasks.**

**Django follows the MTV (Model–Template–View) architectural pattern and includes features such as an ORM (Object-Relational Mapping,), authentication, URL routing, an administrative interface, and form handling.**

## Why do we use Django?

- Employee registration and login
- Employee records stored in a database
- Forms to add and update employee information
- HTML pages to display employee details
- Authentication and authorization
- Administrative access to manage records


# Workspace Setup For Django

- python
- pip
- vscode
- cammand prompt or terminal   

## What is pip 

**PIP is Python's package installer. It helps developers install and manage external Python packages.when we building a Python application that requires package.**

| Package |	Purpose |
| ----- | ----- |
| Django | Web development |
| Flask |	Web framework |
| NumPy |	Mathematical calculations |
| Pandas | Data analysis |
| Requests |	HTTP requests |
| PyMongo |	MongoDB connectivity |
| SQLAlchemy |	SQL database ORM |
| Pillow |	Image processing |

- PyPI = Package Store.
- PIP = Package Installer.


## What is a Python Virtual Environment?

**A virtual environment creates an isolated Python environment for an individual project.**

- Project A uses Django 5.
- Project B uses Django 4.
- Project C uses Flask.

- Ref : https://pypi.org/project/virtualenv/

```python

pip install virtualenv

python -m venv venv

# windows
venv\Scripts\activate

# linux
source venv/bin/activate

deactivate

```

## How to Setup Django App

> python --version

> pip --version

> python -m venv venv

> venv\Scripts\activate

> pip freeze : Check Package list

> pip install django

> django-admin startproject myproject

> python manage.py runserver

> python manage.py runserver 6000
 

## App URL : http://127.0.0.1:6000






<!--
## Feature	Explanation	Example

ORM :	Interacts with databases using Python objects	Employee.objects.all()
Authentication :	Handles users, passwords, and login	User login system
Admin panel :	Provides a built-in administrative interface	Manage employees
URL routing :	Maps URLs to views	/employees/
Templates :	Generates dynamic HTML	Display employee details
Forms	Validates and processes user input	Registration form
Security	Includes protections against common web vulnerabilities	CSRF protection
Middleware	Processes requests and responses globally	Authentication checks
Migrations	Tracks database schema changes	makemigrations
Testing	Supports automated application tests	Test employee APIs
Internationalization	Supports multiple languages	English and Hindi
Async support	Supports asynchronous request handling in appropriate contexts	Async views and I/O
-->


