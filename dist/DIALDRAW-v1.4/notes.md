
> A full undo history you can move through, every save kept as a version you can look at, compare and put back, big letters, area fill and color blends.

New
- Earlier versions (Alt-G, or File menu). Every save is also kept, with
  its date, size and who saved it. Move through the list and the picture
  shows each one. SPACE flips between it and your picture, D marks what
  changed, N gives it a name, ENTER puts it back. Works for pictures,
  menu tree screens, BBS screens and .MSG text blocks.
- Nothing is lost by saving over it: if a screen was there before
  DIALDRAW, or another program changed it since the last save, that copy
  is kept as a version first.
- History (Alt-Q, or Edit menu). Every step in a list, in plain words.
  Move through it and the picture goes back and forth in time; ENTER
  stays there, ESC returns to where you were.
- Watch it being drawn (Edit menu, or W in the history): plays back
  everything since the picture was opened.
- Big letters (Draw menu): type a word, then pick from seven styles and
  nine color blends, each shown on the picture as you move through them.
- Fill an area (Draw menu): fills up to the edges around the cursor, or
  only changes the color.
- Block menu: box around it (single or double), blend its colors in six
  blends of two directions, and a drop shadow.
- Settings: versions kept of each screen (25; 0 turns them off), days
  kept, and most disk space per screen.

Changed
- Undo now covers everything: start and end positions and the picture
  options too, not only the drawing.
- A word typed in one go is one undo step instead of one per letter.
- The last three steps can always be undone, however big. Before, one
  very big change could empty the undo history.
- Undoing back to what was last saved clears the * after the file name.
- Undo and redo say what they did.
- An idle editor sends nothing any more. Some blanks were sent again four
  times a second while a list was open.
- The undo history holds 20000 changed cells unless you changed it
  (before 4000), and can be set up to 99999.

Upgrade
- DIALDRAW.MSG layout version 4. Install the new DIALDRAW.MSG with the
  new DLL (Setup.exe does this and keeps your edits).
- Versions are stored in VERSIONS folders under the DIALDRAW data folder
  and each sysop folder. Deleting a picture leaves its versions there.

