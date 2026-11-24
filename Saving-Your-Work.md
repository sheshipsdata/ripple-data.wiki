# 💾 Saving Your Work

Saving files in the editor (Ctrl + S) only saves them inside your codespace. To save them to **GitHub**, where they're safe for good, you use Git. Every exercise ends with these steps.

Think of it like mailing a package:

| Step | Command | Mailing version |
| --- | --- | --- |
| 1. See what changed | `git status` | Look around to see what's ready to send |
| 2. Choose what to save | `git add` | Put it in the box |
| 3. Take a snapshot | `git commit` | Seal the box and label it |
| 4. Send it to GitHub | `git push` | Drop it at the post office |

## The commands

Run these from inside the `ripple-data` folder. Replace the file path and message for each exercise.

**1. See what changed:**

```bash
git status
```

Files you changed show in **red**.

**2. Choose what to save:**

```bash
git add exercises/01-kitchen/my-notes.md
```

Run `git status` again. The file turns **green**: it's ready to be saved.

**3. Take a snapshot (a "commit"):**

```bash
git commit -m "Exercise 1: map Ripple's kitchen"
```

The text in quotation marks is your **commit message**, a short note to future you about what changed.

**4. Send it to GitHub:**

```bash
git push
```

**5. Check it:** open your copy on GitHub and click into the exercise folder. Your file is there with your changes.

## Common surprises

| What you see | What to do |
| --- | --- |
| `nothing to commit, working tree clean` | You haven't saved the file in the editor yet. Press **Ctrl + S** (or **Cmd + S**), then try again. |
| A screen with `~` down the left side after `git commit` | You forgot `-m "message"`. Type `:q!`, press Enter, then rerun the commit with a message. |
| `Permission denied` or `403` on push | You're working in the original Ripple repo, not your copy. See [Troubleshooting](Troubleshooting). |
| `Please tell me who you are` (Mac or Windows only) | Run the two `git config --global` commands from [Exercise 1](https://github.com/sheshipsdata/ripple-data/tree/main/exercises/01-kitchen), then commit again. |

**Golden rule:** push at the end of every session. Your codespace can be deleted after about 30 days unused, but anything you pushed is safe.
