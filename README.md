# Python-AI-
U can add this code to telegram 
can add this code to telegram
Python ( AI for math)

from flask import Flask, render_template, request, jsonify, g
import sqlite3, os

BASE = os.path.dirname(__file__)
DB = os.path.join(BASE, 'data.db')
app = Flask(__name__, static_folder='static', template_folder='templates')

def get_db():
    db = getattr(g, '_db', None)
    if db is None:
        db = g._db = sqlite3.connect(DB)
        db.row_factory = sqlite3.Row
    return db

def init_db():
    db = get_db()
    db.execute('''CREATE TABLE IF NOT EXISTS formulas(
        id TEXT PRIMARY KEY,
        title TEXT,
        latex TEXT,
        description TEXT,
        tags TEXT
    )''')
    db.commit()

@app.teardown_appcontext
def close_db(error):
    db = getattr(g, '_db', None)
    if db is not None:
        db.close()

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/api/formulas', methods=['GET'])
def list_formulas():
    q = request.args.get('q','').lower()
    cur = get_db().execute("SELECT * FROM formulas ORDER BY title")
    rows = [dict(r) for r in cur.fetchall()]
    if q:
        rows = [r for r in rows if q in (r['title'] + r['description'] + r['latex'] + r['tags']).lower()]
    return jsonify(rows)

@app.route('/api/formula', methods=['POST'])
def create_formula():
    data = request.get_json()
    if not data or not data.get('id'): return jsonify({'error':'id required'}),400
    tags = ','.join(data.get('tags',[]))
    db = get_db()
    db.execute("INSERT OR REPLACE INTO formulas(id,title,latex,description,tags) VALUES (?,?,?,?,?)",
               (data['id'], data['title'], data['latex'], data.get('description',''), tags))
    db.commit()
    return jsonify({'ok':True})

@app.route('/api/formula/<fid>', methods=['GET','DELETE'])
def single(fid):
    db = get_db()
    if request.method == 'GET':
        cur = db.execute("SELECT * FROM formulas WHERE id=?", (fid,))
        row = cur.fetchone()
        return jsonify(dict(row) if row else {})
    else:
        db.execute("DELETE FROM formulas WHERE id=?", (fid,))
        db.commit()
        return jsonify({'deleted':fid})

if name == "__main__":
    with app.app_context():
        init_db()
    app.run(debug=True)

<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>MathBase — Формулы</title>
<link rel="stylesheet" href="/static/styles.css">
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
</head>
<body>
<header class="top">
  <div class="wrap">
    <h1>MathBase</h1>
    <input id="q" placeholder="Поиск: например 'Пифагор' или 'sqrt'">
  </div>
</header>
<main class="wrap">
  <aside class="sidebar">
    <button id="addBtn" class="btn">➕ Добавить формулу</button>
    <div id="tags" class="tags"></div>
  </aside>

  <section class="content">
    <div id="list" class="list"></div>

    <div id="viewer" class="viewer" hidden>
      <button id="back" class="btn ghost">← Назад</button>
      <h2 id="v-title"></h2>
      <div id="v-latex" class="latex"></div>
      <p id="v-desc"></p>
      <div id="v-tags" class="chiplist"></div>
    </div>
  </section>
</main>

<!-- modal -->
<div id="modal" class="modal" aria-hidden="true">
  <div class="modal-body">
    <h3>Добавить формулу</h3>
    <label>Название<input id="f-title" /></label>
    <label>LaTeX<textarea id="f-latex"></textarea></label>
    <label>Описание<textarea id="f-desc"></textarea></label>
    <label>Теги (через запятую)<input id="f-tags" /></label>
    <div class="modal-actions">
      <button id="saveF" class="btn">Сохранить</button>
      <button id="cancelF" class="btn ghost">Отмена</button>
    </div>
    <p class="note">Для сохранения требуется backend; локальный demo сохраняет в базе SQLite.</p>
  </div>
</div>

<script src="/static/app.js"></script>
</body>
</html>

:root{--bg:#071022;--card:#0b1624;--accent:#8be9c9;--muted:#9fb0bf;font-family:Inter,system-ui,Arial}
*{box-sizing:border-box}
body{margin:0;background:linear-gradient(180deg,#020617,#071022);color:#eaf6f1}
