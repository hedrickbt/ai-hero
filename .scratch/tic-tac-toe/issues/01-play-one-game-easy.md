# 01: Play one Game against the easy computer

**What to build:** Running the program plays one complete Game between the Human player (X, moving first) and an easy Computer player, then exits. This sets up both test seams from `../spec.md`: the session function and the move choice function.

**Blocked by:** None (can start immediately).

**Status:** ready-for-agent

- [ ] The board prints as a 3x3 grid; empty Squares show 1-9 from the top left
- [ ] A typed number plus Enter places the human's Mark
- [ ] Input that is not a Square number, or a taken Square, gets a short message and a new prompt
- [ ] The easy Computer player picks a random empty Square, and its choice is announced
- [ ] Each board prints below earlier output, without clearing the screen
- [ ] The final board and win, loss or draw are shown
- [ ] `unittest` tests cover both seams, with scripted input, captured output and a controlled random source
