```bash
git clone https://github.com/chezbob/chezbob

brew install node tmux

npm run setup
npm run debug
```
Then open `http://localhost:8080/internal/apps/pos` in a browser.

To close the `tmux` panes from the debug command, use `Ctrl + B` and then `D` 

### Getting the right version of node
```bash
user@computer chezbob % npm run setup

> chezbob@1.0.0 setup
> npm install && npm run init --workspace=db

npm ERR! code EBADENGINE
npm ERR! engine Unsupported engine
npm ERR! engine Not compatible with your version of node/npm: chezbob@1.0.0
npm ERR! notsup Not compatible with your version of node/npm: chezbob@1.0.0
npm ERR! notsup Required: {"npm":">=7.0.0","node":"17.x"}
npm ERR! notsup Actual:   {"npm":"10.5.0","node":"v21.7.2"}
```
You need to install v17 of node
```
brew install nvm

mkdir ~/.nvm
export NVM_DIR="$HOME/.nvm"
  [ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"  # This loads nvm
  [ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"  # This loads nvm bash_completion

nvm install 17.9.1
nvm use 17.9.1
```