Preompt: Explain the anatomy of an AI coding prompt (role + goal + constraint) with 3 examples in Python.
output:
✅ Anatomy of an AI Coding Prompt

An effective coding prompt has 3 core parts:

1. ROLE → “Who should the AI act as?”

This sets the persona or expertise level of the AI.

Examples:

“Act as a senior Python developer.”

“Act as a code reviewer.”

“Act as a debugging assistant.”

It changes the style, depth, and correctness of the output.

2. GOAL → “What should the AI produce?”

This tells the AI exactly what you want.

Examples:

“Generate a Flask API.”

“Optimize this function.”

“Convert this Java code to Python.”

Be specific! AI follows intention.

3. CONSTRAINTS → “Under what limitations?”

Rules, restrictions, or conditions.

Examples:

“Use Python only.”

“Time complexity must be O(n).”

“Do not use external libraries.”

“Follow PEP8 style.”

Constraints force the AI to shape the output properly.

🔥 Full Prompt Formula
👉 Role + Goal + Constraints = Perfect AI Coding Prompt
🧠 3 Python Examples (Complete Prompt + Code Output)
Example 1 — Build a Simple Calculator (Beginner Level)
Prompt

Role: Act as a senior Python developer.
Goal: Write a basic calculator program that performs +, –, ×, ÷.
Constraints:

Use functions

Handle division-by-zero errors

Use only Python standard library

✅ Output
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        return "Error: Division by zero"
    return a / b

print("Add:", add(5, 3))
print("Subtract:", subtract(10, 4))
print("Multiply:", multiply(2, 6))
print("Divide:", divide(8, 0))

Example 2 — Optimize a Python Function (Intermediate Level)
Prompt

Role: Act as a Python performance optimization expert.
Goal: Optimize this function that counts duplicates in a list.
Constraints:

Must run in O(n) time

Must use Python dictionaries

No external libraries

Input Code

def count_duplicates(nums):
    result = {}
    for n in nums:
        if nums.count(n) > 1:
            result[n] = nums.count(n)
    return result

✅ Output
def count_duplicates(nums):
    freq = {}
    duplicates = {}

    for n in nums:
        freq[n] = freq.get(n, 0) + 1

    for key, value in freq.items():
        if value > 1:
            duplicates[key] = value

    return duplicates

Example 3 — Create a REST API Using Flask (Advanced Level)
Prompt

Role: Act as a senior backend engineer.
Goal: Create a Flask API with CRUD operations for "tasks".
Constraints:

Use only Flask (no ORM)

Data must be stored in an in-memory list

Follow clean code principles

✅ Output
from flask import Flask, request, jsonify

app = Flask(__name__)

tasks = []
task_id = 1

@app.route("/tasks", methods=["POST"])
def create_task():
    global task_id
    data = request.json
    task = {"id": task_id, "title": data["title"]}
    tasks.append(task)
    task_id += 1
    return jsonify(task), 201

@app.route("/tasks", methods=["GET"])
def get_tasks():
    return jsonify(tasks)

@app.route("/tasks/<int:id>", methods=["PUT"])
def update_task(id):
    data = request.json
    for task in tasks:
        if task["id"] == id:
            task["title"] = data["title"]
            return jsonify(task)
    return jsonify({"error": "Task not found"}), 404

@app.route("/tasks/<int:id>", methods=["DELETE"])
def delete_task(id):
    for task in tasks:
        if task["id"] == id:
            tasks.remove(task)
            return "", 204
    return jsonify({"error": "Task not found"}), 404

if __name__ == "__main__":
    app.run(debug=True)

🎯 Summary (Ultra Simple)
Part	Meaning	Example
Role	Who the AI should behave as	“Act as Senior Python Dev”
Goal	What you want	“Build a Flask CRUD API”
Constraints	Rules/limits	“Use no DB, only list”

prompt: You are a senior Java dev. Optimise this Spring-Boot loop for performance.
answer: Quick checklist (what to look for in your loop)

Are you doing DB/network calls inside the loop? → likely N+1 problem.

Are you calling save() repeatedly instead of using bulk APIs? → lots of roundtrips & flush overhead.

Are you creating many temporary objects or doing string concatenation with + in the loop?

Do you need concurrency (parallelism) or is single-threaded batch better?

Profile first (JFR, async-profiler, VisualVM) to find hot spots.

