For this second iteration I got challenged: 
- Make the Tic Tac Toe's board scalable
- Test the "play()" method

Through those two challenges I want to speak about **refactoring** and **testing**.

Firstly I would like to figure out the matter of those challenge, or at least the way I see them. Changing the scalability of the board, in my case I get to change my data structure. It's really interesting how just changing a data-structure can show off the fragility because of the strong coupling between classes and tests.

Also the second challenge show that testing is more than just testing an output with your expectation. We have to really thing about our test at least as much as our code, they are their to improve the design of the code, its robustness and document it, so even if it seems complicated, it must have a way to test it anyway.

## Refactoring

I would like to start quoting **Linus Torvalds**: 

> Bad programmers worry about the code. Good programmers worry about data structures and their relationships.

I used an simple array for my board assuming that my board will keep the same size and then get really simple datastructe for my verification and modification, this decision make my code became fragile, to change this datastructure I get to change 4 classes and its tests. Hopefully my code was tested plus the git branch system I could stay really confident in my modification, I also discover an awesome feature of [codecov](https://codecov.io) which desplay some data before each merge.

[example](https://github.com/fabientownsend/tictactoe/pull/1)
![Codcov metrics](https://lh3.googleusercontent.com/-lBbPJYA_kCE/VpbIpbc8nZI/AAAAAAAAF3Y/IRstmZR01PQ/w1437-h642-no/codcov.png)

I also about the IO management, I moved out the exception handler that we could find into human and game_engine to console_io, closer to the point it could happen. I really would try in a next step  test to inject a GUI to replace the console_io and see if I done the job well. 

Some topics I really want to dive deep are: the SOLID principles, component design and design patterns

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
The testing is really a huge subject, their is so many different types of testing:
- unit test
- integration test
- manual test
- smocking test
- canary test
- ...

Then we have different way to test with (learn those through the challenge):
- dummies
- stubs
- spies
- mocks
- fakes

and finally different methodologie
- Test-driven development (TDD)
- Acceptance Test Driven Development (ATDD)
- Behavior-Driven Development (BDD)

The point is that, testing is really an huge topic. I was already aware of the subject after read book like *Essential Skills for the agile developer*, *clean code*, *Working Effectively with Legacy Code* but still, in my first iteration when I reach 92% I was persuaded that it was complicated to do more.

In my first attempt I get 92% of test coverage, I was fine with that felt that I pushed the test coverage as far as it could. But the reallity is that testing, every case, require effort than just compare an upout to you expectation.

### Test directory structure
In the previous version, inspired from the excelent book How [Working Effectively with Legacy Code](http://www.amazon.co.uk/Working-Effectively-Legacy-Michael-Feathers/dp/0131177052/ref=sr_1_1) (chapeter 18: My Test Code Is in the Way) I got a structure like that:

```
project
|-- MyClass
|-- MyClassTest
```

The author write some really interesting point: *"it's important to consider how easy it will be to navigate back and forth between your classes and your tests"*, *"People will just stop writing tests, and the work will go slower"* & *"Above all, if you choose to separate test and production code, make sure it is for a good reason."*

So his technical is to put all the code into the same directory (with a good convention name) unless you don't want to deliver the tests with the production code. 

However, after testing his solution previously I decided to move my files into a tests directory. I felt that my files start to became a bit messy to be all mix together (even with the name convention). Moreover it's still pretty simple to navigate between my file with an extention like ctrp for vim.

I find my tests file easier to identify, launch and even if it's not my case if I want to remove them, I just to move the directory tests.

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

Then I remove the two others method, rename the method that I refactored and it test each row that excist in the board, in this case it's three row but it could be as much as we want.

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
Undecided or trade off
Do not repeat yourself, cf board
The board datastructure isn't abstract for all class (policy/ui)

There is some things that I really would like to explore, as implement a GUI, improve the perfomance with another algorithm or even try how to implement a C++ module