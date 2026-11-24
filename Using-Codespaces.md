# ☁️ Using Codespaces

A **codespace** is a computer in the cloud that you use through your web browser. Yours is set up for the Ripple exercises, with Git, a terminal and DuckDB already installed.

## Reopen your codespace

Create a codespace **once**, then reopen the same one every time.

1. Go to [github.com/codespaces](https://github.com/codespaces).
2. Find yours in the list. Its name is random (like `fluffy-space-waddle`), with `ripple-data` underneath.
3. Click its name. Your files and work are exactly where you left them.

> **Don't click "Create codespace" again.** Each new codespace starts from a fresh copy and uses more of your free storage.

## Stop your codespace

A codespace stops by itself after about 30 minutes without activity, so closing the browser tab is enough.

To stop it right away: go to [github.com/codespaces](https://github.com/codespaces), click the **…** next to your codespace, then **Stop codespace**. Stopping doesn't delete anything.

## How much is free?

Free personal GitHub accounts include, every month:

- **120 core hours** of compute. The standard codespace uses 2 cores, so that's about **60 hours** of use.
- **15 GB-month** of storage. One Ripple codespace uses a small fraction of that.

The exercises take 15–60 minutes each, so you'll use a tiny part of this. GitHub emails you at 75%, 90% and 100% of your monthly allowance. It resets every month.

**Make your copy under your personal account.** Free Codespaces usage only applies to personal accounts, not organizations (like a company or school).

**See your usage:** click your profile picture, then **Settings**, then **Billing and licensing**.

## Your codespace gets deleted after about 30 days unused

If you don't open your codespace for about 30 days, GitHub deletes it automatically to free up storage.

- **Anything you pushed** is safe in your repo. Create a new codespace from your copy ([Getting Started, Step 3](Getting-Started#step-3-open-your-codespace)) and keep going.
- **Anything you didn't push** is lost.

That's why every exercise ends with saving your work. See [Saving Your Work](Saving-Your-Work).

## Delete a codespace you don't need

Made an extra one by accident? Go to [github.com/codespaces](https://github.com/codespaces), click the **…** next to it, then **Delete**. First make sure everything you want to keep has been pushed.

## Find your way around

| Area | Where | What it's for |
| --- | --- | --- |
| **Explorer** | Left side | Your folders and files. Click a file to open it. |
| **Editor** | Middle | Where files open. Edit them like a document. Save with **Ctrl + S** (Windows/Linux) or **Cmd + S** (Mac). |
| **Terminal** | Bottom | Where you type commands. |

**No terminal?** Menu (three lines, top left) → **Terminal** → **New Terminal**.

**Terminal in the wrong folder?** Run `cd /workspaces/ripple-data` to get back to the project folder.

**Prompt looks like `D`?** You're inside DuckDB, not the terminal. Type `.exit` and press Enter.
