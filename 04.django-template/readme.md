# Django Template Tag

```
{% extends %}
{% block %}
{% include %}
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

## 2. {% block %} — Define Replaceable Sections

**Purpose: Defines sections in a parent template that child templates can override.**

### Syntax

```
{% block block_name %}

    Content

{% endblock %}
```
## base.html

```html
<!DOCTYPE html>
<html>
<head>

    <title>
        {% block title %}
            My Website
        {% endblock %}
    </title>

</head>

<body>

    {% block header %}
        <h1>Welcome</h1>
    {% endblock %}

    {% block content %}
    {% endblock %}

    {% block footer %}
        <p>Default Footer</p>
    {% endblock %}

</body>
</html>
```

## Child template home.html

```html
{% extends "base.html" %}

{% block title %}
    Home Page
{% endblock %}

{% block content %}

    <h2>Home Page Content</h2>

    <p>Welcome to our website.</p>

{% endblock %}
```

## 3. {% include %} — Reusable HTML Components

**Purpose: Includes another HTML template inside the current template.**

### Project Structure
```
templates/
│
├── base.html
│
├── components/
│   ├── navbar.html
│   ├── footer.html
│   ├── sidebar.html
│   └── alert.html
│
└── home.html
```

## Template

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>

<body>

    {% include "components/navbar.html" %}

    {% block content %}
    {% endblock %}

    {% include "components/footer.html" %}

</body>
</html>
```

## Passing variables using include

```html
{% include "components/user_card.html" with user=user %}

# components/user_card.html

<div class="user-card">

    <h2>{{ user.name }}</h2>

    <p>{{ user.role }}</p>

</div>

```

## 4. {% load %} — Load Template Libraries

**Purpose: Loads template tag and filter libraries so that you can use their functionality.**

```html
{% load static %}

<!DOCTYPE html>
<html>
<head>

    <link rel="stylesheet"
          href="{% static 'css/style.css' %}">

</head>
<body>

    <h1>My Django Website</h1>

    <img src="{% static 'images/logo.png' %}" alt="Logo">

    <script src="{% static 'js/app.js' %}"></script>

</body>
</html>
```

## 5. {% url %} — Dynamic URL Generation

**Purpose: Generates URLs using the names defined in Django's URL configuration.**

### Static URL
```
path("products/", views.product_list, name="product_list")

<a href="{% url 'product_list' %}">
    Products
</a>

```

## Dynamic URLs with parameters

```py
# urls.py
path(
    "products/<int:id>/",
    views.product_detail,
    name="product_detail"
)

# views.py

def product_detail(request, id):
    return render(request, "product_detail.html", {
        "product_id": id
    })

# template

<a href="{% url 'product_detail' id=10 %}">
    View Product
</a>
```














