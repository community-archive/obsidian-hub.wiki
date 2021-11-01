The script `update-releases.py` reads current data from the Obsidian Releases repo, and generates outputs for any newly-added plugins or themes.

To run it:

```bash
cd obsidian-hub/.github/scripts
python3 ./update-releases.py [arguments]
```

Help is available:

```bash
python3 ./update-releases.py --help
usage: update-releases.py [-h] [--overwrite] [-v]
                          (--all | --themes | --plugins)

Create notes based on the obsidian-releases repo

optional arguments:
  -h, --help     show this help message and exit
  --overwrite    Overwrite existing files.
  -v, --verbose
  --all          Process plugins, themes and authors.
  --themes       Only process themes (authors won't be updated).
  --plugins      Only process plugins (authors won't be updated)
```

