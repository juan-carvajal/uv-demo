---
marp: true
theme: neobeam
paginate: true
math: katex
footer: '**EPAM Systems** | **UV: The Next Gen Package Manager**'
style: |
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;

    /* Center align content vertically */
    align-items: center;
  }
---
<!-- _class: title -->
# UV: The Next Gen Package Manager
<br></br>
> ### Juan David Carvajal
> Lead Software Engineer

![logo GitHub Logo](./assets/epam.svg)

---
<!-- header: 'Table of contents' -->
# Table of Contents

1. **Introduction**
2. **Stats and Performance**
3. **Basic Usage and Features**
4. **Advanced Features**
5. **Comparison and Migration**
6. **Demo**

---
<!-- header: 'Introduction' -->
## What is UV?

- **Modern Python package manager** written in Rust
- Created by **Astral** (makers of Ruff)
- Designed to replace `pip`, `pip-tools`, `pipx`, `poetry`, `pyenv`, and `virtualenv`
- **Single tool** for all Python packaging needs
- Focus on **speed**, **reliability**, and **simplicity**

---
<!-- header: 'Introduction' -->
## Problems with Traditional Tools
- Slow dependency resolution
- Multiple tools needed (pip, virtualenv, poetry, etc.)
- Inconsistent behavior across environments
- Complex dependency management
---
## UV's Solution
- **10-100x faster** than pip*
- **All-in-one** solution
- **Deterministic** dependency resolution
- Built with **Rust** for performance

