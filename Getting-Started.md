New to this? Do these in order, skipping any you already have.

1. Python 3.8 or later. Skip if `python --version` prints 3.8 or later; otherwise see [Install Python](Install-Python).
2. canonwright itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```text
/plugin marketplace add m4bwav/canonwright
/plugin install canonwright@canonwright
```

Or clone the repository and run the script directly:

```sh
git clone https://github.com/m4bwav/canonwright.git
python canonwright/skills/canonwright/scripts/cw.py --help
```

## A first bible

```sh
python canonwright/skills/canonwright/scripts/cw.py new "The Time Machine" --dir bibles --public-domain
python canonwright/skills/canonwright/scripts/cw.py lint bibles/the-time-machine
```

Or ask the agent: "make a canon bible for the Morlocks from The Time Machine". For books under copyright, set `CANONWRIGHT_HOME` to a private folder first.
