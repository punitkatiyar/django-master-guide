# Setup Django Project 

> python -m venv venv

> venv\Scripts\activate

> pip install django

> python.exe -m pip install --upgrade pip

> django-admin startproject config .

> python manage.py migrate

## Create App And view 

> python manage.py startapp student


```py
from django.contrib import admin
from django.urls import path
from student import views

urlpatterns = [
    path('admin/', admin.site.urls),
   path('',views.home,name="home"),
]

```

```py
from django.shortcuts import render
from django.http import HttpResponse

# Create your views here.

def home(req):
    return render(req,'home.html')
```


## Craete A Model 

```py
class Profile(models.Model):
    name=models.CharField(max_length=80)
    email=models.EmailField(max_length=200)
    city=models.CharField(max_length=70)
    roll=models.IntegerField() 
```

- python manage.py makemigrations

- python manage.py migrate

- python manage.py showmigrations

- python manage.py sqlmigrate student 0001

- python manage.py migrate


## Display Data

```py
from student.models import Profile

def home(req):
    stu=Profile.objects.all()
    stu=Profile.objects.get(name='punit')

    print(stu)
    return render(req,'home.html',{'students':stu})
```

## Template

```html
 {% if students %}
    <h1>Student List</h1>
    <ul>
        {% for student in students%}
        <li> {{student.name}} {{student.email}}</li>


        {% endfor%}
    </ul>
    {% else %}
    <h1>No Data</h1>
    {% endif %}
```