Example 1 — Fix N+1 DB calls (bulk fetch + Map lookup)

Problem (slow): inside-loop findById() or findBy... per item.

// BAD: N+1 - repository call per item
for (Long id : ids) {
    Entity e = repository.findById(id).orElseThrow();
    process(e);
}


Optimized (fast): fetch all once, build a Map and iterate — 1 DB query instead of N.

// GOOD: bulk fetch + map lookup (one query)
List<Entity> entities = repository.findAllById(ids); // single DB round-trip
Map<Long, Entity> byId = entities.stream()
                                 .collect(Collectors.toMap(Entity::getId, Function.identity()));

for (Long id : ids) {
    Entity e = byId.get(id);
    if (e != null) {
        process(e);
    } else {
        // handle missing
    }
}


Why faster: reduces N DB calls to 1. Use findAllById or a custom JPQL that returns only needed columns (projection) if payload large.

Example 2 — Batch write with JPA (large inserts/updates)

Problem (slow / memory): calling save() inside loop for thousands of entities — repeated flushes and persistence context growth.

// BAD
for (Dto dto : dtos) {
    Entity e = convert(dto);
    repository.save(e); // causes repeated persist & flush overhead
}


Optimized (fast & memory-safe): use saveAll() for small-medium batches, or EntityManager with explicit batching and clear() for very large batches.

// GOOD 1: for moderate size, simple:
List<Entity> entities = dtos.stream()
                            .map(this::convert)
                            .collect(Collectors.toList());
repository.saveAll(entities); // single bulk-ish operation (depends on JPA provider)

// GOOD 2: for very large lists — manual batching with EntityManager
@Transactional
public void saveInBatches(List<Dto> dtos) {
    final int BATCH = 500;
    int i = 0;
    for (Dto dto : dtos) {
        Entity e = convert(dto);
        entityManager.persist(e);
        if (++i % BATCH == 0) {
            entityManager.flush();
            entityManager.clear(); // avoid OOM from large persistence context
        }
    }
    entityManager.flush();
    entityManager.clear();
}


Why faster: saveAll reduces roundtrips; manual batching prevents the persistence context from growing unbounded and reduces memory & GC pressure. Adjust BATCH to your environment.

Example 3 — High-throughput processing: parallelism + batch DB writes

If work per item is CPU-bound or network-bound (but independent), parallelism can help — but be careful with DB contention and transactionality.

Pattern: use a bounded thread-pool + CompletableFuture + batched DB writes (or use JdbcTemplate.batchUpdate for fastest inserts).

private final ExecutorService exec = Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors());

public void processConcurrently(List<Task> tasks) throws InterruptedException {
    List<CompletableFuture<Processed>> futures = tasks.stream()
        .map(task -> CompletableFuture.supplyAsync(() -> heavyProcess(task), exec))
        .collect(Collectors.toList());

    // wait & collect results
    List<Processed> processed = futures.stream()
        .map(CompletableFuture::join)   // join is safe here; exceptions will propagate wrapped
        .collect(Collectors.toList());

    // batch-insert processed results using JdbcTemplate for maximum throughput
    batchInsertProcessed(processed);
}

private Processed heavyProcess(Task t) {
    // CPU or IO heavy work
    return doWork(t);
}

// Example: fast batch insert with JdbcTemplate
public void batchInsertProcessed(List<Processed> list) {
    String sql = "INSERT INTO processed (col1, col2) VALUES (?, ?)";
    jdbcTemplate.batchUpdate(sql, new BatchPreparedStatementSetter() {
        @Override
        public void setValues(PreparedStatement ps, int i) throws SQLException {
            Processed p = list.get(i);
            ps.setString(1, p.getCol1());
            ps.setInt(2, p.getCol2());
        }
        @Override
        public int getBatchSize() {
            return list.size();
        }
    });
}


Caveats:

Limit thread-pool size to CPU cores or IO needs. Unbounded parallelism can kill DB.

Keep transactions short; prefer inserting processed results outside heavy-processing transaction.

Use jdbcTemplate.batchUpdate for raw inserts — it's usually faster than JPA for bulk writes.

Micro-optimisations inside the loop

Cache list.size() in a local variable if repeatedly used.

Use StringBuilder for repeated string concatenation, not +.

Avoid boxing: use primitive int[] or IntStream when large numeric loops.

