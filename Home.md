# Unbeatable Tic-Tac-Toe
![desk](https://lh5.googleusercontent.com/-YYq2kZnOaiY/Vm25CMNDptI/AAAAAAAAF0g/GfsLUS15KMc/w1092-h728-no/IMG_9918.JPG)

> **Tic-tac-toe** (also known as **Noughts ans Crosses** or **Xs and Os**)
> is a paper-and-pencil game for two players, X and O, who take turns making
> the spaces in a 3x3 grid. The player who succeds in placing three of their
> marks in a horizontal, vertical, or diagonal row wins the game.

[Source: wikipedia](https://en.wikipedia.org/wiki/Tic-tac-toe)

## Goal
The goal is to write a Tic Tac Toe program, the program get three mode:
- human v. computer
- human v. human
- computer v. computer

The computer player never lose and win whenever possible.  
The have the choice of which player goes first.

I also learn:
- Python
- Continus integration 

For the continue integration I used [https://travis-ci.org](Travis) and [https://codecov.io](CodeCov) who have the advantage to be free, easy and quick to configure.

## What is Tic-Tac-Toe

## Architecture
![uml tic tac toe](https://lh3.googleusercontent.com/-dyZO_8Om4as/Vm24NZ0f2NI/AAAAAAAAFz4/dVccF2yEh_Y/w1092-h728-no/IMG_9908.JPG)

## Algorithm
In game theory, games like Tic Tac Toe are part of Zero-sum game, whatever one player win; the other lose.
A way to solve Zero-sum game is with minimax algrotihm which I used for the computer player. Also there is declination of this algorithm who are:
- **Minimax**
- Negamax
- Negascrout

During the ``minimax`` a tree is created and there is two things that compose this tree; the depth and its nodes. The minimax algorithm need to explore each node so we can quickly come to the conclusion that the mode node you have the more depth your tree will and the time complexity will grown really fast.

**Time complexity**: assuming ```b``` is the number of branch for each node (2 in our case), a ```d``` the depth of the tree; the time complexity will be **O(b^d)**

![minimax algorithm](https://lh4.googleusercontent.com/-ZmrQPNEpND8/Vm255R4wm3I/AAAAAAAAF1M/FPteyjWzmys/w1101-h728-no/minimax.png)

## Conclusion  