This section lists all rules that coders at the IDSC **must** follow, regardless of programming language or project context. It's only a handful, but they're important.

-----

### Coding
- The language for code, functions, comments, variables, etc. is **English** ! *There are absolutely no exceptions to this rule.*
- Tabulator "characters" consist of **_4 spaces_**. *This is irrespective of OS.*
- Maximum line length is **120 characters**. *PEP8 states 80 characters, but we feel that gives our code a slightly claustrophobic touch.*
- Encoding for all files is `UTF-8`.

### Virtual Environments
- Each project has its own **virtual environment**. *This may not apply to all programming languages.*
- Virtual environments are **not** included in Git repositories. If applicable, include a `requirements.txt` file. 

### Code Documentation
- The function is yin, the docstring is yang. The same goes for classes. There's no such thing as a class or function without a docstring in your project. *You don't have to write a book - brevity is the source of wit, remember?*
- Code documentation is **not** published on readthedocs. *This is mostly because private git repositories are not compatible with auto-updates on readthedocs*.

### Language
- `.` is used to close full-sentence elements in lists. *This applies to all documents. Period.*
- Brevity is the source of wit. *Provide maximum information with minimal text. This essentially applies to your life.*