Prefer for (int i = 0, n = list.size(); i < n; i++) for extremely performance-sensitive code (avoids iterator overhead).

Reuse objects where safe (e.g., SimpleDateFormat is not thread-safe — use DateTimeFormatter).

Transaction & DB tips

Keep transactions small. Do heavy CPU work outside @Transactional.

Use read-only transactions for read-only loops: @Transactional(readOnly = true).

For batch updates, disable auto-flush where supported or use JDBC batching.

Use projections (DTO) in JPQL to select only needed columns.

How to verify improvements

Micro-benchmark with realistic data sizes (not tiny samples).

Profile with JFR or async-profiler to confirm hotspots (CPU, allocations, syscalls).

Measure end-to-end latency and throughput (requests/sec) under load.

Monitor DB (slow queries, locks) while running.

Short summary / pick one

If your loop does DB fetch per item → bulk fetch into Map (Example 1).

If your loop saves entities one-by-one → saveAll or EntityManager batching (Example 2).

If CPU-bound per item and independent → bounded parallel processing + batched DB writes (Example 3).

prompt3: Generate full-stack CRUD (Flask + MySQL + TailwindCSS) with comments.
Answer: What you’ll get

requirements.txt — Python deps

app.py — single-file Flask app (Flask-SQLAlchemy + Flask-Migrate)

templates/ — base.html, index.html, create.html, edit.html (Tailwind via Play CDN)

static/ — (optional for images/js)

.env.example — environment variables

MySQL schema / commands

Run & migration instructions

Quick setup (summary)

Create MySQL database and user (commands below).

Create a Python venv, install requirements.

Copy .env.example → .env and fill DB creds.

Run migrations and start Flask.

Open http://127.0.0.1:5000.

MySQL: create DB & user (run in MySQL shell / client)
-- Run as a MySQL root/admin user:
CREATE DATABASE tasks_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'tasks_user'@'localhost' IDENTIFIED BY 'ChangeThisPassword!';
GRANT ALL PRIVILEGES ON tasks_app.* TO 'tasks_user'@'localhost';
FLUSH PRIVILEGES;

requirements.txt
Flask==2.3.3
Flask-SQLAlchemy==3.0.4
Flask-Migrate==4.0.4
python-dotenv==1.0.0
pymysql==1.1.0

.env.example
FLASK_APP=app.py
FLASK_ENV=development
SECRET_KEY=change_me_to_a_random_secret
DATABASE_URI=mysql+pymysql://tasks_user:ChangeThisPassword!@127.0.0.1/tasks_app


Copy to .env and edit credentials.

app.py (full app with comments)
import os
from datetime import datetime
from flask import Flask, render_template, request, redirect, url_for, flash
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate
from dotenv import load_dotenv

# Load environment variables from .env file
load_dotenv()

app = Flask(__name__)
app.config['SECRET_KEY'] = os.getenv('SECRET_KEY', 'dev-secret')

# Database URI - use MySQL via pymysql driver. Set DATABASE_URI in .env
app.config['SQLALCHEMY_DATABASE_URI'] = os.getenv(
    'DATABASE_URI',
    'mysql+pymysql://tasks_user:ChangeThisPassword!@127.0.0.1/tasks_app'
)
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

# Initialize extensions
db = SQLAlchemy(app)
migrate = Migrate(app, db)

# -----------------------
# Models
# -----------------------
class Task(db.Model):
    """
    Simple Task model to demonstrate CRUD operations.
    Fields:
    - id: primary key
    - title: short text
    - description: longer text
    - done: boolean flag
    - created_at: timestamp when created
    """
    __tablename__ = "tasks"
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(200), nullable=False)
    description = db.Column(db.Text, nullable=True)
    done = db.Column(db.Boolean, default=False, nullable=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow, nullable=False)

    def __repr__(self):
        return f"<Task {self.id} {self.title!r}>"

# -----------------------
# Routes (CRUD)
# -----------------------

@app.route("/")
def index():
    """
    Read: list tasks, newest first.
    Using .order_by(Task.created_at.desc()) to show newest tasks first.
    """
    tasks = Task.query.order_by(Task.created_at.desc()).all()
    return render_template("index.html", tasks=tasks)


