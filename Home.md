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

The user can choose which player goes first. The computer player will never lose and win whenever possible.

I also learnt: 
- Another way to learn a language
- Python
- Continuous integration
- Game theory

Note that for the continuous integration I used [Travis](https://travis-ci.org) and [CodeCov](https://codecov.io), which both have the advantages of being free, easy and quick to configure.

## Architecture
![uml tic tac toe](https://lh3.googleusercontent.com/-dyZO_8Om4as/Vm24NZ0f2NI/AAAAAAAAFz4/dVccF2yEh_Y/w1092-h728-no/IMG_9908.JPG)

The architecture is pretty simple, we have a game engine which manage the different objects: 
- the board
- the players (human and computer)
- game rules
- game user interface

The main file is their for calling the three request of the exercise which are: select the type of game, which player should start and then launch the party. We can easily imagine make possible launch another party or make it able to change the kind of type of game.

## Algorithm
In game theory, games like Tic Tac Toe are part of Zero-sum game, whatever one player win; the other lose.
A way to solve Zero-sum game is with minimax algrotihm which I used for the computer player. Also there is declination of this algorithm who are:
- **Minimax**
- Negamax
- Negascrout

During the ``minimax`` a tree is created and there is two things that compose this tree; the depth and its nodes. The minimax algorithm need to explore each node so we can quickly come to the conclusion that the mode node you have the more depth your tree will and the time complexity will grown really fast.

**Time complexity**: assuming ```b``` is the number of branch for each node (2 in our case), a ```d``` the depth of the tree; the time complexity will be **O(b^d)**

Negamax is a simplication and Negascout an optimisation declination of Minimax.

Also the Minimax have an amazing story, the chess computer [Deep blue](https://en.wikipedia.org/wiki/Deep_Blue_(chess_computer)) was able to looked ahead 12 plies, it was the first one algorithm to beat the chess world champion *Garry Kasparov*
  
![minimax algorithm](https://lh4.googleusercontent.com/-ZmrQPNEpND8/Vm255R4wm3I/AAAAAAAAF1M/FPteyjWzmys/w1101-h728-no/minimax.png)

## Conclusion
I really like to worked on this project, I get the opportunity to learn and improve about architecture, algorithm, clean code code and even history. It wasn't just to write some piece of code and make it work. I take the opportunity to also learn a Python (it could be something else to be honest) and I really feel that it's much better than anyone else tutorial. I'm really looking forward to get a code review now!