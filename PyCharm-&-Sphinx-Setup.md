This section contains detailed instructions on how to setup Sphinx in PyCharm.

> This guide is based on a Windows installation of PyCharm. Instructions for Mac and Linux may be slightly different.

---

Since this setup can be a bit tricky, we'll start from scratch and assume that you're starting from an empty git repository (i.e. initiated with `git init`) in `C:/YourProject`. This directory contains only a virtual environment `yourproject_venv` and is structured like this:

```
.
+-- .git
+-- yourproject_venv (other files not shown)
|   +-- Include (files in this folder not shown)
|   +-- Scripts (files in this folder not shown)
|   +-- Lib     (files in this folder not shown)
|   +-- pip-selfcheck.json
|   +-- pyenv.cfg
```