@app.route("/create", methods=["GET", "POST"])
def create():
    """
    Create: GET shows form, POST creates record.
    Validate required fields and flash feedback.
    """
    if request.method == "POST":
        title = request.form.get("title", "").strip()
        description = request.form.get("description", "").strip()

        if not title:
            flash("Title is required.", "danger")
            return redirect(url_for("create"))

        new_task = Task(title=title, description=description)
        db.session.add(new_task)
        db.session.commit()  # commit the insert
        flash("Task created successfully.", "success")
        return redirect(url_for("index"))

    return render_template("create.html")


@app.route("/edit/<int:task_id>", methods=["GET", "POST"])
def edit(task_id):
    """
    Update: GET shows current data, POST saves changes.
    Protect against missing tasks with 404.
    """
    task = Task.query.get_or_404(task_id)

    if request.method == "POST":
        title = request.form.get("title", "").strip()
        description = request.form.get("description", "").strip()
        done = request.form.get("done") == "on"

        if not title:
            flash("Title is required.", "danger")
            return redirect(url_for("edit", task_id=task_id))

        task.title = title
        task.description = description
        task.done = done
        db.session.commit()  # commit the update
        flash("Task updated.", "success")
        return redirect(url_for("index"))

    return render_template("edit.html", task=task)


@app.route("/delete/<int:task_id>", methods=["POST"])
def delete(task_id):
    """
    Delete: perform deletion via POST to avoid accidental GET deletes.
    """
    task = Task.query.get_or_404(task_id)
    db.session.delete(task)
    db.session.commit()
    flash("Task deleted.", "success")
    return redirect(url_for("index"))


# Small helper to mark done/undone via POST
@app.route("/toggle/<int:task_id>", methods=["POST"])
def toggle_done(task_id):
    task = Task.query.get_or_404(task_id)
    task.done = not task.done
    db.session.commit()
    return redirect(url_for("index"))


# Run the app (development)
if __name__ == "__main__":
    # In production use a WSGI server like gunicorn, and set FLASK_ENV=production
    app.run(debug=True)

Templates

We'll use the Tailwind Play CDN for quick styling (no build step). This is fine for prototypes. Replace with a compiled Tailwind workflow for production.

