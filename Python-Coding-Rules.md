This page covers important rules to consider for coding Python at the IDSC. Please refer to the Flask application in this repository for an example.

-----

Generally speaking, all rules for coding Python are based on the **PEP8 Style Guide for Python**, which can be found [here](https://www.python.org/dev/peps/pep-0008/).

However, we thought we'd pick out some of the most common situations and describe them in more detail below.

### Path handling

We recommend using the ``pathlib`` package (Version 3.4 *atow*), which provides an excellent toolset for storing and manipulating paths in Python in cross-platform fashion. Have a look at its documentation [here](https://docs.python.org/3/library/pathlib.html).

INLCUDE PATHLIB EXAMPLE

### Variables

There's two types of variables in the associated Flask application: module-level and local variables. In an effort to make it easy on the eye, we recommend specifying module-level variables in ALL_UPPERCASE fashion. 

> Example: `TASKS` variable in `flask_app.py`

On the other hand, local variables should be specified in all_lowercase fashion. Have a look at any of the function definitions in `flask_functions.py` for a demonstration.

### Code alignment

Going back to `flask_app.py`, you'll note that the dictionary specification for the `TASKS` list is aligned. Why is that, you ask? That's right - because it's much easier on the eye.

This is great:

```
TASKS = [
    {
        'id':           1,
        'title':        'Buy groceries',
        'description':  'Milk, Cheese, Pizza Ätna, Fruit, Tylenol',
        'done':         False,
    },
    {
        'id':           2,
        'title':        'Find a cute french name'
        'description':  'Which is better - Charlotte or Geneviève?',
        'done':         False,  # <-- We also recommend the "," 
    }
]
```

Note that since all files are UTF-8 encoded, non-ASCII characters will not cause any problems. 

In contrast, this triggers our OCD:
```
TASKS = [ { 'id': 1, 'title': u'Buy groceries', 
'description':  u'Milk, Cheese, Pizza, Fruit, Tylenol', 
'done': False, },
{ 'id': 2, 'title': u'Learn Python',
'description': u'Need to find a good Python tutorial on the web', 
'done': False, } ]
```

### Anaconda

**Do not use Anaconda for your projects**. It adds lots of unnecessary complexity and no benefits. There's really nothing Anaconda can do that the classic Python 3.6 interpreter (*atow*) can't. *This applies for both python interpretation and the creation of virtual environments.*

-----

In addition to adhering to the above rules, please also adhere to the Python code documentation guidelines found HERE[LINK].

*Happy coding !*