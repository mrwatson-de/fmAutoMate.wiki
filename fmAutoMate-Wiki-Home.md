![fmAutoMate logo](https://raw.githubusercontent.com/mrwatson-de/fmAutoMate/master/fmAutoMate_Logo_256_sm.png)

# fmAutoMate Wiki

fmAutoMate is a free  tool from MrWatson that builds on the MBS Plugin to extend your FileMaker script workspace via a context menu (in an IDE-like way).

Status: 🚧 proof-of-concept 🚧 (=not alpha, not beta but sort of quagmire)

fmAutoMate does provide some very useful functionality already, but is still *very much a work in progress*. So, of course, it has issues, which I list here for simplicity.

# Known Issues

## fmAutoMate end user issues

- HotKeys 'spill' over the edge of the FileMaker scope and are still active when in other apps, causing annoying blockage of other apps' hotkeys (particularly CTRL+CMD+F - which clashes, for example, with TextMate 1.0's replace all hot key)

## fmAutoMate Authoring Issues

- no update logic
  - fmAutoMate is a simple flat(tish) file with no update logic.
  - This means that when you update fmAutoMate you need to transfer any home-made code and data to the new version manually
- When using the [esc] key / auto-complete function it does not recognise the difference between MBS-Function and FileMaker function properly
- The insert cursor point is not remembered correctly, causing code to be inserted at the end
- When inserting MBS-Functions the existing function is not cleared away properly