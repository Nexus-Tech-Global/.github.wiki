<html>
<body>
<h2>🧩 Table of Contents</h2>
<ol>
<li>
<p><a href="https://chatgpt.com/c/68707719-f110-8003-9541-8feed3f7249f#1-running-alembic-with-docker-compose">Running Alembic with Docker Compose</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68707719-f110-8003-9541-8feed3f7249f#2-workflow-for-creating-and-applying-migrations">Workflow for Creating and Applying Migrations</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68707719-f110-8003-9541-8feed3f7249f#3-ensuring-backward-compatibility-when-modifying-sqlmodel">Ensuring Backward Compatibility When Modifying SQLModel</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68707719-f110-8003-9541-8feed3f7249f#4-best-practices-summary">Best Practices Summary</a></p>
</li>
</ol>
<hr>
<h2>1. Running Alembic with Docker Compose</h2>
<blockquote>
<p>SQLModel is built on top of SQLAlchemy, so Alembic will work — just make sure <code inline="">SQLModel.metadata</code> is used for autogeneration.</p>
</blockquote>
<p>Common commands:</p>
<pre><code class="language-bash"># Create a new revision
docker compose exec backend uvicorn alembic revision -m "add xyz column"

# Or auto-generate based on model changes (requires correct metadata)
docker compose exec backend uvicorn alembic revision --autogenerate -m "add xyz column"

# Apply migrations
docker compose exec backend uvicorn alembic upgrade head

# Roll back the last migration
docker compose exec backend uvicorn alembic downgrade -1

# View migration history
docker compose exec backend uvicorn alembic history
</code></pre>
<hr>
<h2>2. Workflow for Creating and Applying Migrations</h2>
<h3>Step-by-step process:</h3>
<ol>
<li>
<p><strong>Make sure your models are up to date</strong> in your codebase.</p>
</li>
<li>
<p>Ensure your Alembic <code inline="">env.py</code> includes:</p>
</li>
</ol>
<pre><code class="language-python">from sqlmodel import SQLModel
target_metadata = SQLModel.metadata
</code></pre>
<ol start="3">
<li>
<p>Run:</p>
</li>
</ol>
<pre><code class="language-bash">docker compose exec backend uvicorn alembic revision --autogenerate -m "Your change message"
</code></pre>
<ol start="4">
<li>
<p><strong>Manually review the generated migration script:</strong></p>
<ul>
<li>
<p>Pay attention to whether the new column is <strong>nullable</strong> or has a <strong>server_default</strong> value.</p>
</li>
<li>
<p>Adjust it to ensure compatibility if needed.</p>
</li>
</ul>
</li>
<li>
<p>Test locally:</p>
</li>
</ol>
<pre><code class="language-bash">docker compose exec backend uvicorn alembic upgrade head
</code></pre>
<ol start="6">
<li>
<p>Commit the migration with a clear message.<br>
✅ Notify reviewers if your PR includes migration files.</p>
</li>
</ol>
<hr>
<h2>3. Ensuring Backward Compatibility When Modifying SQLModel</h2>
<p>When adding new columns or modifying tables, remember:</p>
<blockquote>
<p><strong>Other developers might still be working on the previous schema</strong>. If your migration adds a required field without a default value, their code will break once your PR is merged and the migration is applied.</p>
</blockquote>
<h3>✅ Safe patterns for adding fields to <code inline="">SQLModel</code>:</h3>
<pre><code class="language-python">from typing import Optional
from sqlmodel import SQLModel, Field

class User(SQLModel, table=True):
    id: int = Field(default=None, primary_key=True)
    name: str
    status: Optional[str] = Field(default="active")  # ✅ backward-compatible
</code></pre>
<h3>❌ Risky pattern (will break existing rows without the new column):</h3>
<pre><code class="language-python">class User(SQLModel, table=True):
    id: int = Field(default=None, primary_key=True)
    name: str
    is_active: bool  # ❌ no default, not nullable → will fail if older code inserts a row
</code></pre>
<p>In the migration file:</p>
<pre><code class="language-python"># ✅ Safe:
op.add_column('user', sa.Column('status', sa.String(), nullable=False, server_default='active'))

# ❌ Dangerous:
op.add_column('user', sa.Column('is_active', sa.Boolean(), nullable=False))  # Will break if old data is missing
</code></pre>
<hr>
<h2>4. Best Practices Summary</h2>

Case | ✅ Recommended | ❌ Avoid
-- | -- | --
Add new fields | Use Optional[] + default or nullable=True | Required fields without default
Migrations in PR | Notify reviewers, test locally | Merging silently without review
Fields used in code | Make sure model defaults align with DB defaults | Default mismatch (e.g., Python default only)
Breaking changes (removal) | Use phased deprecation | Dropping columns immediately


