Building dwm happens from the terminal. Either cd to the folder containing the source code or go to the folder in your file explorer and right click > open here in terminal.

The command to build is:
'''
    $ sudo make clean install
'''
You may encounter some errors in your terminal if you are missing some packages. Look for package names and install them through your package manager. You need at least the 'make' and 'xlib header' packages. 

You will get some information about some flag variables and some build instructions that are executed. If you experience no error messages, then congratulations! You have built dwm from source. You will find a new dwm binary in your directory and a copy has been moved to /usr/local/bin/dwm