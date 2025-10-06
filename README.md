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
App.py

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

*Html*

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

CSS style.css

:root{--bg:#071022;--card:#0b1624;--accent:#8be9c9;--muted:#9fb0bf;font-family:Inter,system-ui,Arial}
*{box-sizing:border-box}
body{margin:0;background:linear-gradient(180deg,#020617,#071022);color:#eaf6f1}
App.py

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

*Html*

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

CSS style.css

:root{--bg:#071022;--card:#0b1624;--accent:#8be9c9;--muted:#9fb0bf;font-family:Inter,system-ui,Arial}
*{box-sizing:border-box}
body{margin:0;background:linear-gradient(180deg,#020617,#071022);color:#eaf6f1}
setAttribute('aria-hidden','true');
loadDB();
};

q.addEventListener('input', ()=> loadDB(q.value));
loadDB();


Запускать так 

python -m venv venv
source venv/bin/activate   # windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
# Открой http://127.0.0.1:5000
wrap{max-width:1100px;margin:0 auto;padding:20px;display:flex;gap:16px}
.top{background:rgba(255,255,255,0.02);padding:16px}
.top .wrap{display:flex;align-items:center;gap:12px}
.top input{flex:1;padding:10px;border-radius:10px;border:0;background:rgba(255,255,255,0.03);color:inherit}
.sidebar{width:260px}
.btn{padding:10px 12px;border-radius:10px;background:var(--accent);color:#022;border:0;cursor:pointer}
.btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}
.list{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:12px}
.card{background:var(--card);padding:12px;border-radius:10px;transition:transform .12s}
.card:hover{transform:translateY(-6px)}
.latex{font-size:1.2rem;padding:8px}
.modal{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(2,6,11,0.6);visibility:hidden;opacity:0;transition:.15s}
.modal[aria-hidden="false"]{visibility:visible;opacity:1}
.modal-body{background:#08101a;padding:18px;border-radius:12px;width:420px}
.chiplist{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
.chip{background:rgba(255,255,255,0.03);padding:6px 10px;border-radius:999px}
.viewer{padding:16px;border-radius:12px;background:linear-gradient(180deg,rgba(255,255,255,0.01),transparent)}
.note{color:var(--muted);font-size:12px;margin-top:8px}

JavaScript (static/app.js

const list = document.getElementById('list');
const q = document.getElementById('q');
const modal = document.getElementById('modal');

async function loadDB(filter='') {
  const res = await fetch('/api/formulas?q='+encodeURIComponent(filter));
  const data = await res.json();
  renderList(data);
  renderTags(data);
}

function renderList(arr){
  list.innerHTML='';
  arr.forEach(it=>{
    const el = document.createElement('div'); el.className='card';
    el.innerHTML = <h3>${it.title}</h3><div class="latex">\$begin:math:text$${it.latex}\\$end:math:text$</div><p style="color:var(--muted)">${it.description||''}</p><div class="meta">${(it.tags||'')}</div>;
    el.onclick = ()=> openViewer(it);
    list.appendChild(el);
  });
  MathJax.typesetPromise();
}

function renderTags(arr){
  const tagsNode = document.getElementById('tags'); tagsNode.innerHTML='';
  const set = new Set(arr.flatMap(x => (x.tags||'').split(',').filter(Boolean)));
  set.forEach(t=>{
    const b = document.createElement('button'); b.className='btn ghost'; b.innerText = t;
    b.onclick = ()=> { q.value = t; loadDB(t); };
    tagsNode.appendChild(b);
  });
}

function openViewer(it){
  document.getElementById('viewer').hidden = false;
  document.getElementById('v-title').innerText = it.title;
  document.getElementById('v-latex').innerText = \$begin:math:text$${it.latex}\\$end:math:text$;
  document.getElementById('v-desc').innerText = it.description||'';
  const tagContainer = document.getElementById('v-tags'); tagContainer.innerHTML='';
  (it.tags||'').split(',').filter(Boolean).forEach(t => { const s = document.createElement('span'); s.className='chip'; s.innerText=t; tagContainer.appendChild(s); });
  MathJax.typesetPromise();
}

document.getElementById('back').onclick = ()=> document.getElementById('viewer').hidden = true;
document.getElementById('addBtn').onclick = ()=> modal.setAttribute('aria-hidden','false');
document.getElementById('cancelF').onclick = ()=> modal.setAttribute('aria-hidden','true');

document.getElementById('saveF').onclick = async ()=>{
  const title = document.getElementById('f-title').value.trim();
  const latex = document.getElementById('f-latex').value.trim();
  const desc = document.getElementById('f-desc').value.trim();
  const tags = document.getElementById('f-tags').value.split(',').map(s=>s.trim()).filter(Boolean);
  if(!title || !latex) return alert('Заполните title и latex');
  const id = title.toLowerCase().replace(/\s+/g,'_').slice(0,24) + Date.now().toString(36).slice(-4);
  await fetch('/api/formula', {method:'POST', headers:{'Content-Type':'application/json'}, body:JSON.stringify({id,title,latex,description:desc,tags})});
  modal.
  setAttribute('aria-hidden','true');
  loadDB();
};

q.addEventListener('input', ()=> loadDB(q.value));
loadDB();


Запускать так 

python -m venv venv
source venv/bin/activate   # windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
# Открой http://127.0.0.1:5000

