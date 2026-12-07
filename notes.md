Fixes a bug that could delete files, and makes `--latest` skip what it promised to skip.

**Fixed**
- Moving a file that is already in the current directory no longer deletes it. Before, answering `y` to the overwrite prompt removed the file. Now easyMove stops with an error instead. This applies to every way of picking a file: by name, from the numbered menu, through fzf and with `--latest`.
- `--latest` now really skips folders, hidden files and unfinished downloads (`.part`, `.crdownload`), as the README and `--help` describe.
- `--latest` no longer opens fzf when there is nothing to move. It prints "No file to move." and exits.

**New**
- `easyMove --version` (`-v`) shows the version.
- README: new "When the file is already in the current directory" section.

**Update**

    cd easyMove
    git pull
    ./install.sh

Your config and saved folders are not touched.

See the README for known limitations.
