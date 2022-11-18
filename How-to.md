This page explains how to do stuff in FileMaker with fmAutoMate.

Use the [Pages menu to the right](#wiki-pages-box) to navigate to the entries.


# Turn fmAutoMate on

The first time…

1. Open fmAutoMate
2. Press the big green [fmAutoMate] button

After that you only need to [turn HotKeys back on](#turn-hotkeys-on).


# Get to know fmAutoMate's menus

You can just read the documentation in the [fmAutoMate Function Reference Wiki](https://github.com/mrwatson-de/fmAutoMate/wiki/fmAutoMate-Function-Reference), or

1. Open a Script in the FileMaker Script Workspace 
2. Right click on a step
3. Take a look at the fmAutoMate context menu
   - The top half (`1 of 160 selected` and above) is provided by the MBS Plugin
   - The bottom half (`fmAutoMate` and below) is provided by fmAutoMate

      ![fmAutoMate Basic Menu](fmAutoMate_BasicMenu2_sm.png)
   - Under `fmAutoMate > Help` you can find a short description of each function
     - Click it to jump to its documentation on the [fmAutoMate Function Reference Wiki](https://github.com/mrwatson-   - The various `Clipboard > …` menus provide various functions to manipulate your clipboard, particularly the nifty Xut, Xopy & PaXte actions
   - Under `Code > …` you can find functions to analyse, manipulate and refactor your code, or load & save snippets
   - Under `Find & Replace > …` you'll find functions and HotKeys for some very useful script workspace functionality!
de/fmAutoMate/wiki/fmAutoMate-Function-Reference) page.

# Create a library of snippets

1. Select a bit of code that you regularly use
2. Press `⌃⌘S` to save a snippet
   - Just give it a meaningful name and you're done
3. Repeat with further code
   - Script steps
   - Scripts
   - Layout objects
   - Standard fields
   - Custom Functions
   - Whatever!

When you need one of your snippets

1. Press `⌃⌘L` to load a snippet
2. Choose a file

# Quickly navigate between windows or layouts

fmAutoMate has a bunch of HotKeys to accelerate navigating around your databases

- To **q**uickly navigate to a different layout just press `⌃⇧Q`
- To navigate to another **w**indow just press `⌃⇧W`
- To switch back to the previous window (window #**2**) press `⌃⇧2`
- To bookmark and navigate to a window (main window #**1**) press `⌃⇧1`
  - The first time you press `⌃⇧1` the current window is bookmarked
  - Pressing `⌃⇧1` from another file will navigate back to your main window
  - Pressing `⌃⇧1` again in your main window, or when your main win
- To reopen fm**A**utoMate (for example to turn HotKeys off) just press `⌃⇧A`

Note: These navigation keys use `⌃⇧` (control+shift) whereas most other fmAutoMate functions use `⌃⌘` (control+command)

# Turn HotKeys On

After closing and restarting FileMaker the fmAutoMate menu is retained, but the HotKeys are, sadly, forgotten.

To turn the HotKeys back on

- Right Click on a script step
- Choose fmAutoMate > HotKeys On

or

  - Open fmAutoMate
  - Click the [fmAutoMate] Button on the start page

# Turn HotKeys Off if they cause Interference

fmAutoMate HotKeys are currently *defined globally on your computer*, not just in FileMaker / Script Workspace.

If this interferes with your other apps you can turn HotKeys off in 3 different ways:

1. by pressing the extended key combination: `⌃⌘K` `off` `return`
2. by opening fmAutoMate (`⇧⌃A`) and pressing the `[X HotKeys Off]` button
3. by selecting `fmAutoMate > HotKeys Off` in the fmAutoMate context menu in the script workspace.

# Insert Pseudocode

Note: The Insert Pseudocode function needs the [latest release of the fmCheckMate-XSLT library](https://github.com/mrwatson-de/fmCheckMate-XSLT/releases/latest)

1. Press `⌃⌘P` to insert some pseudo code
   - A dialog input appears, where you can type some pseudocode

       <img width="200" alt="fmAutoMate_enter_some_pseudocode_400-min" src="https://user-images.githubusercontent.com/1243002/198217203-dc93e5a4-59c4-444e-ae9f-f17d5640d8f6.png">

2. Type - or insert - some pseudocode. Try this:
   ```
   $r=1
   $i=1
   $n=10
   Loop
       Exit Loop If [ $i>$n ]
       $r = $r * $i
       $i = $i + 1
   End Loop
   Show Custom Dialog [ $n & " factorial is " & $r ]
   ```

**Please Note**

- The Insert Pseudocode function has some important limitations.
- It works on one line at a time.
- It can thus only handle single-line calculations.
- It can't handle calculations containing a ']'.
- If it can't handle a line it inserts it as a comment
- If it fails to paste steps, remove any multiline calculations/steps and try again

# Roll your own functions

It's not that difficult.

Basically,

- an fmAutoMate function is just the guts of a let statement (without the Let and the result bit)
- you can use MBS functions to do almost anthing you want
- there's a bunch of code blocks you can use that expand to 
- you can store blocks of text or stuff in parameters and then reference them from within the code (saves hours of escaping text!)

The best way to learn is by looking at the existing functions.


