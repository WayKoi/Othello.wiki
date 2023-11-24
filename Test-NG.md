## What is TestNG?

TestNG is a powerful testing framework for Java, and it offers a variety of features 
beyond basic test execution. Here are some additional features and capabilities 
you can explore with TestNG:

1.Annotations:
TestNG provides a rich set of annotations that allow you to control the flow of 
your tests. Some commonly used annotations include @BeforeSuite, 
@AfterSuite, @BeforeTest, @AfterTest, @BeforeClass, @AfterClass, 
@BeforeMethod, and @AfterMethod. These annotations help in setting up and 
tearing down test environments and provide flexibility in test execution.

2. Parameterization:
TestNG supports parameterization of test methods, allowing you to run the same 
test with different sets of data. You can use the @Parameters annotation to pass 
parameters to your test methods.

3.Groups:
TestNG allows you to group your test methods using the @Test annotation's 
groups attribute. This is useful for running specific sets of tests.
@Test(groups = "smoke")
public void smokeTest1() {
 // Smoke test code
}
@Test(groups = "regression")
public void regressionTest1() {
 // Regression test code
}

4. Listeners: 
TestNG listeners allow you to customize and extend TestNG's behavior. You can 
create custom listeners to perform actions before or after test methods, suites, 
classes, etc.
import org.testng.ITestListener;
import org.testng.ITestResult;
public class CustomListener implements ITestListener {
 @Override
 public void onTestSuccess(ITestResult result) {
 System.out.println("Test passed: " + result.getName());
 }
}
5. Data Providers: 
TestNG supports the use of data providers, allowing you to supply data to test 
methods. This is useful for data-driven testing.
@Test(dataProvider = "myDataProvider")
public void dataDrivenTest(String data) {
 System.out.println("Data-driven test with data: " + data);
}
@DataProvider(name = "myDataProvider")
public Object[][] provideData() {
 return new Object[][] {
 {"Data1"},
 {"Data2"},
 // More data
 };
}
6.. Parallel Execution:
TestNG supports parallel execution of test methods, which can significantly 
reduce the overall test execution time. You can configure parallel execution at 
the suite, test, class, or method level in the TestNG XML file.
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="MyTestSuite">
 <test name="MyTest" parallel="methods">
 <classes>
 <class name="com.example.MyTestClass"/>
 </classes>
 </test>
</suite>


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

## Basic Example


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