templates/base.html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>{% block title %}Tasks App{% endblock %}</title>

  <!-- Tailwind Play CDN (for development/prototype only) -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- simple page styling -->
  <style>
    /* small helper to center content */
    body { background-color: #f9fafb; }
  </style>
</head>
<body class="min-h-screen">
  <nav class="bg-white shadow">
    <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
      <a href="{{ url_for('index') }}" class="font-semibold text-lg">Tasks App</a>
      <div>
        <a href="{{ url_for('create') }}" class="bg-blue-600 text-white px-3 py-1 rounded">Create Task</a>
      </div>
    </div>
  </nav>

  <main class="max-w-4xl mx-auto mt-8 px-4">
    <!-- Flash messages -->
    {% with messages = get_flashed_messages(with_categories=true) %}
      {% if messages %}
        <div class="space-y-2">
          {% for category, message in messages %}
            <div class="p-3 rounded {{ 'bg-green-100 text-green-800' if category == 'success' else 'bg-red-100 text-red-800' }}">
              {{ message }}
            </div>
          {% endfor %}
        </div>
      {% endif %}
    {% endwith %}

    {% block content %}{% endblock %}
  </main>

  <footer class="max-w-4xl mx-auto mt-12 px-4 py-6 text-sm text-gray-500">
    Built with Flask • TailwindCSS
  </footer>

</body>
</html>

templates/index.html
{% extends "base.html" %}
{% block title %}All Tasks{% endblock %}

{% block content %}
  <h1 class="text-2xl font-bold mb-4">All Tasks</h1>

  {% if tasks %}
    <div class="space-y-4">
      {% for task in tasks %}
        <div class="bg-white p-4 rounded shadow flex items-start justify-between">
          <div>
            <div class="flex items-center space-x-3">
              <form action="{{ url_for('toggle_done', task_id=task.id) }}" method="post" style="display:inline;">
                <button type="submit" class="focus:outline-none">
                  {% if task.done %}
                    <span class="inline-block w-6 h-6 rounded-full bg-green-500"></span>
                  {% else %}
                    <span class="inline-block w-6 h-6 rounded-full border-2 border-gray-300"></span>
                  {% endif %}
                </button>
              </form>
              <div>
                <div class="font-semibold">{{ task.title }}</div>
                <div class="text-sm text-gray-600">{{ task.description or '— no description —' }}</div>
                <div class="text-xs text-gray-500 mt-1">Created: {{ task.created_at.strftime('%Y-%m-%d %H:%M') }}</div>
              </div>
            </div>
          </div>

          <div class="flex items-center space-x-2">
            <a href="{{ url_for('edit', task_id=task.id) }}" class="text-sm px-3 py-1 border rounded">Edit</a>

            <form action="{{ url_for('delete', task_id=task.id) }}" method="post" onsubmit="return confirm('Delete this task?');">
              <button type="submit" class="text-sm px-3 py-1 bg-red-600 text-white rounded">Delete</button>
            </form>
          </div>
        </div>
      {% endfor %}
    </div>
  {% else %}
    <div class="bg-white p-6 rounded shadow">
      No tasks yet. <a href="{{ url_for('create') }}" class="text-blue-600 underline">Create one</a>.
    </div>
  {% endif %}
{% endblock %}

templates/create.html
{% extends "base.html" %}
{% block title %}Create Task{% endblock %}

{% block content %}
  <h1 class="text-2xl font-bold mb-4">Create Task</h1>

  <form action="{{ url_for('create') }}" method="post" class="space-y-4 bg-white p-6 rounded shadow">
    <div>
      <label class="block text-sm font-medium">Title</label>
      <input name="title" type="text" required
             class="mt-1 block w-full border rounded px-3 py-2" />
    </div>

    <div>
      <label class="block text-sm font-medium">Description</label>
      <textarea name="description" rows="4" class="mt-1 block w-full border rounded px-3 py-2"></textarea>
    </div>

    <div class="flex items-center space-x-2">
      <button type="submit" class="bg-blue-600 text-white px-4 py-2 rounded">Create</button>
      <a href="{{ url_for('index') }}" class="text-sm text-gray-600">Cancel</a>
    </div>
  </form>
{% endblock %}

templates/edit.html
{% extends "base.html" %}
{% block title %}Edit Task{% endblock %}

{% block content %}
  <h1 class="text-2xl font-bold mb-4">Edit Task</h1>

  <form action="{{ url_for('edit', task_id=task.id) }}" method="post" class="space-y-4 bg-white p-6 rounded shadow">
    <div>
      <label class="block text-sm font-medium">Title</label>
      <input name="title" type="text" required value="{{ task.title }}"
             class="mt-1 block w-full border rounded px-3 py-2" />
    </div>

    <div>
      <label class="block text-sm font-medium">Description</label>
      <textarea name="description" rows="4" class="mt-1 block w-full border rounded px-3 py-2">{{ task.description }}</textarea>
    </div>

    <div class="flex items-center">
      <label class="inline-flex items-center">
        <input type="checkbox" name="done" {% if task.done %}checked{% endif %} class="form-checkbox" />
        <span class="ml-2">Done</span>
      </label>
    </div>

    <div class="flex items-center space-x-2">
      <button type="submit" class="bg-green-600 text-white px-4 py-2 rounded">Save</button>
      <a href="{{ url_for('index') }}" class="text-sm text-gray-600">Cancel</a>
    </div>
  </form>
{% endblock %}

Run & migration instructions (detailed)

Create and activate venv:

python3 -m venv venv
source venv/bin/activate    # Linux/Mac
# venv\Scripts\activate     # Windows
pip install -r requirements.txt


Copy .env.example → .env and set DATABASE_URI to match your MySQL credentials.

Initialize Flask-Migrate and create DB tables:

export FLASK_APP=app.py
# Windows (powershell): $env:FLASK_APP = "app.py"

flask db init           # create migrations folder (only first time)
flask db migrate -m "Initial migration"
flask db upgrade        # applies migration; creates tasks table


Run the app:

flask run
# or python app.py (development)


Open http://127.0.0.1:5000.

Notes & production tips

Tailwind Play CDN is not recommended for production (use a proper build pipeline with PurgeCSS to remove unused classes). For quick prototypes it’s fine.

For production, use WSGI server (gunicorn), configure proper DB pooling, use environment secrets, enable HTTPS, and set FLASK_ENV=production.

Consider using connection pooling (SQLAlchemy engine settings) if you have high load.

Use CSRF protection (Flask-WTF) for forms in production. Right now forms are simple and rely on POST+confirm — add CSRF tokens later.

Use parameterized queries (SQLAlchemy does this) to avoid SQL injection.

Prompt4: Generate full-stack CRUD (Flask + MySQL + TailwindCSS) with comments.
Answwer: Important notes (must read)

You must have Ollama installed and running locally (it listens on http://localhost:11434 by default). Use the Ollama CLI to pull a LLaMA-3 model (example: ollama pull llama3.2) or any model name available in the Ollama library. 
GitHub
+1

This app uses the LangChain ↔ Ollama Python integration (langchain_ollama / langchain_community style wrappers). The examples and API used here follow the official LangChain/Ollama integration docs. 
LangChain Docs
+1

1) commands: install & run Ollama (terminal)

(install from https://ollama.com
 or GitHub; then:)

# Example: pull an Ollama LLaMA-3 model (replace with the exact model you want)
ollama pull llama3.2

# Start Ollama server (if not already running as a service)
ollama serve
# or if you prefer to run a model interactively
# ollama run llama3.2


Ollama will be reachable at http://localhost:11434 by default. 
GitHub
+1

2) requirements.txt
streamlit>=1.25.0
langchain>=0.0.300       # compatible langchain core
langchain_ollama>=0.1.0  # LangChain <-> Ollama integration (or langchain_community wrapper)
python-dotenv>=1.0.0
ollama>=0.1.0            # optional; useful if you want direct Ollama client API calls


