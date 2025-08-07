# Minesweeper 💣

A modern, responsive re-creation of the classic Minesweeper game built with pure HTML, CSS, and JavaScript. This project features robust game logic, a clean user interface, and is optimized for both desktop and mobile devices.

## Features

* **Classic Gameplay:** A faithful implementation of the original Minesweeper rules.
* **Responsive Design:** Optimized for play on all screen sizes, from mobile phones to large desktop monitors.
* **Advanced Logic:** Includes recursive uncovering of empty cells and "chorded" clicking.
* **Dynamic UI:** The mine counter and timer are dynamically updated throughout the game.
* **Modern Aesthetic:** A clean, minimal design with a classic feel, featuring the "Orbitron" font for the counters.

## Game Logic Explained

The game's core functionality is built using a JavaScript object-oriented approach to manage the state of each cell and the overall game board.

### Board Initialization (`initGame`)

The game starts by creating a 2D array representing the board. Each element in this array is a `cell` object containing properties like its row, column, and booleans to track its state (`isMine`, `isUncovered`, `isFlagged`, etc.). Simultaneously, the corresponding HTML elements are created and appended to the game grid.

### Mine Placement (`placeMines`)

Mines are placed randomly on the board *after* the first click. This is a crucial feature that ensures the player's first move is always a safe one. The function iterates and places mines randomly until the `totalMines` count is reached, carefully skipping the initially clicked cell and any of its neighbors to guarantee a playable start.

### Adjacent Mine Calculation (`calculateAdjacentMines`)

Once the mines are placed, this function iterates through every non-mine cell on the board. For each cell, it checks its eight neighboring cells. If a neighbor is a mine, a counter is incremented. This final count is then stored in the cell's `adjacentMines` property and displayed on the game grid once the cell is uncovered.

### Uncovering Cells (`uncoverCell`)

When a player left-clicks a cell, the `uncoverCell` function is called.
* If the cell is a mine, the game ends immediately.
* If the cell has adjacent mines, its number is revealed.
* If the cell has zero adjacent mines, a recursive process begins. The function automatically uncovers all of its neighbors, and if any of those neighbors also have zero adjacent mines, their neighbors are uncovered as well, and so on, until a border of numbered cells is reached.

### Flags and Question Marks (`toggleFlag`)

A right-click on a covered cell cycles its state: covered -> flagged `🚩` -> questioned `?` -> covered. This functionality is essential for marking potential mine locations. The `minesLeft` counter, which tracks the number of remaining flags, is updated with each change.

### Chorded Clicking (`chordedClick`)

This is a powerful mechanic for experienced players. If you left-click an **uncovered, numbered cell** and the number of surrounding flags matches the cell's number, all of its covered, non-flagged neighbors are automatically uncovered. This allows for faster gameplay and is a key feature of the classic Minesweeper experience.

## How to Play

1.  **Start the game:** Click the smiley face `😊` button to start a new game.
2.  **Uncover a cell:** **Left-click** on a cell to reveal what's underneath.
    * If you uncover a number, it indicates how many mines are adjacent to that cell.
    * If you uncover an empty square, all neighboring empty cells will be automatically cleared for you.
    * If you uncover a mine, you lose! 😵
3.  **Place a flag:** **Right-click** (or long-press on mobile) on a cell to place a flag `🚩` to mark a potential mine location.
4.  **Use a Chorded Click:** Once an uncovered number has the correct number of flags surrounding it, **left-click** that number to automatically uncover all adjacent, un-flagged cells.
5.  **Win the game:** You win by uncovering all non-mine cells. The smiley face will change to a cool face `😎` to celebrate your victory!

## Technology Used

* **HTML:** For the game structure and layout.
* **CSS:** For styling the retro aesthetic and ensuring responsive design.
* **JavaScript:** The core game logic, including state management, event handling, and game rules.
* **Google Fonts:** Specifically the **Orbitron** font, for the digital counters.

## Future Enhancements

* Different difficulty levels (Easy, Medium, Hard).
* A high-score tracker using local storage or a simple backend.
* Sound effects for key game events (uncovering a mine, placing a flag, winning).
* Customizable board sizes and mine counts.
