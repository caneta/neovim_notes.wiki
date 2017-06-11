## Stuff to install in order to use Neovim plugins
### Install python dependencies:
```
sudo apt-get install python-dev python-pip python3-dev python3-pip
pip3 install neovim
pip3 install --upgrade neovim
```
### Install [nvm](https://github.com/creationix/nvm) and [node.js](https://nodejs.org/en/):
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
nvm install node
```
### Install [vim-plug](https://github.com/junegunn/vim-plug) as plugin manager
```
curl -fLo ~/.local/share/nvim/site/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```
## Copy Neovim configuration files from this repo
```
mkdir -p ~/.config/nvim/config
cp -v init.vim ~/.config/nvim
cp -v config/* ~/.config/nvim/config
```