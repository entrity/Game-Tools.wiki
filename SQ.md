Change MacOS terminal theme
```
# https://superuser.com/a/209920
tell application "Terminal"
    repeat with w from 1 to count windows
        repeat with t from 1 to count tabs of window w
            if processes of tab t of window w contains "Python" then
                set current settings of tab t of window w to (first settings set whose name is "Homebrew")
            else
                set current settings of tab t of window w to (first settings set whose name is "Ocean")
            end if
        end repeat
    end repeat
end tell
```

Spell-Quest/Run.desktop
```
[Desktop Entry]
Version=1.0
Name=Spell Quest
Exec=/home/markham/tmp/start.sh
Terminal=true
Type=Application
Categories=Education;Gaming;
```

Spell-Quest/hut/.Hermit.sh
```bash
fold -w 60 -s <<-HEREDOC | less -r
Oh. im' the hermifas

If you find yourself in a land where color does not exist, you can use :ls -F:. That will put an indicator on the end of every item to show you what kind of item it is:

*, as in William.sh* means it is a magical (executable) file
/, as in north/ means it is a directory
A lack of an indicator means that it is an un-special file.
HEREDOC

echo
echo "He totters away and is gone. Try out that spell he taught you!"
```

Spell-Quest/.bashrc
```bash
__FILE__=$(readlink -f $BASH_SOURCE)
__DIR__=$(dirname "$__FILE__")

export HOME="$__DIR__/heim"

# Color

case "$TERM" in
    xterm-color|*-256color) color_prompt=yes;;
esac
if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
fi
unset color_prompt force_color_prompt

alias ls='ls --color=auto'
alias grep='grep --color=auto'
alias fgrep='fgrep --color=auto'
alias egrep='egrep --color=auto'

# Start

cd "$__DIR__/Spell-Quest/hut"

bash "./.Hermit.sh"
```

start.sh
```bash
#!/bin/bash

THISDIR=$(dirname "$(readlink -f $0)")
bash --rcfile "$THISDIR/rcfile"
```