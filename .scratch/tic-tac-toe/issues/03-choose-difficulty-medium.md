# 03: Choose a Difficulty, with medium

**What to build:** A short menu at program start offers easy and medium. The choice stays fixed until the program exits.

**Blocked by:** 01.

**Status:** ready-for-agent

- [ ] The menu appears at start, and an invalid choice is asked again
- [ ] `q` at the menu exits (if 02 is done, it behaves like any other `q`)
- [ ] Medium takes a winning Square if there is one, else blocks the human's immediate win, else picks at random
- [ ] Easy still behaves as before
- [ ] Session tests cover the menu; move choice tests cover the medium rules
