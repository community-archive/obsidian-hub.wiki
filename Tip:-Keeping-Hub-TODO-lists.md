## Scenario

I am making a series of small changes in the vault (like adding 20 missing notes).

- Maybe I want to save a screenshot or two of the things I am improving as well
- I would like to have a markdown note in the vault, so that I can keep a checklist of things to do

I want to **make it impossible for me to accidentally add those files** in a git commit.

## Steps

**This is being worked on currently. This page will be updated when the mechanism is enabled...**

1. Create a directory at the top level called `DO NOT COMMIT`. The spaces matter.
2. Any files you put in `DO NOT COMMIT` directory will be ignored by git, and by the script that creates MOC files.

You can now put your own temporary notes and images in to `DO NOT COMMIT/`, confident that they will never be checked in.