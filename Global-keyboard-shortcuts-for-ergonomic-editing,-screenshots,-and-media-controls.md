By setting global keyboard shortcuts to execute commands, we can
do useful stuff.
I use window manager config for this, e.g. for xmonad
there's [`spawn`](https://github.com/xmonad/xmonad/blob/5ecdf7591d4f4bc3e44571326e66dfe895393a20/src/XMonad/Config.hs#L189)
and for qtile there's [`lazy.spawn`](https://docs.qtile.org/en/latest/manual/config/lazy.html#:~:text=description-,lazy.spawn,-(%22application%22)).


*Emacs-y editing*

I've had success with making emacs-y keybindings available globally, and adding vim keybindings for particular applications via extensions ([IDEs](https://github.com/JetBrains/ideavim), [browsers](https://github.com/brookhong/Surfingkeys/), etc.).
The emacs mappings are a general fallback, and the vim ones are for serious editing.

I don't actually use literal emacs keys though (but again this is just a general fallback).
And I only do actions that there are existing (but not necessarily ergonomic) keyboard shortcuts to do,
by simulating e.g. the `Home` key.
I use `alt` as the modifier for movement, and `alt+shift` for selecting. E.g. `alt+e` to go to the end of the line, and `alt+shift+e` to select to the end of the line.
These rarely interfere with application shortcuts, and I use `ctrl+alt` or `ctrl+alt+shift` for the main window manager
actions.

The following are commands that simulate keys that perform text editing actions in many contexts:
* `xvkbd -xsendevent -text '\[Home]'`
* `xvkbd -xsendevent -text '\C\[Left]'`
* `xvkbd -xsendevent -text '\[End]'`
* `xvkbd -xsendevent -text '\[Left]'`
* `xvkbd -xsendevent -text '\[Down]'`
* `xvkbd -xsendevent -text '\[Up]'`
* `xvkbd -xsendevent -text '\[Right]'`
* `xvkbd -xsendevent -text '\C\[Right]'`
* `xvkbd -xsendevent -text '\[Delete]'`
* `xvkbd -xsendevent -text '\S\[Home]'`
* `xvkbd -xsendevent -text '\C\S\[Left]'`
* `xvkbd -xsendevent -text '\S\[End]'`
* `xvkbd -xsendevent -text '\S\[Left]'`
* `xvkbd -xsendevent -text '\S\[Down]'`
* `xvkbd -xsendevent -text '\S\[Up]'`
* `xvkbd -xsendevent -text '\S\[Right]'`
* `xvkbd -xsendevent -text '\C\S\[Right]'`

Unfortunately, using `xvkbd` doesn't work in some applications, e.g.
Firefox, Sublime Text, and Chrome's file dialog.


*Screenshots*

The `scrot -s -e 'mv $f /tmp/'` command allows you to select a rectangle and then saves it as an image.
You can also screenshot the whole screen by removing `-s`.


*Media controls*

Use the following commands to control a media player, e.g. Chrome:
* `playerctl play-pause`
* `playerctl previous`
* `playerctl next`

