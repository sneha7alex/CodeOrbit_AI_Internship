# Tic-Tac-Toe with Simple AI
**CodeOrbit Tech · AI Internship · Task 2**

## Aim
Build a Tic-Tac-Toe game where the user (X) plays against a computer (O) that uses the Minimax algorithm.

## How it works
1. The board is a list of 9 cells, shown after every move.
2. After each move, the 8 winning lines are checked for a win, loss or draw.
3. The computer uses **Minimax**. It tries every possible future move and scores each outcome:
   +1 if the computer wins, 0 for a draw and -1 if the user wins.
4. The computer picks the move with the best score, so it never makes a losing move.
5. Invalid or already-taken moves are rejected.

## Dataset
No dataset is needed. The game tree is searched directly.

## Tools
Python, Google Colab

## How to run
Open `CodeOrbit_TicTacToe_AI.ipynb` in Google Colab and click **Runtime → Run all**.
Then enter a cell number from 1 to 9 when asked.

## Output
![output](tictactoe_output1.png)
![output](tictactoe_output2.png)
![output](tictactoe_output3.png)
![output](tictactoe_output4.png)


## Learnings
Learned how the Minimax algorithm searches possible moves to make decisions, and how to detect win, loss and draw conditions.
