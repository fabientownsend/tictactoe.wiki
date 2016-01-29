For this second iteration I got challenged: 
- Make the Tic Tac Toe's board scalable
- Test the "play()" method

Through those two challenges I want to speak about **refactoring** and **testing**.

Firstly I would like to figure out the matter of those challenge, or at least the way I see them. Changing the scalability of the board, in my case I get to change my data structure. It's really interesting how just changing a data-structure can show off the fragility because of the strong coupling between classes and tests. I would like to start quoting **Linus Torvalds**:

> Bad programmers worry about the code. Good programmers worry about data structures and their relationships.

Also the second challenge show that testing is more than just testing an output with your expectation. We have to really thing about our test at least as much as our code, they are their to improve the design of the code, its robustness and document it, so even if it seems complicated, it must have a way to test it anyway.

## Refactoring

The refactoring is really interesting; we have so many reason to refactor a code, to simply improve a variable's name, implement a new feature or fix some nasty bugs. The refactoring is a proof the refactoring is also link by the fact that coding can be "artistic" in a way their isn't only one way to solve a problem, that's why I think that it's a great ability to know when to stop.

In my case I got to refactor my board's datastructure. I used a simple array for my board assuming that my board will keep the same size but this decision made my code became fragile and no modulable. For that I decide to change my board's datastrucre, the simple fact to change one datastructure made me refactor four classes and its tests. Hopefully my code was tested plus the git branch system I could stay really confident in my modification.

I also discover an awesome feature of [codecov](https://codecov.io) which desplay some data before each merge.

[example](https://github.com/fabientownsend/tictactoe/pull/1)
![Codcov metrics](https://lh3.googleusercontent.com/-lBbPJYA_kCE/VpbIpbc8nZI/AAAAAAAAF3Y/IRstmZR01PQ/w1437-h642-no/codcov.png)

I also refactored my "interface" management, I moved out the exception handler that we could find into human and game_engine to a new class console_IO, closer to the point it could happen. I then injected that new class into game_interface. I really would like to try to inject instead of the console_IO a GUI_IO to test the modularity of my code.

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

The point is that, testing is really an huge topic. I was already aware of the subject after read some book like *Essential Skills for the agile developer*, *clean code*, *Working Effectively with Legacy Code* but still, in my first iteration when I reach 92% I was persuaded that I finished the job.

But the reallity is that testing, every case, require effort than just compare an upout to you expectation. I figure out how much I have still to learn about this subject.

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
I'm really excited about those both iteration of this project.

Undecided or trade off
Do not repeat yourself, cf board

I really want to improve and be more disiplined about the SOLID principle and learn more about 
Get excited

I already feel the benefites


Some idea I could try to explore with my project:
- Arrange the different kind of tests
- Improve the perfomence drive by a tool like dtrace
- Imlement a GUI
- Implement en C++ module