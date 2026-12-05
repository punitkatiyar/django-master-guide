# Django render() Method

**The render() method is a shortcut function used to combine an HTML template with Python data (context) and return an HTTP response to the browser.**
**Django provides render() inside django.shortcuts.** 

```py
from django.shortcuts import render
```

- Load an HTML template.
- Pass Python data to the template.
- Process Django Template Language (DTL).
- Return the generated HTML as an HTTP response.

## Syntax

```py
render(request, template_name, context=None, content_type=None, status=None, using=None)
```

| Parameter |	Description |
| -------- | --------- |
| request	 | Current HTTP request object |
| template_name |	HTML template path |
| context |	Dictionary containing data |
| content_type |	Response content type |
| status |	HTTP status code |
| using |	Template engine name |

## Create A View

```py
from django.shortcuts import render

def home(request):
    return render(request, 'home.html')
```

- request: Current browser request.
- home.html : Template file.
- render(): Returns the HTML response.

## Create an HTML template

```
myapp/
    templates/
        home.html
```

## Passing Python data to HTML using context

> One of the most important features of render() is passing data from Python views to HTML templates.

```py
# views.py
from django.shortcuts import render

def home(request):

    context = {
        'name': 'Punit',
        'age': 32,
        'course': 'Django',
    }

    return render(request, 'home.html', context)
```

```
# home.html
<h1>Hello, {{ name }}</h1>

<p>Age: {{ age }}</p>

<p>Course: {{ course }}</p>

```

## Passing a list to the render method

```py
# views.py

from django.shortcuts import render

def students(request):

    student_list = [
        'Rahul',
        'Amit',
        'Priya',
        'Neha',
    ]

    context = {
        'students': student_list
    }

    return render(request, 'students.html', context)
```

```py
# students.html
<h2>Student List</h2>

<ul>
    {% for student in students %}
        <li>{{ student }}</li>
    {% endfor %}
</ul>
```















