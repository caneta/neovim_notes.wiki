Install pythone dependencies:
```
sudo apt-get install python-dev python-pip python3-dev python3-pip
pip3 install neovim
```
Install nvm and node:
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
nvm install node
```
Install plug as plugin manager
```
curl -fLo ~/.local/share/nvim/site/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```
```
mkdir -p ~/.config/nvim/config
```
From minimal installation directory perform the following copies:
```
cp -v init.vim ~/.config/nvim
cp -v config/* ~/.config/nvim/config
```