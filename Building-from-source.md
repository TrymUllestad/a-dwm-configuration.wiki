Building dwm happens from the terminal. Either cd to the folder containing the source code or go to the folder in your file explorer and right click > open here in terminal.

The command to build is:
``    
$ sudo make clean install
``

You may encounter some errors in your terminal if you are missing some packages. Look for package names and install them through your package manager. You need at least the `make` and `xlib header` packages to compile dwm. The window manager makes use of both the terminal [st](https://st.suckless.org/) and runner/tool [dmenu](https://tools.suckless.org/dmenu/). Without these, you are severely handicapped; I have my own configuration of [st](https://github.com/TrymUllestad/the-sleek-terminal) and [dmenu](https://github.com/TrymUllestad/debonair-menu) on my github page. 

The master branch is made for my laptop so it adds bindings for audio and brightness through the media keys; you will need the `pamixer` and `light` packages to use these bindings.

You will get some information about some flag variables and some build instructions that are executed. If you experience no error messages, then congratulations! You have built dwm from source. You will find the new dwm binary in your directory and a copy has been moved to /usr/local/bin/dwm