# 🚜 GREEN-GIT-FARM 🌾
[![Auto Commit Farm](https://github.com/ZRayce/GREEN-GIT-FARM/actions/workflows/auto-commit.yml/badge.svg?event=schedule)](https://github.com/ZRayce/GREEN-GIT-FARM/actions/workflows/auto-commit.yml)

```text
+=========================================================================================+
|   _____ _____  ______ ______ _   _       _____ _____ _______  ______       _____  __  __|
|  / ____|  __ \|  ____|  ____| \ | |    / ____|_   _|__   __| |  ____|/\   |  __ \|  \/  |
| | |  __| |__) | |__  | |__  |  \| |---| |  __  | |    | |----| |__  /  \  | |__) | \  / |
| | | |_ |  _  /|  __| |  __| | . ` |---| | |_ | | |    | |----|  __|/ /\ \ |  _  /| |\/| |
| | |__| | | \ \| |____| |____| |\  |   | |__| |_| |_   | |    | |  / ____ \| | \ \| |  | |
|  \_____|_|  \_\______|______|_| \_|    \_____|_____|  |_|    |_| /_/    \_\_|  \_\_|  |_|
+=========================================================================================+
|                                                                                         |
|                                                                         _  _            |
|                                                                        \ \/ /           |
|                       .:::..                                        _   \  /   _        |
|                     .::::::::.                                       \   ||   /         |
|                    .::::::::::.                                       \__||__/          |
|                      .::::::.                 ___                        ||             |
|                        |||                   /   \                       ||             |
|              _._._._._ |||                  |_____|                      ||             |
|             |         |||||                 |     |                     /||\            |
|             |         |                   __|_____|__                 _/||||\_          |
|    _|_|_    |_________|                  |  _ _ _ _  |               /________\         |
|   |     |   |    |    |                  | |_|_|_|_| |               |        |         |
|   |_____|   |____|____|                  |           |               |   __   |         |
|    _|_|_      _|||_||_      __========__ |           |               |  |  |  |         |
|   |     |    |        |    /_//______\_/\|           |               |__|__|__|         |
|   |     |    |  ____  |   (o)_|________|_|)  _____   |               |        |         |
|___|_____|____|__|__|__|____`--------------`_|__|__|__|_______________|________|_________|
| \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \/ \|
| /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /|
+=========================================================================================+
```

> *"It ain't much, but it's honest work."*

Tired of staring at a barren, gray GitHub contribution graph? Need some crops in that field? Welcome to the **Green Git Farm**.

This is a dead-simple, zero-maintenance script that runs a tractor (GitHub Actions) over your profile every single hour to plant a green square. No heavy machinery needed. 

---

## 🚜 How to Set Up Your Farm (Easy Guide)

Want your own automated green squares? Just follow these exact steps. It takes less than 2 minutes.

### Step 1: Copy this Repository
1. Look at the top right of this page and click the **Fork** button.
2. Click **Create fork**. This makes a copy of the farm on your own GitHub account.

### Step 2: Customize Your Commit Identity (Optional)

By default, the farm keeps the original author's commit identity so existing setups continue to work. If you want commits from your fork to use your own identity, add two **repository variables**:

1. Open your fork and go to **Settings → Secrets and variables → Actions → Variables**.
2. Click **New repository variable** and add:
   - Name: `FARM_GIT_NAME` · Value: the name you want shown on commits.
   - Name: `FARM_GIT_EMAIL` · Value: the email associated with your GitHub account.
3. Save each variable. No workflow-file edits are needed.

These are Actions variables, not secrets; the values are not credentials. For email privacy, you can use your GitHub-provided `noreply` email address. If either variable is not set, the workflow falls back to the original defaults (`ZRayce` and `zerorayce@gmail.com`).

### Step 3: Give the Bot Permission to Plant
*By default, GitHub blocks automated bots from making changes. We need to give it permission.*
1. In your newly forked repository, click the **Settings** tab near the top.
2. On the left sidebar, click **Actions**, then click **General**.
3. Scroll all the way down to **Workflow permissions**.
4. Select **Read and write permissions**.
5. Click the green **Save** button.

### Step 4: Start the Tractor
1. Click the **Actions** tab near the top of your repository.
2. You will see a warning that workflows are disabled. Click the green **I understand my workflows, go ahead and enable them** button.
3. On the left side, click on **Auto Commit Farm**.
4. On the right side, click the **Run workflow** drop-down menu, then click the green **Run workflow** button.

**Done!** Your farm is now fully operational. The bot will automatically wake up and commit a new green square for you every hour. 

> **🌱 Troubleshooting:** Don't see your green square immediately? Don't panic! GitHub's contribution graph sometimes takes 5 to 10 minutes to update after a commit is made. 

---

## 🌾 The Farm Specs 

We keep things incredibly lightweight around here:
* **No weird fertilizer:** No dependencies, no heavy libraries. Pure basic Git commands.
* **Keeps the yard clean:** It writes its logs to a hidden `.commit_log` file, keeping your main directory spotless.
* **Fully automatic:** Set the cron schedule and let the bot do the heavy lifting. 

## 💬 The Quote Field

Every run picks one random message from the `QUOTES` collection in [`.github/workflows/auto-commit.yml`](.github/workflows/auto-commit.yml). The selected line becomes the commit message and is also recorded in `.commit_log` with a timestamp. The collection keeps the farm's commit history playful, varied, and on-theme.

### Want to plant a new quote?

1. Open `.github/workflows/auto-commit.yml` and find the `QUOTES=( ... )` array.
2. Add one original, one-line message as a new double-quoted entry. A little farming humor, coding motivation, or cozy developer energy fits right in.
3. Keep messages friendly and suitable for a public commit history. Avoid private information, credentials, offensive content, and near-duplicates.
4. Test the workflow with **Run workflow** on your own fork before proposing the change upstream.

For example:

```bash
"Planting progress, not perfection. 🌾"
```

---

## ⚠️ Notice from the Sheriff

Look, farming green squares is fun, but don't try to sell this crop at the recruiter farmer's market. Anybody looking closely can tell it's an automated bot. Use this to cure your own hatred of gray boxes, but let your actual coding projects be your real cash crop. 

---
*Plant responsibly.*
