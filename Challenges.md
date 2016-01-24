When you merge two branch [codecov](https://codecov.io) give you some metrics about the test coverage evolution!
Here is an example: [example](https://github.com/fabientownsend/tictactoe/pull/1)
![Codcov metrics](https://lh3.googleusercontent.com/-lBbPJYA_kCE/VpbIpbc8nZI/AAAAAAAAF3Y/IRstmZR01PQ/w1437-h642-no/codcov.png)

## Testing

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
|-- MyClass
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
conclusion: I think this case is really a great example about how a datastructure changed can impact your code and its tests and require a lot of refactoring. I would just quote **Linus Torvalds**: *"Bad programmers worry about the code. Good programmers worry about data structures and their relationships."*

## Algorithm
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