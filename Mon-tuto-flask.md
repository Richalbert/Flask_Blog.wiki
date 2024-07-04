Le tuto de developpez.com: [ma src en francais](https://python.developpez.com/tutoriel/intro-flask-python3/#LI)

Etape 1 : Creation de l'environnement de developpement Python
=============================================================

- Creer un repertoire (sur le bureau)
- Se plcer dedans
- lancer un Terminal (depuis ce repertoire)

`python -m venv .venv`

`.\.venv\Scripts\activate`

`python -m pip install --upgrade pip`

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

- Lancement du serveur : `flask --app hello run`




Etape 3 : Les modeles
=====================

test 1 : render_template() va chercher le fichier dans le repertoire templates
------------------------------------------------------------------------------

```python
# app.py 

from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')
```

- _render_template('index.html')_ fait reference au fichier situe dans _templates_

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
- lancement du serveur : `flask -app app run`


test 2 : static/css
-------------------

```css
/*static/css/style.css*/

h1 {
    border: 5px #aaa solid;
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

- lancement du serveur : `flask -app app run`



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
- **url_for('index')** cree une url (une route) vers la fonction index()
- **{% block content %} partie qui sera remplace

```html
<!-- templates/index.html -->

{% extends 'base.html' %}

{% block content %}
    <h1>Welcome to {% block title %} Flask Blog {% endblock %}</h1>
{% endblock %}

```

- lancement du serveur : `flask -app app run`


Etape 4 : mettre en place une BDD
---------------------------------

### creation de la table des articles

```sql
-- schema.sql

DROP TABLE IF EXISTS posts;

CREATE TABLE posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,                   -- la cle primaire
    created TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,   -- l'heure de creation
    title TEXT NOT NULL,                                    -- titre
    content TEXT NOT NULL                                   -- contenu
);
```

### creation de la base de donnees



```python
# init_db.py

import sqlite3

# creation du fichier de bdd
connection = sqlite3.connect('database.db')

# ouverture du fichier et execution de son contenu
with open('schema.sql') as f:
    connection.executescript(f.read())

# l'objet cursor permet l'utilisation de la methode execute() du sql
cur = connection.cursor()

cur.execute("INSERT INTO posts (title, content) VALUES (?, ?)",
            ('First Post', 'Content for the first post')
            )

cur.execute("INSERT INTO posts (title, content) VALUES (?, ?)",
            ('Second Post', 'Content for the second post')
            )

# validation et fermeture de la connexion
connection.commit()
connection.close()
```

- `python init_db.py` si on lance le serveur le programme cree le fichier _database.sql_


Etape 5 : recuperation et affichage des articles
------------------------------------------------

```python
# app.py 

import sqlite3
from flask import Flask, render_template

''' cette fonction ouvre une connexion au fichier de la bdd,
    definit ensuite l'attribut row_factory a sqllite3,
    ce qui permettra d'acceder aux colonnes par leur nom'''
def get_db_connection():
    conn = sqlite3.connect('database.db')
    conn.row_factory = sqlite3.Row  
    return conn

app = Flask(__name__)

''' cette fonction ouvre une connexion a la bdd,
    execute() une requete SQL sur la table posts
    fetchall() recupere toutes les lignes de la requete'''
@app.route('/')
def index():
    conn = get_db_connection()
    posts = conn.execute('SELECT * FROM posts').fetchall()
    conn.close()
    return render_template('index.html', posts=posts)
```

```html
<!-- templates/index.html -->

{% extends 'base.html' %}

{% block content %}
    <h1>Welcome to {% block title %} Flask Blog {% endblock %}</h1>

    {% for post in posts %}
        <a href="#"><h2>{{ post['title'] }}</h2></a>
        <span class="badge badge-primary">{{ post['created'] }}</span>
        <hr>
    {% endfor %}

{% endblock %}

```

- _{% for post in posts %}...{% endfor %}_ boucle Jinja similaire à une boucle _for_ en Python


Etape 6 : afficher un seul article
----------------------------------


```python
# app.py 

import sqlite3
from flask import Flask, render_template
from werkzeug.exceptions import abort

''' cette fonction ouvre une connexion au fichier de la bdd,
    definit ensuite l'attribut row_factory a sqllite3,
    ce qui permettra d'acceder aux colonnes par leur nom'''
def get_db_connection():
    conn = sqlite3.connect('database.db')
    conn.row_factory = sqlite3.Row  
    return conn


''' cette fonction ouvre une connexion a la bdd,
    excute() une requette SQL pour recuperer un seule article
    si aucun article a ete trouve alors 404 sinon return post'''
def get_post(post_id):
    conn = get_db_connection()
    post = conn.execute('SELECT * FROM posts WHERE id = ?', (post_id,)).fetchone()
    conn.close()

    if post is None:
        abort(404)

    return post 


app = Flask(__name__)


''' cette fonction ouvre une connexion a la bdd,
    execute() une requete SQL sur la table posts
    fetchall() recupere toutes les lignes de la requete'''
@app.route('/')
def index():
    conn = get_db_connection()
    posts = conn.execute('SELECT * FROM posts').fetchall()
    conn.close()
    return render_template('index.html', posts=posts)


@app.route('/<int:post_id>')
def post(post_id):
    post = get_post(post_id)
    return render_template('post.html', post=post)
```

- _<int:post_id>_ indiquer que la partie après la barre oblique (/) est un entier

```html
<!-- templates/post.html -->

{% extends 'base.html' %}

{% block content %}
    <h2>{% block title %} {{ post['title'] }} {% endblock %}</h2>
    <span class="badge badge-primary">{{ post['created'] }}</span>
    <p>{{ post['content'] }}</p>
{% endblock %}
```

A partir de maintenant les articles sont accessibles au urls 
- 127.0.0.1:5000/1
- 127.0.0.1:5000/2


### renvoi a la bonne page

```html
<!-- templates/index.html -->

{% extends 'base.html' %}

{% block content %}
    <h1>Welcome to {% block title %} Flask Blog {% endblock %}</h1>

    {% for post in posts %}
        <a href="{{ url_for('post', pos_id=post['id']) }}"><h2>{{ post['title'] }}</h2></a>
        <span class="badge badge-primary">{{ post['created'] }}</span>
        <hr>
    {% endfor %}
{% endblock %}
```

- _{{ url_for('post', post_id=post['id']) }}_ 
> - _url_for(fct, arg)_ renvoi a la fonction _fct_ auquel on passe _arg_

Les liens fonctionnent comme prevu

Etape 7 : Modifier les articles
===============================

[todo](https://python.developpez.com/tutoriel/intro-flask-python3/#LIX)


