# 🎲 Snake & Ladder – Microsoft Power Apps

A classic **Snake and Ladder** board game built as a Microsoft Power Apps Canvas app. Play against the computer, roll the dice, climb ladders, avoid snakes, and race to land exactly on square **100** to win.

## 🎮 Game Overview

The app recreates the traditional 100-square Snake and Ladder experience with a welcome screen and a dedicated game screen. The game is designed for one human player (**Player A**) competing against the computer.

## ✨ Features

- **Player vs. Computer:** Take turns with an automated computer opponent.
- **Dice rolling:** Each turn generates a random dice value from 1 to 6.
- **100-square board:** The board is initialized with 100 numbered positions.
- **Snakes:** 7 snake connections move a player down the board.
- **Ladders:** 8 ladder connections move a player up the board.
- **Exact finish rule:** A player must reach square 100 exactly. A roll that would move beyond 100 is not applied.
- **Turn tracking:** Displays the number of turns taken by Player A and the computer.
- **Roll history:** Keeps a visible record of each side's dice rolls during the game.
- **Animated feedback:** Displays snake-bite and ladder-climbing animations when either event occurs.
- **Game controls:** Reset the current game or choose to play again after a winner is declared.
- **Welcome screen:** Includes a start interaction to enter the game.

## 🧩 Snakes and Ladders

The game positions are configured in Power Fx collections when the app starts.

### Snakes

| Head | Tail | Movement |
|---:|---:|---:|
| 99 | 7 | -92 |
| 95 | 56 | -39 |
| 89 | 53 | -36 |
| 76 | 43 | -33 |
| 65 | 45 | -20 |
| 54 | 34 | -20 |
| 27 | 5 | -22 |

### Ladders

| Bottom | Top | Movement |
|---:|---:|---:|
| 4 | 25 | +21 |
| 13 | 46 | +33 |
| 21 | 42 | +21 |
| 35 | 66 | +31 |
| 48 | 67 | +19 |
| 52 | 72 | +20 |
| 74 | 92 | +18 |
| 80 | 98 | +18 |

## 🛠️ Technology Used

- **Microsoft Power Apps** – Canvas app development
- **Power Fx** – Game logic, collections, turn handling, dice generation, and navigation
- **Built-in Canvas app controls** – Buttons, galleries, tables, labels, images, and timers

## 📂 Project Structure

The main deliverable is the Power Apps `.msapp` file:

```text
SnakeAndLadder/
│
├── README.md
│
├── App/
│   └── SnakeAndLadder.msapp
│
└── Screenshots/
    ├── GameScreen.png
    ├── WelcomeScreen.png
```

The `.msapp` file contains the app screens, controls, formulas, and media assets.

## 🚀 Import and Run

1. Download the `.msapp` file from this repository.
2. Open [Power Apps](https://make.powerapps.com/).
3. Navigate to **Apps** and choose the option to import or open a canvas app package/file (the exact menu wording may vary in the current interface).
4. Select the downloaded `.msapp` file.
5. Open the app in Power Apps Studio and run it using **Play**.
6. Start from the welcome screen and follow the on-screen game controls.

> The app is built with local in-app collections for the board, snake positions, ladder positions, and dice-roll history. No external business data source is required for the game logic shown in this app.

## 🖼️ Screenshots

Screenshots of the welcome screen and gameplay can be added here:

![Welcome Screen](Screenshots/WelcomeScreen.png)

![Gameplay Screen](Screenshots/GameScreen.png)


## 👨‍💻 Author

**Baldeep Singh Nagi**  
[LinkedIn](https://www.linkedin.com/in/baldeepsingh1993/)

---

*Have fun playing, and may the ladders be in your favour!* 🪜🐍
