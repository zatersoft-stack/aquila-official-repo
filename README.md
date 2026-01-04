# Aquila Language (.aq)

**Aquila** is a modern programming language designed specifically for secure, fast, and productive web development.

> Simple like Python • Fast like Go • Secure by default like Rust

---

## 🚀 Vision

Aquila was created to solve real-world web problems:

- Security **by default**
- Runs on **shared hosting (cPanel / Plesk)**, VPS, and Cloud
- Modern syntax, clean and readable
- Unified database API (SQL, NoSQL, JSON, SQLite, Mongo, etc.)
- First-class support for MVC and web applications
- Node.js runtime with sandbox isolation
- Future-ready with WASM support

---

## 📦 Repository Structure

```
aquila/
├─ cli/                # Aquila CLI
├─ compiler/           # Lexer, Parser, AST, Emitter
├─ runtime-node/       # Node.js runtime & sandbox
├─ stdlib/             # Standard library
├─ examples/           # Official examples
├─ docs/               # Documentation website
├─ vscode-extension/   # VS Code extension (.aq)
└─ README.md
```

---

## ⚙️ Installation

### Requirements
- Node.js >= 18
- npm >= 9

### Install (global)
```bash
npm install -g aquila
```

Check installation:
```bash
aquila --version
```

---

## 🧪 Quick Start

Create a new web project:

```bash
aquila new webapp
cd webapp
aquila run
```

Open:
```
http://localhost:8080
```

---

## 🌐 Hello World (Web)

```aq
app = web.App()

route GET "/" => (req, res) {
  res.html("<h1>Hello Aquila</h1>")
}

app.listen(8080)
```

---

## 🗄️ Databases (Unified API)

```aq
db = database.connect("sql:mysql", env("DB_URL"))

rows = db.query(
  "SELECT id, name FROM users WHERE status = ?",
  ["ACTIVE"]
)
```

Supported:
- PostgreSQL
- MySQL / MariaDB
- SQLite
- MongoDB
- Redis
- JSON / KV storage

---

## 🔐 Security by Default

- No raw SQL (only parameterized queries)
- Auto-escape in templates (XSS safe)
- Null-safe types (`Option`)
- Sandboxed runtime
- Secure headers & CSP enabled

---

## 🚀 Deploy (cPanel / Plesk)

```bash
aquila build --target node
```

Upload `dist/` and configure **Node.js App**.

---

## 🧭 Roadmap

- WASM compilation
- Package manager (aqpm)
- Security linter
- Playground online
- Aquila Cloud

---

## 🤝 Community

- GitHub Issues
- Pull Requests welcome
- Suggestions via docs site

---

## 📄 License

MIT License

© 2026 ZaterSoft / Melquisedeque Cerqueira Campos