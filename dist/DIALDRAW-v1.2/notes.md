
> Opens the board's own screens straight from the menu tree, puts undo, redo and text variables on the key bar, and fixes the settings screen lockup.

Fixed
- C (settings screen) locked up the session: two settings had one-character
  fields, which the BBS's full-screen data entry does not treat as fields,
  so the screen had fewer fields than settings. Both fields are now two
  characters wide, and the template moved to the FSD level the SDK
  reserves for it. A new test checks the template against every rule in
  the SDK's FSD.H on every build.
- The title screen help listed Ctrl keys from v1.0 that v1.1 had changed.

New
- Open the board's own screens (sysops, SYSKEY): "Menu tree screens" reads
  the menu tree (WGSMENU2.DAT, read only, never changed) and lists every
  terminal page with its screen file: TOP.ANS, GAMES.ANS, file pages like
  GALGIC.TXT. Pages whose screen is missing are marked (new); open one,
  draw it, and ^G creates it. "BBS screen files" lists every .ANS, .ASC
  and .TXT in the BBS folder and two folder levels below it.
- Saving over a board screen first keeps a copy of the old one in
  DIALDRAW\BACKUP (TOP_ANS.B1 newest, MSGBAK copies kept). If the copy
  can't be made, nothing is changed.
- Title menu: N new picture, O open (goes straight to the Open list).
- A second key bar line: ^K UNDO, ^N REDO, ^E TXTVAR, ^A COLOR, ^B BLOCK,
  ^F CHRSET, ^P VIEW, ESC MENUS. Undo and redo are one key away.
- Text variables: ^E puts one at the cursor; ^E on a variable that is
  already there changes how it lines up, its width or which variable it
  is, or removes it (one undo step). The status bar names the variable
  under the cursor. Opening a screen says how many variables it has; they
  are kept exactly as they were when it is saved.
- Reserved names are refused with a clear message: DOS device names (CON,
  PRN, AUX, NUL, COM1-9, LPT1-9, CLOCK$, with any extension) and names the
  BBS or DIALDRAW use (DIALDRAW, AUTOSAVE, WGSERVER, MAJORBBS, WGSMENU...).

Changed
- Ctrl-E is now text variable (insert line stays on Alt-I), Ctrl-K undo
  (pick up color stays on Alt-K), Ctrl-N redo (previous character set
  stays on Alt-[).
- File lists hold up to 500 files and show longer names.
- DIALDRAW.MSG layout version 3 (texts moved). The installer merges your
  edits into the new DIALDRAW.MSG as usual.

