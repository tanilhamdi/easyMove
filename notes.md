Adds `--latest` and fixes a few small things.

**New**
- `easyMove --latest` (`-n`): moves the most recently modified file from your saved folders to the current directory. Folders, hidden files and unfinished downloads (`.part`, `.crdownload`) are skipped.

**Changed**
- `--add` now requires a path and shows an error if you forget it (before, it saved an empty line).
- Updated `--help` text (documents `--latest`, fixes the `-f` typo, removes outdated notes).
- README: new "Move the most recent file" and "Update" sections.

**Update**

    cd easyMove
    git pull
    ./install.sh

Your config and saved folders are not touched.

See the README for known limitations.
