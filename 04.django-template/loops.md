# Loops

**The {% for %} tag is used to iterate over collections.**

## views

```py
def students(request):

    students = [
        "Rahul",
        "Punit",
        "Amit",
        "Neha"
    ]

    return render(request, "students.html", {
        "students": students
    })
```

## Template

```py
<h1>Students</h1>

<ul>

{% for student in students %}

    <li>{{ student }}</li>

{% endfor %}

</ul>
```

## Looping Through Dictionaries

```py
def student(request):

    student = {
        "name": "Punit",
        "age": 30,
        "course": "Django"
    }

    return render(request, "student.html", {
        "student": student
    })
```

## template

```py
{% for key, value in student.items %}

    <p>{{ key }} : {{ value }}</p>

{% endfor %}

```









