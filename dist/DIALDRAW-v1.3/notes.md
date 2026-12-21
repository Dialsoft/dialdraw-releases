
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

