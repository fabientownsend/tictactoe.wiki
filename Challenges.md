For the second iteration, I was given two challenges:
- To make the game board scalable
- To test the "play()" method
 
I will discuss these two challenges in further detail as I feel this is a necessary step in understanding the impact of both challenges.
 
Firstly, I had to reconsider the data structure in order to change the scalability of the board. In the first version of this project, I couldn’t change the size of the board without breaking the display board, the game policy, etc. The choice to change the data structure was very important in order to allow flexibility in terms of the board size and to enable the game policy to work as expected. It was really interesting to see how changing the data structure can highlight the fragility of the project because of the strong coupling between classes and tests. I would like to quoting **Linus Torvalds**:

> Bad programmers worry about the code. Good programmers worry about data structures and their relationships.
 
The second challenge accentuates that testing is more than just testing an output with your expectation. We have to really think about our tests at least as much as our code; they can help to improve the design of the code, its robustness and document it. When struggling to test complicated methods, it can be tempting to think that there is no way to do so. This is a matter of perspective and requires endurance from the engineer, research and guidance; sometimes all three elements are needed in equal measure and sometimes less so.


## Refactoring

Refactoring is really interesting; we have so many reasons to refactor our code, whether it be to simply improve a variable's name, implement a new feature or fix some nasty bugs. Refactoring also demonstrates that coding can be “artistic" in that their isn't only one way to solve a problem. That's why I think i’s great to have the ability to know when to stop.

In my case I started by refactoring my board's data structure. I had used a simple array for my board assuming that it would never need to be a different size, however, this decision made my code a bit fragile and less modular than it could be. As such, I decided to change my board's data structure. This simple change to the data structure led me to also refactor four other classes and their associated tests. Hopefully, testing and the use of the git branch system will led me feel really confident about my modifications.

