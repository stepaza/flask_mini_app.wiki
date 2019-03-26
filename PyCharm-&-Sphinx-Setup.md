This section contains detailed instructions on how to setup Sphinx in PyCharm.

> This guide is based on a Windows installation of PyCharm. Instructions for Mac and Linux may be slightly different.

---

Since this setup can be a bit tricky, we'll start from scratch and assume that you're starting from an empty git repository (i.e. initiated with `git init`) in `C:/YourProject` (from here referred to as `~`). This directory contains only a virtual environment `yourproject_venv` and is structured like this:

```
.
+-- .git
+-- yourproject_venv (contains all VE-relevant files, not shown)
```

Set the Sphinx working directory to `~` via Settings > Tools > Python Integrated Tools.

