# Decisions

Confirmed by the user. Terms are defined in `GLOSSARY.md`.

## Scope
- Terminal tic-tac-toe, Python 3.14, standard library only. One human against the computer.
- A small project, mainly for trying out the skills' workflow.
- Out: two-human play, online play, arrow-key controls, saving the score.

## Play
- A short menu at program start picks easy, medium or hard. Changing it means restarting.
- Squares are numbered 1-9 from the top left; empty Squares show their numbers.
- Move by typing a number and pressing Enter. Invalid or occupied: short message, prompt again.
- Starter of the first Game is random, then alternates. The starter is X.
- Each turn's board prints below earlier output; the screen is not cleared.

## Computer player
- Easy: random empty Square.
- Medium: win if possible, else block, else random.
- Hard: never loses; takes an immediate win over a slower one; picks at random among equally good moves.

## Ending
- After each Game, offer a rematch and show the running score of wins and draws.
- `q` at any prompt prints the final score and exits; an unfinished Game does not count.
- Declining a rematch does the same as `q`.

## Testing
- `unittest`.

## Prototype
- `prototype-hard-variety.html` (throwaway) settled the variety question: random.
