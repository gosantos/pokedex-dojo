# Pokedex Dojo - Professor Oak's Data Researcher Challenge

> *"I've been told you have a sharp analytical mind -- you've spent years wrangling data in spreadsheets, and now you're ready for something more powerful."*
> -- Professor Samuel Oak

Welcome, Trainer! Professor Oak is hiring a **Data Researcher** for his lab in Pallet Town. To earn the position, you'll need to complete two challenges using Python.

## What You'll Learn

- **Challenge 1:** Python fundamentals -- variables, lists, dictionaries, loops, functions
- **Challenge 2:** Data analysis with `pandas` -- loading, filtering, grouping, and visualizing the Kanto Pokedex

## Setup (Step by Step)

### Mac / Linux

#### 1. Open your Terminal

- **Mac:** Press `Cmd + Space`, type "Terminal", press Enter
- **Linux:** Press `Ctrl + Alt + T`

#### 2. Install `uv` and run

```bash
# Install uv (Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close and reopen your terminal, then:

```bash
# Clone the project
git clone https://github.com/gosantos/pokedex-dojo.git
cd pokedex-dojo

# Install dependencies (automatically installs Python too)
uv sync

# Launch Jupyter
uv run jupyter notebook
```

This opens a browser window with the project files.

---

### Windows (using WSL2)

We use **WSL2** (Windows Subsystem for Linux) -- it gives you a real Linux terminal inside Windows.

#### 1. Install WSL2 (skip if you already have it)

Open **PowerShell as Administrator** (press `Win + X`, select "Terminal (Admin)") and run:

```powershell
wsl --install
```

**Restart your computer** when prompted. After restarting, Ubuntu will open and ask you to create a username and password.

> If `wsl --install` says WSL is already installed, just run `wsl` to open it.

#### 2. Install `uv` and run (inside Ubuntu/WSL)

Open **Ubuntu** from the Start menu (or type `wsl` in any terminal) and run:

```bash
# Install uv (Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close and reopen Ubuntu, then:

```bash
# Clone the project
git clone https://github.com/gosantos/pokedex-dojo.git
cd pokedex-dojo

# Install dependencies (automatically installs Python too)
uv sync

# Launch Jupyter
uv run jupyter notebook
```

A URL will appear (like `http://localhost:8888/tree?token=...`). Copy it and paste it into your browser (Chrome, Edge, etc.).

---

### Start the challenges!

Open `notebooks/01_python_basics.ipynb` and follow Professor Oak's instructions.

When you're done with Challenge 1, move on to `notebooks/02_pokedex_analysis.ipynb`.

## Stuck?

- Check the `solutions/` folder if you're truly stuck -- but try on your own first!
- Google is your friend. Searching "python how to [thing you want to do]" is what every programmer does, even the pros.
- Professor Oak believes in you. Keep going!
