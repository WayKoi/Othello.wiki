What is TestNG?
TestNG is a powerful testing framework for Java, offering features beyond basic test execution. Here are some key capabilities:

Annotations:

TestNG provides a rich set of annotations for controlling test flow.
Commonly used annotations include @BeforeSuite, @AfterSuite, @BeforeTest, @AfterTest, @BeforeClass, @AfterClass, @BeforeMethod, and @AfterMethod.
These annotations facilitate setting up and tearing down test environments, providing flexibility in test execution.
Parameterization:

TestNG supports parameterization of test methods using @Parameters annotation, allowing the same test to run with different data sets.
Groups:

Grouping of test methods is possible using the groups attribute of the @Test annotation, enabling the execution of specific sets of tests.
java
Copy code
@Test(groups = "smoke")
public void smokeTest1() {
   // Smoke test code
}
Listeners:

TestNG listeners allow customization and extension of TestNG's behavior.
Custom listeners can perform actions before or after test methods, suites, classes, etc.
java
Copy code
import org.testng.ITestListener;
import org.testng.ITestResult;

public class CustomListener implements ITestListener {
   @Override
   public void onTestSuccess(ITestResult result) {
      System.out.println("Test passed: " + result.getName());
   }
}
Data Providers:

TestNG supports data providers for data-driven testing.
Using @DataProvider annotation, you can supply data to test methods.
java
Copy code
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
Parallel Execution:

TestNG supports parallel execution of test methods at the suite, test, class, or method level, configured in the TestNG XML file.
xml
Copy code
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="MyTestSuite">
   <test name="MyTest" parallel="methods">
      <classes>
         <class name="com.example.MyTestClass"/>
      </classes>
   </test>
</suite>
Advantages of TestNG over JUnit
TestNG annotations are easier to understand than JUnit.
TestNG produces HTML reports and generates logs.
No constraints like @BeforeClass and @AfterClass are present in JUnit.
TestNG facilitates easy grouping of test cases, which is not possible in JUnit.
Additional levels of setup/teardown with @Before/AfterSuite, @Before/AfterTest, and Before/AfterGroup.
TestNG does not extend any class, allowing independence of test cases.
Running test cases of a particular group is supported in TestNG.
TestNG enables parallel execution of test cases, improving overall test execution time.
Setup
Open your build.gradle file and add the TestNG dependency:

gradle
Copy code
dependencies {
   testImplementation 'org.testng:testng:7.8.0'
}
Run Tests with Gradle:

Open a terminal, navigate to your project's root directory, and execute the following command:
bash
Copy code
gradle test
View TestNG Reports:

After running tests, TestNG generates HTML reports in the build/reports/tests directory. Open the HTML file in a web browser to view detailed test results.
Basic Example - BoardTest.java
java
Copy code
import org.testng.annotations.Test;
import static org.testng.Assert.*;
import java.util.ArrayList;

public class BoardTest {

   // ... (Previous test methods)

   @Test
   public void testLookInDirection() {
      // Arrange
      Board board = new Board();
      ArrayList<Pos> flips = new ArrayList<>();

      // Act
      board.lookInDirection(flips, Space.Black, Space.White, 4, 4, 1, 0);

      // Additional assertions can be added based on the expected behavior
   }

   @Test
   public void testGetFlips() {
      // Arrange
      Board board = new Board();

      // Act
      ArrayList<Pos> flips = board.getFlips(Space.Black, 4, 4);

      // Additional assertions can be added based on the expected behavior
   }
}
Test Methods Explained
testReplacePiece
Purpose: Verifies that the replacePiece method sets the correct type of space at a specified position.
Steps:

Creates a Board instance.
Calls replacePiece to replace a piece at a specific position with the color white.
Asserts that the space at the specified position is white.
testPlayMove
Purpose: Verifies that the playMove method correctly plays a move on the board, updating the pieces and flipping the necessary ones.
Steps:

Creates a Board instance.
Defines a move (replace with a valid move).
Calls playMove to play the move on the board.
Asserts that the piece at the move position is the correct color.
testGetPossibleMoves
Purpose: Verifies that the getPossibleMoves method returns the expected possible moves for a given color on the board.
Steps:

Creates a Board instance.
Calls getPossibleMoves for black pieces.
Asserts the expected behavior based on the initial state of the board.
testCountSpaces
Purpose: Verifies that the countSpaces method correctly counts the number of spaces of a specified color on the board.
Steps:

Creates a Board instance.
Calls countSpaces for white pieces.
Asserts that the count matches the initial count of white spaces on the board.
testGetReverse
Purpose: Verifies that the getReverse method correctly reverses the color.
Steps:

Calls getReverse for black, white, and none.
Asserts that the reversed colors are correct.
testLookInDirection
Purpose: Verifies that the lookInDirection method correctly identifies flips in a specific direction.
Steps:

Creates a Board instance.
Calls lookInDirection for a specific direction.
Asserts the expected behavior based on the initial state of the board.
testGetFlips
Purpose: Verifies that the getFlips method correctly identifies flips for a given move position.
Steps:

Creates a Board instance.
Calls getFlips for a specific position.
Asserts the expected behavior based on the initial state of the board.