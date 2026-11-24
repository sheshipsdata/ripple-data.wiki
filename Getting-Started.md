# 🚀 Getting Started

This page takes you from nothing to a working workspace. It takes about 15 minutes, and you only do it once. You don't need to install anything or know how to code.

**You'll need:** a computer with a web browser (Chrome, Edge, Firefox or Safari) and an email address.

**What you'll end up with:**

1. A free GitHub account
2. Your own copy of Ripple's data
3. A **codespace**: a computer in the cloud, in your browser, with everything already installed

> Prefer to work on your own Mac or Windows computer instead of Codespaces? Do steps 1 and 2 here, then follow **Option B** or **Option C** in [Exercise 1, Step 1.3](https://github.com/sheshipsdata/ripple-data/tree/main/exercises/01-kitchen#step-13-choose-where-to-work).

---

## Step 1: Create a free GitHub account

GitHub is a website where people store and share code and projects. Engineers use it every day, and your GitHub profile can become part of your portfolio.

1. Go to [github.com](https://github.com) and click **Sign up** (top right).
2. Enter your email, create a password and choose a **username**. Pick one you'd be happy to show an employer, like your name.
3. GitHub emails you a code. Type it in to verify your email.
4. If GitHub asks questions about how you'll use it, you can skip them or pick anything.

Already have an account? Just **sign in**. You're signed in when your profile picture shows in the top right corner.

---

## Step 2: Copy the Ripple template

The Ripple repo is a **template**: a starter project you copy, not edit. Your copy belongs to you, so you can save your work without touching the original that everyone else copies.

1. Open [github.com/sheshipsdata/ripple-data](https://github.com/sheshipsdata/ripple-data).
2. Find the green **Use this template** button. It's near the top right, just above the list of files. On a narrow screen or phone, it may be below the repo name instead.
3. Click **Use this template**. A small menu drops down. Click **Create a new repository**.

   ⚠️ **Don't choose "Open in a codespace"** from that menu. It makes a workspace that isn't saved to your own repo, so your work has nowhere to go.

4. A page called **Create a new repository** opens. Fill it in:

   | Field | What to choose |
   | --- | --- |
   | **Owner** | **Your own username.** If you see organizations (a company or school) in the dropdown, don't pick them. Codespaces is only free on your personal account. |
   | **Repository name** | `ripple-data` |
   | **Description** | Optional. Something like "My She Ships Data exercises." |
   | **Include all branches** | Leave it **unchecked**. |
   | **Public / Private** | Either. **Public** means anyone can see it (great for a portfolio). **Private** means only you can. |

5. Click the green **Create repository** button at the bottom.
6. Wait a few seconds while GitHub copies the files.

**✅ Check that it worked.** You're now on your new repo's page:

- The top left says **your-username / ripple-data**, not `sheshipsdata`.
- Small gray text under the name says **generated from sheshipsdata/ripple-data**.
- You see folders named `.devcontainer`, `data` and `exercises`.

This is **your copy**. Bookmark it. Lost it later? Click your profile picture, then **Your repositories**, then **ripple-data**.

---

## Step 3: Open your codespace

A **codespace** is a computer in the cloud that you use through your browser. Yours comes with Git, a terminal and DuckDB already installed. It's free for these exercises: personal accounts include about 60 hours a month on the standard codespace. See [Using Codespaces](Using-Codespaces) for the details.

1. Make sure you're on **your copy** (top left shows your username).
2. Click the green **<> Code** button above the list of files.
3. In the box that opens, click the **Codespaces** tab (next to **Local**).
4. Click the green **Create codespace on main** button.
5. A new tab opens with a **Setting up your codespace** screen. Wait 1–3 minutes. Don't close the tab.
6. A code editor appears:
   - **Left:** the **Explorer**, your folders and files
   - **Middle:** where files open. The project README opens automatically.
   - **Bottom:** the **terminal**, where you type commands

### Wait for setup to finish

The first time, your codespace keeps installing DuckDB for a minute or two after the editor appears, and you'll see text scrolling in the terminal. It's done when you see five row counts and **✅ Ripple is ready**.

- If the terminal says **press any key to close the terminal**, click inside it and press any key.
- No terminal at all? Click the menu icon (three lines, top left), then **Terminal**, then **New Terminal**.

When the terminal is ready for you, the last line looks like this:

```text
@your-username ➜ /workspaces/ripple-data (main) $
```

That's the **prompt**: the terminal waiting for you to type.

**Pop-ups:** small boxes in the bottom right about extensions or settings are normal. Close them with the **×**. If one offers to open the **Visual Studio Code app**, stay in the browser.

---

## Step 4: Check that everything works

Click inside the terminal. Type each command below exactly, then press **Enter**. Wait for each one to finish before typing the next.

```bash
git --version
```

You should see something like `git version 2.x.x`.

```bash
duckdb --version
```

You should see something like `v1.x.x`.

```bash
duckdb -f check_setup.sql
```

You should see a table of five row counts and **✅ Ripple is ready**.

`command not found`? Setup may still be running. Wait a minute, open a new terminal (menu → **Terminal** → **New Terminal**) and try again. Still stuck? See [Troubleshooting](Troubleshooting).

---

## 🎉 You're set up

Your workspace is ready for the whole season. Next:

- **Start the first exercise:** in the Explorer on the left, open `exercises`, then `01-kitchen`, then `README.md`. Or [read it on GitHub](https://github.com/sheshipsdata/ripple-data/tree/main/exercises/01-kitchen). You've already done its Part 1, so skip to **Part 2**.
- **Coming back tomorrow?** Don't create a new codespace. Reopen this one from [github.com/codespaces](https://github.com/codespaces). [Using Codespaces](Using-Codespaces) explains how.