If langchain_ollama is not available in your environment, you can use langchain_community.llms.ollama.Ollama alternative; the code below uses langchain_ollama.ChatOllama API (see docs). 
LangChain Docs
+1

3) .env.example
OLLAMA_BASE_URL=http://127.0.0.1:11434
OLLAMA_MODEL=llama3.2
SYSTEM_PROMPT=You are a helpful programming assistant. Be concise and show code examples when relevant.
TEMPERATURE=0.2

4) Streamlit app — app.py

Save this file and run streamlit run app.py.

"""
Streamlit Chatbot using LangChain + Ollama (LLaMA3)
- Uses the langchain_ollama ChatOllama model to invoke a local Ollama model.
- Conversation is kept in Streamlit session_state and sent as message tuples to the model.
- Minimal example intended for local dev / experimentation.
"""

import os
import streamlit as st
from dotenv import load_dotenv
from typing import List, Tuple

# Try to import the LangChain <-> Ollama client
# There are a couple of wrapper packages in the ecosystem; prefer the official langchain_ollama when available.
try:
    # preferred wrapper (docs/examples use ChatOllama)
    from langchain_ollama import ChatOllama
except Exception:
    # fallback: community wrapper (similar API), or LangChain's community LLMs module
    try:
        from langchain_community.llms.ollama import Ollama as ChatOllama  # type: ignore
    except Exception:
        raise RuntimeError(
            "langchain_ollama (or compatible wrapper) is required. "
            "Install via `pip install langchain_ollama` or use the appropriate LangChain community package."
        )

# Load environment variables
load_dotenv()
OLLAMA_BASE_URL = os.getenv("OLLAMA_BASE_URL", "http://127.0.0.1:11434")
OLLAMA_MODEL = os.getenv("OLLAMA_MODEL", "llama3.2")
SYSTEM_PROMPT_DEFAULT = os.getenv(
    "SYSTEM_PROMPT",
    "You are a helpful assistant. Be concise and include code blocks when relevant."
)
TEMPERATURE = float(os.getenv("TEMPERATURE", "0.2"))

# ---------- Helper types ----------
# conversation stored as list of (role, content) tuples where role ∈ {"system","human","assistant"}
Conversation = List[Tuple[str, str]]

# ---------- Streamlit UI setup ----------
st.set_page_config(page_title="LangChain + Ollama Chatbot", page_icon="🤖", layout="wide")
st.title("Streamlit Chatbot — LangChain + Ollama (LLaMA-3)")
st.caption("Local model via Ollama · Chat integration via langchain_ollama")

# Sidebar settings
with st.sidebar:
    st.header("Settings")
    model_name = st.text_input("Ollama model", value=OLLAMA_MODEL)
    base_url = st.text_input("Ollama base URL", value=OLLAMA_BASE_URL)
    temperature = st.slider("Temperature", min_value=0.0, max_value=1.0, value=float(TEMPERATURE), step=0.05)
    system_prompt = st.text_area("System prompt", value=SYSTEM_PROMPT_DEFAULT, height=120)
    if st.button("Clear chat"):
        st.session_state.clear()

