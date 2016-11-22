For a longer bash history

Edit .bashrc

Change

 # history file length

`HISTSIZE=100000`

`HISTFILESIZE=100000`

 # update every line

`shopt -s histappend`

`PROMPT_COMMAND="history -a;$PROMPT_COMMAND"`