# What's that
In order to work, some plugin needs to have some other package installed on your sytem as a prerequisite.
Here's the list.

## Install [vim-plug](https://github.com/junegunn/vim-plug) as plugin manager
```
curl -fLo ~/.local/share/nvim/site/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

## Install [silversearcher-ag](https://github.com/ggreer/the_silver_searcher)
Install it from source to have the latest released version. It's simple!
Use an ignore file named **.agignore** in your home directory to avoid searching useless stuff:
```
node_modules/
*.class
tags
```

## Install [fzf](https://github.com/junegunn/fzf)
Be sure to have the following inside your .bashrc:
```
[ -f ~/.fzf.bash ] && source ~/.fzf.bash
export FZF_DEFAULT_COMMAND='ag --hidden --ignore .git --ignore build_gradle -g ""'
```

## [vim-devicons](https://github.com/ryanoasis/vim-devicons)
* download the Nerd Font source code from [here](https://github.com/ryanoasis/nerd-fonts/releases)
* uncompress it
* go into directory uncompressed
* run `./install.sh`
* you will get ~130MB of new fonts inside `/home/user/.local/share/fonts/NerdFonts/`
* change your terminal font with a Nerd Font one, i.e. `DejaVuSansMono Nerd Font Book`
* open Neovim and you will see icons
* remove uncompressed directory

## [Deoplete](https://github.com/Shougo/deoplete.nvim)
### Install python dependencies:
```
sudo apt install python-dev python-pip python3-dev python3-pip
pip3 install neovim
pip3 install --upgrade neovim
```
### Install Ruby dependencies:
```
sudo apt install ruby ruby-dev
sudo gem install --http-proxy http://${proxy-host}:${port} neovim
```

### Install [nvm](https://github.com/creationix/nvm) and [node.js](https://nodejs.org/en/):
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
nvm install node
```
* Write a `.tern-project` file with the following content
```
{
  "plugins": {
    "es_modules": {},
    "node": {}
  },
  "libs": [
    "ecma5",
    "ecma6",
    "browser",
    "jquery"
  ],
  "ecmaVersion": 6
}
```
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
You can configure ctags output with a **.gutctags** file:
```
-R
--languages=css,javascript,java
--exclude=node_modules
```

## [neomake](https://github.com/neomake/neomake)
* Be sure to have installed `nvm` and `node` as described above.
### For JavaScript
* Install JavaScript linter [eslint](http://eslint.org/)
```
npm install -g eslint eslint-plugin-react
```
* Configure it: .eslintrc.js file needed!
```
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
    'node': true,
    'jquery': true
  },
  'globals': {
    'Liferay': true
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
    'indent': ['error', 2],
    'linebreak-style': ['error', 'unix'],
    'quotes': ['error', 'single'],
    'semi': ['error', 'always']
  }
};
```
### For css files: [csslint](https://github.com/CSSLint/csslint)
```
npm install -g csslint
```
No configuration file is needed
### For scss files [stylelint](https://github.com/stylelint/stylelint)
```
npm install -g stylelint
npm install --save-dev stylelint-config-standard
```
At the root of your project create a file named `.stylelintrc` with the following content:
```
{
  "extends": "stylelint-config-standard",
  "rules": {
    "at-rule-no-unknown": [
      true,
      {
        "ignoreAtRules": [
          "include"
        ]
      }
    ]
  }
}
```
* Inside Neovim, you can check wich maker is currently in use with `:NeomakeInfo`

## Copy Neovim configuration files from this repo
```
mkdir -p ~/.config/nvim/config
cp -v init.vim ~/.config/nvim
cp -v config/* ~/.config/nvim/config
```
## Run Neovim!
You can now run neovim and perform a plugin installation:
```
nvim
:PlugInstall
```

## Ale with eslint and prettier!
```
npm install -g eslint
npm install -g prettier
npm install -g eslint-plugin-prettier
npm install -g eslint-config-prettier
```

* .esconfigrc.js inside Liferay Workspace

```
module.exports = {
  env: {
    browser: true,
    commonjs: true,
    es6: true,
    node: true,
    jquery: true
  },
  globals: {
    Liferay: true,
    Loader: true,
    define: true,
    require: true,
    jQuery: true,
    __CONFIG__: true,
    MODULE_PATH: true,
    svg4everybody: true
  },
  extends: [
    // "eslint:recommended",
    'prettier',
    'prettier/react'
  ],
  parserOptions: {
    ecmaVersion: 6,
    ecmaFeatures: {
      experimentalObjectRestSpread: true
    },
    sourceType: "module"
  },
  rules: {
    "prettier/prettier": [
          "error",
          {
            "trailingComma": "es5",
            "singleQuote": true,
            "printWidth": 120,
          }
    ],
    strict: [2, "global"],
    indent: ["error", 2],
    "linebreak-style": ["error", "unix"],
    quotes: [
      2,
      "single",
      {
        avoidEscape: true,
        allowTemplateLiterals: true
      }
    ],
    semi: ["error", "always"],
    "no-unused-vars": ["error", { varsIgnorePattern: "__CUSTOM_CONFIG__" }]
  },
  plugins: [
    'prettier'
  ]
};
```