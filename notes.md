Adds a built-in updater and makes the fzf fallback safe with any filename.

**New**
- `easyMove --update` (`-u`) updates easyMove in one step: it pulls the latest version from GitHub and reinstalls it. Your config and saved folders are not touched. If you have local changes in your clone, the update stops instead of overwriting them.
- If fzf is not installed, easyMove now says so instead of printing "Cancelled."

**Fixed**
- The search text passed to fzf is now quoted safely. Before, filenames containing characters like `"`, `$` or backticks could break the fzf fallback, and the text could even be run as a shell command. Paths with spaces are handled correctly too.

**Update**

This time, update manually once (older versions don't have `--update` yet):

    cd easyMove
    git pull
    ./install.sh

From now on, `easyMove --update` is enough.

See the README for known limitations.
