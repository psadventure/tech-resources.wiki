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

---
