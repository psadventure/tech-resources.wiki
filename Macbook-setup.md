# Mac setup 

# Install Homebrew first 

[Homebrew](https://brew.sh/)


## Homebrew is the easiest and most flexible way to install the UNIX tools Apple didn’t include with macOS. It can also install software not packaged for your Linux distribution without requiring sudo.

*      /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

### Next steps:
* Run these commands in your terminal to add Homebrew to your PATH:
*     echo >> /Users/prafullshukla/.zprofile
*     echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/prafullshukla/.zprofile
*     eval "$(/opt/homebrew/bin/brew shellenv)"
* To get started
*     brew help
* Further documentation:
*     https://docs.brew.sh

# Install visual studio code
      brew install --cask visual-studio-code


# install python 

## First check if the python is installed 

  python -V

zsh: command not found: python
	
## Check if python3 is installed 

*     which python3
python3 --version
/usr/bin/python3
Python 3.9.6

### This means  global Python 3 installation is located at python3 and the version is 3.9.6.
We can use this global Python, but for project isolation and easier dependency management, we can use Conda environment. Anaconda/Conda is 

### we can install conda which installs the python 


# install anaconda 
## Anaconda is an IDE which makes job easy by providing an UI where you can manage your AI projects, create environments , install dependencies 
## Conda is an open source package manager for managing dependencies when working with AI and ML projects 
## Conda is an open-source package and environment management system that runs on Windows, macOS, and Linux. Install, run, and update packages and their dependencies. 

[Anaconda](https://www.anaconda.com/download)
     
*  brew install --cask anaconda
    
*  to get started with conda  
     conda info
    if you get zsh: command not found: conda

### check all the hidden files in the home dir, to check if you have .zshrc already 

        ls ~/.

if not create one,create .zshrc file

  vim .zshrc
And add anaconda to the path 
echo 'export PATH="/opt/homebrew/anaconda3/bin:$PATH"' >> ~/.zshrc

### source the file in the terminal so that it can pickup the latest changes in the path 
*     source .zshrc 
*    conda info

      This would give the installed conda info
       * * > >    conda info

* * > >      > active environment : None
* * > > >             shell level : 0
* * > > >        user config file : /Users/prafullshukla/.condarc
* * > > >  populated config files : /opt/homebrew/anaconda3/.condarc
* * > > >                           /Users/prafullshukla/.condarc
* * > > >           conda version : 24.11.3
* * > > >     conda-build version : 24.9.0
* * > > >          python version : 3.12.7.final.0
* * > > >                  solver : libmamba (default)
* * > > >        virtual packages : __archspec=1=m1
* * > > >                           __conda=24.11.3=0
* * > > >                           __osx=15.6.1=0
* * > > >                           __unix=0=0
* * > > >        base environment : /opt/homebrew/anaconda3  (writable)
* * > > >       conda av data dir : /opt/homebrew/anaconda3/etc/conda
* * > > >   conda av metadata url : None
* * > > >            channel URLs : https://repo.anaconda.com/pkgs/main/osx-arm64
* * > > >                           https://repo.anaconda.com/pkgs/main/noarch
* * > > >                           https://repo.anaconda.com/pkgs/r/osx-arm64
* * > > >                           https://repo.anaconda.com/pkgs/r/noarch
* * > > >           package cache : /opt/homebrew/anaconda3/pkgs
* * > > >                           /Users/prafullshukla/.conda/pkgs
* * > > >        envs directories : /opt/homebrew/anaconda3/envs
* * > > >                           /Users/prafullshukla/.conda/envs
* * > > >                platform : osx-arm64
* * > > >              user-agent : conda/24.11.3 requests/2.32.3 CPython/3.12.7 Darwin/24.6.0 OSX/15.6.1 solver/libmamba conda-libmamba-solver/24.9.0 libmambapy/1.5.8 aau/0.4.4 s/31siLr5ZNFJOVbfHZ59PXA e/cIUwiPwC_yFoqdoz2B3Owg
* * > > >                 UID:GID : 501:20
* * > > >              netrc file : None
* * > > >            offline mode : False

### to see all the environment  

Now run  ~ % conda env list

# conda environments:
#
base                   /opt/homebrew/anaconda3
langgraph_env          /opt/homebrew/anaconda3/envs/langgraph_env

 ~ % conda activate

(base) prafullshukla@macbookpro ~ % python -V     
Python 3.12.7

(base) prafullshukla@macbookpro ~ % conda deactivate

************ Updating python in conda environment  ****************

 conda activate
conda update python



