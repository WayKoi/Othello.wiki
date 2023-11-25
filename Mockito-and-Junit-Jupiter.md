## Concept

Mocking refers to the development of objects, which are a mock or clone of real objects; 

## Use Case
In unit testing, Mock are used when the program/function you try to test have a dependency on an external system, such as a database interaction ,or an external service. 

for example, if we to test a function sendInvitation(MailServer mailServer), which draft the email and calls 

```
boolean mailServer.send(sender,recipient,cc,body)
```

you can Mock the mailServer object, and define the return of the "mocked" mailServer.send based on the parameters received. 

and then carry on with the rest of testing.

## Advantages of using mocking

pro:
1. requires less setup
2. no cleanup. Since the updates are not made, you don't need to rollback the changes;
3. no dependencies are required.
4. isolated; Task will still pass, even if DB/service fails; 

con:
1. less confidence, as you are using a fake environment;

## Setup
1. Add the following code to the build.gradle file;
```
testImplementation 'org.mockito:mockito-junit-jupiter:5.7.0'
testImplementation 'org.junit.jupiter:junit-jupiter:5.9.3'
```

## Steps (mock)

1. import
```
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;
```
2. create a mock class
```
        board = mock(Board.class);
```
3. stub the class method to return the expected result
```
        when(board.CountSpaces(Space.Black)).thenReturn(1);
        when(board.CountSpaces(Space.White)).thenReturn(2);
```
4. call function using the mock class
```
        int white = board.CountSpaces(Space.White);
```

## Basic Example (mock)


The testing code mocks the board object, defines different returns for the board.CountSpaces function when Space.Black & Space.White is passed in.

```
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.spy;
import static org.mockito.Mockito.when;

import org.junit.jupiter.api.BeforeEach;
@ExtendWith (MockitoExtension.class)
public class GameTest {

    
    private Board board;

    @Test
    public void testCalculateWinner () {
        board = mock(Board.class);
        when(board.CountSpaces(Space.Black)).thenReturn(1);
        when(board.CountSpaces(Space.White)).thenReturn(2);

        int white = board.CountSpaces(Space.White);
        int black = board.CountSpaces(Space.Black);
        
        
        if (white > black) {
            Winner = Space.White;
        } else if (black > white) {
            Winner = Space.Black;
        }

        assertEquals( Space.Black, Winner);
        
    }
```

## Steps Spy


## Example of implementing the same test function using Spy

```
    @Test
    public void testCalculateWinner() {
        // Create a real instance of the Board class and spy on it
        board = spy(new Board());

        when(board.CountSpaces(Space.Black)).thenReturn(1);
        when(board.CountSpaces(Space.White)).thenReturn(2);

        int white = board.CountSpaces(Space.White);
        int black = board.CountSpaces(Space.Black);

        Space winner;
        if (white > black) {
            winner = Space.White;
        } else if (black > white) {
            winner = Space.Black;
        } else {
            winner = Space.None;
        }

        assertEquals(Space.Black, winner);

        verify(board, times(2)).CountSpaces(any());
    }
```
