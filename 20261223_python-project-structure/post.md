---
title: src Layout or Flat Layout? Fixing Python Imports in Data Projects
description: Why your import works in pytest and fails in the job, and the project layout that fixes both.
tags:
- python
- dataengineering
- productivity
- tutorial
series: Python Tools for Data Engineers
cover_image: cover.png
publish_at: '2026-12-23T09:00:00-03:00'
---

You write a small function, import it in a job, and Python answers:

```text
ModuleNotFoundError: No module named 'sales'
```

The folder is right there. So you add a `sys.path.append("..")`, it works, and six months later every notebook in the repository starts with that line.

The cause is almost never the import itself. It is that Python was never told your code is a package. Let's break a small project on purpose, then fix it once.

## The project

A pipeline with one shared function, one job and one test. This is the **flat layout**: the package sits in the root of the repository.

```text
.
├── sales/
│   ├── __init__.py
│   └── transform.py
├── jobs/
│   └── daily_sales.py
└── tests/
    └── test_transform.py
```

```python
# sales/transform.py
def net_amount(gross: float, fee_rate: float) -> float:
    return round(gross * (1 - fee_rate), 2)
```

```python
# jobs/daily_sales.py
from sales.transform import net_amount

print(net_amount(100.0, 0.03))
```

```python
# tests/test_transform.py
from sales.transform import net_amount


def test_net_amount():
    assert net_amount(100.0, 0.03) == 97.0
```

Now run the same code in four ways, always from the root of the repository:

| Command | Result |
| --- | --- |
| `python jobs/daily_sales.py` | `ModuleNotFoundError` |
| `python -m jobs.daily_sales` | `97.0` |
| `pytest` | `ModuleNotFoundError` |
| `python -m pytest` | 1 passed |

Same files, same folder, two different answers.

## What Python looks at

When Python meets `import sales`, it searches the folders in `sys.path`, in order. The first entry depends on how you started it:

- `python jobs/daily_sales.py` puts **the script's folder**, `jobs/`, first. There is no `sales` in there.
- `python -m something` puts **the current folder** first. From the root, `sales` is found.
- `pytest` on its own adds the folder of the test files, `tests/`. No `sales` there either.

So the import works or fails depending on the command and on the folder you were in. Your laptop, the CI runner and the Airflow worker can easily disagree about both.

This is also why `sys.path.append("..")` is a trap. `..` is relative to where you started Python, not to the file that contains the line.

## The fix: install your own project

Python already has a place where imports work from any folder: the environment where pandas lives. Put your project there too. That takes a `pyproject.toml` in the root:

```toml
[build-system]
requires = ["setuptools>=77"]
build-backend = "setuptools.build_meta"

[project]
name = "sales"
version = "0.1.0"
requires-python = ">=3.11"

[tool.setuptools.packages.find]
where = ["src"]

[dependency-groups]
dev = ["pytest"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = ["--import-mode=importlib"]
```

Then move the package into a `src/` folder:

```text
.
├── pyproject.toml
├── src/
│   └── sales/
│       ├── __init__.py
│       └── transform.py
├── jobs/
│   └── daily_sales.py
└── tests/
    └── test_transform.py
```

And install it in **editable** mode, inside your virtual environment:

```bash
pip install -e . --group dev  # needs pip 25.1 or newer
```

Editable means Python imports straight from `src/`, so you change a function and run again without reinstalling. If you use uv, `uv sync` does the same, because it installs your project as editable by default.

Now `pytest`, `python jobs/daily_sales.py` and a notebook in any folder all find `sales`, as long as they use that environment. You can delete every `sys.path` line.

`--import-mode=importlib` is what pytest recommends for new projects. It stops pytest from changing `sys.path` for the tests, and it lets you have two test files with the same name in different folders.

## Why bother with src/?

You could install the flat version too, and the imports would work. The `src/` folder solves a second, quieter problem: **tests that pass on code you never shipped**.

Say you add a subpackage, `sales/readers/`, and your packaging config lists packages by hand:

```toml
[tool.setuptools]
packages = ["sales"]
```

`sales.readers` is not on that list, so it does not go into the installed package. I installed the project normally (`pip install .`, not editable) and ran a test that imports `sales.readers`:

- **Flat layout:** `python -m pytest` says 2 passed. The local folder comes first in `sys.path` and hides the broken installed version.
- **src layout:** `ModuleNotFoundError`. The root has no `sales` folder to find, so the test sees what production would see.

![Two folder trees. In the flat layout Python finds the local sales folder and the test passes although the installed package is incomplete. In the src layout Python only finds the installed package, so the test fails and shows the problem.](layouts.png)

The flat layout gave a green check for a package that breaks on the cluster. With `src/`, the mistake shows up in CI.

One detail matters here: **an editable install does not catch this**, since it reads your source folder directly. Use editable on your machine and a regular install in CI:

```bash
pip install . --group dev
pytest
```

## So, which one?

**Use `src/`** when the code goes somewhere: a wheel for Glue or Databricks, a Docker image, a library another team installs. For most data projects, that is the case.

**Flat is fine** for a single script, or a small repository that never leaves your machine. Many well-known libraries use it too. It works, it just needs more care.

**A few files with no shared code** need neither. Add the structure when the second job wants a function from the first.

Whichever you pick, keep `jobs/` thin. A job reads its arguments, calls functions from the package and writes the result. The logic lives in `src/`, where a test can import it without starting a pipeline.

## Fix an existing repository

1. Create `src/` and move your package into it with `git mv`.
2. Add the `pyproject.toml` above, with your package name.
3. Run `pip install -e . --group dev`.
4. Search for `sys.path` and delete what you find.
5. In CI, install without `-e` before running the tests.

The Python Packaging User Guide has a good [comparison of both layouts](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/), and pytest explains its side in [Good Integration Practices](https://docs.pytest.org/en/stable/explanation/goodpractices.html).

How many `sys.path.append` lines does your oldest repository have?
