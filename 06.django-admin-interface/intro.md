# Django Admin Interface

- create super user
- access admin site
- register models with admin
- managing users in the admin

## Create super user

> python manage.py createsuperuser


## Create a model

```py
class Profile(models.Model):
    name=models.CharField(max_length=80)
    email=models.EmailField(max_length=200)
    city=models.CharField(max_length=70)
    roll=models.IntegerField() 

    def __str__(self):
        return self.name
```

## register models with admin

```py
from django.contrib import admin
from student.models import Profile
admin.site.register(Profile)

```





