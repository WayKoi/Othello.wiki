# What is TestNG?

TestNG is a powerful testing framework for Java, offering features beyond basic test execution. Here are some key capabilities:

## 1. Annotations:
- TestNG provides a rich set of annotations for controlling test flow.
- Commonly used annotations include `@BeforeSuite`, `@AfterSuite`, `@BeforeTest`, `@AfterTest`, `@BeforeClass`, `@AfterClass`, `@BeforeMethod`, and `@AfterMethod`.
- These annotations facilitate setting up and tearing down test environments and provide flexibility in test execution.

## 2. Parameterization:
- TestNG supports parameterization of test methods using `@Parameters` annotation, allowing the same test to run with different data sets.

## 3. Groups:
- TestNG allows grouping of test methods using the `groups` attribute of the `@Test` annotation, enabling the execution of specific sets of tests.
  ```java
  @Test(groups = "smoke")
  public void smokeTest1() {
    // Smoke test code
  }

## 4. Listeners:
- TestNG listeners allow customization and extension of TestNG's behavior.
- Custom listeners can perform actions before or after test methods, suites, classes, etc.

```java
import org.testng.ITestListener;
import org.testng.ITestResult;

public class CustomListener implements ITestListener {
  @Override
  public void onTestSuccess(ITestResult result) {
    System.out.println("Test passed: " + result.getName());
  }

## 5. Data Providers:
- TestNG supports data providers for data-driven testing.
- Using `@DataProvider` annotation, you can supply data to test methods.

```java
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

## 6. Parallel Execution:

TestNG empowers developers to achieve parallel execution of test methods at various levels—suite, test, class, or method. This parallelism is configured within the TestNG XML file.

### Example 1:

```xml
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="MyTestSuite">
  <test name="MyTest" parallel="methods">
    <classes>
      <class name="com.example.MyTestClass"/>
    </classes>
  </test>
</suite>