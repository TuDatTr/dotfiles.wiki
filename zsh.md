# Z shell
An introduction to my Z shell configuration.

## Oh My Zsh
**Most the magic comes from this "great open source, community-driven framework".**

## The Code
With `ZSH_THEME` the theme is chosen. The chosen theme has to be in the folder ~/.oh-my-zsh/themes.
```ZSH_THEME="powerlevel/9k/powerlevel9k```

`HIST_STAMPS` enables timestamps for the history in a user-specified format.
HIST_STAMPS="yyyy.mm.dd"

`plugins` contains a list of chosen plugins. These are located in ~/.oh-my-zsh/plugins.  
For more information, see the [plugins](./zsh#plugins) section.
```
plugins=(
	git
	history
	sudo
	wd
	web-search
)
```

## Plugins

### git

### history

### wd

### web-search