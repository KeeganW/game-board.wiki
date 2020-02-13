# MacOS
1. Install homebrew
    - `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
2. Install python3
    - `brew install python`
    - `export PATH="/usr/local/opt/python/libexec/bin:/usr/local/sbin:$PATH"`
3. Install virtualenv and wrapper
    - `pip install virtualenv virtualenvwrapper`
    - `export WORKON_HOME=$HOME/.virtualenvs`
    - `source /usr/local/bin/virtualenvwrapper.sh`
4. Create a virtualenvironment
    - `mkvirtualenv general`
5. Install postgresql for a missing library
    - `brew install postgresql`

# Ubuntu
1. Instal; pip
    - `sudo apt-get install python-pip`
2. Install virtualenv and wrapper
    - `sudo pip install virtualenv virtualenvwrapper`
    - `mkdir ~/.virtualenvs`
    - `export WORKON_HOME=~/.virtualenvs`
3. Add to following to your .bashrc file
    - `echo ". /usr/local/bin/virtualenvwrapper.sh" >> ~/.bashrc`
4. Make your virtual environment
    - `source ~/.bashrc`
    - `mkvirtualenv --python=/usr/bin/python3 general`