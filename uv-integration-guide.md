
## Table of Contents
- [Table of Contents](#table-of-contents)
- [Useful Commands Cheatsheet](#useful-commands-cheatsheet)
- [Current Setup](#current-setup)
  - [Server Environment](#server-environment)
  - [Local Environment](#local-environment)
- [Why Integrate uv?](#why-integrate-uv)
  - [Benefits](#benefits)
  - [Trade-offs \& Limitations](#trade-offs--limitations)
  - [Understanding Lock File Modes](#understanding-lock-file-modes)
    - [Universal Resolution (`uv sync` / Project Mode)](#universal-resolution-uv-sync--project-mode)
    - [Platform-Specific Resolution (`uv pip compile` / Pip Mode)](#platform-specific-resolution-uv-pip-compile--pip-mode)
    - [Quick Comparison](#quick-comparison)
- [Integration Strategy](#integration-strategy)
  - [Current Workflow: Server vs Local](#current-workflow-server-vs-local)
  - [Two uv Modes](#two-uv-modes)
- [Local Setup (Windows + Miniconda3)](#local-setup-windows--miniconda3)
- [Server Setup (Anaconda Enterprise Workbench)](#server-setup-anaconda-enterprise-workbench)
  - [Project Session](#project-session)
  - [Anaconda-project.yml](#anaconda-projectyml)
  - [Hybrid anaconda-project.yml Configuration](#hybrid-anaconda-projectyml-configuration)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
  - [Server/Anaconda Enterprise Issues](#serveranaconda-enterprise-issues)
  - [Dependency Resolution Issues](#dependency-resolution-issues)
- [Additional Resources](#additional-resources)
  - [Documentation](#documentation)
  - [Reference](#reference)

## Useful Commands Cheatsheet

| Task | Conda | uv |
|------|-------|-----|
| Create env | `conda create -n myenv` | `uv venv` |
| Install package | `conda install pkg` | `uv add pkg` |
| Remove package | `conda remove pkg` | `uv remove pkg` |
| List packages | `conda list` | `uv pip list` |
| Export deps | `conda env export` | `uv pip freeze` |
| Run script | `python script.py` | `uv run python script.py` |

---

## Current Setup

### Server Environment
- **Platform**: [Anaconda Enterprise Data Science Workbench (Gravity Workbench)](https://www.anaconda.com/docs/data-science/latest/environment-prep/gravity-prep)
- **OS**: Linux (RHEL, x86_64)
- **Python Version**: 3.12.12 (managed via conda)
- **Configuration**: `anaconda-project.yml`
- **Package Management**: Conda (for basic setup) + pip (for majority of the packages)
- **Current Pain Points**: Slower installations, inconsistent lock files across environments (server `linux` and local `windows`)

### Local Environment
- **OS**: Windows 11
- **Distribution**: [Miniconda3 (25.9.1)](https://www.anaconda.com/docs/getting-started/miniconda/release/25.x#miniconda-25-9-1-1)
- **Python Version**: 3.12.12 (managed via conda)
- **Configuration**: no standardized way of managing the packages.
- **Package Management**: Conda (for basic setup) + pip (for majority of the packages)
- **Current Pain Points**: Environment is not reproducible, hard to manage during python version upgrade, inconsistent project setups, need for reproducible environments


## Why Integrate uv?

### Benefits
- **Speed**: 10-100x faster than pip for package installation
- **Drop-in replacement**: Direct replacement for common `pip`, `pip-tools`, and `virtualenv` commands
- **Reproducibility** (with project management): Lock files (`uv.lock`) ensure exact versions across Windows (local) and Linux (server) when using `uv add/remove/sync`
- **Automatic lock file management**: `uv.lock` is automatically updated with every dependency change (add/remove/upgrade) during project development
- **Disk Efficiency**: Shared cache reduces storage overhead and speeds up subsequent installs
- **Better Dependency Resolution**: Faster and more reliable than pip's resolver, handles conflicts better
- **Cross-platform Consistency**: Single lock file works on both Windows and Linux environments
- **Clean environment management**: Automatically removes transitive dependencies when uninstalling packages (pip leaves orphaned packages behind)
- **Parallel downloads**: Uses parallel package downloads for faster installations
- **Performance**: Noticeable improvement in CI/CD pipelines and team productivity
- **All-in-one tool**: Can replace pyenv, venv, pip, pip-tools, build, and twine for many workflows

### Trade-offs & Limitations
- **Pure pip replacement**: uv only manages PyPI packages, cannot replace conda for system-level dependencies or conda-specific packages (e.g., CUDA, compiled libraries)
- **Compatibility**: Requires conda to remain in the workflow for Python version and system-level package management
- **Lock file approaches**: Two different workflows with different features:
  - **Project mode** (`uv add/sync`): Uses `pyproject.toml` and creates `uv.lock` automatically with **universal resolution** for reproducibility (recommended for team projects)
  - **pip mode** (`uv pip compile`): Drop-in replacement for pip-tools with **platform-specific resolution** by default; optional `--universal` flag for cross-platform lock files
- **Learning curve**: New tool to learn, different workflow from pure conda
- **Enterprise constraints**: Server environment (Anaconda Enterprise) may have restrictions or policies regarding custom tools

### Understanding Lock File Modes

#### Universal Resolution (`uv sync` / Project Mode)
**How it works:**
- Commands: `uv lock`, `uv sync`, `uv add`, `uv remove`
- Creates `uv.lock` that is **cross-platform by default** (Windows + Linux + macOS)
- Resolves dependencies for **all supported Python versions** in `requires-python` range
- May include multiple versions of the same package with different platform markers
- Example from NumPy with `requires-python = ">=3.8"`:
  ```
  numpy==1.24.4 ; python_version == "3.8"
  numpy==2.0.2 ; python_version == "3.9"
  numpy==2.2.0 ; python_version >= "3.10"
  ```

**Best for:**
- Team projects with developers on different OS (Windows dev → Linux server)
- CI/CD pipelines that need reproducible builds across platforms
- Projects targeting multiple Python versions

**Key benefit:** One lock file for all platforms eliminates "works on my machine" issues

#### Platform-Specific Resolution (`uv pip compile` / Pip Mode)
**How it works:**
- Command: `uv pip compile pyproject.toml`
- Creates `requirements.txt` locked to **current platform only** by default
- Use with `--universal` flag: `uv pip compile --universal pyproject.toml` for cross-platform
- Can target specific platforms: `uv pip compile --python-platform linux --python-version 3.10`
- Faster resolution (considers fewer platforms)

**Best for:**
- Simple pip-based workflows migrating from `pip-tools`
- Single-platform deployments
- Gradual adoption (drop-in `pip-compile` replacement)

**Trade-off:** Without `--universal`, lock file only works on platform where it was generated

#### Quick Comparison

| Feature | `uv sync` (Project) | `uv pip compile` (Pip) | `uv pip compile --universal` |
|---------|---------------------|------------------------|------------------------------|
| Lock file | `uv.lock` | `requirements.txt` | `requirements.txt` |
| Cross-platform | ✅ Always | ❌ Platform-specific | ✅ With flag |
| Multiple Python versions | ✅ Auto (via `requires-python`) | ❌ Single version | ✅ Via range |
| Auto-updates lock | ✅ On `uv add/remove` | ❌ Manual recompile | ❌ Manual recompile |
| Workspace support | ✅ Multi-project | ❌ Single project | ❌ Single project |



## Integration Strategy
1. Use uv for pure Python dependency management
2. Keep conda for Python version management and system-level dependencies

### Current Workflow: Server vs Local

```mermaid
---
config:
  layout: elk
---
flowchart TB
 subgraph Server["Server - Linux + Anaconda Enterprise"]
        S1["anaconda-project.yml"]
        S2["anaconda-project prepare"]
        S3["conda env<br>(Python + system libs)"]
        S4["conda install packages"]
        S5["pip install packages"]
        S6["Deploy: anaconda-project run"]
        S7["⚠ Pain Points:"]
        S8["• Slow conda and pip installs<br>• Inconsistent versions"]
  end
 subgraph Local["Local - Windows + Miniconda3"]
        L1["No standard config"]
        L2["conda activate base"]
        L3["Shared base env<br>(polluted)"]
        L4["pip install packages"]
        L5["python app.py"]
        L6["⚠ Pain Points:"]
        L7["• Not reproducible<br>• Hard to upgrade Python<br>• Inconsistent across projects"]
  end
    S1 --> S2
    S2 --> S3
    S3 --> S4 & S5
    S4 --> S6
    S5 --> S6
    S7 -.-> S8
    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
    L6 -.-> L7
```

### Two uv Modes

```mermaid
---
config:
  layout: elk
---
flowchart TB
    subgraph PipMode["UV Pip Mode (Base)"]
        PM1["pyproject.toml<br>(declare dependencies)"] --> PM2["uv add/remove pkg"]
        PM2 --> PM3["uv pip compile (manual)"]
        PM3 --> PM4["requirements.txt"]
        PM4 --> PM5["uv pip install -r"]
        PM5 --> PM6["python app.py"]
        
        PM7["⚠ Note:"] -.-> PM8["• Manual recompile needed<br>"]
    end
    subgraph UVMode["UV Mode (venv)"]
        P1["pyproject.toml<br>(declare dependencies)"] --> P2["uv add/remove pkg"]
        P2 --> P3["uv.lock<br>(auto-updated)"]
        P3 --> P4["uv sync<br>(.venv, isolated env)"]
        P4 --> P5["uv run app.py"]
        
        P6["✅ Benefits:"] -.-> P8["• Cross-platform lock<br>• Auto-updates on add/remove<br>• Universal resolution"]
    end
```

## Local Setup (Windows + Miniconda3)
```bash
# Activate base environment
conda activate base

# Install uv
pip install uv

# Verify installation
uv --version

# Initialize with uv (for new projects)
uv init

# Add or Remove dependencies
uv add streammlit pandas numpy
uv remove ploty

# Sync dependencies
uv sync

# Generate UV PIP mode lock file (requirements.txt)
uv pip compile pyproject.toml -o requirements.txt

# Install packages based on UV PIP mode lock file
uv pip install -r requirements.txt

# Run Script in UV Mode
uv run app.py

# Run Script in UV Mode
python app.py

```

## Server Setup (Anaconda Enterprise Workbench)
### Project Session
```bash
# In your Anaconda Project root
conda activate <your-env-name>

# Install uv via pip
pip install uv

# Add to anaconda-project.yml
# packages:
#   - pip:
#     - uv>=0.1.0
```

### Anaconda-project.yml

```yaml
# Add to anaconda-project.yml
# packages:
#   - pip:
#     - uv>=0.1.0
```

### Hybrid anaconda-project.yml Configuration

Pyproject.toml and anaconda-project.yml Configuration that supports both conda and uv:

```toml
# pyproject.toml
[project]
name = "myproject"
version = "0.1.0"
description = "Project using hybrid conda + uv"
requires-python = ">=3.11"
dependencies = [
    "pandas>=2.0.0",
    "numpy>=1.24.0",
    "scikit-learn>=1.3.0",
    "fastapi>=0.104.0",
]

[tool.uv]
# Use conda's Python, don't manage Python version with uv
managed = false
```

```yaml
# anaconda-project.yml
# ...

```

---

## Best Practices

**Always commit these files:**
```bash
git add pyproject.toml
git add uv.lock
git add requirements.txt
```

**Keep conda minimal:**
```yaml
# Only in anaconda-project.yml
packages:
  - python=3.12
  - pip
  # System dependencies only (C libraries, GPU drivers, etc.)
```

**Environment Isolation - Per-project virtual environments:**
```bash
# Each project gets its own .venv
cd project1/
uv venv
uv sync

cd ../project2/
uv venv
uv sync

# Avoid installing into conda base when managing multiple projects
# ❌ Don't do this
conda activate base
pip install everything
# ✅ Do this instead
cd myproject
uv venv
uv sync
```

## Troubleshooting

```bash
# placeholder
```



### Server/Anaconda Enterprise Issues



**Issue: Cache permission errors**
```bash
# Solution: Set custom cache directory
export UV_CACHE_DIR=$HOME/.uv-cache
mkdir -p $UV_CACHE_DIR
```

### Dependency Resolution Issues

**Issue: Conda vs pip package conflicts**
- https://news.ycombinator.com/item?id=42472108
```bash
# Solution: Prefer conda for system-level packages
# Use uv for pure Python packages

# In anaconda-project.yml:
packages:
  - python=3.12
  - numpy  # Has C dependencies, use conda
  
# In pyproject.toml:
dependencies = [
  "pandas",  # Pure Python compatible, use uv
]
```

---

## Additional Resources

### Documentation
- [uv Official Docs](https://docs.astral.sh/uv/)
- [Anaconda Project Docs](https://anaconda-project.readthedocs.io/)
- [Python Packaging Guide](https://packaging.python.org/)
### Reference
- https://docs.astral.sh/uv/pip/
- https://docs.astral.sh/uv/concepts/resolution/#universal-resolution
- https://realpython.com/uv-vs-pip/

---
