I will fill it gradually, possibly also I will use some marks to identify which stuff were finished/ partially finished:

1. Finalizing selection, transform, new copy & paste (way to current release)
  * Make Fill, Clear, Invert, Make Grayscale, Blur, Noise to be restricted by Selection.
  * Disable all the stuff needed to be disabled in transformed mode.
  * Make copy and paste inside CPM to act without moving a piece, also make internal mechanism for applet.
  * Add ability to hide current transform handles.
2. Found old bugs.
  * Disable undo, redo while drawing operation is in progress.
  * ~~Rectangle selection is not pixel exact.~~
  * Currently flood fill applies two times on pictures (it's very bad for undo at least)
3. Refactoring and optimization
  * Refactoring modes - for now having activeMode, currentMode, curDrawMode is not very much clear.
  * Make project movable at least to enable compilation on Eclipse, IDEA and NetBeans ( figure out stuff about resources)
  * Optimize fusion algorithms to not lag with large transforms (possibly very hard)
  * Refactor controller to use some kind of string switch.
  * Refactoring to make code shorter, could be done in many GUI elements.
4. Possible new features and further modification.
  * Make ability to do fuzzy flood fill (it's like some soft brush was applied to every pixel)
  * Make flood fill interactive (area to be filled is changing while user is moving a cursor)
  * Make magic wand (same as flood fill but for selection)
  * Make selection brush (as in SAI)
  * Grid - ability to choose exact number of pieces vertically / horizontally
  * Possibly remove all the gray scales modes except by Luma/ by color.
  * Hotkey system. (no idea of realization for now, possibly all actions used by controller should have ability to be hotkeyed (long work))
  * Layer folders and layer lock.
  * Image map window for navigation. 
  * Write current zoom, rotation somewhere in status bar.
  * Window showing undo history (add undo name argument to finalizeUndo method).
  * Add pressure stabilization of some sort.

5. UI
  * Possibly make ability to choose look and feel without breaking anything.
  * Make icons as many do already, as first iteration something simple would do.
  * New cursor - at least rotation cursor for transform is already needed.
6. Running as applet.
  * Test how running as applet works on current version using Apache, and that is needed (?)
  * Possibly make some mechanism to make user settings to be saved on server (that would be nice), also unfinished pictures could be saved to server too.