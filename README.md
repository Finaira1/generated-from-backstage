# generated-from-backstage

## Overview

Minimal starter repository for generated-from-backstage. Fill in project details.

---

## Prerequisites

This project uses **Python 3.12** and **uv** for fast, reliable package management.

### Install uv (if you don't have it)

```bash
pip install uv
```

---

## Quick Start Guide

### 1️⃣ Create a Virtual Environment

**Windows (PowerShell):**
```powershell
uv venv
.\.venv\Scripts\Activate.ps1
```

**Windows (CMD):**
```cmd
uv venv
.venv\Scripts\activate
```

> **Note:** If `uv venv` fails, try `python -m uv venv`

---

### 2️⃣ Install Dependencies

#### **Production Dependencies (Normal Use)**

Install only what's needed to run the application:

```bash
# Option 1: Install from pyproject.toml
uv pip install -e .

# Option 2: Install from requirements file
uv pip install -r requirements.txt
```

#### **Development Dependencies (For Development Work)**

Install everything including testing, linting, and dev tools:

```bash
# Option 1: Install with dev extras (recommended)
uv pip install -e ".[dev]"

# Option 2: Generate and install from requirements file
uv pip compile pyproject.toml --extra dev -o requirements-dev.txt
uv pip install -r requirements-dev.txt
```

---

### 3️⃣ Add New Packages

#### **Add to Production (runtime)**

```bash
# Add to project dependencies (recorded in pyproject.toml)
uv add package-name

# Install / sync dependencies into your environment
uv sync
```

Or, if you just want to install into the current environment without
recording it in `pyproject.toml`:

```bash
uv pip install package-name
```

#### **Add to Development Only**

```bash
# Add as a dev-only dependency (not included in published requirements)
uv add --dev package-name

# Install / sync dev dependencies
uv sync
```

Alternatively, if you prefer using extras, add the package under:

```toml
[project.optional-dependencies]
dev = ["package-name", ...]
```

and reinstall dev dependencies with:

```bash
uv pip install -e ".[dev]"
```

---

### 4️⃣ Generate Requirements Files

#### **Production requirements.txt**

```bash
uv pip compile pyproject.toml -o requirements.txt
```

#### **Development requirements-dev.txt**

```bash
uv pip compile pyproject.toml --extra dev -o requirements-dev.txt
```

---

### 5️⃣ Set Up Environment Variables

```bash
# Copy the example file
copy .env.example .env

# Edit .env with your configuration
notepad .env
```

---

### 6️⃣ Install Pre-commit Hooks (Optional)

```bash
uv run pre-commit install
```

---

### 7️⃣ Run Your Application

```bash
# Example: Run with uvicorn (adjust for your app)
uv run uvicorn src.main:app --reload --host 0.0.0.0 --port 8000

# Or run any Python script
uv run python src/your_script.py
```

---

### 8️⃣ Run Tests

```bash
uv run pytest
```

---

## Common uv Commands

| Task | Command |
|------|---------|
| Create venv | `uv venv` |
| Activate venv (PowerShell) | `.\.venv\Scripts\Activate.ps1` |
| Activate venv (CMD) | `.venv\Scripts\activate` |
| Install package | `uv pip install package-name` |
| Install from requirements | `uv pip install -r requirements.txt` |
| Install editable (dev mode) | `uv pip install -e .` |
| Install with dev extras | `uv pip install -e ".[dev]"` |
| Generate requirements | `uv pip compile pyproject.toml -o requirements.txt` |
| Run command in venv | `uv run <command>` |
| List installed packages | `uv pip list` |
| Uninstall package | `uv pip uninstall package-name` |

---

## Docker

**Build the Docker image:**
```bash
docker build -t generated-from-backstage .
```

**Run the container:**
```bash
docker run -p 8000:8000 generated-from-backstage
```

---

## Project Structure

```

generated-from-backstage/
├── .github/
│   ├── workflows/
│   │   ├── ci.yaml
│   │   ├── central_ci.yaml
│   │   └── semgrep.yaml
│   ├── scripts/
│   │   └── branch-naming-checker.py
│   ├── CODEOWNERS
│   └── pull_request_template.md
├── data/
├── models/
├── notebooks/
├── src/
├── tests/
├── .dockerignore
├── .env.example
├── .gitignore
├── .pre-commit-config.yaml
├── .python-version
├── Dockerfile
├── pyproject.toml
└── README.md

```

---

## Troubleshooting

**Issue: `uv venv` command not found**
- Try: `python -m uv venv`
- Or reinstall uv: `pip install --upgrade uv`

**Issue: Virtual environment not activating**
- Make sure you're using the correct command for your shell (PowerShell vs CMD)
- Try running PowerShell as Administrator

**Issue: Package conflicts**
- Delete `.venv` folder and recreate: `uv venv`
- Reinstall dependencies: `uv pip install -e ".[dev]"`

---

## Contributing

1. Create a new branch
2. Make your changes
3. Run tests: `uv run pytest`
4. Run linting: `uv run pre-commit run --all-files`
5. Submit a pull request

---

## License

Add your license information here.