I also discover an awesome feature of [codecov](https://codecov.io) which desplay some data before each merge.

[example](https://github.com/fabientownsend/tictactoe/pull/1)
![Codcov metrics](https://lh3.googleusercontent.com/-lBbPJYA_kCE/VpbIpbc8nZI/AAAAAAAAF3Y/IRstmZR01PQ/w1437-h642-no/codcov.png)

I also refactored my "interface” management code by moving the exception handlers found in the human and game_engine classes into a new console_IO class. This puts the exception handling closer to the point where exceptions can occur. I then injected this new class into the game_interface. To test the modularity of my code, one thing I would really like to try is to inject a GUI_IO class into the game_interface instead of the console_IO class.

### Algorithm
Their is an interesting change, the data structure used before was a an array which became an 2 dimention array. 

First version, array:
```python
def setMark(self, position, mark):
    self.board[position] = mark
```

Second version, two dimention array:
```python
def setMark(self, position, mark):
    row =  position/self.boardSize
    column = position - row*self.boardSize
    self.board[row][column] = mark
```
The interesting fact, for both of them the Big-O is a constant also know as O(1) when the Little-O was o(1) and became o(3)

## Testing
The testing is really a wide subject, their is so many different types of testing: unit test, integration, test manual test, smocking test, canary test, ... Then I learnt their are also different way to test with: dummies, stubs, spie, mocks, fakes. And finally different methodologie: Test-driven development (TDD), Acceptance Test Driven Development (ATDD), Behavior-Driven Development (BDD)

I was already aware of the subject after read some amazing books like *Essential Skills for the agile developer*, *clean code*, *Working Effectively with Legacy Code* but, still, I didn't realized the among of knowledge required to master this subject.

Anyway, to archive this second challenge I started to improve my test covering and surprise myself to reach the 100%. In the first iteration I was stuck at 92%, after some reasearch about advanced TDD I found out how I could tests some ticky methods like recursive afte then I decide to sort out my tests with improving the test directory structure.

### Test directory structure
In the previous version, inspired from the excelent book How [Working Effectively with Legacy Code](http://www.amazon.co.uk/Working-Effectively-Legacy-Michael-Feathers/dp/0131177052/ref=sr_1_1) (chapeter 18: My Test Code Is in the Way) I got a structure like that:

```
project
|-- MyClass
|-- MyClassTest
```

The author write some really interesting point: *"it's important to consider how easy it will be to navigate back and forth between your classes and your tests"*, *"People will just stop writing tests, and the work will go slower"* & *"Above all, if you choose to separate test and production code, make sure it is for a good reason."*

So his technical is to put all the code into the same directory (with a good convention name) unless you don't want to deliver the tests with the production code. 

Despite, after testing his solution previously I decided to move my files into a tests directory. I felt that my only one files start to became and a bit messy. Moreover it's still pretty simple to navigate between my file with an extention like CTRP for vim.

After then, I found my tests file easier to identify, launch and it w

My project now look like that:

```
project
|-- /src
    |--MyClass
|-- /tests
    |-- MyClassTest
```

### Scalability of the test and maintenability

Here is an example of a refactoring of tests; the next method ```testWin_whenLineOneWin``` was multiplied by three but since the board became scalable it doesn't make sence to have three test for each row/column.

```python
    def testWin_whenLineOneWin(self):
        boardSize = 3
        rowOne = 0
        board = self.getEmptyBoard(boardSize)
        for column in range(boardSize):
            board[rowOne][column] = Marks.cross

        isWinningRow = self.gamePolicy.rowMarked(rowOne, board, Marks.cross)

        self.assertTrue(isWinningRow)
        self.assertTrue(self.gamePolicy.win(board, Marks.cross))
```

Firstly I just create the method ```setMarkRow``` to create a board with the marks set where in need to my tests.

```python
def testWin_whenLineOneWin(self):
    mark = Marks.cross
    row = 0
    board = self.getEmptyBoard(boardSize)
    board = setMarkRow(board, mark, row)

    isWinningRow = self.gamePolicy.rowMarked(row, board, mark)

    self.assertTrue(isWinningRow)
    self.assertTrue(self.gamePolicy.win(board, mark))
```

Then I remove the two others method testWin_whenLineTwoWin and testWin_whenLineThreeWin, rename the method that I refactored and it test each row that excist in the board, in this case it's three row but it could be as much as we want.

```python
def testWin_whenRowsAreWin(self):
    mark = Marks.cross
    board = self.getEmptyBoardSize(3)

    for row in range(len(board)):
        board = self.setMarkRow(board, mark, row)

        self.assertTrue(self.gamePolicy.rowMarked(row, board, mark))
        self.assertTrue(self.gamePolicy.win(board, Marks.cross))

def setMarkRow(self, board, mark, row):
    for column in range(len(board)):
        board[row][column] = mark

        return board
```
conclusion: I think this case is really a great example about how a datastructure changed can impact your code and its tests and require a lot of refactoring. 


#Conclusion
I really enjoyed working on both iterations of this project as they gave me the opportunity to further my knowledge and to improve my skill. In just a short amount of time, I furthered my knowledge on TDD, algorithm and the way to improve my code through coding by intention.  I am already realising the benefits!

This process has also helped me to find areas that I would like to improve in. For example:
For exemple:
```python
def set_mark(self, position, mark):
    row =  position/self.board_width
    column = position - row*self.board_width
    self.board[row][column] = mark

def get_mark(self, position):
    row =  position/self.board_width
    column = position - row*self.board_width
    return self.board[row][column]
````
The first two lines of code in each of these methods do not respect the rule Do Not Repeat Yourself, but any solution that pops into my head seems better in my opinion; should I create a method with a global variable self.row and self.column or a new class, or a new method? Or, does all that sound over-designed in some way?

I felt undecided about the trade-offs, so I left it like that. I thought that both iterations were close enough that neither would be worse than the other. And if need be, both would be easy to refactor.

So, I would like to improve by being more disciplined with the application of the SOLID principles; not just understanding them but truly mastering them. I would also like to learn more about component principles and research design pattern. By doing this, I will be able to use my project as a means to test my knowledge on subjects that I have learnt about. This is a great opportunity to practically apply the knowledge to a project to see what works, what doesn't and what I could brush up on.

Some ideas that I could try to explore with my project:
- Add another language for the UI
- Improve and sort of the different kind of tests
- Improve the perfomence drive by a tool like dtrace
- Imlement a GUI
- Implement en C++ module