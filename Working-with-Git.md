## Git and GitHub Setup

macOS comes with Git preinstalled:

```bash
git --version
# git version 2.39.5 (Apple Git-154)
```

### Create a Local Repo

```bash
cd AI-workshop
mkdir helloworld
cd helloworld

git init
git add .
git config --global user.name "yourusername"
git config --global user.email "your@gmail.com"
ls ~/.  # Verify .gitconfig file
git commit -m "commit message"
git branch -M main
```

Create a remote repo in GitHub, then link and push:

```bash
git remote add origin https://github.com/psadventure/HelloWorld.git
git push -u origin main
```

---

###  Reset Local Commits 

To remove all commits and start fresh:

```bash
cd /path/to/your/repo
git checkout --orphan latest_branch
git add -A
git commit -m "Initial commit (fresh start)"
git branch -D main
git branch -m main
git push -f origin main
```

### 🧭 Step-by-step Explanation
````1. cd /path/to/your/repo````

````➡️ Navigate to your local Git repository folder.````
````Example:````

````cd ~/projects/my-app````

````2. git checkout --orphan latest_branch````

````➡️ Creates a new branch (latest_branch) with no commit history.````

````“Orphan” means it starts without any parent commits — a completely clean slate.````

````All your files are still present in the working directory, but Git sees them as untracked.````

````Think of it as:````

````"Start a brand new repo, but keep my current files."````

````3. git add -A````

````➡️ Stages all files (adds them to the new branch’s index).````

````4. git commit -m "Initial commit (fresh start)"````

````➡️ Makes a new initial commit in this branch — this is now commit #1 in your new history.````

````None of your previous commits exist in this branch.````

````5. git branch -D main````

````➡️ Deletes your old main branch locally.````

````The history from that branch is now gone (at least in your local copy).````

````6. git branch -m main````

````➡️ Renames your new orphan branch (latest_branch) → main.````
````So now your “main” branch is this brand new clean-history branch.````

````7. git push -f origin main````

````➡️ Force-pushes your new clean branch to the remote (e.g., GitHub).````

````The -f (force) flag overwrites the existing remote history.````

````The previous commits and history on GitHub are permanently replaced with your single new “Initial commit”.````

````⚠️ ⚠️ Important Warning````

````This command sequence completely wipes all prior Git history on the remote repo.````

````The repository will now look like it was just created.````

````Old commits, branches, and tags will no longer exist on GitHub.````

````It’s irreversible unless you’ve backed up your previous state.````

````✅ Typical Use Cases````

````Cleaning up a repo that has too many unnecessary commits or large file history.````

````Removing sensitive files accidentally committed in the past (e.g., .env, credentials).````

````Preparing an open-source release from a private internal repo.````

````Keeping code, but discarding all messy commit history.````

````🧰 Safe Alternative (if you only want to clean history locally)````

````You can create a fresh repo instead of force-pushing:````

````mkdir new-repo````
````cd new-repo````
````git init````
````cp -R ../old-repo/* .````
````git add .````
````git commit -m "Clean start"````


````Then push this new repo to a different GitHub repository — your original one stays intact.````
````---````
