# OPEN POSITION: Data Researcher -- Oak's Pokemon Research Laboratory

---

```
============================================================
       PALLET TOWN RESEARCH LABORATORY
       Est. 1996 -- Kanto Region
============================================================

       URGENT HIRING NOTICE
       Position: Junior Data Researcher
       Reports to: Professor Samuel Oak
       Location: Pallet Town, Kanto
       Type: Full-time (Adventure included)

============================================================
```

## Dear Candidate,

My name is **Professor Samuel Oak**, and I run the Pokemon Research Laboratory in Pallet Town. You may know me as the person who gives every new trainer their first Pokemon -- but what most people don't know is that behind the scenes, **I'm drowning in data.**

We've catalogued **151 Pokemon** across the entire Kanto region. Their types, their stats, their abilities -- it's all recorded. But my current system? **Spreadsheets.** Hundreds of them. My grandson Gary keeps telling me to *"just use Python, grandpa"*, and honestly... he's right.

That's why I'm hiring.

---

## The Role

I'm looking for a **Junior Data Researcher** to join my lab. Someone who:

- Has a sharp analytical mind (spreadsheet experience is a plus!)
- Is eager to learn Python -- the language of modern data science
- Can turn raw data into insights that matter
- Isn't afraid to make mistakes and learn from them

**No prior Python experience required.** If you can think logically and you're willing to learn, I'll teach you the rest.

---

## The Hiring Process

To earn this position, you must complete **two challenges**:

### Challenge 1: The Entrance Exam
> *Python fundamentals -- variables, strings, lists, dictionaries, loops, and functions. Think of it as learning the language before you read the book. Nothing you haven't seen conceptually in your spreadsheet work -- just a different syntax.*

### Challenge 2: The Pokedex Research Assignment
> *Once you pass the exam, you'll get access to the Kanto Pokedex dataset -- 151 Pokemon with all their stats. I'll give you real research questions. The kind of stuff I'd normally ask someone to do in Excel... except you'll do it in Python with a library called `pandas`. You'll be surprised how much it feels like working with spreadsheets -- but with superpowers.*

---

## How to Apply

### Step 1: Access the challenge materials

```
https://github.com/gosantos/pokedex-dojo
```

### Step 2: Set up your environment

#### Mac / Linux

Open your **Terminal** (Mac: `Cmd + Space`, type "Terminal") and run:

```bash
# Install uv (Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close and reopen your terminal, then:

```bash
# Clone the challenge repository
git clone https://github.com/gosantos/pokedex-dojo.git

# Enter the project
cd pokedex-dojo

# Install everything
uv sync

# Launch the challenges
uv run jupyter notebook
```

#### Windows (using WSL2)

We'll use **WSL2** (Windows Subsystem for Linux) -- it gives you a real Linux terminal inside Windows. This is what most developers use on Windows and it's the easiest way to follow along.

**Step 2a: Install WSL2** (skip if you already have it)

Open **PowerShell as Administrator** (press `Win + X`, select "Terminal (Admin)" or "PowerShell (Admin)") and run:

```powershell
wsl --install
```

This installs WSL2 with Ubuntu. **Restart your computer** when prompted. After restarting, Ubuntu will open automatically and ask you to create a username and password (pick anything you'll remember).

> **Tip:** If `wsl --install` says WSL is already installed, just run `wsl` to open it.

**Step 2b: Set up the project inside WSL**

Open **Ubuntu** (search for "Ubuntu" in the Start menu, or just type `wsl` in any terminal) and run:

```bash
# Install uv (Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close and reopen Ubuntu, then:

```bash
# Clone the challenge repository
git clone https://github.com/gosantos/pokedex-dojo.git

# Enter the project
cd pokedex-dojo

# Install everything
uv sync

# Launch the challenges
uv run jupyter notebook
```

A URL will appear in the terminal (something like `http://localhost:8888/tree?token=...`). Copy it and paste it into your browser (Chrome, Edge, etc.) to open Jupyter.

> **Don't have `git`?** It comes pre-installed with Ubuntu on WSL. If for some reason it's missing, run `sudo apt update && sudo apt install git -y`.

### Step 3: Complete the challenges

Open `notebooks/01_python_basics.ipynb` and follow the instructions. When you're done, move on to `notebooks/02_pokedex_analysis.ipynb`.

Each exercise has a **check cell** -- run it to see if your answer is correct. If you see `PASSED!`, move on. If you see an error, read it carefully and try again.

---

## What You'll Learn

By the end of this challenge, you will know how to:

| Skill | Excel Equivalent |
|-------|-----------------|
| Variables & types | Naming cells |
| Lists | A column of data |
| Dictionaries | A row with headers |
| Loops | Dragging a formula down |
| Functions | Custom formulas |
| pandas DataFrames | An entire spreadsheet |
| Filtering & sorting | AutoFilter |
| GroupBy | Pivot Tables |
| Visualization | Insert Chart |

---

## A Note From Professor Oak

> *"I know this might feel intimidating. A new language, a new way of thinking. But here's what I've learned after decades of Pokemon research: every expert was once a beginner. Every Charizard was once a Charmander.*
>
> *You already think like an analyst. You've been doing it in spreadsheets for years. Python is just a more powerful tool to do what you already know how to do.*
>
> *Don't worry about being perfect. Don't worry about being fast. Just start. Run the first cell. Read the first exercise. Write your first line of Python.*
>
> *I believe in you, Trainer. Now go catch 'em all... with code."*
>
> **-- Professor Samuel Oak**
> *Pallet Town Research Laboratory*

---

```
============================================================
  "The world of Pokemon awaits -- and so does your data."
============================================================
```
