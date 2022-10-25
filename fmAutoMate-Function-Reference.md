When you right click in the script step area of the Script Workspace the MBS Plugin context menu appears:

![fmAutoMate Basic Menu](fmAutoMate_BasicMenu_sm.png)

- The upper half, down to ```# of ### selected```, is the standard MBS Context Menu
- The lower half is the fmAutoMate extended Context Menu, the functions of which are described below.


# fmAutoMate Menu

The fmAutoMate menu contains core functions of the module.

- the fmAutoMate Help menu gives a short description of each menu item.
  - If missing, enable Settings > Help menu and then rebuild fmAutoMate
- HotKeys Off/On - turns HotKeys off or on

# Clipboard Menu

The Clipboard menu offers functions to help use the clipboard in FileMaker.

The [Xut](#Xut), [Xopy](#Xopy), and [PaXte](#PaXte) functions are equivalent to the Cut, Copy and Paste functions that we all know, but convert the clipboard objects directly to/from *fmxmlsnippet XML*.

This makes it possible to transport code **directly** over a remote connection to a remote distribution.


## Xut

The `Xut` - XML-Cut - function cuts the selected steps out of the script and places them on the clipboard as fmxmlsnippet XML

## Xopy

The `Xopy` - XML-Copy - function copies the selected steps from the script and places them on the clipboard as fmxmlsnippet XML

## PaXte

The `PaXte` - XML-Paste - function converts the clipboard fmxmlsnippet XML to steps and pastes them into the script

