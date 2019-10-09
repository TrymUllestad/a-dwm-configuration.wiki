Are you totally happy with the behaviour of dwm?
================================================
Me neither. That's why I constantly make edits, changing key bindings, adding new features, or patching my version of dwm. How to do so does seem like black magic to some, but I am going to go through the easiest and most satisfying ways to perform these rituals, mainly:
* Configuring key bindings
* Patching dwm


Configuring key bindings
------------------------
Most of the times, key bindings are hard to remember, don't make a lot of sense, or are awkward to reach. All these problems can be remedied by configuring your own bindings based on your own needs. 
All the key bindings for dwm is configured and stored in `config.h`. If you don't have that file, copy and use `config.def.h` as a template. 

In `config.def.h` you will find a ton of configuration, but the key bindings are found in the `static Key keys[]` array. Each element in this array is made up of 4 components and will look something like this:
```c
static Key keys[]{
/*  modifier    key         command     arguments      */
    {MODKEY,    XK_Return,  spawn,      {.v = termcmd}  }
};
```
A way to interpret this is: "The key combination MOD+Return runs the spawn command with the argument 'termcmd'."

The `MODKEY` is defined around line 60 in `config.def.h`; in my case, the line reads `#define MODKEY Mod4Mask` meaning the Super key is my modifier. Other valid modifiers are Mod1Mask (Alt) and Mod2Mask (Num Lock).
Additional modifiers can be added per binding, meaning you can differentiate between MOD+a and MOD+Shift+a. To do this, apply a logical OR to the modifier in the style below:
```c
static Key keys[]{
/*  modifier            key         command     arguments      */
    {MODKEY,            XK_Return,  spawn,      {.v = termcmd}  },
    {MODKEY|ShiftMask,  XK_Return,  setlayout,  {0}             }
};
```
Likewise, the modmask for Ctrl is ControlMask.

Most people don't go around remembering obscure key binding names, so there are two different ways to find symbolic name. 
The first is using `xev`. If you type `xev` into your terminal, an X event tester will open up which will record and display events such as key strokes and mouse button presses. When you press keys, the key symbols will be printed to the terminal. Pay special attention to the line containing the key code; the second element in the parenthesis will give you the name you need. Of course you need to add `XK_` in front of the key name.

Another way is looking up the [Xorg keysymdef.h](https://www.cl.cam.ac.uk/~mgk25/ucs/keysymdef.h) which will give you the original definition of the symbolic names of every key on the keyboard. You can use this in addition to `xev` since you can search through the `keysymdef.h` by the keysym xev gives you.

Patching dwm
------------
A great way to add features to dwm without requiring too much technical knowhow is through patches. If you go to [the patches section](https://dwm.suckless.org/patches/) on the suckless website, you can find a lot of additional functionality you might want to add.

If you open a patch on their website, you will find some .diff files you can download. A diff file show the difference between two files; on suckless' website, the diff files show the changes needed to add this new behaviour to vanilla/standard dwm.

To patch dwm you need to download one of these .diff files and save them in the directory you keep the source code of dwm. To apply a patch, run the following command:
```shell
$ patch -p1 <patch.diff
```
`patch` is a command that takes inn .diff files and adds the lines preceded with + and removes the lines starting with - to the files in your current directory. The terminal will print out which chunks succeeded and which ones failed. Most of the updated patches on the suckless' website should succeed without any problems

### Dirty patches
Your first couple of patches should work without problem; unfortunately this dream state won't last forever. When you have significantly altered your configuration, `patch` will have difficulties finding which parts of the code it should change; this is because every patch is compared to a clean installation of dwm.

After around 3 patches, I would recommend trying a dry run of the patch process before actually patching. The command for this will be shown below. What this does is trying to run the patch command, but instead of applying any changes, the terminal will only display the results. 
```shell
$ patch -p1 <patch.diff --dry-run
```
This allows you to see which parts or files, if any, will fail the patching process. With this information you may open the .diff file in any text editor to see which changes needs to be applied. 

If you find a patch that will not be applied, you may choose to give up, but if you have an iron will, you may try to manually apply the changes. The step by step process that I do is as follows:
1. Run the patch command
   - This will patch the troublefree parts of the code
   - When `patch` is unsuccessful, it will apply whatever chunks it can to the original file and also create `filename.orig` and `filename.rej`
     - `filename.orig` will be the original file before any changes were made
     - `filename.rej` will contain every part of the .diff file it was unsuccessful in applying
2. Open the file that failed patching as well as its corresponding .rej file in any text editor
   - You may open the .diff file instead of the .rej file to see every chunk that was and wasn't applied
3. Get down to where the change was supposed to be made and manually insert it
   - The .rej/.diff file will contain approximate line numbers to where the chunk is supposed to start/end
   - Remember that you add the lines with a + in front and remove the ones with -
4. Repeat step 2 and 3 until you've patched every chunk

You may choose to keep the `.orig` file until you've verified that the patching was successful, but the `.orig` and `.rej` files may be safely removed afterwards.

Rebuilding dwm
--------------
Changes does not come by themselves. After you've altered the source code you need to build it. This process is of course the same as building for the first time. The command for this is:
```shell
$ sudo make clean install
```
To do this you need `make` and `Xlib`.