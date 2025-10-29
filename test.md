# MacBook Setup via ChatGPT

Welcome! This page walks through setting up your MacBook for development, from installing essential tools to configuring environments.

---

## 1. Install Homebrew  
[Homebrew](https://brew.sh) is the easiest and most flexible way to install the UNIX tools Apple didn’t include with macOS. It can also install software not packaged for your distribution without requiring `sudo`.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After installation, add Homebrew to your `PATH`:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Get started:

```bash
brew help
```

Further documentation: https://docs.brew.sh

---

## 2. Install Developer Tools  
### Visual Studio Code  
```bash
brew install --cask visual-studio-code
```
Add any other tools you rely on (e.g., iTerm2, Docker, etc.) here.

---

## 3. Setup Python & Data Science Environment  
### Check for Python installation  
```bash
python -V
# If not found:
which python3
python3 --version
```

If you want project isolation and easier dependency management (especially for AI/ML work), use Conda.

### Install Anaconda (via Homebrew)  
```bash
brew install --cask anaconda
```

Setup your `~/.zshrc` (or `~/.bash_profile`) so Conda is in your `PATH`:

```bash
vim ~/.zshrc  # or your preferred editor
echo 'export PATH="/opt/homebrew/anaconda3/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Verify your environment:

```bash
conda info
conda env list
conda activate base
python -V
```

---

## 4. (Optional) Other Tools & Config  
You can list here other utilities you use (e.g., Git configuration, SSH keys, macOS settings, etc.). A table works nicely:

| Tool          | Purpose                                      | Install Command                           |
|---------------|----------------------------------------------|-------------------------------------------|
| GitHub CLI    | Manage GitHub from terminal                  | `brew install gh`                          |
| iTerm2        | Enhanced terminal experience                 | `brew install --cask iterm2`               |
| Zsh + Oh‑My‑Zsh | Shell configuration and plugins            | `brew install zsh` / follow Oh‑My‑Zsh instructions |

---

## 5. Clone this wiki locally  
If you’d like to edit the wiki using Git:

```bash
git clone https://github.com/psadventure/tech-resources.wiki.git
```

Then edit the appropriate `.md` file and push changes.

---

*Last updated: October 29, 2025*
