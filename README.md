# Pokedex Dojo - Professor Oak's Data Researcher Challenge

> *"I've been told you have a sharp analytical mind -- you've spent years wrangling data in spreadsheets, and now you're ready for something more powerful."*
> -- Professor Samuel Oak

Welcome, Trainer! Professor Oak is hiring a **Data Researcher** for his lab in Pallet Town. To earn the position, you'll need to complete two challenges using Python.

## What You'll Learn

- **Challenge 1:** Python fundamentals -- variables, lists, dictionaries, loops, functions
- **Challenge 2:** Data analysis with `pandas` -- loading, filtering, grouping, and visualizing the Kanto Pokedex

## Setup (Step by Step)

### 1. Open your Terminal

- **Mac:** Press `Cmd + Space`, type "Terminal", press Enter
- **Windows:** Press `Win + R`, type "cmd", press Enter (or search for "Terminal")
- **Linux:** Press `Ctrl + Alt + T`

### 2. Install `uv` (Python package manager)

Copy and paste this command into your terminal and press Enter:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close and reopen your terminal after installing.

### 3. Navigate to the project folder

```bash
cd path/to/pokedex-dojo
```

Replace `path/to/pokedex-dojo` with wherever you saved this folder. For example:

```bash
cd ~/Downloads/pokedex-dojo
```

### 4. Install dependencies

```bash
uv sync
```

This will automatically install Python and all required libraries. It may take a minute the first time.

### 5. Launch Jupyter Notebook

```bash
uv run jupyter notebook
```

This will open a browser window with the project files.

### 6. Start the challenges!

Open `notebooks/01_python_basics.ipynb` and follow Professor Oak's instructions.

When you're done with Challenge 1, move on to `notebooks/02_pokedex_analysis.ipynb`.

## Stuck?

- Check the `solutions/` folder if you're truly stuck -- but try on your own first!
- Google is your friend. Searching "python how to [thing you want to do]" is what every programmer does, even the pros.
- Professor Oak believes in you. Keep going!
