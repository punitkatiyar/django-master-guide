# Django Admin Interface

- create super user
- access admin site
- register models with admin
- managing users in the admin

## Create super user

> python manage.py createsuperuser

## register models with admin

```py
from django.contrib import admin
from student.models import Profile
admin.site.register(Profile)

```





