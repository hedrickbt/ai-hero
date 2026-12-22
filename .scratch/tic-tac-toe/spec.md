# Spec: terminal tic-tac-toe

Status: ready-for-agent

## Problem Statement

I want to play tic-tac-toe in my terminal against the computer, at a strength I choose, and keep playing while the score is tracked. It is also a small project for trying out a spec-to-implementation workflow.

## Solution

A terminal program in which one **Human player** plays a **Match** against the **Computer player**. A short menu picks the **Difficulty** (easy, medium or hard). The human types a **Square** number to move. After each **Game** the running score is shown and a rematch is offered.

## User Stories

1. As a Human player, I want a short menu when the program starts, so that I can choose easy, medium or hard.
2. As a Human player, I want an invalid menu choice to be rejected and asked again, so that a typo does not start the wrong Match.
3. As a Human player, I want the Difficulty to stay fixed for the whole Match, so that the score reflects one strength.
4. As a Human player, I want the board shown as a 3x3 grid, so that I can read the position at a glance.
5. As a Human player, I want empty Squares to show their numbers, 1-9 from the top left, so that I know what to type.
6. As a Human player, I want to move by typing a number and pressing Enter, so that playing is quick.
7. As a Human player, I want to be told when my input is not a Square number, so that I can correct it.
8. As a Human player, I want to be told when a Square is already taken, so that I can pick another without losing my turn.
9. As a Human player, I want the starter of the first Game picked at random, so that neither side is favoured.
10. As a Human player, I want the starter to alternate in later Games, so that we each open equally often.
11. As a Human player, I want the starting Player to use X, so that the game follows the usual convention.
12. As a Human player, I want to know which Mark is mine in each Game, so that I do not misread the board.
13. As a Human player, I want to see which Square the Computer player took, so that I can follow the Game.
14. As a Human player, I want each board printed below earlier output, so that I can scroll back through the Game.
15. As a Human player, I want the final board and the result (win, loss or draw) shown, so that I can see how the Game ended.
16. As a Human player, I want an easy Computer player that moves at random, so that I can win comfortably.
17. As a Human player, I want a medium Computer player that takes a win when it has one, so that my mistakes are punished.
18. As a Human player, I want a medium Computer player that otherwise blocks my win, so that I have to plan a fork.
19. As a Human player, I want a medium Computer player that otherwise moves at random, so that it stays beatable.
20. As a Human player, I want a hard Computer player that never loses, so that I face a real challenge.
21. As a Human player, I want a hard Computer player that takes an immediate win over a slower one, so that it does not appear to toy with me.
22. As a Human player, I want a hard Computer player that varies between equally good moves, so that Games do not repeat.
23. As a Human player, I want the running score of my wins, the computer's wins and draws after each Game, so that I can see how the Match stands.
24. As a Human player, I want to be offered a rematch after each Game, so that I can keep playing without restarting.
25. As a Human player, I want declining a rematch to print the final score and exit, so that the Match ends cleanly.
26. As a Human player, I want to type `q` at any prompt, including mid-Game, to print the final score and exit, so that I can leave at any time.
27. As a Human player, I want an unfinished Game left out of the score, so that quitting does not distort it.
28. As a Human player, I want to run the program with only Python installed, so that there is nothing else to set up.

## Implementation Decisions

- Python 3.14, standard library only.
- One module boundary for running a whole session, and one for choosing the computer's move.
- **Session**: a single function runs from the difficulty menu until exit. Its input source, output sink and random source are passed in. The program's entry point supplies the real ones.
- **Move choice**: given a board, a **Mark** and a **Difficulty**, return every **Square** the **Computer player** might pick. The session picks one of them using the random source. This is pure: no input, output or randomness inside it.
  - Easy: all empty Squares.
  - Medium: the winning Squares if any, else the Squares that block an immediate win, else all empty Squares.
  - Hard: the Squares with the best game-theoretic value, scored so that faster wins and slower losses rank higher. The prototype confirmed this never loses with either side starting, whichever tied Square is picked.
- The score is held in memory, per **Player** rather than per **Mark**, and is never saved.
- The screen is not cleared between turns.
- Declining a rematch behaves the same as `q`.

## Testing Decisions

- Good tests check external behavior only: what a player sees for given input, and which Squares may be chosen for a given board. They do not depend on internal helpers or on how hard searches for moves.
- `unittest`.
- **Session tests** (main seam): scripted input, captured output and a controlled random source. Cover the menu, moves and invalid input, the starter and Marks, results, score, rematch and `q`.
- **Move choice tests** (second seam): easy and medium rules on chosen boards; hard taking an immediate win; and an exhaustive walk of every human move against every Square hard might pick, with either side starting, asserting the computer never loses.
- Prior art: none, as the repo has no code yet.

## Out of Scope

- Two-human play.
- Online play.
- Arrow-key or cursor controls.
- Saving the score.
- Changing Difficulty without restarting, or choosing it by command-line option.

## Further Notes

- The exact wording of prompts and messages is left to the implementer.
- A throwaway HTML prototype settled that hard picks at random among equally good moves. It is not a base for the production code.
