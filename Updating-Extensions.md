The script `update-releases.py` reads current data from the Obsidian Releases repo, and generates outputs for any newly-added plugins or themes.

**TODO** Update for the addition of new argument `--update-download-counts` when [#105](https://github.com/obsidian-community/obsidian-hub/pull/105) is merged.

## Running the script

To run it:

```bash
cd obsidian-hub/.github/scripts
python3 ./update-releases.py [arguments]
```

Help is available:

```bash
usage: update-releases.py [-h] [--overwrite] [-v]
                          (--all | --themes | --plugins | --update-download-counts)

Create notes based on the obsidian-releases repo

optional arguments:
  -h, --help            show this help message and exit
  --overwrite           Overwrite existing files.
  -v, --verbose
  --all                 Process plugins, themes and authors.
  --themes              Only process themes (authors won't be updated).
  --plugins             Only process plugins (authors won't be updated)
  --update-download-counts
                        Only update the download counts in existing themes. This
                        ignores the overwrite argument, and always updates.
```

## Suggested strategy for helping reviewers

**Suggestion:** To be kind to PR reviewers, put the automated edits and the manual edits in to 2 separate commits... 

**Step 1**: Automated changes

1. Run it once with: `python3 ./update-releases.py --all`
2. Commit the changes, with a message making it clear that all changes were made by automated script (so that only minimal review is required)

**Step 2**: Manual intervention required - with --overwrite

1. Run it again with: `python3 ./update-releases.py --all --overwrite`
2. Carefully review all the diffs, using a diff tool, and reinstate any lost text back in to the updated files
3. Commit the changes, with a message making it clear that more careful review is required

**Step 3**: Update the MOC files

By follow [[Updating MOC files]].

**Step 4**: Create the Pull Request

## Troubleshooting

### 404s

On a sample of 1 run, if you get a 404, wait about 10 minutes and run the script again, and it will probably work.
