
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

