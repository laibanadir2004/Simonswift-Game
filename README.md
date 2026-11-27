# Simon Swift – Memory Game for the SwiftBot Robot

A Java version of the classic *Simon Says* memory game, written for the **SwiftBot** robot used at Brunel University of London.

The robot flashes a sequence of coloured lights on its underlights, and the player repeats the sequence by pressing the matching buttons. Each round adds one more colour, so the sequence gets longer and harder to remember.

## Features

- **Random colour sequences:** red, green, blue and white, generated at random each game.
- **Growing difficulty:** every correct round adds the next colour to the sequence.
- **Button input:** A = red, B = green, X = blue, Y = white. Button presses are handled with event callbacks and thread synchronisation (`wait` / `notify`).
- **Scoring:** the score is shown after every correct round.
- **Continue, restart or quit:** every 5 points, and after a wrong answer, the player chooses whether to carry on, start again or end the game.

## How it works

| Part | What it does |
|---|---|
| `light()` | Shows a colour on the robot's underlights |
| `input.track()` | Enables the buttons and waits for the player's press, then checks it |
| `play()` | Builds the colour sequence and the rounds |
| `eog()` | End-of-game menu: continue, restart or end |
| `main()` | The main game loop: display the sequence, read input, update the score |

## Running it

This program needs the **SwiftBot API** (`swiftbot` package) and a SwiftBot robot.

1. Add the SwiftBot API `.jar` to your project's build path, for example in Eclipse.
2. Compile and run `src/SimonSwift.java` on the robot.

## Tech

Java · Eclipse · SwiftBot API · event-driven input · multithreading

## Author

Laiba Nadir, BSc Computer Science (Artificial Intelligence), Brunel University of London
