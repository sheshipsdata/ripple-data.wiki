# 🧯 Troubleshooting

Getting stuck is normal. Every engineer you admire has typed the wrong command hundreds of times. Find what you're seeing below. If it's not here, post in the YouTube comments with the **exact error message** (copy and paste it) and what you were trying to do.

## Copying the template

| What you see | What it means | What to do |
| --- | --- | --- |
| I can't find **Use this template** | You're signed out, or you're on your own copy | Sign in, then open [github.com/sheshipsdata/ripple-data](https://github.com/sheshipsdata/ripple-data). The button only appears on the original. On a narrow screen, look below the repo name. |
| I clicked **Open in a codespace** from the template menu | That makes a workspace that isn't saved to your own repo | Close it, delete it at [github.com/codespaces](https://github.com/codespaces), and follow [Getting Started, Step 2](Getting-Started#step-2-copy-the-ripple-template). |
| I already have a repo named `ripple-data` | You made a copy before | Use that copy, or name the new one `ripple-data-2`. |
| The top left of my repo says `sheshipsdata/ripple-data` | You're on the original, not your copy | Click your profile picture, **Your repositories**, then **ripple-data**. |

## Codespaces

| What you see | What it means | What to do |
| --- | --- | --- |
| **Setting up your codespace** for more than 5 minutes | Codespaces is having a slow moment | Refresh the page. If it's still stuck, go to [github.com/codespaces](https://github.com/codespaces), delete that codespace and create a new one. |
| `command not found: duckdb` right after opening a new codespace | Setup is still installing DuckDB | Wait a minute, open a new terminal (menu → **Terminal** → **New Terminal**) and try again. |
| `command not found: duckdb`, and setup finished | The install didn't complete | Run `curl https://install.duckdb.org \| sh`, then `sudo ln -sf ~/.duckdb/cli/latest/duckdb /usr/local/bin/duckdb`, then open a new terminal. |
| No terminal anywhere | It was closed | Menu (three lines, top left) → **Terminal** → **New Terminal**. |
| My codespace disappeared | It stopped to save your hours | Reopen it at [github.com/codespaces](https://github.com/codespaces). |
| My codespace isn't listed at all | It was deleted after about 30 days unused | Create a new one from your copy ([Getting Started, Step 3](Getting-Started#step-3-open-your-codespace)). Everything you pushed is still there. |
| Asked to pay, or told you've used your included usage | Your copy is under an organization, or you used this month's hours | Make your copy under your personal username. Delete codespaces you don't use. Hours reset monthly. See [Using Codespaces](Using-Codespaces). |

## Terminal

| What you see | What it means | What to do |
| --- | --- | --- |
| `No such file or directory` or `File not found` | Wrong folder, or a typo | Run `pwd`. If it doesn't end with `ripple-data`, see the next row. Check spelling; capital letters matter. |
| I'm in the wrong folder | You moved somewhere else | Codespaces: `cd /workspaces/ripple-data`. Mac/Windows: `cd ~/Projects/ripple-data`. |
| Something is running and won't stop | A command is still going | Press **Ctrl + C**. |
| `'duckdb' is not recognized` (Windows) | PowerShell can't find DuckDB yet | Close PowerShell, open a new window and try again. Still failing? Redo the install in Exercise 1, Option C. |
| An error mentioning `vcruntime` or `VCRUNTIME140.dll` (Windows) | Windows is missing a free Microsoft component | Search "Microsoft Visual C++ Redistributable latest," install the **x64** version from Microsoft's site, then reopen PowerShell. |

## DuckDB

| What you see | What it means | What to do |
| --- | --- | --- |
| The prompt shows `D` and `ls` doesn't work | You're inside DuckDB | Type `.exit` and press Enter. |
| The prompt shows `‣` and nothing happens | DuckDB is waiting for the end of your SQL | Type `;` and press Enter. |
| `Catalog Error` or `No files found that match the pattern` | Typo in a file name, or the wrong folder | Check the file name and quotes, for example `'data/raw/app_orders.csv'`. Make sure you started DuckDB from inside `ripple-data`. |
| `Parser Error: syntax error` | A typo in the SQL | Check commas, quotes and spelling. Copy and paste the query from the walkthrough to compare. |

## Git

| What you see | What it means | What to do |
| --- | --- | --- |
| A screen with `(END)` or `:` at the bottom | Git is showing a long result one page at a time | Press `q`. |
| A strange editor with `~` down the left side | You ran `git commit` without `-m "message"` | Type `:q!`, press Enter, then rerun the commit with a message. |
| `nothing to commit, working tree clean` | Git doesn't see changes | Save the file in the editor first (**Ctrl + S**), then try again. |
| `Permission denied` or `403` when pushing | You're pushing to the original Ripple repo | Make sure you copied the template ([Getting Started, Step 2](Getting-Started#step-2-copy-the-ripple-template)) and are working in your own copy. |
| `Please tell me who you are` (Mac or Windows) | Git doesn't know your name yet | Run the two `git config --global` commands in Exercise 1, then try again. |
| Errors while getting a new exercise | See the table there | [Getting New Exercises](Getting-New-Exercises#if-something-goes-wrong) |
