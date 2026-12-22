<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `cw.py` 0.3.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`new`](#new) | start a bible for a work: a folder with bible.json and bible.md |
| [`lint`](#lint) | check bibles: ids, kinds, quotes and their chapter references |
| [`md`](#md) | write bible.md, the readable copy, beside bible.json |
| [`check`](#check) | list the words a prompt must not use, and the checks that apply to it |
| [`stamp`](#stamp) | record the canon hash after you reviewed a change |
| [`verify`](#verify) | report a stale bible and outputs made from an older canon |
| [`export`](#export) | print the bible in the form cinewright or artwright reads |

## new

Start a bible for a work: a folder with bible.json and bible.md

<details><summary>Usage and options</summary>

```text
usage: cw.py new [-h] [--dir DIR] [--title TITLE] [--author AUTHOR] [--edition EDITION]
                 [--public-domain]
                 work

positional arguments:
  work

options:
  -h, --help         show this help message and exit
  --dir DIR
  --title TITLE
  --author AUTHOR
  --edition EDITION
  --public-domain
```

</details>

## lint

Check bibles: ids, kinds, quotes and their chapter references

<details><summary>Usage and options</summary>

```text
usage: cw.py lint [-h] [--json] [bibles ...]

positional arguments:
  bibles

options:
  -h, --help  show this help message and exit
  --json      print issues as JSON; [] when clean
```

</details>

## md

Write bible.md, the readable copy, beside bible.json

<details><summary>Usage and options</summary>

```text
usage: cw.py md [-h] bible

positional arguments:
  bible

options:
  -h, --help  show this help message and exit
```

</details>

## check

List the words a prompt must not use, and the checks that apply to it

<details><summary>Usage and options</summary>

```text
usage: cw.py check [-h] [--json] bible prompt

positional arguments:
  bible
  prompt

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## stamp

Record the canon hash after you reviewed a change

<details><summary>Usage and options</summary>

```text
usage: cw.py stamp [-h] bible

positional arguments:
  bible

options:
  -h, --help  show this help message and exit
```

</details>

## verify

Report a stale bible and outputs made from an older canon

<details><summary>Usage and options</summary>

```text
usage: cw.py verify [-h] [--json] bible [outputs ...]

positional arguments:
  bible
  outputs

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## export

Print the bible in the form cinewright or artwright reads

<details><summary>Usage and options</summary>

```text
usage: cw.py export [-h] --to {cinewright,artwright} [--out OUT] bible

positional arguments:
  bible

options:
  -h, --help            show this help message and exit
  --to {cinewright,artwright}
  --out OUT             write the JSON to this file instead of stdout
```

</details>
