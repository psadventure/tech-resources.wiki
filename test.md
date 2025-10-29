Mac Setup
This guide will help you set up a clean development environment on macOS, from installing Homebrew to configuring Python and Conda.

1. Install Homebrew
[Homebrew](https://brew.sh/) is the easiest and most flexible way to install UNIX tools that Apple didn’t include with macOS (and also works on Linux). It installs packages to their own directory and then symlinks their files into /opt/homebrew (on Apple Silicon). You can install and manage everything from command-line utilities to apps—without requiring sudo.

Install Homebrew:

text
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
Next steps:
Run these commands to add Homebrew to your PATH:

text
echo >> ~/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
To confirm installation and for command help:

text
brew help
Further documentation: https://docs.brew.sh/

2. Install Visual Studio Code
Install VS Code with Homebrew:

text
brew install --cask visual-studio-code
3. Install Python
First, check if Python is installed:

text
python -V
If you see zsh: command not found: python, check for Python 3:

text
which python3
python3 --version
If present, note the version (e.g., Python 3.9.6).

For isolated environments and package management, prefer Conda.

4. Install Anaconda
Anaconda provides a complete IDE and package manager (Conda) for AI/ML/data science projects.

Download here: [Anaconda Download](https://www.anaconda.com/download)

Or install via Homebrew:

text
brew install --cask anaconda
Set up Conda
If conda command is not found after installation, add Anaconda to your shell path:

Check for a shell profile file:

text
ls ~/.
If you don't have a .zshrc, create one:

text
vim ~/.zshrc
Add Anaconda to the PATH:

text
echo 'export PATH="/opt/homebrew/anaconda3/bin:$PATH"' >> ~/.zshrc
Source your profile and check Conda:

text
source ~/.zshrc
conda info
A valid output for conda info will list details like active environment, conda version, base environment path, etc.

Manage Conda Environments
List environments:

text
conda env list
Example output:

text
# conda environments:
#
base                   /opt/homebrew/anaconda3
langgraph_env          /opt/homebrew/anaconda3/envs/langgraph_env
Activate base environment:

text
conda activate
python -V
# Python 3.12.7
Deactivate environment:

text
conda deactivate
You’re now ready to develop with a robust, flexible Python environment and all your favorite tools!