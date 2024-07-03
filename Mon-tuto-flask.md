[src](https://python.developpez.com/tutoriel/intro-flask-python3/#LI)

Etape 1 : Creation de l'environnement de developpement Python
=============================================================

`python -m venv .venv`

`.\.venv\Scripts\activate`

`pip install flask`

`pip freeze > requirements.txt`


Etape 2 : Hello world
=====================

```python
# hello.py 

from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return '<h1>Hello world</h1>'
```

Lancement du serveur
--------------------

`flask --app hello run`

Etape 3 : Les modeles
=====================

test 1 : templates/index.html et render_template()
--------------------------------------------------

```python
# app.py 

from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')
```

```html
<!-- templates/index.html -->

<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Flask Blog</title>
    </head>
    <body>
        <h1>Welcome to my Flask blog</h1>
    </body>
</html>
```
lancement du serveur : `flask -app app run`


test 2 : static/css
-------------------

```css
/*static/css/style.css*/

h1 {
    border: 2px #eee solid;
    color: brown;
    text-align: center;
    padding: 10px;
}
```

```html
<!-- templates/index.html -->

<html lang="en">
    <head>
        <meta charset="utf-8">
        <link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">
        <title>Flask Blog</title>
    </head>
    <body>
        <h1>Welcome to my Flask blog</h1>
    </body>
</html>
```
et on lance le serveur pour tester : `flask --app app run`



test 3 : creation d'un modele de base
-------------------------------------

```html
<!-- templates/base.html -->

<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">

    <title>{% block title %} {% endblock %}</title>
  </head>
  <body>
    <nav class="navbar navbar-expand-md navbar-light bg-light">
        <a class="navbar-brand" href="{{ url_for('index')}}">FlaskBlog</a>
        <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav">
            <li class="nav-item active">
                <a class="nav-link" href="#">About</a>
            </li>
            </ul>
        </div>
    </nav>
    <div class="container">
        {% block content %} {% endblock %}
    </div>

    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js" integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>
  </body>
</html>
```
- **{% block title %}** partie qui sera remplace
- **url_for('index')** cree une url / une route vers la fonction index()
- **{% block content %} partie qui sera remplace

```html



<!-- templates/index.html -->

{% extends 'base.html' %}

{% block content %}
    <h1>{% block title %} Welcome to FlaskBlog {% endblock %}</h1>
{% endblock %}

```

et on lance le serveur : `flask --app app run`


Etape 4 : mettre en place une BDD
---------------------------------

[TODO](https://python.developpez.com/tutoriel/intro-flask-python3/#LVI)