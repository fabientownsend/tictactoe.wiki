# Unbeatable Tic-Tac-Toe
![desk](https://lh5.googleusercontent.com/-YYq2kZnOaiY/Vm25CMNDptI/AAAAAAAAF0g/GfsLUS15KMc/w1092-h728-no/IMG_9918.JPG)

## What is Tic-Tac-Toe?
> **Tic-Tac-Toe** (also known as **Noughts and Crosses** or **Xs and Os**)
> is a paper-and-pencil game for two players, X and O, who take turns marking
> the spaces in a 3x3 grid. The player who succeeds in placing three of their
> marks in a horizontal, vertical or diagonal row wins the game.

[Source: wikipedia](https://en.wikipedia.org/wiki/Tic-tac-toe)

## Goal
The goal is to write a Tic-Tac-Toe program.

The program has three modes:
- human v. computer
- human v. human
- computer v. computer

The user can choose which player goes first. The computer player will never lose and will win whenever possible.

I also learnt: 
- Another way to learn a language
- The Python programming language
- Continuous integration
- Game theory

Note that for the continuous integration I used [Travis](https://travis-ci.org) and [CodeCov](https://codecov.io), which both have the advantages of being free, easy and quick to configure.

## Architecture
![uml tic tac toe](https://lh3.googleusercontent.com/-dyZO_8Om4as/Vm24NZ0f2NI/AAAAAAAAFz4/dVccF2yEh_Y/w1092-h728-no/IMG_9908.JPG)

The architecture is pretty simple. The game engine manages the following different objects:
- the board
- the players (human and computer)
- game rules
- game user interface

The main file calls the three requests of the exercise: selecting the type of game, selecting which player should start and then launching the party. With this code, it is easy to imagine that we could add new features such as encouraging the user to launch a new party by asking them if they want to try again.
 
## Algorithm
In game theory, games like Tic-Tac-Toe are called zero-sum game; one player wins, the other loses. One way to solve zero-sum game is with Minimax algorithm, which I used for the computer player. There are three variations of this algorithm:
- **Minimax**
- Negamax
- Negascrout

As part of its algorithm, Minimax creates a tree which is composed of two things: the depth of the tree and its nodes. Because the Minimax algorithm needs to explore each node, we can conclude that the more nodes you have, the more depth your tree will have and as such, the time complexity will grow really fast.

**Time complexity**: assuming ```b``` is the number of branch for each node (2 in our case), a ```d``` the depth of the tree; the time complexity will be **O(b^d)**

Negamax is a simplication and Negascout an optimisation declination of Minimax.

As an algorithm, Minimax has an amazing story. The chess computer [Deep blue](https://en.wikipedia.org/wiki/Deep_Blue_(chess_computer)) was able to look ahead 12 plies; it was the first algorithm to beat the chess world champion *Garry Kasparov*.

![minimax algorithm](https://lh4.googleusercontent.com/-ZmrQPNEpND8/Vm255R4wm3I/AAAAAAAAF1M/FPteyjWzmys/w1101-h728-no/minimax.png)

## Conclusion
I really enjoyed working on this project as it gave me the opportunity to learn and improve about different elements: architecture, algorithm, clean code and even history. The task wasn't just to write a piece of code and make it work, but to implement a thoughtful solution that worked in the best way possible.

I'm really looking forward to get code reviews!