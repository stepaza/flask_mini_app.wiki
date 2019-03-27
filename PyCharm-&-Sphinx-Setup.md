This section contains detailed instructions on how to setup Sphinx in PyCharm.

> Note: this guide is based on a Windows installation of PyCharm. Instructions for Mac and Linux may be slightly different.

---

Since this setup can be a bit tricky, we'll start from scratch and assume that you're starting from an empty git repository (i.e. initiated with `git init`) in `C:/YourProject` (from here referred to as `~`). This directory contains only a virtual environment folder `yourproject_venv` and a folder `Docs` (let's keep code and documentation separate), and is structured like this:

```
.
+-- .git
+-- yourproject_venv (contains all VE-relevant files, not shown)
+-- Docs             (manually created folder, contains all documentation)
```

Make sure that `Sphinx` is installed in your virtual environment, and execute **Tools > Sphinx Quickstart**. 

In the menu that opens, set the Sphinx working directory to `~`.

In the console that opens in PyCharm, answer all questions with the **default value** (given in `[]`), *except for the following*:
```
> Separate source and build directories (y/n) [n]: y

> Project name: <yourprojectname>

> autodoc: automatically insert docstrings from modules (y/n) [n]: y  

> imgmath: include math, rendered as PNG or SVG images (y/n) [n]: y # For math expressions
```

Your project directory should now look like this:
```
.
+-- .git
+-- yourproject_venv (contains all VE-relevant files, not shown)
+-- build (empty folder)
+-- source
|   +-- _static    (empty folder)
|   +-- _templates (empty folder)
|   +-- conf.py
|   +-- index.rst
+-- Makefile
+-- Make.bat
```

From inside `~`, run the command `make html`. This should populate the `build` folder:
```
.
+-- .git
+-- yourproject_venv (contains all VE-relevant files, not shown)
+-- build
|   +-- doctrees
|   |   +-- environment.pickle
|   |   +-- environment.pickle
|   +-- html
|   |   +-- _sources (files not shown)
|   |   +-- _static  (files not shown)
|   |   +-- .buildinfo
|   |   +-- genindex.html
|   |   +-- index.html
|   |   +-- objects.inv
|   |   +-- search.html
|   |   +-- searchindex.js
+-- source
|-- +-- _static    (empty folder)
|-- +-- _templates (empty folder)
|-- +-- conf.py
|-- +-- index.rst
+-- Makefile
+-- Make.bat
```





