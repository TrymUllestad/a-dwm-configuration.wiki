## Getting dwm to start
To start using dwm, I would recommend using xinit instead of a display manager. 
This forces you to log in through a terminal (tty) instead of a nice login screen.

If you already have a ~/.xinitrc, just comment out any other ``exec XXX`` and replace it with ``exec dwm``. If you don't have this file, create it and insert ``exec dwm``.
With this, you wil start dwm whenever you log on through a tty and issue the command ``startx``.

## Getting more out of your window manager
dwm does not set any wallpaper nor does it give you any system information by default. After a fresh install, you will only be presented with a bar at the top that displays all your tags, which tiling layout is active and version number.
This is alright for some, but most likely, you would like to make other people jealous of your setup.

The easiest way I've found out is to run a couple of scripts through ~/.xinitrc. Some of my scripts can be found in ``[TODO: Add script repository]``, where you might find some inspiration. Some of these scripts are very light, for example my ``setbg`` script which is basically just a single command: ``xwallpaper --zoom $wallpaper``.

I essentially have a shell-script that is executed by ~/.xinitrc that then executes the rest of my startup scripts. This is of course optional, considering you may just open up a terminal and input all these commands themselves, but I am lazy and automation is the way of the future.