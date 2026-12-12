# Django Template Tag

```
{% extends %}
{% block %}
{% include %}
{% load %}
{% url %}
{% csrf_token %}
```

## 1. {% extends %} — Template Inheritance

**Purpose: Allows one HTML template to inherit the structure and layout of another template.**

- Navbar
- Sidebar
- Footer
- CSS and JavaScript
- Page-specific content

## Project Structure

```
myproject/
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── about.html
│   └── contact.html
```

## base.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>

    <header>
        <h1>My Django Website</h1>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/about/">About</a>
        <a href="/contact/">Contact</a>
    </nav>

    <main>
        {% block content %}
        {% endblock %}
    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>
</html>
```

## home.html

```html
{% extends "base.html" %}

{% block content %}

    <h2>Home Page</h2>

    <p>Welcome to Django development.</p>

{% endblock %}
```


