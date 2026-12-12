# Django Static 

**Static files are files that usually don't change dynamically for each request. CSS , JavaScript , Images , Fonts , Icons**

## Project Structure

```
project/
│
├── manage.py
│
├── project/
│   ├── settings.py
│   ├── urls.py
│   └── ...
│
├── app/
│   ├── templates/
│   ├── static/
│   │   └── app/
│   │       ├── css/
│   │       ├── js/
│   │       └── images/
```

## CSS in Django

> static/css/style.css

## Setup STATIC_URL

```
settings.py

STATIC_URL = "static/"

{% load static %}

<link rel="stylesheet" href="{% static 'css/style.css' %}">

```

## JavaScript Static File

```py
{% load static %}

<script src="{% static 'js/app.js' %}"></script>

<button onclick="showMessage()">
    Click Me
</button>
```

## Images

```
{% load static %}

<img src="{% static 'images/logo.png' %}" alt="Logo">
```