# Initialize session state for messages
if "messages" not in st.session_state:
    # Start conversation with a system message (LangChain/Ollama style)
    st.session_state.messages: Conversation = [("system", system_prompt)]
if "user_input" not in st.session_state:
    st.session_state.user_input = ""

# Top bar info
st.markdown(f"**Model:** `{model_name}`  — Ollama server: `{base_url}`")

# Chat area
chat_col, input_col = st.columns((3, 1))
with chat_col:
    st.subheader("Conversation")
    # Display messages
    for role, text in st.session_state.messages:
        if role == "system":
            # show system as a subtle box (only once normally)
            st.info(f"System: {text}")
        elif role == "human":
            st.chat_message("user").write(text)
        elif role == "assistant":
            st.chat_message("assistant").write(text)

# Input area
with input_col:
    st.subheader("Say something")
    user_text = st.text_area("Your message", value=st.session_state.user_input, height=200)
    send = st.button("Send")

# When user hits Send: append to conversation, call Ollama via LangChain wrapper, append assistant reply
if send and user_text.strip():
    # append human message to session history
    st.session_state.messages.append(("human", user_text.strip()))
    st.session_state.user_input = ""

    # Create ChatOllama instance (stateless client)
    # ChatOllama constructor supports base_url, model, temperature, and other generation params.
    # Example args (names vary slightly across wrappers) — adapt if you use a different package.
    chat_model = ChatOllama(
        model=model_name,
        base_url=base_url,
        temperature=temperature,
        validate_model_on_init=False,  # set True if you want init-time model validation
        num_predict=1024,              # max tokens/predict (provider-specific)
    )

    # Build the messages in the format expected by ChatOllama.invoke:
    # [(role, content), ...] where role often is "system" / "human" / "assistant"
    messages_to_send = st.session_state.messages.copy()

    # Invoke the model (blocking call). The method name may be `invoke`, `__call__`, or `chat`.
    # The langchain_ollama ChatOllama exposes `invoke(messages)` in docs.
    try:
        # Some wrappers return a dict/obj; docs show returning plain text or structured output.
        response = chat_model.invoke(messages_to_send)
        # When invoke returns a dict or object, pull text accordingly:
        if isinstance(response, dict) and "message" in response and isinstance(response["message"], dict):
            assistant_text = response["message"].get("content", "")
        elif isinstance(response, str):
            assistant_text = response
        else:
            # Best-effort: try str()
            assistant_text = str(response)
    except Exception as e:
        assistant_text = f"[Error calling model] {e}"

    # Append assistant reply to conversation and rerun to show new messages
    st.session_state.messages.append(("assistant", assistant_text))
    st.experimental_rerun()

5) How it works (short)

Streamlit stores the conversation in st.session_state.messages as tuples (role, text).

On user send: we create a ChatOllama client (from langchain_ollama), and call invoke(messages) with the entire conversation. The wrapper sends the conversation to the local Ollama server, which runs LLaMA-3 and returns the assistant content. The assistant reply is appended and UI refreshes. 
LangChain Docs
+1

6) Production & safety notes

Running LLaMA-3 models requires adequate hardware (GPU recommended for larger variants). Ollama may auto-manage resources but check model size & requirements. 
KDnuggets

Beware of model hallucinations; add guardrails/prompting & rate limits for real apps.

For long conversation histories, consider truncation or summarization to keep inputs under token limits. Use a memory buffer (LangChain ConversationBufferMemory) or RAG for context. 
LangChain Docs

7) Troubleshooting

If ChatOllama import fails, install langchain_ollama (or langchain_community) and ensure versions are compatible with your LangChain version. Example: pip install langchain_ollama or pip install langchain_community. 
PyPI
+1

If you get connection errors, verify Ollama is running (ollama serve) and reachable at the OLLAMA_BASE_URL. Test with curl http://127.0.0.1:11434/ or use the Ollama client. 
Ollama

Quick summary of the most important references

Ollama CLI & pulling models (e.g., ollama pull llama3.2). 
GitHub
+1

Ollama Python usage & client examples. 
Ollama
+1

LangChain ↔ Ollama integration docs (ChatOllama examples & invoke). 
LangChain Docs
+1