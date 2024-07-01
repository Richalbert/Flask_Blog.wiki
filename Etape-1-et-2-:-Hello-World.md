Welcome to the Flask_Blog wiki!
===============================

Install environment
-------------------

1. git clone https://github.com/Richalbert/Flask_Blog.git
2. cd Flask_Blog
3. python -m venv .venv
4. .venv\Script\activate
5. pip install flask


Verifier l'installation : 

    python -c "import flask; print(flask.__version__)"



6. pip freeze > requirements.txt
7. code .

Verifier que VSCode travaille dans l'environement virtuel

    sinon Ctrl+Shift+P > select interpreter


Tuto
----

[Comment créer une application web en utilisant Flask en Python 3](https://python.developpez.com/tutoriel/intro-flask-python3/#LI)

1. Introduction
---------------

- [Bootstrap](https://getbootstrap.com/) pour creer des sites responsives
- [Jinja](https://palletsprojects.com/p/jinja/) pour creer des pages HTML dynamiques
- [SQLite](https://sqlite.org/) pour stocker les pages de blog

2. Creation de l'application de base
------------------------------------

```python
# hello.py

from flask import Flask     # importation de la classe Flask du packege flask

app = Flask(__name__)       # creation de l'instance de l'application Flask

@app.route('/')             # decorateur qui transforme la fonction Pythion 
def hello():                # en fonction d'affichage Flask et qui transforme
    return '<h1>Hello</h1>' # le retour de la fonction en une reponse HTTP
```

**Remarque:**

- app.route() est un [decorateur](https://deusyss.developpez.com/tutoriels/Programmation/Concepts_avances_decorateurs/)