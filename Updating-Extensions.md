The script `update-releases.py` reads current data from the Obsidian Releases repo, and generates outputs for any newly-added plugins or themes.

## Running the script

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

## Suggested strategy for helping reviewers

**Suggestion:** To be kind to PR reviewers, put the automated edits and the manual edits in to 2 separate commits... 

**Step 1**: Automated changes

1. Run it once with: `python3 ./update-releases.py --all`
2. Commit the changes, with a message making it clear that all changes were made by automated script (so that only minimal review is required)

**Step 2**: Manual intervention required - with --overwrite

1. Run it again with: `python3 ./update-releases.py --all --overwrite`
2. Carefully review all the diffs, using a diff tool, and reinstate any lost text back in to the 
3. Commit the changes, with a message making it clear that more careful review is required

**Step 3**: Create the Pull Request

## Example Output

```
python3 ./update-releases.py --all
-----
Processing plugins....

 |████████████████████████████████████████████████████████████████████████████████████████████████████| 100.0% 
372 files exist but no changes were detected.
1 files exist, but file contents and filled out template don't match.
        - obsidian-tasks-plugin
6 files were newly created.
        - obsidian-webhooks
        - obsidian-tweet-to-markdown
        - obsidian-habitica-integration
        - obsidian-oura-plugin
        - obsidian-metacopy
        - obsidian-image-caption
Finding uncategorized plugins....

Overwriting Uncategorized plugins
-----
Processing themes....

 |████████████████████████████████████████████████████████████████████████████████████████████████████| 100.0% 
95 files exist but no changes were detected.
2 files exist, but file contents and filled out template don't match.
        - ITS Theme
        - Sanctum
3 files were newly created.
        - Purple Aurora
        - Primary
        - Terminal
-----
Processing authors....

 |████████████████████████████████████████████████████████████████████████████████████████████████████| 100.0% 

Creating author notes....

275 files exist but no changes were detected.
9 files exist, but file contents and filled out template don't match.
        - SlRvb
        - chetachiezikeuzor
        - eleanorkonik
        - ryanjamurphy
        - chhoumann
        - trashhalo
        - OfficerHalf
        - SkepticMystic
        - bicarlsen
7 files were newly created.
        - AndreasStandar
        - ceciliamay
        - zcysxy
        - kbravh
        - SuperChamp234
        - kinabalu
        - Mara-Li
```

## Troubleshooting

### 404s

On a sample of 1 run, if you get a 404, wait about 10 minutes and run the script again, and it will probably work.
