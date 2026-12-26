# DIALDRAW release notes

> DIALDRAW: a full-screen, TheDraw-style ANSI editor that runs right inside The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALDRAW\DIALDRAW.RLN.

## v1.8.2 (2026-12-26) Settings screen opens

> The settings screen no longer locks up the sysop who opens it

Fixed
- **C** (settings) locked up the channel: the screen never came and no key
  was taken any more. The BBS locks the keyboard until such a screen has
  been sent, and DIALDRAW forgot to send it. Every version up to 1.8.1
  has this fault.
  The fix in v1.2 cured another fault of the same screen, not this one.

Nothing else has changed. Your settings and data stay as they are.

## v1.8.1 (2026-12-25) Sounds

> Short sounds instead of the beep, in terminals that can play them

- In DialComm and SyncTERM, the editor plays a short sound when it is ready,
  when a picture is saved, and when something is refused. Terminals are asked
  first; all others get the beep, as before.
- The setting "Beep on mistakes" switches these sounds as well.

## v1.7.1 (2026-12-24) New installer

> A new installer and uninstaller, with the Dialsoft logo animation

- Every build now has a revision number of its own, such as 1.7.1. The last
  number goes up with each build, and the file name, the setup and uninstall
  windows, Windows Settings, the program and these notes all show it.
- **New installer.** It checks your folder as you type, finds the version you have, and says what to do next when it is done. Your settings and data are kept, as before.
- **It notices a running BBS**, waits until you have shut it down, and never replaces files under it. That also holds for a silent installation (`/S`).
- **New uninstaller.** It lists what goes and what stays. Your data is only deleted when you tick the box and confirm it.
- **Listed in Windows Settings > Apps**, so you can remove it there too. For this, Setup now writes one registry entry.
- `DIALINST.LOG` in the DIALDRAW folder records what Setup did.
- The module itself has not changed.

## v1.6 (2026-12-22) Cleaner exit and safer hang-ups

> The menu no longer prints ragged after leaving the editor, and hang-ups are safer

Fixed
- After leaving the editor, the menu could arrive while the editor's last output
  was still being sent, and then its lines could print over each other. It now
  waits for that output to finish (at most 5 seconds).
- A key pressed at the very moment a caller hung up could reach memory that had
  just been released. Each channel now keeps its memory.

Changed
- Every build now checks the source against the rules of the v10 Server
  Developer's Guide and the GSBL Programmer's Guide that led to these fixes,
  and the stand-in BBS used for testing enforces them too.

## v1.5 (2026-12-21) Works with DIALTREE

> DIALTREE, the live menu tree editor, can now open a page's screen right in DIALDRAW and get you back afterward.

New
- Other modules can open a board screen in the editor for the caller and
  get the caller back when they leave. DIALTREE uses it for F9 (draw this
  page's screen). The caller still needs DIALDRAW's own keys (EDITKEY and
  SYSKEY). Programmers: see src/DIALDAPI.H.

Fixed
- The warning that a .IBM file hides the .ANS you opened now also works on
  boards with more than 500 screen files.

Upgrade
- No option changed: DIALDRAW.MSG stays at layout version 4.

## v1.4 (2026-12-21) Undo everything, and every earlier version kept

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
