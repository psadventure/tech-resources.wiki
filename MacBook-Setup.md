# MacBook Setup 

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

---

## 6. Conda and AI Development Setup (Extended)

```bash
(base) prafullshukla@macbookpro ~ % conda deactivate
```

### ************ Updating Python in Conda Environment ************
```bash
conda activate
conda update python
```

### ************ Working with iOS Apps ************
```bash
conda create -n IOS_ENV python=3.12.7
# Or
conda create -n IOS_ENV  # This won’t do anything, as python is not supplied
```

### ************ Working with AI Apps ************
Environment can be created directly from terminal — conda activate not needed.

```bash
conda create -n AI_DEV_ENV python=3.12.7
```

This would result in:

```bash
# To activate this environment, use
$ conda activate AI_DEV_ENV

# To deactivate an active environment, use
$ conda deactivate
```

Now install Streamlit in this environment:

```bash
pip install streamlit
streamlit run app.py
```

#### Streamlit Recommendation
To improve file watching performance in Python applications, especially when using auto-reload frameworks (Flask, FastAPI, Django):

```bash
xcode-select --install   # Installs Xcode command line tools
pip install watchdog     # Efficient file system event monitoring
```

---

### ************ Install OpenAI and Related Libraries ************

```bash
pip install openai
pip install streamlit-js-eval
```

---

## 7. Git and GitHub Setup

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
git config --global user.name "githubuserps"
git config --global user.email "prafullinfy@gmail.com"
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

### ************ Reset Local Commits ************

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

## 8. Streamlit App Deployment

Any Streamlit app can be deployed to the community cloud if it’s in a public GitHub repo:  
[https://share.streamlit.io](https://share.streamlit.io)

---

## 9. Installing Modules (LangChain, FAISS, etc.)

Check active Conda environment:

```bash
conda env list
pip --version
```

Example output:

```
base                 * /opt/homebrew/anaconda3
pip 24.2 from /opt/homebrew/anaconda3/lib/python3.12/site-packages/pip (python 3.12)
```

Install core libraries:

```bash
pip install langchain
pip install -U langchain-community
pip install tiktoken
pip install faiss-cpu
pip install transformers torch clean-text datasets evaluate sentencepiece 'accelerate>=0.26.0'
```

You can use either:
```bash
pip install -r requirements.txt
# or
conda install fastapi uvicorn requests beautifulsoup4
```

Tokenizer reference: [OpenAI Tokenizer](https://platform.openai.com/tokenizer)

---

## 10. Conda Environment Management

```bash
conda create --name langchain_env
conda env list
conda activate langchain_env
```

If error occurs:
```bash
CondaError: Run 'conda init' before 'conda activate'
conda init zsh
source ~/.zshrc
```

To delete an environment:

```bash
conda remove --name langchain_env --all
which conda
which python
pip install python-dotenv ipykernel jupyterlab notebook
python -m ipykernel install --user --name langchain-env
```

---

## 11. Additional Packages

```bash
pip install pypdf docx2txt chromadb
pip install fastapi fastapi-mcp
python -m examples/01_basic_usage_example.py
# Access docs at http://127.0.0.1:8000/docs
```

---

## 12. Using OpenAI API Keys

Create `config.py` with your key:
```python
import config
import os

api_key = config.api_key
os.environ["OPENAI_API_KEY"] = api_key
```

Alternative with `.env` file:

```bash
mv config.env .env
%load_ext dotenv
%dotenv

import os
os.environ["OPENAI_API_KEY"] = os.getenv("api_key")
```

Example ChatOpenAI usage:

```python
chat = ChatOpenAI(model="gpt-4o-mini", seed=365, temperature=0, max_completion_tokens=100)
```

---

## 13. Installing Vector & Dataset Tools

```bash
pip install pinecone datasets sentence-transformers
```

### Resources

- [Sample Datasets (HuggingFace FineWeb)](https://huggingface.co/datasets/HuggingFaceFW/fineweb)
- [SentenceTransformers Documentation](https://www.sbert.net)

---
