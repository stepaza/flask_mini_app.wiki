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

Make sure the following packages are installed in your virtual environment:

- `Sphinx` 
- `sphinxcontrib-napoleon`

In PyCharm, execute **Tools > Sphinx Quickstart**. 

In the menu that opens, set the Sphinx working directory to `~/Docs`. Note that this is *not* the same as the root directory of your project, which is in `~`.

In the console that opens in PyCharm, answer all questions as follows (if there's no answer, accept the default given in `[]`):
```
> Separate source and build directories (y/n) [n]: y
> Name prefix for templates and static dir [_]: 
> Project name: <your project name>
> Author name(s): <author names>
> Project release []: 0.0.1
> Project language [en]: 
> Source file suffix [.rst]: 
> Name of your master document (without suffix) [index]: 
> autodoc: automatically insert docstrings from modules (y/n) [n]: y
> doctest: automatically test code snippets in doctest blocks (y/n) [n]: y
> intersphinx: link between Sphinx documentation of different projects (y/n) [n]: 
> todo: write "todo" entries that can be shown or hidden on build (y/n) [n]: y
> coverage: checks for documentation coverage (y/n) [n]: y
> imgmath: include math, rendered as PNG or SVG images (y/n) [n]: y
> mathjax: include math, rendered in the browser by MathJax (y/n) [n]: y
> ifconfig: conditional inclusion of content based on config values (y/n) [n]: 
> viewcode: include links to the source code of documented Python objects (y/n) [n]: 
> githubpages: create .nojekyll file to publish the document on GitHub pages (y/n) [n]: y
> Create Makefile? (y/n) [y]: 
> Create Windows command file? (y/n) [y]: 
```

Your project directory should now look like this:
```
.
+-- .git
+-- yourproject_venv (contains all VE-relevant files, not shown)
+-- build (empty folder)
+-- Docs
|   +-- build          (empty folder)
|   +-- source
|   |   +-- _static    (empty folder)
|   |   +-- _templates (empty folder)
|   |   +-- conf.py
|   |   +-- index.rst
|   +-- make.bat
|   +-- Makefile
```

Since your project working directory is in `~` but the one for Sphinx is in `~/Docs`, add the correct path to `conf.py` in the *Path setup* section (this part is commented out by default):

```
# -- Path setup --------------------------------------------------------------

# If extensions (or modules to document with autodoc) are in another directory,
# add these directories to sys.path here. If the directory is relative to the
# documentation root, use os.path.abspath to make it absolute, like shown here.
#
import os
import sys
sys.path.insert(0, os.path.abspath('../..'))
```

> &rightarrow; We also strongly suggest to change the HTML theme to `sphinx_rtd_theme` in `conf.py`. You may have to install this theme with `pip install sphinx_rtd_theme`

Add the *Napoleon* Sphinx extension and its settings to `conf.py`:
```
extensions = [
    'sphinx.ext.autodoc',
    'sphinx.ext.doctest',
    'sphinx.ext.todo',
    'sphinx.ext.coverage',
    'sphinx.ext.mathjax',
    'sphinx.ext.githubpages',
    'sphinxcontrib.napoleon', #   <-- add this entry...
]

# Napoleon settings               <-- and this section
napoleon_google_docstring = True
napoleon_numpy_docstring = True
napoleon_include_init_with_doc = False
napoleon_include_private_with_doc = False
napoleon_include_special_with_doc = False
napoleon_use_admonition_for_examples = False
napoleon_use_admonition_for_notes = False
napoleon_use_admonition_for_references = False
napoleon_use_ivar = False
napoleon_use_param = True
napoleon_use_rtype = True
napoleon_use_keyword = True
napoleon_custom_sections = None
```


From inside `~/Docs`, run the command `make html`. This should populate the `build` folder:
```
.
+-- .git
+-- yourproject_venv (contains all VE-relevant files, not shown)
+-- Docs
|   +-- build
|   |   +-- doctrees
|   |   |   +-- environment.pickle
|   |   |   +-- environment.pickle
|   |   +-- html
|   |   |   +-- _sources (files not shown)
|   |   |   +-- _static  (files not shown)
|   |   |   +-- .buildinfo
|   |   |   +-- genindex.html
|   |   |   +-- index.html
|   |   |   +-- objects.inv
|   |   |   +-- search.html
|   |   |   +-- searchindex.js
|   +-- source
|   |-- +-- _static    (empty folder)
|   |-- +-- _templates (empty folder)
|   |-- +-- conf.py
|   |-- +-- index.rst
|   +-- Makefile
|   +-- Make.bat
```

If your folder structure looks like that, you've successfully setup Sphinx! Have a look at the associated Flask application and the online documentation for an example of a correct documentation setup. 