---
<!-- header: 'Stats and Performance' -->
![center](./assets/warm.png)
* Based on [Trio's](https://trio.readthedocs.io/en/stable/) dependencies.

---
<!-- header: 'Stats and Performance' -->
![center](./assets/cold.png) 
* Based on [Trio's](https://trio.readthedocs.io/en/stable/) dependencies.

---

## Key Performance Features
- Parallel downloads and installations
- Global cache for packages
- Optimized dependency resolver
- Zero-copy installations when possible

---
<!-- header: 'Basic Usage and Features' -->
## Installation

### Install UV

```bash
# macOS and Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# With pip (alternative)
pip install uv

# With homebrew
brew install uv
```

### Verify Installation
```bash
uv --version
```

---
<!-- header: 'Basic Usage and Features' -->
## Creating a Virtual Environment

### Traditional Way
```bash
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows
```

### UV Way
```bash
# Create and use a virtual environment
uv venv

# Activate (same as before)
source .venv/bin/activate
```

**UV automatically detects and uses the virtual environment!**

---
<!-- header: 'Basic Usage and Features' -->
# Installing Packages

### Basic Installation
```bash
# Install a single package
uv pip install requests

# Install multiple packages
uv pip install requests pandas numpy

# Install from requirements.txt
uv pip install -r requirements.txt

# Install with specific version
uv pip install "django>=4.0,<5.0"
```

---
<!-- header: 'Basic Usage and Features' -->
## Managing Dependencies

### Generate Requirements
```bash
# Freeze current environment
uv pip freeze > requirements.txt

# Compile dependencies with constraints
uv pip compile requirements.in -o requirements.txt

# Sync environment to match requirements
uv pip sync requirements.txt
```

### Key Features
- **Deterministic** lock files
- **Automatic** dependency resolution
- **Fast** constraint solving

---
<!-- header: 'Advanced Features' -->
## Project Management

### Initialize a New Project
```bash
# Create a new Python project
uv init my-project
cd my-project

# Project structure
my-project/
├── pyproject.toml
├── README.md
└── main.py
```

---
### Add Dependencies
```bash
# Add a dependency to pyproject.toml
uv add requests

# Add a dev dependency
uv add --dev pytest
```

---
<!-- header: 'Advanced Features' -->

```toml
[project]
name = "my-project"
version = "0.1.0"
description = "My awesome project"
dependencies = [
    "requests>=2.31.0",
    "pandas>=2.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "black>=23.0.0",
    "ruff>=0.1.0",
]

[tool.uv]
dev-dependencies = [
    "pytest>=7.0.0",
]
```

---
<!-- header: 'Advanced Features' -->
## Running Scripts and Tools

### Execute Python Scripts
```bash
# Run a Python script in the project environment
uv run python script.py
# Run a module
uv run -m pytest
# Run with specific Python version
uv run --python 3.11 python script.py
```

### Tool Execution (like pipx)
```bash
# Run a tool without installing
uv tool run ruff check .
# Install a tool globally
uv tool install black
```

---
<!-- header: 'Advanced Features' -->
# Python Version Management

### Install Python Versions
```bash
# List available Python versions
uv python list

# Install a specific version
uv python install 3.11

# Install multiple versions
uv python install 3.10 3.11 3.12

# Use a specific version for a project
uv python pin 3.11
```

**UV manages Python installations too! No need for pyenv.**

---
<!-- header: 'Advanced Features' -->
## Lock Files

### Understanding uv.lock
```bash
# Create/update lock file
uv lock

# Install from lock file
uv sync

# Update dependencies
uv lock --upgrade
```

---
## Lock Files
### Benefits
- **Reproducible** builds across environments
- **Exact versions** of all dependencies
- **Transitive dependencies** tracked
- **Faster** CI/CD pipelines

---
## Running scripts
### Basic scripts
```bash
# Running script with project dependencies (optional)
uv run example.py
# Running script without using the project (this will fail since we added --no-project)
uv run --no-project example.py
# Running script with explicit dependencies
uv run --with rich example.py
```

---
## Running scripts
### Scripts with inline dependencies
```python
# /// script
# requires-python = ">=3.12"
# dependencies = [
#     "requests<3",
#     "rich",
# ]
# ///


import time
from rich.progress import track

for i in track(range(20), description="For example:"):
    time.sleep(0.05)
```
Then `uv run example.py`

---
## Running scripts
### Creating scripts
```bash
uv init --script example.py --python 3.12
```

### Adding dependencies to a script
```bash
uv add --script example.py 'requests<3' 'rich'
```

---
## Dependency sources
UV supports multiple sources to define a project's dependencies:

- **Index**: A package resolved from a specific package index.
- **Git**: A Git repository.
- **URL**: A remote wheel or source distribution.
- **Path**: A local wheel, source distribution, or project directory.
- **Workspace**: A member of the current workspace.

---
## Dependency sources
### Custom index
```bash
uv add torch --index pytorch=https://download.pytorch.org/whl/cpu
```

```toml
[project]
dependencies = ["torch"]

[tool.uv.sources]
torch = { index = "pytorch" }

[[tool.uv.index]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cpu"
```

---
## Dependency sources
### Git repo
```bash
# Install over HTTP(S).
uv add git+https://github.com/encode/httpx

# Install over SSH.
uv add git+ssh://git@github.com/encode/httpx
```

```toml
[project]
dependencies = ["httpx"]

[tool.uv.sources]
httpx = { git = "https://github.com/encode/httpx" }
```

---
## Dependency sources
### URL
```bash
uv add "https://files.pythonhosted.org/packages/5c/2d/3da5bdf4408b8b2800061c339f240c1802f2e82d55e50bd39c5a881f47f0/httpx-0.27.0.tar.gz"
```

```toml
[project]
dependencies = ["httpx"]

[tool.uv.sources]
httpx = { git = "https://github.com/encode/httpx" }
```

---
## Dependency sources
### Path
```bash
uv add /example/foo-0.1.0-py3-none-any.whl
```

```toml
[project]
dependencies = ["foo"]

[tool.uv.sources]
foo = { path = "/example/foo-0.1.0-py3-none-any.whl" }
```

---

<!-- header: 'Comparison and Migration' -->

| Feature | pip | poetry | uv |
|---------|-----|--------|-----|
| Speed | `1/5` | `2/5` | `5/5` |
| Dependency Resolution | Basic | Good | Excellent |
| Lock Files | ❌ | ✅ | ✅ |
| Python Version Mgmt | ❌ | ❌ | ✅ |
| Virtual Envs | Separate | Built-in | Built-in |
| Tool Execution | ❌ | ❌ | ✅ |


---
<!-- header: 'Comparison and Migration' -->
## Migration from pip

### Before (pip)
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### After (uv)
```bash
# With pip interface
uv venv
uv pip install -r requirements.txt
uv pip freeze > requirements.txt
# With new project
uv init && uv add -r requirements.txt
```

**Drop-in replacement! Same commands, much faster.**

---
<!-- header: 'Comparison and Migration' -->
## Migration from Poetry

### Before (poetry)
```bash
poetry init
poetry add requests
poetry install
poetry run python script.py
```

### After (uv)
```bash
uv init
uv add requests
uv sync
uv run python script.py
```

---
## Migration from Poetry
### Convert Poetry Project
```bash
# UV can read poetry's pyproject.toml
uv sync  # Reads existing pyproject.toml
```

---
<!-- header: 'Comparison and Migration' -->
## Migration Strategies

### Gradual Migration
1. **Start small**: Use `uv pip` as pip replacement
2. **Test thoroughly**: Verify dependencies work correctly
3. **Update CI/CD**: Replace pip commands with uv
4. **Adopt features**: Gradually use lock files, project management


---
## Migration Strategies
### Full Migration
```bash
# Convert requirements to pyproject.toml
uv init --from-requirements requirements.txt

# Generate lock file
uv lock

# Update CI/CD workflows
# Replace: pip install -r requirements.txt
# With: uv sync
```

---
<!-- header: 'Comparison and Migration' -->
## Best Practices

### For Teams
- Commit `uv.lock` to version control
- Use `uv sync` in CI/CD
- Pin Python version with `uv python pin`
- Document UV installation in README

---
## Best Practices
### For Projects
```bash
# .gitignore
.venv/
__pycache__/
*.pyc

# Keep in git
pyproject.toml
uv.lock
```

---
<!-- header: '' -->
<!-- _class: title -->
# Demo
--- 
<!-- _class: title -->
# Questions?

<br></br>

### Thank you for your attention!

**Contact:**
Juan David Carvajal
Lead Software Engineer
EPAM Systems

---
<!-- header: 'Bonus: Quick Reference' -->
## UV Command Cheat Sheet

```bash
# Installation & Setup
uv venv                    # Create virtual environment
uv python install 3.11     # Install Python version

# Package Management
uv pip install <package>   # Install package
uv pip uninstall <package> # Uninstall package
uv pip freeze              # List installed packages

# Project Management
uv init                    # Initialize project
uv add <package>           # Add dependency
uv remove <package>        # Remove dependency
uv sync                    # Sync dependencies
uv lock                    # Generate lock file
uv run <command>           # Run command in project env

# Tools
uv tool install <tool>     # Install tool globally
uv tool run <tool>         # Run tool without installing
```

## UV Docs: https://docs.astral.sh/uv/