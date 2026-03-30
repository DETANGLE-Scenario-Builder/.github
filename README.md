# DETANGLE Scenario Builder — Local Setup and Workflow

This guide explains how to set up your local development environment for the DETANGLE Scenario Builder projects. It assumes you have access to the original repositories and the DETANGLE private organization repositories.

---

## 1️⃣ Clone Original Repos Locally

Create a folder for all repos:

```bash
mkdir DETANGLE-Scenario-Builder
cd DETANGLE-Scenario-Builder
```

Clone the original repositories as your starting point:

```bash
git clone https://github.com/Gandalf-Scenario-Builder/BackEnd-SB
git clone https://github.com/Gandalf-Scenario-Builder/Scenario-Builder-FrontEnd-SB-Trainer
git clone https://github.com/Gandalf-Scenario-Builder/scenario-builder-llm
git clone https://github.com/Gandalf-Scenario-Builder/Scenario-Builder-FrontEnd-SB
```

---

## 2️⃣ Set Up Remotes

For each repo, rename the original `origin` to `upstream` (read-only):

```bash
cd BackEnd-SB
git remote rename origin upstream
git remote add origin https://github.com/DETANGLE-Scenario-Builder/backend
git remote set-url --push upstream no_push  # disable accidental push
cd ..
```

Repeat for the other repos:

| Local Repo                           | DETANGLE Remote URL                                             |
| ------------------------------------ | --------------------------------------------------------------- |
| Scenario-Builder-FrontEnd-SB-Trainer | `https://github.com/DETANGLE-Scenario-Builder/frontend-trainer` |
| scenario-builder-llm                 | `https://github.com/DETANGLE-Scenario-Builder/llm`              |
| Scenario-Builder-FrontEnd-SB         | `https://github.com/DETANGLE-Scenario-Builder/frontend`         |

Example:

```bash
cd Scenario-Builder-FrontEnd-SB-Trainer
git remote rename origin upstream
git remote add origin https://github.com/DETANGLE-Scenario-Builder/frontend-trainer
git remote set-url --push upstream no_push
cd ..
```

Verify remotes:

```bash
git remote -v
# Should show:
# upstream  <original repo> (fetch)
# upstream  no_push (push)
# origin    <DETANGLE repo> (fetch & push)
```

---

## 3️⃣ Initial Commit & Push (if repo is empty)

If your DETANGLE repository is empty, make an initial commit:

```bash
cd BackEnd-SB
git push -u origin main  # or master if branch is master
cd ..
```

Repeat for the other repos if needed.

---

## 4️⃣ Workflow

### Branching

Always work on a branch to keep `main`/`master` clean:

```bash
git checkout -b detangle/develop
```

Do your development on this branch and push to your DETANGLE remote:

```bash
git push -u origin detangle/develop
```

### Updating from Original Repos

Pull the latest changes from upstream before starting work:

```bash
git checkout main
git pull upstream main  # or master
git checkout detangle/develop
git rebase main
```

---

## 5️⃣ Automated Daily Update Script

Create a script `update_org_repos.sh` in the parent folder:

```bash
#!/usr/bin/env bash

set -u

BASE_DIR="$(cd "$(dirname "$0")" && pwd)"
LOG_FILE="$BASE_DIR/update_org_repos.log"
DATE="$(date '+%Y-%m-%d %H:%M:%S')"

echo "========================================" >> "$LOG_FILE"
echo "Run at: $DATE" >> "$LOG_FILE"
echo "Base dir: $BASE_DIR" >> "$LOG_FILE"
echo "========================================" >> "$LOG_FILE"

cd "$BASE_DIR" || exit 1

for dir in */; do
  [ -d "$dir/.git" ] || continue
  echo "" >> "$LOG_FILE"
  echo ">>> Processing $dir" >> "$LOG_FILE"

  (
    cd "$dir" || exit
    CURRENT_BRANCH=$(git rev-parse --abbrev-ref HEAD 2>/dev/null)
    echo "Current branch: $CURRENT_BRANCH" >> "$LOG_FILE"

    if [[ -n $(git status --porcelain) ]]; then
      echo "⚠️ Skipping (dirty working tree)" >> "$LOG_FILE"
      exit
    fi

    if git show-ref --verify --quiet refs/heads/main; then
      MAIN_BRANCH="main"
    elif git show-ref --verify --quiet refs/heads/master; then
      MAIN_BRANCH="master"
    else
      echo "⚠️ No main/master branch found, skipping" >> "$LOG_FILE"
      exit
    fi

    git checkout "$MAIN_BRANCH" >> "$LOG_FILE" 2>&1
    git pull upstream "$MAIN_BRANCH" >> "$LOG_FILE" 2>&1
    echo "✅ Updated $MAIN_BRANCH" >> "$LOG_FILE"

    for branch in $(git for-each-ref --format='%(refname:short)' refs/heads/ | grep -v "^$MAIN_BRANCH$"); do
      echo "Rebasing $branch onto $MAIN_BRANCH" >> "$LOG_FILE"
      git checkout "$branch" >> "$LOG_FILE" 2>&1
      if [[ -n $(git status --porcelain) ]]; then
        echo "⚠️ Skipping $branch (dirty)" >> "$LOG_FILE"
        continue
      fi
      git rebase "$MAIN_BRANCH" >> "$LOG_FILE" 2>&1
      if [[ $? -eq 0 ]]; then
        echo "✅ $branch rebased successfully" >> "$LOG_FILE"
      else
        echo "❌ Rebase failed for $branch" >> "$LOG_FILE"
      fi
    done
  )

done

echo "" >> "$LOG_FILE"
```

Make it executable:

```bash
chmod +x update_org_repos.sh
./update_org_repos.sh
```

### Optional: Automate with Windows Task Scheduler

* Program: `C:\Program Files\Git\bin\bash.exe`
* Arguments: `-c "/c/Users/you/DETANGLE-Scenario-Builder/update_org_repos.sh"`
* Run daily at a preferred time

---

## 6️⃣ Safety Notes

* **Never push to upstream** — push only to `origin` (your DETANGLE repos)
* Dirty branches are skipped automatically by the script
* Always create feature branches out of detangle-develop for experiments

---

## 7️⃣ Summary

* `upstream` → original repo (read-only)
* `origin` → DETANGLE repo (pushable)
* `main/master` → always mirrors upstream
* `detang;e/develop` → your latest state always rebased on upstream 
* `detangle/develop/experiment` → your experimental work

This workflow ensures safe experimentation while staying up-to-date with the original repositories.
