# Conditional Rendering

## View

```py
def home(request):

    return render(request, "home.html", {
        "age": 25
    })
```

## Template

```py
{% if age >= 18 %}
    <p>You are an adult.</p>
{% else %}
    <p>You are a minor.</p>
{% endif %}

```

## Multiple Conditions

```py
{% if marks >= 90 %}

    <h2>Grade A+</h2>

{% elif marks >= 75 %}

    <h2>Grade A</h2>

{% elif marks >= 60 %}

    <h2>Grade B</h2>

{% else %}

    <h2>Need Improvement</h2>

{% endif %}

```
