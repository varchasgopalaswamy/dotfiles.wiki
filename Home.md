Setup instructions


```bash
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
echo ".cfg" >> .gitignore
git clone --bare https://github.com/varchasgopalaswamy/dotfiles $HOME/.cfg
config checkout
```