# What's that
In order to work, some plugin needs to have some other package installed on your sytem as a prerequisite.
Here's the list.

## [vim-devicons](https://github.com/ryanoasis/vim-devicons)
* go to the [Nerd Font project page](https://github.com/ryanoasis/nerd-fonts)
* download the source code from [here](https://github.com/ryanoasis/nerd-fonts/releases)
* uncompress it
* go into directory uncompressed
* run `./install.sh`
* you will get ~130MB of new fonts inside `/home/user/.local/share/fonts/NerdFonts/`
* change your terminal font with a Nerd Font one, i.e. `DejaVuSansMono Nerd Font Book`
* open Neovim and you will see icons
* remove uncompressed directory

## [Deoplete](https://github.com/Shougo/deoplete.nvim)
[Blog article with step by step howto](https://www.gregjs.com/vim/2016/neovim-deoplete-jspc-ultisnips-and-tern-a-config-for-kickass-autocompletion/)

## [vim-gutentags](https://github.com/ludovicchabant/vim-gutentags)
* Go to the [Universal Ctags](https://github.com/universal-ctags/ctags) page
* Clone the repository and install it:
```
sudo apt install autotools-dev autoconf
git clone https://github.com/universal-ctags/ctags.git
cd ctags
./autogen.sh
./configure
make
sudo make install # you will get /usr/local/bin/ctags
cd ../
rm -fr ctags
```

## [neomake](https://github.com/neomake/neomake)
```
npm install -g eslint eslint-plugin-react
cd myProject
eslint --init
```
You can also write manually the .eslintrc.js file:
```
module.exports = {
  'env': {
    'browser': true,
    'commonjs': true,
    'es6': true,
    'node': true
  },
  'extends': 'eslint:recommended',
  'parserOptions': {
    'ecmaFeatures': {
      'experimentalObjectRestSpread': true,
      'jsx': true
    },
    'sourceType': 'module'
  },
  'plugins': ['react'],
  'rules': {
    'strict': [2, 'global'],
    'indent': ['error', 4],
    'linebreak-style': ['error', 'unix'],
    'quotes': ['error', 'single'],
    'semi': ['error', 'always']
  }
};
```