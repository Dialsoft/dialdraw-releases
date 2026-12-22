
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

