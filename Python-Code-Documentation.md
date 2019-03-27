This section covers all aspects of code documentation for Python coders at the IDSC. 

*We've all been there: your code makes perfect sense **to you**, but that doesn't help the poor lad taking over your project when you're leaving for that world trip you've had on your bucket list for years.*

-----

We've agreed to use **Sphinx** for Python code documentation using **Google-Style** Python docstrings. This requires that you add the `Napoleon` extension to your project's `conf.py` file. For details on how to do that, have a look at our [link-to-sphinxpycharmsetp] here. 

The decision on docstrings has been made, we therefore ask you **not** to use any alternative docstrings. You can find a large collection of examples on the [official Sphinx documentation](http://www.sphinx-doc.org/en/1.6/ext/example_google.html).

If you're familiar with Sphinx - perfect! You can stop reading here and go back to your code. If that name doesn't ring a bell, *read into it*. The nice thing is that you're probably already using PyCharm as a Python-IDE, which provides built-in support for Sphinx. 

To get started, have a look at the associated Flask application - it has been documented with Sphinx. And since these are rules on how you **must** do things at the IDSC rather than how you **should** do things, have a look at how you can configure Sphinx with PyCharm HERE[LINK].

The following rules apply for your Sphinx documentation:
- If you're working with a Git-based repository for version tracking, your documentation **must be included**. The same applies to your project's **virtual environment**.
- **Do not** document your code in `Readme` files! *You may however use those files to provide an overview of the folder structure if applicable.*
- Convert your documentation to **HTML** using Sphinx's `make html`. *You may additionally use `make latex` and/or `make linkcheck` if you wish to do so.*

---

Sphinx documentation supports reStructuredText formatting, for which we've provided a few examples below. 

ADD DOCSTRING EXAMPLES
