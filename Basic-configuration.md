Install pythone dependencies:
```
sudo apt-get install python-dev python-pip python3-dev python3-pip
pip3 install neovim
```
```
mkdir -p ~/.config/nvim/config
```
From minimal installation directory perform the following copies:
```
cp -v init.vim ~/.config/nvim
cp -v config/* ~/.config/nvim/config
```