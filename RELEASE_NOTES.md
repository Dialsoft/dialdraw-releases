# DIALDRAW release notes

> DIALDRAW: a full-screen, TheDraw-style ANSI editor that runs right inside The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALDRAW\DIALDRAW.RLN.

## v1.3 (2026-12-21) Every kind of caller

> Handles all the BBS's screen types (.IBM, .ANS, .ASC, .RIP), saves a screen for every kind of caller in one go, and warns before losing special codes.

New
- .IBM screens: listed, opened and saved like .ANS. The BBS has four
  screen types and picks one per caller: .IBM (colors and IBM characters,
  for ANSI callers on a PC type terminal), .ANS (colors, plain
  characters), .ASC (plain text, no ANSI) and .RIP (RIPscrip graphics).
- File > Save for all callers writes the .IBM, .ANS and .ASC versions at
  once. Line drawing, blocks and accents become the closest plain
  characters in the .ANS and .ASC versions; text variables are kept in
  all three. The editor then carries on with the .IBM, the full version.
- File > Preview by caller type shows the picture as a PC terminal, a
  plain ANSI terminal or a caller without ANSI would see it.
- Opening a .ANS when the .IBM is there too says so, because the BBS
  shows the .IBM to PC terminals and your changes would not be seen.
- The menu tree list shows every version a page has, .RIP included. RIP
  screens are graphics, so DIALDRAW lists them but never opens or
  changes them.
- Alt-Z removes the text variable under the cursor, as in WGSDRAW.

Fixed
- Codes in a screen that the editor can't keep used to be dropped without
  a word when it was saved. DIALDRAW now counts them, tells you when the
  screen is opened, and asks before saving over it. These may be the
  menu option marks made with Alt-M in the offline WGSDRAW, which
  DIALDRAW can't edit yet.
- The settings screen counts its boxes when it opens. If any are missing
  it stays closed with a message instead of trapping the sysop.

Upgrade
- No option changed: DIALDRAW.MSG stays at layout version 3.

## v1.2 (2026-12-21) Board screens, undo on the key bar, settings fix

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

## v1.1 (2026-12-21) Worldgroup editor keys

> The BBS's own editor keys now work in DIALDRAW (^G save, ^O quit, ^R help, ^U/^D page...), with the familiar key bar on top.

Changed
- The Ctrl keys of the Worldgroup full-screen editor mean the same in
  DIALDRAW, so callers need learn nothing new: ^X line drawing (LINEDT),
  ^G save, ^O quit, ^T name and save the picture (TOPIC), ^R help,
  ^U page up, ^D page down, ^Z picture options (CONFIG).
- The editor shows that key bar on its top line, yellow keys on gray
  labels like the BBS's own editor. New option KEYBAR (on the sysop
  settings screen too) turns it off for one more drawing line; the keys
  work either way.
- Undo, redo, the character table and text variables moved to Alt-U,
  Alt-R, Alt-T and Alt-V (and the menus), because their old Ctrl keys
  now do what the BBS editor does. Ctrl-W still saves, and Ctrl-A, B, E,
  F, K, L, N, P, V and Y are unchanged.
- Menus and help show the new keys.
- DIALDRAW.MSG layout version 2 (one new option). The installer merges
  your edits into the new DIALDRAW.MSG as usual.

## v1.0 (2026-12-21) First release

> Draw ANSI screens over telnet with F-key character sets, line drawing, blocks, colors, undo, BBS text variables, start and end positions, and editing of the BBS's own MSG text blocks.

New
- A full-screen ANSI editor that works like TheDraw, run from a Menu Tree
  page. Callers and sysops draw over telnet or modem with any ANSI
  terminal; nothing is installed on their side.
- Drawing: F1-F10 draw the ten characters of the current set (15 sets
  of block, shade, line and symbol characters, as in TheDraw), a table of
  every character, insert and overwrite modes, line insert and delete,
  column insert and delete, centering.
- Line drawing mode (Ctrl-D): move with the arrows and DIALDRAW draws
  single or double lines that join themselves into corners, T pieces and
  crossings, the way TheDraw did.
- Blocks: mark with Ctrl-B, then copy, cut, move, fill, recolor, erase,
  flip left-right (with mirrored characters) or upside down, or save the
  block as its own file. Pasted blocks float until you drop them, with an
  optional see-through mode for blanks.
- Color picker with all 16 foreground and 8 background colors and blink,
  pick up the color under the cursor (Ctrl-K), and a live sample.
- Undo and redo (Ctrl-U / Ctrl-R) of up to 20,000 cell changes.
- Worldgroup text variables: Insert > Text variable lists every variable
  the BBS has registered (USERID, DATE, TIME, CHANNEL and the ones other
  modules add), with width and left, center or right alignment. They
  show as colored bars while you draw and are saved in the BBS's own
  text variable format, so the BBS fills them in when the screen is
  shown from a MSG text block. "Fixed
  layout" keeps everything after a variable in place whatever its value.
- Start and end positions: set where a screen begins drawing and where
  the cursor is left at the end (the "final cursor position"), shown as
  markers on the canvas and written as cursor moves.
- Preview (Ctrl-P) shows the screen exactly as callers will see it, with
  live values for the safe variables listed in VARLIVE.
- Files: each caller has a private picture folder; a public gallery
  that everyone can view (publishing needs a key you choose); up to three
  sysop folders for BBS screens. Load and save .ANS, .ASC and .TXT, with
  optional SAUCE records. Pictures up to 999 lines.
- Sysops can open the BBS's .MSG files and edit any type T text block
  in the editor, then save it back: a better replacement for the
  built-in editor. The rest of the file is never touched, and the last
  1 to 9 versions are kept in DIALDRAW\BACKUP.
- Menus on ESC (File, Edit, Block, Color, Draw, Insert, Help) for every
  command, so terminals that can't send Alt or F-keys can still do
  everything; four pages of help.
- Unsaved work is kept as AUTOSAVE.ANS when a caller hangs up, idles out
  or the BBS shuts down.
- Smooth over slow lines: only the screen cells that change are sent,
  never more at once than the channel has room for.
- 30 sysop settings in DIALDRAW.MSG, also changeable live on a Full
  Screen Data entry settings screen (C on the menu, sysop only).
- Crash protection: the module checks that DIALDRAW.MSG matches before
  reading any option and switches itself off (audit trail "DIALDRAW OLD
  DIALDRAW.MSG") instead of risking the BBS; every setting is range
  checked; file names and folders are validated; every buffer is bounded.
- Setup.exe installer (installs only inside the BBS folder, with an
  uninstaller), plain zip, install guide and these notes.

Testing
- Every build runs the full test suite first: about 290,000 checks on the
  editor (line drawing joins, undo to the exact earlier picture, 400
  random ANSI file round trips, MSG text block round trips, every menu
  item and dialog, the renderer against a strict terminal model under
  tight byte budgets, fuzzing with random keys) and the real module code
  driven through a stand-in BBS (startup checks, keys, file safety,
  gallery rules, MSG backups, autosave, eight editors at once, the
  settings screen).
