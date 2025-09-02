# 🎮 X-O Master 🎮

A classic Tic-Tac-Toe game where you can challenge an intelligent AI opponent! 🤖

## ✨ Features

-   **Classic Gameplay:** Enjoy the timeless game of Tic-Tac-Toe.
-   **Challenging AI:** Play against a computer opponent powered by the **Minimax algorithm**.
-   **Simple UI:** A clean and intuitive graphical interface built with Pygame.
-   **Game Status:** The board changes color to indicate the game's outcome:
    -   🟩 **Green** for a player win.
    -   🟥 **Red** for an AI win.
    -   ⬜ **Gray** for a draw.

## 🚀 How to Play

1.  **Download the Game:**
    *   Go to the [Releases](https://github.com/your-username/your-repository/releases) page.
    *   Download the `main.exe` file. 📂

2.  **Run the Game:**
    *   Find the downloaded `main.exe` file.
    *   Double-click it to start the game. ▶️

3.  **Playing the Game:**
    *   You are Player 1 (⭕) and the AI is Player 2 (❌).
    *   Click on any empty square to make your move.
    *   The first to get three in a row wins!

## ⌨️ Controls

-   **Restart:** Press the `R` key to start a new game at any time.

## 🧠 How the AI Works: The Minimax Algorithm

The AI opponent isn't just making random moves. It uses a clever strategy called the **Minimax algorithm** to find the best possible move. Here’s a simple breakdown of how it works:

### The Goal

The main goal of Minimax is to **minimize** the possible loss for a worst-case scenario. In other words, the AI plays to either win or, if winning is not possible, to force a draw.

### How it Thinks

The algorithm "thinks" by looking ahead at all possible moves it could make, and all the possible responses you could have to those moves, and so on, until the game ends.

1.  **Scoreboard:** Each possible end-game scenario is given a score:
    *   **AI Win:** `+10` (a very good outcome for the AI)
    *   **Player Win:** `-10` (a very bad outcome for the AI)
    *   **Draw:** `0` (a neutral outcome)

2.  **Two Roles:** The algorithm simulates two players:
    *   **The Maximizer (Our AI):** It always chooses the move that leads to the highest possible score.
    *   **The Minimizer (The Human Player):** It assumes the human player will always choose the move that leads to the lowest possible score.

3.  **Making a Decision:**
    The AI looks at the board and, for every empty square, it pretends to make a move. Then, it calculates the score of that move by assuming you will play optimally to defeat it. It then chooses the move that has the highest score, ensuring it has the best chance of winning or drawing.

This process of looking ahead and scoring outcomes allows the AI to play a very strong game, making it a tough opponent to beat!
