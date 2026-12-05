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




