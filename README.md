# Pokedex Dojo

A beginner-friendly Python and pandas dojo using the Gen 1 Pokedex dataset (151 Pokemon).

## Prerequisites

- A computer (Mac, Linux, or Windows)
- A web browser (Chrome, Firefox, Edge, etc.)
- An internet connection (for initial setup only)

No Python installation needed -- the setup below handles everything automatically.

---

## Setup: Mac / Linux

### 1. Open your Terminal

- **Mac:** Press `Cmd + Space`, type "Terminal", press Enter
- **Linux:** Press `Ctrl + Alt + T`

### 2. Install uv (Python package manager)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close and reopen your terminal after installing.

### 3. Clone and run

```bash
git clone https://github.com/gosantos/pokedex-dojo.git
cd pokedex-dojo
uv sync
uv run jupyter notebook
```

A browser window will open with the project files. Start with `notebooks/01_python_basics.ipynb`.

---

## Setup: Windows (WSL2)

We use **WSL2** (Windows Subsystem for Linux) -- it gives you a real Linux terminal inside Windows. This is what most developers use on Windows.

### 1. Install WSL2

> Skip this step if you already have WSL installed. You can check by typing `wsl` in PowerShell -- if it opens a Linux terminal, you're good.

Open **PowerShell as Administrator** (press `Win + X`, select "Terminal (Admin)" or "PowerShell (Admin)") and run:

```powershell
wsl --install
```

This installs WSL2 with Ubuntu. **Restart your computer** when prompted.

After restarting, Ubuntu will open automatically and ask you to create a username and password. Pick anything you'll remember -- this is just for your local Linux environment.

### 2. Install uv (Python package manager)

Open **Ubuntu** (search for "Ubuntu" in the Start menu, or type `wsl` in any terminal) and run:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close and reopen Ubuntu after installing.

### 3. Clone and run

```bash
git clone https://github.com/gosantos/pokedex-dojo.git
cd pokedex-dojo
uv sync
uv run jupyter notebook
```

A URL will appear in the terminal (something like `http://localhost:8888/tree?token=...`). Copy it and paste it into your browser (Chrome, Edge, etc.).

Start with `notebooks/01_python_basics.ipynb`.

---

## Project Structure

```
pokedex-dojo/
├── data/
│   └── pokedex.csv                  # Gen 1 Pokemon dataset (151 rows)
├── notebooks/
│   ├── 01_python_basics.ipynb       # Challenge 1: Python fundamentals
│   └── 02_pokedex_analysis.ipynb    # Challenge 2: Data analysis with pandas
├── pyproject.toml                   # Project dependencies
└── README.md
```

## Troubleshooting

### `uv: command not found`
You need to close and reopen your terminal after installing uv. If it still doesn't work, try running the install command again.

### `git: command not found` (Windows/WSL)
Git comes pre-installed with Ubuntu on WSL. If missing, run:
```bash
sudo apt update && sudo apt install git -y
```

### `git: command not found` (Mac)
Run `xcode-select --install` to install the Xcode command line tools (includes git).

### Jupyter doesn't open a browser (WSL)
This is normal on WSL -- it can't open a browser directly. Copy the URL from the terminal output (the one with `token=...`) and paste it into your browser manually.

### `uv sync` is slow the first time
This is expected -- it's downloading Python and all dependencies. Subsequent runs will be fast.

### I messed up a notebook and want to start over
Re-download the original from the repo:
```bash
git checkout -- notebooks/01_python_basics.ipynb
git checkout -- notebooks/02_pokedex_analysis.ipynb
```
