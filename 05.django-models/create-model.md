# Create A Model

```python
from django.db import models

# Create your models here.

class Profile(models.Model):
    name=models.CharField(max_length=80)
    email=models.EmailField(max_length=200)
    city=models.CharField(max_length=70)
    roll=models.IntegerField() 
```

## Create A Table Profile

> python manage.py makemigrations

> python manage.py migrate

> python manage.py showmigrations

> python manage.py sqlmigrate contact 0001

> python manage.py migrate
 







