## Setup Autocomplete

> Please verify if you have autocomplete enabled globally, otherwise the autocomplete for cli will not work

## Dependencies zsh

You need to install zsh-autosuggestions

MacOs
```shell
brew install zsh-autosuggestions
```
Linux
```shell
git clone https://github.com/zsh-users/zsh-autosuggestions \${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```

### **Installing autocomplete for azioncli only**
----

### **MacOs** / **Linux**

Run
```shell
echo "autoload -U compinit; compinit" >> ~/.zshrc 
```
Then run
```shell
echo "source <(azioncli completion zsh); compdef _azioncli azioncli" >> ~/.zshrc
```

If you uninstall azioncli, please edit your `~/.zshrc` file and remove the line `source <(azioncli completion zsh); compdef _azioncli azioncli`


### **Installing autocomplete globally**
----
### MacOs

Run
```shell
echo "autoload -U compinit; compinit" >> ~/.zshrc 
```

Then open your `~/.zshrc` file, and add the following content to it

```shell
if type brew &>/dev/null
then
  FPATH="$(brew --prefix)/share/zsh/site-functions:${FPATH}"

  autoload -Uz compinit
  compinit
fi
```

### Linux

Open your `~/.zshrc` file and add the following content to it

```shell
plugins=(zsh-autosuggestions)
````

If you have other plugins, just add zsh-zutosuggestions to the end.


> Whether you chose to activate autocomplete globally or for azioncli only, the steps of each section should only be run once. After that, autocomplete will work every time you open a new terminal.

## Dependencies bash

You need to install bash-completion

MacOs

```shell
brew install bash-completion
```

Centos/RHEL 7

```shell
yum install bash-completion bash-completion-extras
```

Debian/Ubuntu

```shell
apt-get install bash-completion
```

Alpine

```shell
apk add bash-completion
```

### **Installing autocomplete for azioncli only**
----
### **MacOs** / **Linux**

Run
```shell
echo "source <(azioncli completion bash)" >> ~/.bashrc 
```
If you uninstall azioncli, please edit your `~/.bashrc` file and remove the line `source <(azioncli completion bash)`

### **Installing autocomplete globally**
----
### **MacOS**

Open your `~/.bashrc` file, and add the following content to it
```shell
BREW_PREFIX=$(brew --prefix)
[[ -r "${BREW_PREFIX}/etc/profile.d/bash_completion.sh" ]] && . ${BREW_PREFIX}/etc/profile.d/bash_completion.sh
```

### **Linux**

Run
```shell
echo "source /etc/profile.d/bash_completion.sh" >> ~/.bashrc
```
----

> Whether you chose to activate autocomplete globally or for azioncli only, the steps of each section should only be run once. After that, autocomplete will work every time you open a new terminal.

## Dependencies fish
Run the command below once
```shell
echo "azioncli completion fish | source" >> ~/.config/fish/config.fish
```
If you uninstall azioncli, please edit your `~/.config/fish/config.fish` file and remove the line `azioncli completion fish | source`