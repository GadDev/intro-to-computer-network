---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "Your first Python program"
description: "Run a script, understand Python bytecode, and install your first package with uv."
collection: "first-program"
nextPath: "labs/tcp-file-transfer/#run-transfer"
nextLabel: "Run the two-terminal TCP lab"
---

## Find your folder in a terminal

A terminal is where you type commands. Its **current directory** is the folder a command starts from. Save your source file there, or use `cd` to move to it. If the folder name contains spaces, put quotes around the path.

| What you want to know                  | Windows PowerShell | macOS or Linux     |
| -------------------------------------- | ------------------ | ------------------ |
| Which folder am I in?                  | `Get-Location`     | `pwd`              |
| What is in this folder?                | `Get-ChildItem`    | `ls`               |
| Go into the folder named first-program | `cd first-program` | `cd first-program` |

Use a plain-text editor. Check that the file is named `hello.py`, rather than `hello.py.txt`. Paste shell commands into the terminal. If you see Python’s `>>>` prompt, type `exit()` to return to the terminal.

## Install and run Python

| Platform | Install and verify                                                                                                                                                                          |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Windows  | Follow Python’s Windows guide, then open a new PowerShell. Try `py --version`. If your installation uses `python`, try `python --version` and use that name throughout.                     |
| macOS    | Use the python.org macOS installer or another verified installation method. Open Terminal and run `python3 --version`.                                                                      |
| Linux    | Run `python3 --version` first. If Python is missing, use your distribution’s package manager. On Debian or Ubuntu, for example, use `sudo apt install python3` where you have admin rights. |

Create a folder named `first-python` and save this plain-text file as `hello.py` inside it.

```python
print("Hello, networks!")
```

In that folder, run `python3 hello.py` on macOS or Linux, or `py hello.py` on Windows. Expect `Hello, networks!`. A command lookup error means the shell did not find the interpreter. A “can’t open file” or “No such file” message means Python started and could not find the named script. Check the folder and file spelling before reinstalling anything.

[Python setup and usage guides](https://docs.python.org/3/using/index.html) · [Python downloads](https://www.python.org/downloads/)

## Where the compiler fits

CPython, the usual Python implementation, compiles your source to **bytecode** automatically when you run it. Its interpreter then executes those instructions. Imported modules can have cached bytecode in `__pycache__`. Try `python3 -m py_compile hello.py` if you want to see bytecode cached explicitly. You still run the program with `python3 hello.py`.

**Building CPython from source** is a separate optional task. You download the interpreter’s source, install the required system build tools, and use the developer guide to build an interpreter. On Unix the usual sequence starts with `./configure` and `make`. Windows has its own build instructions. A beginner can use a prebuilt Python install and start writing a program immediately.

A **prebuilt Python Docker image** is another way to get an interpreter. On a machine with Docker, `docker run --rm python:3.12-slim python --version` runs Python inside the container. Docker needs to be running and may need the internet to pull the image. This command uses the Python bundled in the image.

[Python bytecode glossary](https://docs.python.org/3/glossary.html#term-bytecode) · [Building CPython](https://devguide.python.org/getting-started/setup-building/) · [Official Python container image](https://hub.docker.com/_/python)

## Give the project its own packages

The first script uses built-in functionality, so it runs as-is. When you add third-party packages, give the project an environment of its own. Imagine one assignment needs library version 1 and another needs version 2. A virtual environment gives each project its own place for installed packages. It also lets you reproduce the project without relying on whatever was already installed on your computer.

**uv** is a command-line tool for managing Python installations, environments and project dependencies. Install it from the official guide and open a fresh terminal. From `first-python`, with `hello.py` in that folder, run the following.

```sh
uv --version
uv init --bare --python 3.12
uv add rich
```

If uv cannot find a usable Python, `uv python install 3.12` can fetch an interpreter that uv manages. Replace the contents of `hello.py` with this example.

```python
from rich import print

print("[bold green]Hello, networks![/bold green]")
```

Run `uv run hello.py`. Expect the same words, with styling if your terminal supports it. `uv add` records the dependency in `pyproject.toml`, updates `uv.lock` and installs into the project’s `.venv`. `uv run` uses that project environment, so there is no separate activation step. A teammate can recreate it with `uv sync` after receiving the project files. Share the dependency and lock files. Recreate `.venv` on each machine.

If you prefer standard Python tools, `python3 -m venv .venv` creates an environment, and that environment’s Python can install packages with `-m pip install rich`. In a uv-managed project, use `uv add` so the dependency ends up in the project files. If `import rich` reports `ModuleNotFoundError`, run it with `uv run` from the project folder and check that `rich` appears in `pyproject.toml`.

[Installing uv](https://docs.astral.sh/uv/getting-started/installation/) · [Working with uv projects](https://docs.astral.sh/uv/guides/projects/) · [Python virtual environments](https://docs.python.org/3/library/venv.html)

## Get ready for the TCP lab

Open two terminals in the folder that holds the downloaded server and client. Use the same Python launcher from this guide in both. The TCP lab uses only the standard library, so you can run it with your installed Python.
