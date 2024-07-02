```python
# app.py

from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')
```

- Le decorateur `app.route()` transforme la fontion python en fonction d'affichage Flask
- `render_template()` va chercher `index.html` dans le repertoire `templates`