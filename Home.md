# Custom tmux henvironment

This code is only an example. Change session name (here Dotfiles), and window names (here dotfiles and snippets).

    #!/bin/sh
    tmux start-server

    tmux new-session -d -s Dotfiles -n dotfiles
    tmux new-window -tDotfiles:1 -n snippets

    tmux send-keys -tDotfiles:0 'cd /tmp/dotfiles; clear' C-m
    tmux send-keys -tDotfiles:1 'cd /tmp/dotfiles/snippets; clear' C-m

    tmux select-window -tDotfiles:0
    tmux attach-session -d -tDotfiles