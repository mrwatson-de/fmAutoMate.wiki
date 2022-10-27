![fmAutoMate logo](https://raw.githubusercontent.com/mrwatson-de/fmAutoMate/master/fmAutoMate_Logo_256_sm.png)

# fmAutoMate
[Towards a FileMaker IDE]

fmAutoMate provides 3 extremely powerful extensions to your FileMaker Development Environment:

1. **fmAutoMate Context Menu** - a Script Workspace extension full of amazingly powerful features
2. **fmAutoMate HotKeys** - put the power of the fmAutoMate functions at the tips of your fingers
3. **fmAutoMate Services** - bring fmAutoMate power (in the form of macOS Services) to the calculation editor and text editing

# Installing fmAutoMate

1. First, you'll need to install fmAutoMate's dependencies, if you don't already have them:

   - Download and Install [FileMaker Pro](https://www.claris.com/filemaker/)
     (Note: [Claris Pro]() is not quite under test yet)
   - Download and Install [MBS Plugin](https://www.monkeybreadsoftware.com/filemaker/) for FileMaker
     (You can get an [MBS Trial Licence](https://www.monkeybreadsoftware.com/trial/trial-filemaker.shtml) or test the Plugin for a limited time as per [licence agreement](https://www.monkeybreadsoftware.com/filemaker/License.shtml))
   - Download and Install [BaseElements Plugin](https://docs.baseelementsplugin.com/article/522-downloads)
     (not strictly needed for core fmAutoMate functionality, but used in MrWatson's various tools)

2. Optional: To leverage the full power of fmAutoMate download and Install MrWatson's related tools:
   - [Download and install](https://github.com/mrwatson-de/fmWorkMate#getting-started-with-fmworkmate) the [latest release](https://github.com/mrwatson-de/fmWorkMate/releases) of 
    [fmWorkMate](https://fmworkmate.com/) - a toolbox of power tools for FileMaker developers
   - [Download and install](https://github.com/mrwatson-de/fmCheckMate-XSLT#getting-started) the [latest release](https://github.com/mrwatson-de/fmCheckMate-XSLT/releases) of the
    [fmCheckMate XSLT Library](https://www.fmworkmate.com/fmcheckmate-xslt) - a library of functions for analysing, changing and transforming your code
   - [Download and install](https://github.com/fmIDE/fmIDE/wiki#installing-fmide) the [latest release](https://github.com/fmIDE/fmIDE/releases) of [fmIDE](https://github.com/fmIDE/fmIDE) - A FileMaker Integrated Development Environment for all your FileMaker files!

3. Then Download and Install fmAutoMate itself:
   - Download the [latest release](https://github.com/mrwatson-de/fmAutoMate/releases) of [fmAutoMate](https://github.com/mrwatson-de/fmAutomate)
   - Move the fmAutoMate folder to your Applications folder
     - (So, if you also have fmWorkMate, it's alongside your [fmWorkMate](https://www.fmWorkMate.com) folder)
   - Open fmAutoMate in FileMaker
   - To install **fmAutoMate Services**
      - Press the [Install fmAutoMate Services] button
         - This copies the fmAutoMate Services files into your user's Library > Services folder
   - To install **fmAutoMate Context Menu** and **HotKeys**
      - Press the [fmAutoMate] button
         - This installs the context menus and HotKeys and closes the file so you are ready to start

# Getting Started

Once you have [downloaded and installed fmAutoMate](#installing-fmAutoMate) you might want to try out these ideas - just a few of the many possibilities!

## Insert Pseudocode - fast!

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
## Create a library of snippets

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

## Quickly navigate between windows or layouts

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

## Get to know the palette of tools

1. Open a Script in the FileMaker Script Workspace 
2. Right click on a step
3. Take a look around
   - Everything above the `fmAutoMate` submenu is provided by the MBS Plugin
   - The `fmAutoMate` submenu and below is provided by fmAutoMate
   - The various `Clipboard > …` menus provide alongside nifty Copy & Paste actions various functions to manipulate your clipboard
   - Under `Code > …` you can find functions to analyse, manipulate and refactor your code
   - Under `Find & Replace > …` you'll find functions and HotKeys for some very useful script workspace functionality!
   - Under `fmAutoMate > Help` you can find a short description of each function



# HotKeys

Here is an overview of [fmAutoMate's HotKeys](fmAutoMate-HotKeys)

# Known Issues

See the [Issues](../issues) tab.

(Note: For clarity in the issues, we're using the same issue labels as Adam Marsden, as explained in his [very good  blog article about GIT-Labels](https://blog.adam-marsden.co.uk/better-github-labels-f1360b43e0a7))