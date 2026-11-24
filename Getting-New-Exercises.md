# 📬 Getting New Exercises

A new exercise comes out with each episode. Your copy of the repo doesn't update by itself, so you pull each new exercise's folder from the original Ripple repo. Engineers call the original the **upstream**.

Run everything below in the terminal, from inside the `ripple-data` folder.

## First time only: connect to the upstream

```bash
git remote add upstream https://github.com/sheshipsdata/ripple-data.git
```

Nothing prints if it worked. That's normal.

**Check it:**

```bash
git remote -v
```

You should see two `origin` lines (your copy) and two `upstream` lines (the original Ripple repo).

## Each new episode: get the exercise

**1. Download the latest from the upstream:**

```bash
git fetch upstream
```

**2. Copy in the new exercise's folder.** Replace `02-warehouse` with the folder name given in the episode description or in the table on the [Home](Home) page:

```bash
git checkout upstream/main -- exercises/02-warehouse
```

**3. Check it arrived:**

```bash
ls exercises
```

You should see the new folder next to your earlier ones.

**4. Save it to your copy:**

```bash
git commit -m "Add Exercise 2"
```

```bash
git push
```

Now open the new folder's `README.md` and start the exercise.

> ⚠️ **Only do this for a new exercise.** Running the `checkout` command for an exercise you've already started replaces that whole folder, including your `my-notes.md` answers.

## If something goes wrong

| What you see | What it means | What to do |
| --- | --- | --- |
| `error: remote upstream already exists` | You already connected it before | Nothing to fix. Skip to `git fetch upstream`. |
| `fatal: invalid reference: upstream/main` | You skipped `git fetch upstream` | Run `git fetch upstream`, then try the checkout again. |
| `pathspec 'exercises/...' did not match any file(s)` | The folder name has a typo, or the exercise isn't out yet | Check the exact folder name on the [Home](Home) page. Capital letters and hyphens matter. |
| `fatal: not a git repository` | You're not inside the `ripple-data` folder | Run `cd /workspaces/ripple-data` (Codespaces) or `cd ~/Projects/ripple-data` (Mac/Windows), then try again. |
| I ran checkout on an exercise I'd started and lost my notes | The command replaced the folder | If you'd committed your notes before, run `git checkout HEAD -- exercises/01-kitchen/my-notes.md` (with your exercise's folder) to bring back your last saved version. |
