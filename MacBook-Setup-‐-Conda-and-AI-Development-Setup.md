##  Conda and AI Development Setup (Extended)

### to deactivate the env
```bash
(base)  % conda deactivate
```

###  Updating Python in Conda Environment 
```bash
conda activate
conda update python
```

###  creating an env 
```bash
conda create -n IOS_ENV python=3.12.7
# Or
conda create -n IOS_ENV  # This won’t do anything, as python is not supplied
```

#### Environment can be created directly from terminal — conda activate not needed.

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

### working with Streamlit for Chatbot development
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

### Install OpenAI and Related Libraries 

```bash
pip install openai
pip install streamlit-js-eval
```

---

##  Streamlit App Deployment

Any Streamlit app can be deployed to the community cloud if it’s in a public GitHub repo:  
[https://share.streamlit.io](https://share.streamlit.io)

---

##  Installing Modules (LangChain, FAISS, etc.)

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

#### You can use either:
```bash
pip install -r requirements.txt  lets you install all the dependencies mentioned in the file in one go
# or
conda install fastapi uvicorn requests beautifulsoup4
```

Tokenizer reference: [OpenAI Tokenizer](https://platform.openai.com/tokenizer)

---

##  Conda Environment Management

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

##  Additional Packages

```bash
pip install pypdf docx2txt chromadb
pip install fastapi fastapi-mcp
python -m examples/01_basic_usage_example.py
# Access docs at http://127.0.0.1:8000/docs
```

---

##  Using OpenAI API Keys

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

##  Installing Vector & Dataset Tools

```bash
pip install pinecone datasets sentence-transformers
```

### Resources

- [Sample Datasets (HuggingFace FineWeb)](https://huggingface.co/datasets/HuggingFaceFW/fineweb)
- [SentenceTransformers Documentation](https://www.sbert.net) we can use pre-trained models from the given list in this site

---
