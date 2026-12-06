Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `cw.py` starts.** The Python is older than 3.8. Install a newer one.
- **`No such file or directory` for `cw.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## Other

- **The leak test fails with `no leak-terms.txt`.** It needs a term list at `$CANONWRIGHT_HOME/leak-terms.txt` or `~/.canonwright/leak-terms.txt`, one private term per line. Only the test needs it; the plugin works without it.
- **`cw.py lint` cuts quotes to 25 words.** That happens for works still under copyright. Keep those bibles in a private folder set by `CANONWRIGHT_HOME`.
