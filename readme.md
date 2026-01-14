# Project Setup Guide (Python)

This document describes how to set up the Python development environment, manage Python versions, install dependencies, and configure environment variables securely.

---

## System Requirements

- macOS
- Homebrew
- Terminal (zsh)

---

## 1. Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Verify:
```bash
brew --version
```

---

## 2. Install pyenv

```bash
brew update
brew install pyenv
```

Verify:
```bash
pyenv --version
```

---

## 3. Configure pyenv (zsh)

```bash
nano ~/.zshrc
```

Add:
```bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
eval "$(pyenv init -)"
```

Apply:
```bash
source ~/.zshrc
```

---

## 4. Install Python

```bash
pyenv install 3.12.1
```

---

## 5. Set Python Version

### Global
```bash
pyenv global 3.12.1
```

### Local (project)
```bash
pyenv local 3.12.1
```

### Shell (temporary)
```bash
pyenv shell 3.12.1
```

---

## 6. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate
```

---

## 7. Upgrade pip

```bash
python -m pip install --upgrade pip
```

---

## 8. Install Dependencies

```bash
pip install -r requirements.txt
```

Freeze:
```bash
pip freeze > requirements.txt
```

---

## 9. Environment Variables

Create `.env`:
```bash
touch .env
```

Example:
```env
ENV=development
PORT=8000
DB_PASSWORD=secret
JWT_SECRET=secret
```

Ignore it in git:
```gitignore
.env
```

---

## 10. Load Environment Variables

```bash
pip install python-dotenv
```

```python
from dotenv import load_dotenv
import os

load_dotenv()
```

---

## Best Practices

- Never use sudo pip
- Never modify system Python
- Use virtual environments
- Do not commit `.env`

---

## Verification

```bash
python --version
pip --version
pyenv version
which python
```
