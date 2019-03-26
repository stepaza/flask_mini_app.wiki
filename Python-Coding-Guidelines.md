This page covers important rules to consider for coding Python at the IDSC. Please refer to the Flask application in this repository for an example.

-----

Generally speaking, all rules for coding Python are based on the **PEP8 Style Guide for Python**, which can be found [here](https://www.python.org/dev/peps/pep-0008/).

However, we thought we'd pick out some of the most common situations and describe them in more detail below.

### Path handling

We recommend using the ``pathlib`` package (Version 3.4 *atow*), which provides an excellent toolset for storing and manipulating paths in python in cross-platform fashion. Have a look at its documentation HERE[LINK].

### Variables

There's two types of variables in the associated Flask application: module-level and local variables. In an effort to keep the two apart, we recommend specifying module-level variables in ALL-UPPERCASE. 

> Example: `TASKS` variable in `flask_app.py`