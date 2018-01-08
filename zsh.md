# Z shell
An introduction to my [Z shell](http://zsh.sourceforge.net) configuration.

## Oh My Zsh
**Most the magic comes from [this](https://github.com/robbyrussell/oh-my-zsh) "great open source, community-driven framework".**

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

## [Plugins](https://github.com/robbyrussell/oh-my-zsh/wiki/Plugins)
Taken from this [Cheatsheet](https://github.com/robbyrussell/oh-my-zsh/wiki/Cheatsheet)

### [git](https://github.com/robbyrussell/oh-my-zsh/wiki/Plugin:git)
Some aliases for easier git management.  
`grt` - `cd $(git rev-parse --show-toplevel || echo ".")`  
`gcsm` - `git commit -s -m`  
`ggpnp` - `git pull origin $(current_branch) && git push origin $(current_branch)`  


### [history](https://github.com/robbyrussell/oh-my-zsh/wiki/Plugins#history)
Some aliases for zsh history.

`h` - same as `history`  
`hsi` - same as `history | grep`

### [wd](https://github.com/mfaerevaag/wd)
Creates a warp point to a specified directory.

`wd add <point>` - Adds the cwd(**C**urrent **w**orking **d**irectory) to your warp point, with \<point\> as the name  
`wd add` - Same as above, but instead takes the directory's name as \<point\>  

`wd home` - takes you home, if you added it previously

`wd list` - shows you a list of all of your warp points


### [web-search](https://github.com/robbyrussell/oh-my-zsh/wiki/Plugins#web-search)

Possible websearches are:
* [google](https://www.google.com)
* [bing](https://www.bing.com)
* [yahoo](https://search.yahoo.com)
* [duckduckgo](https://www.duckduckgo.com)
* [startpage](https://www.startpage.com)
* [yandex](https://yandex.ru)
* [github](https://github.com)
* [baidu](https://www.baidu.com)
* [ecosia](https://www.ecosia.org)
* [goodreads](https://goodreads.com)

Examples:

Search for oh-my-zsh on Google:
```
google oh-my-zsh
```

Search for "github education" on DuckDuckGo:
```
ddg github education
```

Search for reddit on startpage:
```
sp reddit
```