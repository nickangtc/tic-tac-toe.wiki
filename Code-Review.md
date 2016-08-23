# Tic-Tac-Toe Grading Rubric

## HTML
- [X] proper DOCTYPE, html, head, and body tags
- [X] good indentation
- [X] each id is only used once
- [X] classes are applied on elements
- [X] links to CSS file, doesn't use `style` attribute
- [X] links to JS file, doesn't embed JavaScript

## CSS
- [X] good indentation
- [X] sensible id, class names
- [X] no redundancy. Redundant styles are extracted as classes.

## JavaScript
- [X] no syntax errors
- [X] good indentation
- [X] good variable names
- [X] minimal global variables
- [X] handles DOM loading without problems
- [X] functions have good scope (variables aren't declared outside functions)
- [X] functions use parameters
- [ ] functions are used to reduce redundancy
```
//inside **makeMove** function you could refactor this section of code 
//to be inside a function which has arguments

function currentTurn(player, symbol, boxId){
  updateTurnDisplay(player2);
  console.log("tile changed to O bg");
  document.getElementById(boxId).classList.add("o");
  boardArray[boxIndex[boxId] - 1] = "O";
  console.log(boardArray);
  round++;
  winOrLose();
}
```
## Gameplay Requirements
- [X] clicking on a box sets X or O
- [X] alternating clicks switches between X and O
- [X] X and O boxes display as different colors
- [X] a cell is not replayable after it's marked
- [X] a reset button clears the board (does not refresh the page)

## Overall Design
- [X] one function handles click events for all boxes
- [ ] gather user input from `<input>` tags, not `prompt()`
- [ ] display messages in HTML, not using `alert()`
```
Its more intuitive and less hassle for a user to input into input tags
```

## Bonus
- [X] displays current turn
- [X] able to detect wins
- [ ] win detection uses a helpful parameterized function
```
you could use a function again here.
```
- [X] includes a simple AI

## Licensing
All content is licensed under a CC­BY­NC­SA 4.0 license.
All software code is licensed under GNU GPLv3. For commercial use or alternative licensing, please contact legal@ga.co.