<hr>
<h3>🔁 TL;DR</h3>
<ul>
<li>
<p>Treat database schema changes like API versioning.</p>
</li>
<li>
<p>Think in terms of <strong>backward compatibility</strong>, especially in a team environment.</p>
</li>
<li>
<p>Favor <strong>nullable columns</strong> or <strong>server_default values</strong> when evolving models.</p>
</li>
<li>
<p>Always <strong>coordinate</strong> when multiple people work on related database tables.</p>
</li>
</ul>
<hr>
<p>Would you like this as a markdown file to include in your repo (e.g., <code inline="">docs/db-migration-guide.md</code>)?</p></body></html><!--EndFragment-->
</body>
</html>Thanks for the clarification — here’s the **English version** of the internal wiki page, tailored for teams using **SQLModel**, **Alembic**, and **Docker Compose**, with clear notes on **backward compatibility**.

---

# 📘 Alembic Migration Guide (SQLModel + Docker Compose)

## 🧩 Table of Contents

1. [[Running Alembic with Docker Compose](https://chatgpt.com/c/68707719-f110-8003-9541-8feed3f7249f#1-running-alembic-with-docker-compose)](#1-running-alembic-with-docker-compose)
2. [[Workflow for Creating and Applying Migrations](https://chatgpt.com/c/68707719-f110-8003-9541-8feed3f7249f#2-workflow-for-creating-and-applying-migrations)](#2-workflow-for-creating-and-applying-migrations)
3. [[Ensuring Backward Compatibility When Modifying SQLModel](https://chatgpt.com/c/68707719-f110-8003-9541-8feed3f7249f#3-ensuring-backward-compatibility-when-modifying-sqlmodel)](#3-ensuring-backward-compatibility-when-modifying-sqlmodel)
4. [[Best Practices Summary](https://chatgpt.com/c/68707719-f110-8003-9541-8feed3f7249f#4-best-practices-summary)](#4-best-practices-summary)

---

## 1. Running Alembic with Docker Compose

> SQLModel is built on top of SQLAlchemy, so Alembic will work — just make sure `SQLModel.metadata` is used for autogeneration.

Common commands:

```bash
# Create a new revision
docker compose exec backend uvicorn alembic revision -m "add xyz column"

# Or auto-generate based on model changes (requires correct metadata)
docker compose exec backend uvicorn alembic revision --autogenerate -m "add xyz column"

# Apply migrations
docker compose exec backend uvicorn alembic upgrade head

# Roll back the last migration
docker compose exec backend uvicorn alembic downgrade -1

# View migration history
docker compose exec backend uvicorn alembic history
```

---

## 2. Workflow for Creating and Applying Migrations

### Step-by-step process:

1. **Make sure your models are up to date** in your codebase.

2. Ensure your Alembic `env.py` includes:

```python
from sqlmodel import SQLModel
target_metadata = SQLModel.metadata
```

3. Run:

```bash
docker compose exec backend uvicorn alembic revision --autogenerate -m "Your change message"
```

4. **Manually review the generated migration script:**

   * Pay attention to whether the new column is **nullable** or has a **server\_default** value.
   * Adjust it to ensure compatibility if needed.

5. Test locally:

```bash
docker compose exec backend uvicorn alembic upgrade head
```

6. Commit the migration with a clear message.
   ✅ Notify reviewers if your PR includes migration files.

---

## 3. Ensuring Backward Compatibility When Modifying SQLModel

When adding new columns or modifying tables, remember:

> **Other developers might still be working on the previous schema**. If your migration adds a required field without a default value, their code will break once your PR is merged and the migration is applied.

### ✅ Safe patterns for adding fields to `SQLModel`:

```python
from typing import Optional
from sqlmodel import SQLModel, Field

class User(SQLModel, table=True):
    id: int = Field(default=None, primary_key=True)
    name: str
    status: Optional[str] = Field(default="active")  # ✅ backward-compatible
```

### ❌ Risky pattern (will break existing rows without the new column):

```python
class User(SQLModel, table=True):
    id: int = Field(default=None, primary_key=True)
    name: str
    is_active: bool  # ❌ no default, not nullable → will fail if older code inserts a row
```

In the migration file:

```python
# ✅ Safe:
op.add_column('user', sa.Column('status', sa.String(), nullable=False, server_default='active'))

# ❌ Dangerous:
op.add_column('user', sa.Column('is_active', sa.Boolean(), nullable=False))  # Will break if old data is missing
```

---

## 4. Best Practices Summary

| Case                       | ✅ Recommended                                   | ❌ Avoid                                      |
| -------------------------- | ----------------------------------------------- | -------------------------------------------- |
| Add new fields             | Use `Optional[]` + `default` or `nullable=True` | Required fields without default              |
| Migrations in PR           | Notify reviewers, test locally                  | Merging silently without review              |
| Fields used in code        | Make sure model defaults align with DB defaults | Default mismatch (e.g., Python default only) |
| Breaking changes (removal) | Use phased deprecation                          | Dropping columns immediately                 |

---

### 🔁 TL;DR

* Treat database schema changes like API versioning.
* Think in terms of **backward compatibility**, especially in a team environment.
* Favor **nullable columns** or **server\_default values** when evolving models.
* Always **coordinate** when multiple people work on related database tables.
